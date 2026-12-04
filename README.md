# MOBIUS.NVR

**A vendor-agnostic Network Video Recorder — one interface for every camera on the property.**

MOBIUS.NVR unifies mixed-brand IP camera fleets behind a single web application:
live low-latency video, PTZ control, motion detection, continuous and
motion-triggered recording, and per-user preferences — regardless of which
manufacturer sits behind each tile.

[**elfegesystems.com**](https://elfegesystems.com) · [**Contact**](https://elfegesystems.com/contact) · [elfege@elfege.com](mailto:elfege@elfege.com)

---

## The problem

Camera hardware is a patchwork. A single site accumulates cameras from different
manufacturers over years, and each speaks its own dialect — different streaming
protocols, different PTZ command sets, different quirks in how (and whether) it
exposes a second stream. The usual result is one vendor app per brand, no shared
recording policy, and a live view that only works well in the vendor's own
walled garden.

MOBIUS.NVR removes the vendor from the equation. You stop caring which brand is
behind each tile.

## What it does

**One interface, many vendors.** Cameras from several major and budget brands —
plus any standards-compliant ONVIF device — present in a single grid. The RTSP
path for a generic ONVIF camera is discovered automatically rather than
hardcoded, and streams are made browser-safe (transcoded only when the codec
requires it).

**Latency you can choose.** Per-camera streaming from sub-second WebRTC through
low-latency HLS to lightweight snapshot polling for constrained mobile grids,
so a control-room wall and a phone on cellular each get an appropriate mode.

**Recording that fits the site.** Continuous, motion-triggered, and manual
recording with timeline playback, tiered storage, and retention policy.

**PTZ, audio, and motion across brands.** Pan/tilt/zoom, two-way audio, and
motion detection are normalized across vendor command sets behind one set of
controls. Listen and talk state follow the camera, not the window: mute a
stream or open a talk channel anywhere and every view of that camera agrees,
with microphone gain and the camera's own speaker level adjustable in place
while you are talking. Zoom is capability-aware: a camera declared to have a
zoom lens spends scroll-wheel and pinch gestures on its own optics first and
continues digitally once the lens stops moving or stops answering, while every
other camera — including the many that pan and tilt but do not zoom — zooms
digitally from the first gesture, without limit and relative to the current
view.

**Runtime configuration as data.** The system's tunable values — thresholds,
labels, display tokens, per-user preferences — live in the database and can be
changed live, without redeploying, and are audited when they change.

**Settings that know where they belong.** A layout is a property of the screen,
not of the person looking at it, so the grid arrangement, video fit, hidden
cameras, page density and menu chrome are bound to the MACHINE by default: a
lobby wall panel and an office desk keep their own layouts, and each survives a
browser cache clear because it is held on the server rather than in the browser.
Where any individual setting lives is itself an administrator-owned policy — one
checkbox per setting promotes it to follow a user's account across every machine
instead, and every open screen refreshes the moment that choice changes.

**One Settings window, over the live wall.** Settings open as a single large
window on top of the camera wall instead of replacing it, with one tab per group
of settings (View, Fullscreen, Streaming, Audio, Performance, and, for
administrators, Cameras, Tests, Storage, Network, Logs, Data and Diagnostics).
Each setting is a labelled row with its control and a plain-language
explanation; every label, explanation and colour is database text an operator
can reword live. A change applies to the wall beneath immediately. Changing the
global video fit resets this screen's per-camera fits so the new choice applies
to every tile; when an administrator has made the fit account-wide, it also
resets the per-camera fits saved for the account. Re-selecting the fit already
in use changes nothing. The window works from the keyboard (Tab, the arrow keys
across the tabs, Space and Enter, Esc to close the topmost layer) and announces
each switch's and tab's state to screen readers. Old bookmarks to the settings
page still open this window, on the requested tab.

**Health that self-heals.** A backend watchdog and a frontend freeze detector
based on decoded-frame progress catch the "connected but frozen" failure that a
naive uptime check misses, and recover the stream automatically.

**Resource accounting you can trust.** CPU and memory are measured per camera,
not just per machine, by attributing every media process to the camera it serves.
A metric that cannot be measured says so in words rather than reporting a
plausible-looking zero. Machines running a video wall report their own load
through a guided, one-screen agent setup, which is what makes automatic
load-shedding possible when a wall is under pressure.

**One bounded microphone path, never a second camera connection.** The NVR
publishes whole-fleet microphone descriptors to the operator-authorized
MOBIUS.VAA suite; the retired per-camera opt-in remains compatibility data and
does not filter that suite. Discovery is not raw-audio permission. Each audio
request still needs the dedicated `NVR_VAA_TOKEN`, and NVR grants at most one
short-lived claimant per camera only after the existing MediaMTX/go2rtc hub
produces a fresh PCM frame. Expiry, explicit revoke, and shutdown stop that
reader. Audio-probe fields remain honest, staleable hints about the NVR's
current published stream—not claims about camera hardware and not authority.

**Private by design.** Credentials are encrypted at rest, access is per-user, and
the whole system runs on infrastructure the operator controls.

## Who it is for

**Engineering teams evaluating a build.** MOBIUS.NVR is a working example of a
hard systems problem solved end to end: real-time multi-protocol media, a
database-as-source-of-truth architecture, self-healing health monitoring, and a
data-driven configuration model. If your team is weighing a custom video or
real-time-media capability, it is a concrete reference for what that looks like
in production.

**Recruiters and hiring teams.** This is a production system maintained by a
single engineer — spanning media streaming, backend services, a browser
front-end, database design, and deployment. It runs continuously against real
hardware, not as a demo.

## Status

MOBIUS.NVR is in continuous production use, running a mixed-vendor camera fleet
across multiple streaming protocols. It is developed by Elfege Systems LLC and
offered commercially; the source and its history are maintained privately.

## By the numbers

<!-- STATS:START -->
| | |
|---|---|
| **Current release** | `v7.10.1` — actively developed (1559 commits) |
| **Cameras unified** | 6 vendor families — Eufy · Reolink · UniFi · Amcrest · SV3C · generic ONVIF |
| **Codebase** | ~140k lines (Python backend + React-Native app) |
| **Quality gate** | 1343 automated tests across 167 suites, run on every release |

<sub>Figures regenerated from the private repository on each release.</sub>
<!-- STATS:END -->

## Commercial and licensing enquiries

Licensing, deployment, integration, and consulting:

**[elfegesystems.com](https://elfegesystems.com)** · [**Get in touch**](https://elfegesystems.com/contact) · [elfege@elfege.com](mailto:elfege@elfege.com)

Use of this software is governed by the terms in [LICENSE](LICENSE) — commercial
use requires a paid license.

---

*MOBIUS.NVR is developed by Elfege Systems LLC as part of the MOBIUS ecosystem.*
