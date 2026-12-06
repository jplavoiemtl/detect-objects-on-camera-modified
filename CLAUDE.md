# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Working Guidelines

1. **Think first, then read**: Before making any changes, think through the problem and read relevant files in the codebase.

2. **Check in before major changes**: Before making any major changes, check in with the user to verify the plan.

3. **Explain changes at a high level**: At every step, provide a high-level explanation of what changes were made.

4. **Keep it simple**: Make every task and code change as simple as possible. Avoid massive or complex changes. Every change should impact as little code as possible. Simplicity is paramount.

5. **Maintain architecture documentation**: Keep a documentation file that describes how the architecture of the app works inside and out.

6. **Never speculate about unread code**: Never make claims about code you haven't opened. If a specific file is referenced, read it before answering. Investigate and read relevant files BEFORE answering questions about the codebase. Give grounded, hallucination-free answers.

## Project Overview

This is an Arduino UNO Q object detection application that runs on the Arduino App Lab platform. It detects objects from a USB camera feed using the `video_objectdetection` Brick and provides a web-based UI for real-time monitoring.

## Running the Application

The app runs on Arduino UNO Q hardware via Arduino App Lab:
```bash
arduino-app-cli app start user:detect-objects-on-camera-modified
arduino-app-cli app stop user:detect-objects-on-camera-modified
```

Access the web UI at `<board-hostname>.local:7000` (e.g., `arduino-q.local:7000`).

**Note**: Windows users need [Bonjour](https://support.apple.com/kb/DL999) installed for `.local` hostname resolution. Alternatively, add `192.168.30.223 arduino-q.local` to your hosts file.

## Architecture

### Backend (Python)

**Entry Points:**

- `python/main.py` - Supervisor wrapper that auto-restarts `inner_main.py` on crash (exit code 1)
- `python/inner_main.py` - Main application logic

**Core Modules:**

- `capture.py` - Video frame capture via Socket.IO from the video runner container (`ei-video-obj-detection-runner:4912`). Handles reconnection, staleness detection, bbox scaling, and frame retry with immediate reconnect triggering
- `mqtt_client.py` - MQTT client for publishing detection events and device status
- `mqtt_secrets.py` - MQTT credentials (broker IP, port, username, password, client ID)
- `persistence.py` - Detection history storage in `data/imageslist.log` (JSON lines), image rotation, and persistent settings (`data/settings.json`) with debounced atomic writes
- `health_monitor.py` - Watchdog that monitors MQTT connectivity and attempts device reboot if MQTT is down for 5 minutes. It no longer contains any Docker/container-restart code — that was removed 2026-08-23; see "In-app runner restart cannot work" below
- `ui_handlers.py` - WebSocket event handlers for frontend communication
- `video_recorder.py` - Circular JPEG pre-buffer plus MP4/WebM clip writer for detection videos. The pre-buffer is bounded by **age**, not frame count, and clips are never encoded across a stream outage (see `_trim_to_contiguous`) — both guard against the clip-duration failure documented in `project_plans/video_clip_duration_fix.md`

**Arduino App Bricks Used:**

- `WebUI` - Hosts the web interface and Socket.IO transport
- `VideoObjectDetection` - **Opens the camera in this container** (`/dev/video0`) and pushes JPEG frames over TCP to the runner on port 5050; inference results come back over Socket.IO on 4912. See "Data flow" under Docker Architecture. Runs YOLO-based object detection on video frames. Uses `on_detect_all` callback which sends all detections regardless of confidence. Python-side threshold filtering is applied in `inner_main.py`. **Payload conventions changed with the App Lab SDK update** — two separate changes: (1) detection values are wrapped in a list of dicts, and (2) `bounding_box_xyxy` is now in **source-frame pixels** (640x480), where it was previously model-input space (416x416). The raw bbox is also what gets published to MQTT in `inner_main.py`, so those coordinates changed units too
- `Bridge` - Controls hardware (LED state, animations)

### Frontend (assets/)

- `index.html` - Main page with video iframe, confidence slider, label dropdown, and detection history navigation
- `app.js` - Socket.IO client handling detection events, history browsing, and UI updates
- `style.css` - Styling (not shown but referenced)

### Key Configuration Constants

In `inner_main.py`:

- `DEBOUNCE_SECONDS = 60` - LED stays on this long after detection
- `_DEFAULT_CONFIDENCE = 0.6` - Default detection threshold (overridden by `data/settings.json` if present)
- `_DEFAULT_LABEL = "bottle"` - Default target object label (overridden by `data/settings.json` if present)
- `LOCAL_TIMEZONE = 'America/Montreal'` - Timestamp timezone
- `LOW_FPS_WARN = 5.0` - Stream fps below this logs a `[STREAM]` warning. A degraded stream must be loud; the previous check only fired at exactly 0 fps and stayed silent for two months

In `capture.py`:

- `VIDEO_STREAM_PORT = 4912` - Video runner Socket.IO port
- `VIDEO_WS_HOST = "ei-video-obj-detection-runner"` - Video runner Docker hostname
- `MODEL_INPUT_SIZE = 416` - YOLO input dimensions. **No longer used for bbox scaling** — the brick reports frame-space pixels, so `scale_bbox_to_frame()` passes them through unchanged. Do not reintroduce magnitude-based guessing between model space and frame space; the two ranges overlap and the guess is wrong ~half the time (see `project_plans/bbox_coordinate_space_fix.md`)
- `FRESH_RETRY_TOTAL = 5.0` - Seconds to retry frame capture during detection save (triggers immediate reconnect if disconnected)
- `WATCHDOG_MAX_OFFLINE = 300.0` - Seconds offline before the outage is called sustained. **Logs only** — the app cannot restart the runner
- `OUTAGE_LOG_INTERVAL = 300.0` - Minimum seconds between repeats of that warning. Deliberately rate-limited: the unbounded loop this replaced destroyed the evidence of the failure it was reacting to

In `video_recorder.py`:

- `BUFFER_SECONDS = 2` - Seconds of pre-detection footage, enforced by frame **age**
- `POST_SECONDS = 8` - Seconds of post-detection footage
- `MAX_FPS_ESTIMATE = 30` - Safety cap on buffer length only; not the eviction policy
- `MAX_STREAM_GAP = 2.0` - Frames spaced wider than this mark a stream outage; everything before the last such gap is dropped rather than spliced into the clip
- `FINALIZE_GRACE = 2.0` - Seconds past the post deadline before the watchdog thread forces the write (a stalled stream must not leave `_recording_active` stuck True)

In `persistence.py`:

- `MAX_DETECTION_IMAGES = 40` - Max saved detection images before rotation
- `SETTINGS_SAVE_DEBOUNCE = 3` - Seconds to wait before writing settings to disk (coalesces rapid changes)
- Detection images saved to `assets/images/` (served by WebUI)
- Log file at `data/imageslist.log`
- Settings file at `data/settings.json` (persists confidence & label across restarts)

### WebSocket Events (Frontend <-> Backend)

**Backend to Frontend:**

- `detection_saved` - New detection captured with image
- `history_list` - Full detection history array
- `labels` - Available detection labels and current selection
- `threshold` - Current confidence threshold
- `image_data` - Single detection record by index

**Frontend to Backend:**

- `override_th` - Change detection confidence threshold
- `override_label` - Change target detection label
- `request_labels`, `request_history`, `request_threshold`, `request_image` - Data requests

### MQTT Topics

- `unoq/status` - Device heartbeat (online/offline/active/idle)
- `unoq/detection` - Detection events with label, confidence, bbox

## Docker Architecture

The app runs as two Docker containers managed by Arduino App Lab:

1. **Main container** (`detect-objects-on-camera-modified-main-1`) - Runs the Python app on port 7000
2. **Video runner container** (`detect-objects-on-camera-modified-ei-video-obj-detection-runner-1`) - Edge Impulse inference service on port 4912

### Data flow — the main container owns the camera

This is the **reverse** of what earlier revisions of this file claimed. Verified
2026-08-23 by reading the brick source inside the running container:

```
 main container                                    runner container
 ───────────────────────────────                   ────────────────────────────
 VideoObjectDetection brick
   Camera() ── opens /dev/video0
   camera_loop() ──── JPEG frames ──TCP 5050──▶  gst tcpserversrc ! jpegdec
                                                   └▶ yolo-x inference
 capture.py  ◀────── Socket.IO 4912 ──────────────  serves ws/http on :4912
```

- `arduino/app_bricks/video_objectdetection/__init__.py:63` — `Camera()` opens
  `/dev/video0` (set by `VIDEO_DEVICE` in `.cache/app-compose-overrides.yaml`)
- `:183 camera_loop()` — connects to `runner:5050`, sends a priming black frame,
  then streams JPEG frames captured from the camera
- The runner's actual pipeline is
  `tcpserversrc host=0.0.0.0 port=5050 ! jpegdec`. The
  `gst-launch-1.0 v4l2src device=/dev/video0 ...` lines it prints on failure are
  **example hints in its troubleshooting text**, not what it runs.

Consequences worth remembering:

- `inner_main.py` holding an open fd on `/dev/video0` is **correct and expected** —
  it is the brick doing its job. It is not a leak.
- The runner never touches the camera. A camera problem shows up in the **main**
  container, not the runner.
- Restarting the runner does not restart the camera feed.

### Platform versions

Updated by JP on 2026-11-05. The update stopped the app and removed its containers;
it had to be started again with `arduino-app-cli app start`.

| Component | Before (to 2026-11-05) | Now |
|---|---|---|
| `arduino-app-cli` / daemon | 0.12.1 | 0.14.1 |
| `arduino-app-lab` (board) | 0.9.0 | 0.12.0 |
| `arduino-router` | 0.9.0 | 0.11.0 |
| `arduino-unoq-radio-firmware` | 0.6.1 | 0.7.0 |
| Brick assets | 0.11.0 | 0.13.2 |
| Runner image | `ei-models-runner:0.11.2` | `ei-models-runner:0.13.2` |
| Main image | `python-apps-base:0.11.0` | `python-apps-base:0.13.2` |

Verified after the 0.13.2 update: runner command and healthcheck unchanged; the
brick still reports `bounding_box_xyxy` in source-frame pixels (a real detection gave
`[274, 60, 357, 346]` on 640x480); clips 10.0 s at 9.5 fps; watchdog suite 24/24.
The brick directory also has `brick_compose.ventunoq.yaml` (`ei-qnn-models-runner`,
for VENTUNO Q); the UNO Q uses `brick_compose.yaml`. `wsaccel` is still absent from the
main image, so `capture.py` must keep `skip_utf8_validation` (see "Websocket UTF-8
validation" below). 0.13.2 did **not** fix the runner `node` leak: a month of memlog
(Nov 5 – Dec 6) gave ~99 MB/day with no browser viewer and ~78 MB/day with one (before
the UTF-8 fix: ~85 and ~200). Handled by the watchdog's planned night restart.

After any App Lab update, recheck: the app is running, the bbox units, clip duration,
`./tools/test_runner_watchdog.sh`, and that `tools/runner_memlog.sh` still finds `node`.

### Websocket UTF-8 validation (fixed 2026-11-05)

`capture.py` creates its Socket.IO client with
`websocket_extra_options={"skip_utf8_validation": True}`. **Do not remove it.**
Without the compiled `wsaccel` helper (absent from `python-apps-base`), `websocket-client`
validates each ~80 KB base64 frame byte by byte in pure Python: 85–93 ms per frame,
~80% of a core at 9.5 fps, holding the GIL. That capped the app near 10 fps (lower with
bigger daytime frames), delayed Socket.IO pongs and caused reconnect storms when a
browser viewer was also connected. Likely present since `websocket-client` was added
on 2025-12-18 (`1723a6c`).

| | Before | After |
|---|---|---|
| Main container CPU | 102–114 % | ~26 % |
| Load average | ~4.0 | ~2.1–2.4 |
| `[STREAM]` | 4.5–9.5 fps, frequent disconnects | `fps=10.0 disconnects=0 max_gap=0.13s` |

Safe: the peer is the local runner and base64 is ASCII; a bad frame still fails
`b64decode`/`imdecode`, which `_process_frame_data` catches. Details and rollback:
`project_plans/websocket_utf8_cpu_fix.md`.

### The healthcheck is a readiness gate, not a liveness probe

From the brick's compose
(`/var/lib/arduino-app-cli/assets/0.13.2/compose/arduino/video_object_detection/brick_compose.yaml`;
the directory name follows the brick assets version, see "Platform versions" below):

```yaml
healthcheck:
  test: ["CMD-SHELL", "grep -i ':13BA' /proc/net/tcp | grep ' 0A ' || exit 1"]
  interval: 2s
  retries: 25
```

Paired in the generated `app-compose.yaml` with:

```yaml
main:
  depends_on:
    ei-video-obj-detection-runner:
      condition: service_healthy
```

Its job is to hold `main` back until the runner is ready to **accept** the TCP feed.
For that purpose it is correct. It goes false the moment the feed connects, because
a single-connection TCP server stops listening once it accepts.

So as a **liveness** signal it is exactly inverted, and both readings are verified:

| Runner state | Port 5050 | Docker health |
|---|---|---|
| Streaming normally | `01` ESTABLISHED only | `unhealthy` (failing streak 15533) |
| Crash-looping, no feed | `0A` LISTEN, waiting | **`healthy`** |

Never restart on `health=unhealthy`. The first cron watchdog did exactly that, for
seven weeks. Port 4912 is the real service port and holds a genuine `0A` listener.

### In-app runner restart cannot work (code removed 2026-08-23)

`health_monitor.restart_video_runner_container()` **could never succeed**, and has
now been deleted along with its Unix-socket and host-API helpers (~110 lines). Do
not reintroduce it. The main container is sandboxed with no Docker socket, no Docker
CLI and no Docker API, so every fallback failed on every cycle:

```
[HEALTH] Docker socket not found at /var/run/docker.sock
[HEALTH] Docker API at 172.17.0.1:2375 failed: [Errno 111] Connection refused
[HEALTH] Trying docker CLI as last resort...
sh: 1: docker: not found
[HEALTH] ✗ All container restart methods failed
```

Commit `d380c87` (2026-01-10) documented this limitation; a later revision of this
file wrongly claimed the restart works "via the Docker Unix socket". It does not.

Worse, the retry loop was unbounded: on 2026-08-23 it wrote **36,087 log lines in
55 minutes** (3,222 of them `sh: 1: docker: not found`), rotating the main
container's log past the point of the failure it was reacting to and destroying the
evidence.

`capture.py` still detects a sustained outage, but now only logs it, at most once per
`OUTAGE_LOG_INTERVAL`, naming the host watchdog as the recovery path. Recovery belongs
outside the container — that is what `tools/runner_watchdog.sh` is for.

**Manual recovery:**

```bash
docker restart detect-objects-on-camera-modified-ei-video-obj-detection-runner-1
```

### Known failure: /dev/shm exhaustion

The runner writes decoded frames to `multifilesink location=resized%05d.jpg` with a
working directory of `/dev/shm/edge-impulse-cli*` — a **64 MB tmpfs** (Docker's
default `ShmSize`, not overridden by the brick compose).

If the runner is killed abnormally, its frames are left behind and the tmpfs fills.
Every subsequent start then fails on its first write (~70 ms after accepting the
feed) with *"GStreamer stopped before emitting any images"*, leaking one more empty
temp dir per attempt. **The loop is self-sustaining — it never recovers on its own.**

Diagnose:

```bash
docker exec ...-runner-1 df -h /dev/shm        # 100% full is the tell
docker exec ...-runner-1 ls -d /dev/shm/edge-impulse-cli* | wc -l
```

Fix without restarting anything:

```bash
docker exec ...-runner-1 sh -c 'rm -rf /dev/shm/edge-impulse-cli*'
```

The crash loop heals on its next cycle, with no restart and no dropped container.

**A `docker restart` of the runner also fixes it** — verified by injection on
2026-09-02: the tmpfs is recreated with the container's process namespace, so
`/dev/shm` comes back empty. It is the blunter of the two remedies (the container
goes down and the brick spends ~40s reconnecting) but it means the watchdog's plain
restart is a valid recovery path for this failure, and no `/dev/shm`-aware special
case is needed in it.

**Recurred 2026-09-02**, 10 days after the first occurrence, from the same cause:
`node` OOM-killed at 897 MB, `/dev/shm` 100% full with 1,761 leaked dirs, ~6 runner
restarts/minute, no video for 4.9 hours. The ten-day cadence is holding. Full
investigation: `project_plans/video_runner_shm_exhaustion.md`.

### Host watchdogs: three failures, and the rules for any future one

Three host cron watchdogs have failed, each differently. The first two acted when
they should not have; the third could not act at all:

```bash
# v1 — Jan 10 to Mar 1 2026 (commit d380c87) — restarted every 2 min for 7 weeks
*/2 * * * * docker ps --filter "health=unhealthy" -q | grep -q . && docker restart ...

# v2 — Mar 1 to Aug 12 2026 (commit 1abba7a) — REMOVED, DO NOT REINSTATE
*/2 * * * * docker exec ...-runner-1 netstat -tuln | grep -q :4912 || docker restart ...

# v3 — Aug 23 to Sep 2 2026 (commit 9e1187e) — bounded and safe, but BLIND
*/2 * * * * .../tools/runner_watchdog.sh     # probed 4912 with a bare TCP connect
```

v1 trusted Docker health status, which is inverted (above). v2 was correct until the
App Lab update to brick assets `0.11.0` removed `netstat` from the runner image, so
`docker exec` exited 126 and `||` fired **every single run** — 720 restarts a day,
~28s of downtime out of every 120s, corrupting detection clips for two months. See
`project_plans/video_clip_duration_fix.md`.

v3 was this repo's own `tools/runner_watchdog.sh`. Its escalation, cap and cooldown
were all correct — and it never used any of them, because its probe could not fail.
It tested port 4912 with a bare TCP connect, but **`docker-proxy` holds that host
port for the container's entire lifetime**, regardless of whether anything inside is
alive:

```
root 1069173  Aug23  /usr/sbin/docker-proxy -proto tcp -host-ip 0.0.0.0                      -host-port 4912 -container-ip 172.20.0.2 -container-port 4912
```

So the connect always succeeded. On 2026-09-02 the runner crash-looped for **4.9
hours** while the watchdog log stayed completely empty. Measured during that
outage, and again by deliberate injection afterwards:

| Runner state | TCP connect to 4912 | HTTP GET to 4912 |
|---|---|---|
| Streaming normally | accepted | 200 |
| Crash-looping | **accepted** | connection reset |
| Paused (`docker pause`) | **accepted** | times out |

A bare TCP connect on a published port is a permanent false **positive**, exactly as
Docker health status is a permanent false **negative**. Both are useless as liveness
signals, for opposite reasons.

Rules for any future watchdog:

- **Bound the blast radius first.** Cap restarts (e.g. 2/hour) with a cooldown and a
  timestamped log. Both failures above were unbounded; a cap would have turned each
  into a nuisance instead of a months-long outage.
- **Probe port 4912 from the host with an HTTP request**
  (`curl -sS --max-time 5 -o /dev/null http://127.0.0.1:4912/`). The probe must prove
  the service *answers*; a bare TCP connect only proves `docker-proxy` is running and
  is always true (that was v3). Never `docker exec` — the image's toolset changes
  without warning. Never Docker health status.
- **Distinguish "target is down" from "our probe broke."** Act only on curl's
  transport failures (7, 28, 35, 52, 56). Any other exit code means curl could not do
  its job, and must stop the watchdog rather than trigger it — reading broken tooling
  as a sick container is exactly what turned v2 into 720 restarts a day.
- **Require several consecutive failures** before acting. Both failures above acted
  on a single probe.
- **Never use `||`** with a command that can fail for reasons other than an unhealthy
  target. `||` fires on exit 126/127 too.
- **Test it against a simulated failure, not a closed port.** Every one of the three
  failures above would have been caught before install by a test that reproduced the
  real failure shape. v3 was "verified" with `WATCHDOG_PORT=59999` — a port with no
  `docker-proxy` in front of it, i.e. the one condition under which its probe worked.
  `tools/test_runner_watchdog.sh` now does this properly.

### The watchdog script

`tools/runner_watchdog.sh` implements the rules above. It lives **in the repo**, not
only in `crontab`, because the first two watchdogs existed solely as a crontab line
described in a markdown file — and the description went stale while the job kept
running. Install it from here so the code and its documentation move together.

| Situation | Action |
|---|---|
| Service on 4912 answers HTTP | Silent, exit 0 |
| Probe tool itself failed | Log `ERROR`, **do nothing** — never act on a broken probe |
| Container stopped or absent | Silent, exit 0 — a deliberate `app stop` is not a fault |
| 1-2 consecutive failures | Log `WARN`, do nothing |
| 3 consecutive failures | `docker restart`, record the timestamp |
| Already 2 restarts this hour | Log `BLOCKED`, refuse — needs a human |
| Service recovers | Log `OK`, reset the counter |
| Healthy, 02:00–05:00 Montréal, `node` RSS > 500 MB | `PLANNED` restart, at most once per night, same hourly cap |
| Healthy, night window, `node` RSS unreadable | Log `ERROR` once per day, **do nothing** |

**Planned night restart (added 2026-12-06).** The runner's `node` leak (upstream,
unchanged by App Lab 0.13.2) runs ~80–100 MB/day with or without a browser viewer
once the UTF-8 fix removed the reconnect storms (memlog, Nov 5 – Dec 6). Left to the
probe alone the runner lived ~8 days (restarts Nov 14, 22, 29, no OOM kills), but the
last 3–4 days of each cycle were degraded: fps 9.8 → 5–7, up to 243 app disconnects
a day, up to 85 GB/day of swap-in, ~130 MB free RAM. Degradation starts around
500 MB, so the watchdog now restarts the runner at night once `node` passes that,
before it degrades. Memory is read with `docker top -eo pid,comm,rss` (host `ps`,
not `docker exec`). Expect a `PLANNED` line every ~3–4 nights; one every night means
the leak got faster, none for a week means the reading broke or the leak was fixed.

State and log live in `~/.local/state/runner-watchdog/`. The log self-trims to 500
lines, deliberately: the in-app recovery loop it replaces wrote 36,087 lines in 55
minutes and destroyed the evidence of the failure it was reacting to.

**Status: INSTALLED on the board since 2026-08-23**, running every 2 minutes from
the `arduino` user's crontab. Keep this line current — a stale "not installed" note
is exactly how the old `AGENTS.md` kept recommending a harmful cron job.

Check, install, or remove:

```bash
crontab -l                      # expect one runner_watchdog line (+ the runner_memlog line, see below)
(crontab -l 2>/dev/null; echo '*/2 * * * * /home/arduino/ArduinoApps/detect-objects-on-camera-modified/tools/runner_watchdog.sh') | crontab -
crontab -r                      # removes ALL cron jobs for this user
```

Run it once by hand — silence and exit 0 means healthy:

```bash
/home/arduino/ArduinoApps/detect-objects-on-camera-modified/tools/runner_watchdog.sh; echo "exit=$?"
```

Tunable via environment: `WATCHDOG_FAIL_THRESHOLD` (3), `WATCHDOG_MAX_RESTARTS` (2),
`WATCHDOG_PORT` (4912), `WATCHDOG_PROBE_TIMEOUT` (5), `WATCHDOG_CONTAINER`,
`WATCHDOG_STATE_DIR`, `WATCHDOG_DRY_RUN`, `WATCHDOG_MEM_LIMIT_MB` (500; `0` disables
the planned restart), `WATCHDOG_MEM_START_HOUR` (2) / `WATCHDOG_MEM_END_HOUR` (5,
exclusive), `WATCHDOG_MEM_TZ` (`America/Montreal`), and `WATCHDOG_HOUR` (tests only).

Dry-run the planned restart against the live runner without touching its state:

```bash
D=$(mktemp -d); WATCHDOG_DRY_RUN=1 WATCHDOG_HOUR=3 WATCHDOG_STATE_DIR=$D ./tools/runner_watchdog.sh; cat $D/watchdog.log; rm -rf $D
```

### Runner memory logger (read-only)

`tools/runner_memlog.sh` appends one line every 10 minutes to
`~/.local/state/runner-watchdog/memlog.log` (self-trims to ~31 days): `node` RSS and
swap, host `MemAvailable` and swap used, connections on 4912 split into internal
(main container) and external (browsers), plus the main app's Socket.IO disconnects
and average fps over the interval. It never acts on anything.

It also logs slow host-level decline, as counters cumulative since boot (diff two
lines for a rate): `sunreclaim_mb` (unreclaimable kernel slab), `pswpin`/`pswpout`,
`tcp_out`/`tcp_retrans` (host network namespace only — SSH/SMB, not container
traffic) and `wlan_tx_mb`. On 2026-11-01, after 80 days of uptime, Wi-Fi throughput
board→PC had fallen to 0.4–0.58 MB/s with a good signal (90%, 270 Mbit/s); a reboot
restored 2.8–3.2 MB/s, and `SUnreclaim` went 114 → 42 MB. The live stream needs
~820 KB/s, so below that the browser falls behind (~20 s live delay) and `Latest`
slows. Which component degraded (Wi-Fi driver `ath10k_snoc` vs a kernel slab leak)
is not yet proven.

Why it exists: on 2026-11-01 the leak was ~185 MB/day (vs ~75 MB/day in August),
watchdog restarts had shortened from every 12 to 7 to 5 days, and fps sagged from 10
toward ~5 in the days before each restart. A hidden live iframe also keeps streaming
~600 KB/s over the board's Wi-Fi while a saved image is shown, which pushed Wi-Fi RTT
to 0.1–1.5 s and made `Latest` take ~0.8 s instead of ~0.3 s. The log is meant to show
whether viewers or reconnects speed up the leak.

**Status: INSTALLED on the board since 2026-11-01**, `*/10` in the `arduino` user's
crontab, next to the watchdog line.

```bash
tail ~/.local/state/runner-watchdog/memlog.log
```

### Testing the watchdog — run the suite, never a closed port

```bash
./tools/test_runner_watchdog.sh          # 37 cases, no board impact, ~30s
```

**Do not "verify" this script by pointing it at a closed port.** That is what was
done in August 2026 (`WATCHDOG_PORT=59999`) and it passed while the watchdog was
blind — a closed port has no `docker-proxy` in front of it, so the test avoided the
one component that was broken.

The suite reproduces the real failure shape offline, with three local listeners:

| Fixture | Behaviour | Represents |
|---|---|---|
| `healthy` | `python3 -m http.server` — accepts + answers | a live runner |
| `proxyonly` | accept-then-close, no HTTP | **`docker-proxy` over a dead runner** |
| `dead` | nothing listening | container gone |

Any probe that cannot tell `healthy` from `proxyonly` is not a liveness check. That
one case is the whole reason the suite exists.

It also covers escalation, the hourly cap, `BLOCKED`, recovery reset, a stopped
container, log trimming, and — the v2 lesson — that a broken or missing probe tool
never triggers a restart. Section 8 covers the planned night restart: above/below the
limit, inside/outside the window (05:00 is outside), once per night, unreadable memory
or a failing `docker top` never restarting and logging once, the shared cap, and that
a night-time outage still takes the 3-strike path. The fake `docker` answers `top`
from a file; sections 1–7 run at a fixed midday hour so the night rule cannot fire.

Beyond the suite, two failures can be injected on the board itself. Both drop the
video feed for a few minutes and both undo in one command:

```bash
# service dead, docker-proxy still listening  (undo: docker unpause)
docker pause   ...-runner-1

# the real /dev/shm exhaustion                (undo: rm, or let the watchdog restart)
docker exec ...-runner-1 sh -c 'dd if=/dev/zero of=/dev/shm/TESTFILL bs=1M count=64'
```

## Triage: "no live image in the web UI"

Work top to bottom. **Do step 0 first** — the main container's log rotates
(`max-size: 5m, max-file: 2`) and a failing app can burn through both files in under
an hour, erasing the cause. The kernel journal survives; Docker's logs may not.

**0. Grab the volatile evidence before anything else**

```bash
journalctl -k --no-pager | grep -i "oom-kill\|Out of memory"     # survives log rotation
docker logs -t --since=2h detect-objects-on-camera-modified-main-1 > /tmp/main.log
docker logs -t --since=2h detect-objects-on-camera-modified-ei-video-obj-detection-runner-1 > /tmp/runner.log
```

**1. What has the watchdog already seen?**

```bash
cat ~/.local/state/runner-watchdog/watchdog.log
```

`BLOCKED` = it hit the 2/hour cap and gave up, which means restarting is not fixing
the problem — go to step 4.

An **empty log during an outage is itself a finding**, not an all-clear. It means the
watchdog could not see the failure, which is what happened on 2026-09-02 (the probe
could not fail; see "Host watchdogs" above). Confirm the watchdog can still tell a
dead runner from a live one before trusting its silence:

```bash
curl -sS --max-time 5 -o /dev/null http://127.0.0.1:4912/ ; echo "http rc=$?"
```

`rc=0` with no video means the runner serves but the pipeline is broken — keep going
down this list. A non-zero rc with an empty watchdog log means the watchdog is
broken; run `./tools/test_runner_watchdog.sh`.

**2. Are the containers up?**

```bash
docker ps --format '{{.Names}}  {{.Status}}' | grep detect
```

**Ignore the `(healthy)` / `(unhealthy)` field entirely** — it is inverted (see
"readiness gate" above). `healthy` during an outage is normal and means nothing.

**3. Is the runner crash-looping?**

```bash
docker logs --since=10m ...-runner-1 2>&1 | grep -c "Starting EI inference runner"
```

`0` is healthy. Anything above ~2 is a crash loop — one restart per ~10 seconds.

**4. Is `/dev/shm` full?** — the known failure, see above

```bash
docker exec ...-runner-1 df -h /dev/shm
```

100% full ⇒ this is the 2026-08-23 failure. Fix without restarting anything:

```bash
docker exec ...-runner-1 sh -c 'rm -rf /dev/shm/edge-impulse-cli*'
```

**5. Was it an OOM?** (step 0 already answered this)

A `global_oom` killing `node` means the runner's memory growth hit the board's
1.7 GB ceiling. Expect it roughly every ten days of uptime. Upstream bug — reported
to Arduino / Edge Impulse 2026-08-23; see `project_plans/video_runner_shm_exhaustion.md`.

**6. Is the camera actually present?**

```bash
lsusb | grep -i camera
journalctl -k --no-pager | grep -i "uvc\|usb 1-" | tail
```

No USB events around the failure time ⇒ the camera is **not** the problem. Remember
the camera belongs to the **main** container, not the runner.

**7. Is the brick feeding the runner?**

```bash
grep "TCP connection" /tmp/main.log | tail
```

`established` then `lost` within ~100 ms, repeatedly, means the runner is dying as
fast as the brick connects — the runner is at fault, not the brick.

**8. What does the app itself think?**

```bash
grep "\[STREAM\]" /tmp/main.log | tail -3
```

Healthy looks like `fps=10.0 disconnects=0 max_gap≈0.13s frame_age=0.0s`.

### Things that are NOT bugs

Confirmed by investigation; do not "fix" these:

- `inner_main.py` holding an fd on `/dev/video0` — the brick owns the camera.
- The container reading `unhealthy` while streaming perfectly.
- `OpenCV: FFMPEG: tag 0x30385056/'VP80' is not supported...` on every clip — WebM
  has no FourCC field, the tag is dropped and VP8 is encoded correctly.
- `[CAPTURE] Video stream down for Ns. This app cannot restart the runner...` —
  a deliberate once-per-5-minutes notice, not a retry loop. If you instead see
  `[HEALTH] ... All container restart methods failed`, the board is running code
  from before 2026-08-23 and needs an app restart to pick up the current version.

## Environment Variables

- `VIDEO_RUNNER_PORT` - Override video stream port (default: 4912)
- `VIDEO_RUNNER_HOST` - Override video runner hostname (default: `ei-video-obj-detection-runner`)

## Planning and Documentation Rules

- **All implementation plans must be written to `project_plans/`** in the project root. When creating plans for new features or changes, write them as markdown files in `project_plans/` (e.g., `project_plans/persistent_settings_plan.md`).
- When modifying `task.md`, `implementation_plan.md`, or `walkthrough.md` in internal planning directories, also copy them to `project_plans/`.
