# computer

> Experimental. Apache-2.0. Incubating in iii-experimental while the sandbox
> path is validated end-to-end; graduates to iii-hq/workers once proven.

Drive a full desktop on the [iii engine](https://github.com/iii-hq/iii) bus.
Where the [browser](https://github.com/iii-hq/workers/tree/main/browser) worker
gives an agent a Chromium tab, `computer` gives it a whole screen: it hands the
model a screenshot and clicks, types, and scrolls by coordinate. The harness
discovers `computer::*` as tools automatically, so the model sees the screen and
acts on it with no glue.

The worker does only the one thing no other worker can: capture the screen and
move the cursor. Three backends sit behind one surface:

- **native** (no endpoint, no image): drive the local machine this worker runs
  on, with screen capture and input injection built in. No external server.
- **iii-sandbox** (an `image`): boot a fresh desktop inside an iii-sandbox
  microVM and drive it purely through iii primitives (`sandbox::exec` /
  `sandbox::fs`), no computer-server and no socket into the guest. A fixed
  virtual display means 1:1 coordinates, no HiDPI or multi-monitor ambiguity,
  and no host permission prompts.
- **computer-server** (an `endpoint`): drive a remote or already-running desktop
  by connecting to its in-guest executor over WebSocket. `computer` only
  connects; boot that desktop out of band.

Everything else composes with the workers that already exist: run commands and
touch files with the [shell](https://github.com/iii-hq/workers/tree/main/shell)
worker, persist with `state`, schedule with `cron`. iii owns the session
lifecycle, the bus, durable state, the live screen stream, and the harness that
drives it all.

## What iii adds over a one-shot computer-use client

- **Durable sessions.** Every session is mirrored into `state`; on restart the
  worker reconnects them best-effort, so a crash or redeploy does not lose live
  desktops.
- **A live screen, without polling.** The screencast pump pushes frames onto the
  `computer:frames` stream (`stream::set`), so the console and any number of
  watchers follow the desktop in real time.
- **Reactive lifecycle.** Sibling workers bind `computer::session-started` /
  `computer::session-stopped` instead of polling.
- **Harness-native.** No separate agent loop: the model drives the desktop as
  ordinary tools, and every action is an iii function call with tracing for
  free.

## Setup

This worker is not in the registry yet, so `iii worker add computer` does **not**
work. You run it from source against a local engine. Three steps.

**1. Install and start the iii engine.** The worker connects to it over the bus.

```bash
curl -fsSL https://install.iii.dev/iii/main/install.sh | sh
iii            # starts the engine on ws://127.0.0.1:49134; leave it running
```

**2. Build and run the worker.** Needs a Rust toolchain ([rustup.rs](https://rustup.rs)).
In a second terminal:

```bash
git clone https://github.com/iii-experimental/computer.git
cd computer
cargo run --release      # connects to the engine, registers computer::*
```

Leave it running; it prints `computer ready` once registered. Point it at a
different engine with `cargo run --release -- --url ws://host:49134`.

**3. macOS only: grant permissions.** The native backend needs two, and the
worker tells you when one is missing instead of failing silently. The first
`sessions::start` asks macOS for Screen Recording; if no dialog appears, add it
by hand:

- System Settings > Privacy & Security > **Screen Recording**: enable the
  terminal (or binary) running the worker. Without it, screenshots are the
  wallpaper only, every window stripped.
- System Settings > Privacy & Security > **Accessibility**: same. Without it,
  clicks and typing are silently dropped.

Quit and reopen the terminal after granting so the permission takes effect, then
run the worker again. (No permissions are needed for the sandbox backend below.)

## First session

With the engine and worker running, drive the local desktop from any terminal
with the `iii` CLI:

```bash
# start a session on this machine (native backend)
iii trigger computer::sessions::start --json '{}'
# -> { "session_id": "c1", "endpoint": "native", "screen": {...} }

# see the screen (returns an image block)
iii trigger computer::screenshot --json '{"session_id":"c1"}'

# click at a pixel read off that screenshot (top-left origin)
iii trigger computer::act --json '{"session_id":"c1","action":"click","x":640,"y":360}'

# stop when done
iii trigger computer::sessions::stop --json '{"session_id":"c1"}'
```

Or let an agent drive it: the harness discovers `computer::*` as tools, so a
model started against this engine sees the screen and acts with no glue.

## Sandbox desktop (no host permissions)

To drive a throwaway Linux desktop instead of your Mac (no Screen Recording, no
Accessibility, nothing to grant), run it inside an iii-sandbox microVM:

```bash
# 1. add the sandbox worker (this one IS in the registry)
iii worker add iii-sandbox

# 2. build + register the desktop image (see images/desktop for the walkthrough),
#    then boot a fresh desktop and drive it exactly like a native session
iii trigger computer::sessions::start --json '{"image":"desktop"}'
```

The worker boots the VM, brings up a fixed-resolution virtual display, and drives
it through `sandbox::exec`. 1:1 coordinates, captures every window. iii-sandbox
runs on macOS Apple Silicon (libkrun) and Linux (`/dev/kvm`).

## Driving it from your own worker

The same calls from Rust, for a sibling worker instead of the CLI:

```rust
use iii_sdk::protocol::TriggerRequest;
use iii_sdk::{register_worker, InitOptions};
use serde_json::json;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let iii = register_worker("ws://localhost:49134", InitOptions::default());

    // No endpoint: drive the machine this worker runs on (native backend).
    let started = iii.trigger(TriggerRequest {
        function_id: "computer::sessions::start".into(),
        payload: json!({}),
        action: None,
        timeout_ms: Some(30_000),
    }).await?;
    let session_id = started["session_id"].as_str().unwrap();

    // See the screen: an image block the vision model renders inline.
    iii.trigger(TriggerRequest {
        function_id: "computer::screenshot".into(),
        payload: json!({ "session_id": session_id }),
        action: None,
        timeout_ms: Some(15_000),
    }).await?;

    // Act by coordinate (pixels read off that screenshot, top-left origin).
    iii.trigger(TriggerRequest {
        function_id: "computer::act".into(),
        payload: json!({ "session_id": session_id, "action": "click", "x": 640, "y": 360 }),
        action: None,
        timeout_ms: Some(10_000),
    }).await?;

    Ok(())
}
```

Pass `image` for a sandboxed desktop (see [Sandbox desktop](#sandbox-desktop-no-host-permissions))
or `endpoint` for a remote computer-server desktop
(`json!({ "endpoint": "http://host:8000" })`); omit both to drive the local
machine.

The rest of the surface: `computer::act` (click / right_click / double_click /
move / drag / scroll / type / press / hotkey, by coordinate), `computer::observe`
(screenshot plus the accessibility tree on macOS), `computer::displays`, and
`computer::sessions::list` / `computer::sessions::stop`. For running commands or
reading and writing files on the desktop, use the
[shell](https://github.com/iii-hq/workers/tree/main/shell) worker. Function ids
and schemas live in the code; `cargo run --release -- --manifest` prints them.

## Configuration

Stored in the `configuration` worker under the `computer` key; every field is
editable live from the console. Timeouts and the screencast rate hot-reload;
`default_endpoint` and `os` apply to sessions started after the change.

```yaml
computer:
  default_endpoint: ''      # computer-server endpoint for a remote desktop; empty = drive the local machine (native)
  os: linux                 # guest OS label recorded on sessions
  max_sessions: 2           # concurrent desktop connections
  idle_stop_ms: 300000      # stop sessions idle this long; 0 disables
  screencast_fps: 15        # live-view frame rate cap
  max_screenshot_dimension: 1280 # downscale screenshots/frames to this longest edge (native backend)
  screenshot_quality: 70    # JPEG quality 1-100 (native backend)
  command_timeout_ms: 120000 # timeout for each backend action (fixed at connect)
  connect_timeout_ms: 15000  # backend connect timeout at session start
  sandbox_image: ''          # iii-sandbox image for a sandbox session; empty = name it per call
  sandbox_width: 1280        # sandbox virtual display width
  sandbox_height: 800        # sandbox virtual display height
  sandbox_idle_timeout_secs: 86400 # idle_timeout_secs for sandbox::create; kept high, the worker owns teardown
  screen_capture_preflight: true # macOS: ask for Screen Recording at native start, fail loud if denied; false to skip
```

## Sandbox desktop image

The `iii-sandbox` backend needs a desktop in the guest (Xvfb, xdotool,
imagemagick, openbox). A prebaked image is in [`images/desktop`](images/desktop);
build it, push it, and register it as a `custom_images` entry on the iii-sandbox
worker, then start a session with `{ "image": "desktop" }`. iii-sandbox boots on
macOS Apple Silicon (libkrun) and Linux (`/dev/kvm`).

## Custom trigger types

Sibling workers (and the console UI) can subscribe to session activity. Both
bindings accept an optional `{ "session_id": "..." }` filter.

| Trigger type | Fires when | Payload to subscribers |
|---|---|---|
| `computer::session-started` | A session connected and is ready | `{ session_id, endpoint, os, screen, timestamp }` |
| `computer::session-stopped` | A session ended | `{ session_id, reason: "stopped" \| "idle", timestamp }` |

## Live screen

`computer::screencast::start` / `stop` and `computer::frame` drive the live
viewport: the worker polls the backend at `screencast_fps` and pushes the newest
frame onto the `computer:frames` stream (one item per session). These three are
internal console-UI plumbing, not agent surface, and stay out of agent tool
lists.
