# Highline Tech — Home Monitoring Platform
 
A custom software layer on top of [Home Assistant](https://www.home-assistant.io/)
that coordinates smart-home devices into one aging-in-place monitoring system,
with a simulator-based test harness so the whole thing can run and be tested
without any hardware attached.
 
Built at **Highline Tech MT** (a home-monitoring startup I co-founded in 2026).
This repository is a **curated, sanitized excerpt** of a larger private business
repo — the device/software layer only, with all credentials and per-install
config removed.
 
## What's actually deployed
 
Four capabilities run on real hardware in the live system:
 
1. **Z-Wave door lock** — lock/unlock/status for a Schlage deadbolt via zwave-js-server.
2. **Door open/close detection** — Aqara contact sensors, with open-too-long and heat-loss logic.
3. **Thermostat monitoring** — live temperature/climate readout for the home.
4. **YOLO camera** — local person detection that records footage on motion or a change in the scene.
**Everything else in this repo is built and tested in simulation but is NOT
deployed** — including the water-leak detector, the valve auto-shutoff, presence/
wellness, smart plugs, and the Zigbee/PoE health monitors. They exist as working
monitors with simulators and passing tests, written ahead of a hardware rollout
that hasn't happened. Each device folder states its own status at the top of its
README.
 
> **What's included here.** This excerpt centers on the shared architecture and the
> simulator/test harness. Of the four deployed capabilities, the verified modules
> for the **lock** and the **door/window sensors** are included, and the camera's
> **detection + room-zone logic** is included. The thermostat/climate readout and
> the camera's recording pipeline run in the production system and are **not** part
> of this public excerpt.
 
## Architecture
 
```
                    ┌──────────────────────────────┐
   Home Assistant   │   core/ha.py                 │   SimulatedHA (tests)
   (real hardware)  │   HAClient  ── REST + WS ──┐ │   same interface,
         ▲          └───────────────────────────┼─┘   in-memory events
         │                                      │
         │            one shared connection     ▼
         │        ┌───────────────────────────────────────────┐
         │        │  run.py  — the orchestrator               │
         └────────│  wires every configured device monitor    │
                  │  onto ONE event bus                        │
                  └───────────────────────────────────────────┘
                     │        │         │                │
                 doorwindow  leak*    valve*  …   cameras/zones
                     │        │         │                │
                     └────────┴────┬────┴────────────────┘
                                   ▼
                        core/notifier.py  — one delivery path
                        (level filter → payload → webhook)
                    (* = simulated monitor, not deployed on hardware)
```
 
- **One shared Home Assistant interface, two backends.** Every device depends only
  on the thin async surface in [`core/ha.py`](devices/core/ha.py): `get_state`,
  `set_state`, `call_service`, and an `events()` stream. `HAClient` is the real
  REST + WebSocket transport; `SimulatedHA` is an in-memory twin that emits the
  same Home-Assistant-shaped `state_changed` events. **The automation code runs
  unmodified against either**, so the system can be exercised with no hardware.
- **Cross-device coordination on one event bus.** [`run.py`](devices/run.py)
  instantiates a monitor for each configured device against a single connection,
  so monitors that never reference each other can still coordinate on shared
  events. (The leak→valve chain is the clearest example — it's simulated, not
  deployed, but it shows why the one-bus design exists.)
- **Monitors emit; one notifier delivers.** A monitor never formats its own
  alert — it calls `_alert(level, code, message)`. The single
  [`Notifier`](devices/core/notifier.py) applies level filtering, stamps which
  device/area produced the alert, and delivers it. One place decides delivery.
- **Failure isolation.** One monitor raising — a bad parse, a failed control
  call — must not stop the others or kill the event loop that keeps every
  timer-based check alive. `dispatch` and `run_checks` isolate each monitor, and
  there are tests that prove a deliberately-crashing monitor doesn't take its
  neighbors down.
## Repository layout
 
```
devices/
  core/            shared HA client + simulator, unified notifier, config + module loaders
  run.py           the orchestrator: config → wired system on one bus
  test_system.py   whole-system test: all monitors on one SimulatedHA, scenario asserted
  house.example.yaml   per-install wiring (which monitors run, which HA entities they watch)
 
  zwave/               Z-Wave Schlage deadbolt control          [deployed — verified on hardware]
  aqara-door-window/   door/window contacts + open-too-long     [deployed — verified on hardware]
  cameras/             local YOLO detection + room-zone tracking [detection/zone logic from the deployed camera]
 
  aqara-water-leak/    leak → valve chain                       [simulated — not deployed]
  zooz-valve-actuator/ water-main valve + freeze watch          [simulated — not deployed]
  aqara-temp-humidity/ per-room temperature monitor             [simulated — not deployed]
  aqara-fp1e-presence/ presence + wellness window               [simulated — not deployed]
  honeywell-t6-thermostat/ thermostat-state monitor             [simulated — not deployed]
  thirdrealm-smart-plugs/  routine-appliance activity           [simulated — not deployed]
  sonoff-zigbee-dongle/    Zigbee mesh health                   [simulated — not deployed]
  netgear-poe-switch/      PoE/camera uplink health             [simulated — not deployed]
 
.github/workflows/zone-tests.yml   CI for the camera zone logic
```
 
Each device folder has its own `README.md`, a monitor module, an in-memory
**simulator**, and a **test**. The thermostat folder here is a pre-deployment
monitor; the live thermostat monitoring in production runs through a different
integration not included in this excerpt.
 
## Running it
 
No hardware required for any of the below.
 
```bash
# Show the wired system without connecting to anything
python devices/run.py devices/house.example.yaml --dry-run
 
# Whole-system test: boot every monitor on one SimulatedHA and assert a
# realistic scenario end-to-end
python devices/test_system.py
 
# Any single device against its own simulator
cd devices/aqara-door-window && python test_aqara_door_window.py
```
 
To run against a live Home Assistant, copy `house.example.yaml` to `house.yaml`
and set the entity IDs to match (that file and camera `config.json` are
git-ignored).
 
## Testing
 
- **Every device ships a simulator and a test** that runs on the standard library
  alone — fast, deterministic, no hardware, no network.
- **`test_system.py`** is the integration test: all monitors on one simulated bus,
  with a realistic scenario asserted at the single delivery path.
- The camera's **zone state machine** (`cameras/zones.py`) is pure standard library
  and has its own tests, so it runs in CI in seconds without pulling in OpenCV/Torch.
```
$ python devices/test_system.py
PASS  test_full_house_scenario
PASS  test_notifier_level_filter
PASS  test_disabled_device_not_started
PASS  test_dispatch_isolates_a_failing_monitor
PASS  test_run_checks_isolates_a_failing_monitor
5/5 passed
```
 
## Scope & honesty
 
- **Deployed on real hardware:** the Z-Wave lock, door open/close detection,
  thermostat monitoring, and the YOLO camera (records on motion/scene change).
- **Simulated, not deployed:** every other device monitor here. Each is
  feature-complete and passes its tests, but was written ahead of a hardware
  rollout and is not installed. Each folder's README says so.
- This is a **sanitized excerpt** of a private business repository, published as a
  portfolio piece with the other founder's agreement. Credentials, per-install
  config, model weights, and all non-engineering material have been removed.
## My role
 
I built this device/software layer: the shared Home Assistant client and its
in-memory twin, the orchestrator and one-bus wiring, the unified notifier, the
device monitors with their simulators and tests, the camera zone state machine,
and the CI. AI-assisted development tools were used throughout; I reviewed and own
the code and the design decisions behind it.
 
— Grant Frandsen
 
