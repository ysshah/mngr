# Tiered restart and unified health-recovery UX (recontextualized)

This is a recontextualization of the original `plan-tiered-workspace-restart.md`
(written before the v2 surgical-restart port landed) against the current repo.
The surgical tier described in v1 now exists; this plan covers the remaining
container-restart tier and the UX/state-machine changes that build on top of it.

## What already exists (do not re-design)

- `libs/mngr_forward/imbue/mngr_forward/server.py` emits
  `workspace_backend_failure` envelopes on connect-error / SSE-EOF /
  502-503-504 / non-2xx-non-3xx response paths (`_INFRASTRUCTURE_5XX_STATUSES`).
  The plugin does NOT 302 on 503; it serves a styled loader. Recovery routing
  is driven from chrome JS via SSE.
- `apps/minds/imbue/minds/desktop_client/workspace_server_health.py` holds the
  tracker. States: `HEALTHY` / `STUCK` / `RESTARTING`. Timer-driven STUCK
  transition (5 s) with a `post_recovery_grace_seconds` window to drain stale
  failures after recovery. `mark_stuck()` exists for dispatch-failure rollback.
- `app.py::_handle_restart_workspace_server_api` dispatches
  `tmux kill-window -t ${MNGR_PREFIX}system-services:svc-system_interface;
  touch services.toml` via `mngr exec` through the `ConcurrencyGroup` / Host
  abstraction. Local + remote handled uniformly. Returns 200 on dispatch ack;
  on dispatch error, returns 502 and calls `mark_stuck`.
- Background probe loop (`_HEALTH_PROBE_INTERVAL_SECONDS = 2 s`) calls
  `agent_creator.probe_workspace_through_plugin` while any agent is non-HEALTHY.
- `/_chrome/events` SSE pushes `workspace_server_status` events, with a
  snapshot of non-HEALTHY agents on connect.
- `static/chrome.js` redirects the content frame to `/agents/{id}/recovery`
  when the currently-displayed agent transitions to STUCK; once-per-episode
  dedup is on `redirectedAgents`.
- `templates/recovery.html` is a full page (not a banner) with a Restart
  button, SSE subscription, and auto-return to `return_to` on HEALTHY.
- `landing.html` marks STUCK rows with a "Server not responding" badge and
  routes a stuck-row click to the recovery page.

User-facing strings still say "workspace server" even though the internal
tmux window moved to `svc-system_interface` and the host directory layout
uses `apps/system_interface/`.

## Scope of this v1.5 plan

The "container restart" tier from v1 is not built. v1's chrome-banner-modal
architecture is obsolete (no banner exists today). The remaining work is the
second tier, the L2 probe, the tracker extensions, and the UX polish.

## Expected behavior

### Auto-recovery (tracker enters STUCK)

- Chrome JS already navigates to the recovery page on STUCK. On entry, the
  page consults the L2 probe result (passed in as a template field, or
  fetched via a small JSON endpoint).
- If L2 says the container is healthy, the page auto-fires surgical restart
  silently and renders: *"System interface got stuck. Reloading (your agents
  are unaffected)."* The Restart button is suppressed in this state.
- The page stays on auto-surgical until SSE reports HEALTHY (auto-return to
  `return_to`) or 15 seconds elapse.
- After 15 s without recovery, OR if L2 initially showed a container-level
  fault, the page switches to a confirmation block: *"Workspace seems
  stuck. Would you like to restart it? (In-progress work may be
  interrupted.)"* with **Restart** and **Cancel** buttons.
- Once container restart is in flight, the page enters a non-dismissable
  in-flight state ("Restarting workspace...") until SSE reports HEALTHY.

### Manual restart affordances

- Landing-page row gains a restart icon. Click opens the confirmation
  block; confirm fires container restart.
- Sidebar workspace row gains a right-click context menu with:
  - **Restart system interface** -- no confirmation, fires surgical
    immediately. If recovery doesn't arrive within 15 s, the recovery
    page's confirmation block appears.
  - **Restart workspace** -- same confirmation as the landing row;
    confirms then fires container restart.

### Failure handling

- Restart dispatch failure (SSH unreachable, docker SDK error, mngr exec
  non-zero exit) drives the tracker into a new `RESTART_FAILED` state
  carrying `last_restart_error`. The SSE payload includes the reason.
  The recovery page renders *"Restart failed: <reason>. Try again?"* with
  a retry button.
- A subsequent probe success at any point flips the tracker back to
  HEALTHY and clears the page.

### Direct navigation fallback

- Direct nav to a stuck workspace still lands on the plugin's 503 loader
  (no 302). The user follows the in-app recovery flow as today. We are
  not adding a plugin-side redirect in this revision; if it ever becomes
  necessary it is a small, isolated follow-up.

### What stays the same

- The plugin remains a dumb reverse proxy + envelope emitter. No probing
  or interpretation moves into it.
- Existing tracker transition rules. `RESTART_FAILED` is additive.
- Existing surgical mechanism: `tmux kill-window` + `touch services.toml`
  dispatched via `mngr exec` (NOT paramiko). Works local + remote through
  the Host abstraction.

## Changes

### New: container-restart tier

- New endpoint `POST /api/agents/{id}/restart-container`. Returns 202
  immediately, marks the tracker `RESTARTING`, and asynchronously calls
  into `ProviderInstanceInterface` to bounce the container. Dispatch
  failures land the tracker in `RESTART_FAILED` (SSE-broadcast).
- Gated on `ProviderInstanceInterface.supports_shutdown_hosts`. For
  providers that return `False` (currently Modal), the endpoint returns
  409 and the manual UI affordances are hidden / disabled.
- **Open design question (resolve before implementation):** for non-local
  providers (vps_docker, lima, imbue_cloud, ssh), `stop_host` + `start_host`
  shuts and restarts the entire host VM, which is heavier than "restart
  the container." The two reasonable options:
  - (a) Treat host stop/start as "container restart" for v1.5. Slow on
    cloud providers (minutes) but uses only existing operations.
  - (b) Add a new fine-grained `restart_container` operation to
    `ProviderInstanceInterface` that providers can implement separately
    (e.g. via `docker restart` over SSH for vps_docker). More plumbing,
    much faster restart UX.
  Default to (a) for v1.5 and tag (b) as a follow-up unless you say
  otherwise. Pass `create_snapshot=False` to `stop_host` to keep latency down.

### Restart-workspace-server endpoint

- Migrate to literal 202 + SSE-driven completion for symmetry with the
  container endpoint. Behavior is effectively unchanged today; this is a
  status-code change and a small recovery-page state-machine update.

### New: layer-2 probe

- Background task in minds that, while any agent is non-HEALTHY, every
  2-3 s runs `mngr exec` of a small composite check:
  `tmux has-session -t ${MNGR_PREFIX}system-services 2>/dev/null &&
   curl --max-time 1 -fs http://localhost:<ttyd_port>/ >/dev/null`.
  Provider-agnostic; works wherever `mngr exec` works.
- Also run once on first transition into STUCK so the recovery page can
  decide tier without waiting for the next periodic tick.
- Feed L2 probe failures into the tracker as a STUCK-driving signal
  alongside L1 envelopes.
- Probe is idle when all tracked agents are HEALTHY (same activation
  contract as today's L1 probe loop).
- `docker inspect` from v1 is dropped -- it only works on the
  local/docker provider and adds a per-provider branch for marginal
  value over the `mngr exec` composite check.

### Tracker

- Add `RESTART_FAILED` state and a `last_restart_error: str | None` field
  on `_AgentRecord`. New transition method `mark_restart_failed(agent_id,
  error)` that replaces the current `mark_stuck` call site on dispatch
  failure. SSE payload extended with optional `error` field.
- Existing `mark_stuck` stays for L2-probe-driven STUCK from RESTARTING
  (i.e. probe says still bad but no explicit dispatch error).

### Frontend

- Drop the chrome-banner work item from v1 -- there is no banner now.
- `templates/recovery.html`: extend the JS state machine with
  auto-surgical, 15 s escalation timer, confirmation block, in-flight,
  and `RESTART_FAILED` states. Read initial tier suggestion from a new
  template field or `/api/agents/{id}/health` lookup so the page knows
  which state to enter on load.
- `landing.html` / `static/landing.js`: add a per-row restart icon. Click
  opens the confirmation block (inline or as a small modal) and on
  confirm POSTs to `/api/agents/{id}/restart-container`.
- `static/sidebar.js`: add a right-click context menu (it does not exist
  today) with the two entries described above.
- User-facing copy rename: "workspace server" -> "system interface" across
  the recovery page title/body, landing badge, sidebar menu entries, and
  any other user-visible strings. Internal symbols
  (`WorkspaceServerHealthTracker`, `workspace_server_status`, the
  endpoint path `restart-workspace-server`) keep their names in v1.5 to
  avoid breaking pinned URLs; renaming those is a follow-up.

### Tests

- `workspace_server_health_test.py`: add cases for `RESTART_FAILED`
  transitions and `last_restart_error` propagation.
- `test_desktop_client.py`: add cases for the container-restart endpoint
  (202 path, `supports_shutdown_hosts=False` -> 409), L2 probe driving
  STUCK, and the recovery page's tier selection.
- `mngr_forward/server_test.py`: no changes -- the plugin contract is
  unchanged.
- One `@pytest.mark.docker` test exercises a real `stop_host` + `start_host`
  cycle against the local/docker provider end-to-end.

### Changelog

- `changelog/tiered-workspace-restart-v2.md`: brief description of the
  container-restart tier, the L2 probe, the auto-surgical UX, and the
  copy rename.

## Open questions

- **Container-restart granularity for non-local providers** (option a vs
  option b above). Default a; confirm before implementation.
- **`supports_shutdown_hosts=False` UX** (Modal): hide the affordance
  entirely, or show it disabled with a tooltip explaining why?
- **L2 probe cadence**: 2 s matches the L1 probe and the chrome
  redirect-poll cadence; 3 s halves the `mngr exec` traffic. Default 2 s
  for parity.
- **Confirmation block vs modal**: inline block in the recovery page is
  simpler; a true modal overlay matches v1's wording. The recovery page
  is already a dedicated route, so an inline block reads better. Default
  inline.
- **Endpoint path rename** (`restart-workspace-server` ->
  `restart-system-interface`): out of scope for v1.5 because it breaks
  any pinned callers; revisit after the copy rename settles.
