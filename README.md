<p align="center"><img src="media/banner.svg" alt="dronecore: onboard autonomy and validation engine for multirotor UAVs" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/demonstrations-42%2F42%20required%20outcomes-2ea043" alt="42 of 42 demonstration runs passed">
  <img src="https://img.shields.io/badge/tests-2%2C945%20passing-2ea043" alt="2,945 tests passing">
  <img src="https://img.shields.io/badge/mypy-strict-3776ab" alt="mypy strict">
  <img src="https://img.shields.io/badge/GNSS--denied-9%2F12%20conditions-2ea043" alt="GNSS-denied coverage: 9 of 12 conditions met">
  <img src="https://img.shields.io/badge/SITL-ArduCopter%204.7%20%7C%20PX4%201.16-6e7681" alt="SITL on ArduCopter and PX4">
  <img src="https://img.shields.io/badge/evidence-simulation%20%2B%20SITL%20%C2%B7%20not%20flown-d29922" alt="simulation and SITL only, not flown">
</p>

# dronecore: onboard judgement for autonomous multirotors

This is the public showcase for **dronecore**, an autonomy and validation engine for multirotor drones that I am
building on my own. The source code is private and proprietary. This repository holds what a reviewer needs to judge
the work without the code: recorded demonstrations, measured results and a technical report.

**What dronecore does:** it gives a drone judgement. The aircraft keeps track of how well it knows where it is. It
notices when a sensor, a motor, the battery or the weather turns against it. It then decides whether to continue,
return, divert or land, and it writes down why. It also refuses to take off on a mission it cannot finish safely.

<p align="center"><img src="media/demo-1-complete-flight.gif" alt="A simulated quadrotor runs preflight checks, takes off, flies a curved climbing 3D path, returns, assesses the landing pad and lands" width="86%"></p>
<p align="center"><sub><b>Demo 1, complete flight</b>, replayed in the 3D viewer: preflight, take-off, hover, a
climbing 3D path, return, pad assessment, descent on the marker, touchdown. Every pose comes from integrating motor
forces in a 6-DOF physics model, and the autonomy flew on its own estimates. Full recording:
<a href="media/video/demo-1-complete-flight.mp4">MP4</a>. <b>Simulated, not flown.</b></sub></p>

## At a glance

| | |
|---|---|
| **Scope** | perception, 3D planning, trajectories, flight control, state estimation, fault detection, recovery decisions, landing, GNSS-free navigation, a 6-DOF simulator and a 3D replay viewer |
| **Size** | about 40,000 lines of typed Python in 227 modules, plus 28,000 lines of tests |
| **Quality gates** | 2,945 tests passing (2 timing tests fail under full parallel load and pass when run alone), `mypy --strict` clean, ruff clean, deterministic "golden" replays of 66 flights and 78 scenarios with zero differences on Windows and Linux, and an architecture test that stops onboard code from importing the simulator |
| **Real autopilots** | runs closed-loop over MAVLink against ArduCopter 4.7.2 SITL and PX4 1.16 SIH |
| **Evidence** | 471 signed result records (263 model, 6 recorded dataset, 202 SITL) |
| **Timeline** | 517 commits, November–December 2026, released in staged versions up to 0.9.0 |
| **Honest limit** | nothing has flown on real hardware yet; every number here comes from simulation, recorded datasets or SITL |

## Demonstrations

A campaign of 14 demonstrations, each run with 3 random seeds and judged against a required outcome written before
the run. **42 of 42 runs reached their required outcome, with 0 collisions.** A safe abort counts as a pass only
where the scenario calls for one.

| Demonstration | The aircraft… | Result |
|---|---|---|
| 0. Preflight refusal | refuses to launch: 15 m/s gusts forecast, and the route needs 8.5 Ah from a 5 Ah battery | refused 3/3 |
| 1. Complete flight | flies preflight → curved 3D climb → precision landing | complete 3/3, 0.09 m from the pad |
| 2. Urban 3D | routes over a mapped power line, then finds an unmapped crane and building with lidar | complete 3/3, 4.01 m minimum clearance |
| 3. Mountain and weather | estimates a wind front the forecast missed, rejects exposed ridge-top sites, lands safely | safe 3/3 |
| 4. Wildlife | tracks a circling raptor, a flock and a head-on gull, and evades them | complete 3/3 |
| 5a–h. Failures | GNSS loss, link loss, compass, barometer, lidar, motor, weak battery, occupied landing pad | safe 24/24; faults detected in 0.4–5.1 s |
| 6. Combined stress | mountain, wind, raptor, GNSS degradation, weak cell and lidar failure, all at once | safe 3/3 |

| | |
|---|---|
| <img src="media/images/demo-3-mountain-weather.png" alt="Mountain flight: wind-limit recovery chosen, estimated wind 10.2 m/s against true 9.2 m/s" width="100%"> | <img src="media/images/demo-4-wildlife.png" alt="Wildlife flight: evasive manoeuvre away from a tracked bird" width="100%"> |
| **Demo 3:** wind estimated onboard (10.2 m/s; true value 9.2), recovery chosen by achievable ground speed | **Demo 4:** a tracked bird closes in; the aircraft picks the escape with the largest predicted separation |
| <img src="media/images/demo-5h-landing-blocked.png" alt="Landing assessment: a van on pad B; the aircraft holds, then diverts to pad C" width="100%"> | <img src="media/images/demo-2-urban.png" alt="Urban flight over a power line between buildings; an unmapped crane found by lidar" width="100%"> |
| **Demo 5h:** a van is parked on pad B; the aircraft holds, assesses, then diverts to pad C | **Demo 2:** 3D routing over a mapped power line; an unmapped crane found by lidar |

<p align="center"><img src="media/images/demo-6-combined-stress.png" alt="Combined stress test: several faults at once in mountain terrain" width="70%"></p>
<p align="center"><sub><b>Demo 6, combined stress:</b> six problems at once; the aircraft still reaches a safe state in all three runs.</sub></p>

**Videos:** [complete flight](media/video/demo-1-complete-flight.mp4) ·
[wildlife evasion](media/video/demo-4-wildlife.mp4) · [combined stress](media/video/demo-6-combined-stress.mp4) ·
[dynamic obstacles (GIF)](media/flight-4-dynamic-obstacles.gif)

## GPS / GNSS-denied navigation

dronecore can keep flying when satellite positioning is jammed, spoofed or simply not there. It uses stereo and
downward cameras, an IMU, a rangefinder, a barometer and a compass. It gets absolute position fixes by matching
camera images against maps and the measured ground profile against an elevation model. And it always reports how
uncertain its position is, so it can refuse, turn back or land before it gets lost.

<p align="center"><img src="media/images/gnss-denied-error.png" alt="Worst horizontal error on a 5.3 km route without GNSS: 105-307 m with odometry only, 58-70 m with an error model, 10.1-13.9 m with map and terrain fixes" width="80%"></p>

| | Result |
|---|---|
| 5.3 km at 100 m altitude, no GNSS, with map and terrain fixes | development seeds: worst error **10.1–13.9 m** (target < 15 m). Fresh seeds: 12.2, 19.1 and 13.6 m, **2 of 3** under the target |
| Same route, no absolute fixes at all | drift **0.9–1.2 % of distance** (target ≤ 2 %), truth inside the reported 3σ 100 % of the time |
| 1 km out and back on ArduCopter SITL, no GNSS | **2 of 2** home, autopilot error at most 11.9 and 12.6 m, touchdowns 6.5 m and 0.01 m from take-off |
| GNSS spoofing with faked Doppler | caught within 20 s, 20/20 seeds |
| Coverage matrix (jamming, spoofing, night, fog, water, failures…) | **9 of 12 conditions met** in 10-run campaigns; the 3 misses are published |
| Onboard cost | **6.5–6.9 % of one laptop core** (median) with the faster image kernels, an opt-in option; the 95th percentile is above the 10 % target in 2 of 3 runs. The first measurement, 10.9 %, missed and stays on record |
| Harder simulation (December) | with a realistic elevation-model error, the high-altitude condition falls from 10/10 to **0/10** |
| Making the filter honest (judged on fresh seeds and maps, with that error on; opt-in options) | cold start **6/10, missed**; water in wind **9/10, missed** (10/10 without the error); worst map fix **33.0 m, missed** (limit 25 m); 5.3 km with fixes **2 of 3, missed**. With the options off, cold start and water stay 0/10 |
| SITL flights again (December) | 1 km GNSS-denied leg **missed** on ArduCopter (0 of 2), PX4 (0 of 2) and Gazebo: map fixes stopped partway along the planned route, or never came. Marker landing at the end of a GNSS-denied leg: 2 of 10 within 0.5 m, **missed**. **Safety finding:** on one PX4 trial the position estimate diverged after landing was requested and the touchdown was hard (5.03 m/s) |

All results above are from simulation or SITL. Full write-up: **[GNSS_DENIED_NAVIGATION.md](GNSS_DENIED_NAVIGATION.md)**

## Every decision is explained

The aircraft never acts silently. Each decision in a flight comes with what it saw and why it chose that option over
the alternatives. This excerpt is from the demo 3 mission report, at the moment the wind rose above the safe limit:

```text
t=61.8  [RECOVERY] WIND_LIMIT: estimated wind 10.5 m/s above the 10 m/s limit for 5 s
        RTL            chosen    83 m away at 4.4 m/s over the ground, needs 1754 of 4620 mAh
        DIVERT:B       feasible  341 m away at 11.3 m/s over the ground, needs 2653 of 4620 mAh
        DIVERT:C       rejected  53 m above the ground here: high ground is exposed to stronger wind
        FIELD:field-1  rejected  cannot make headway: wind 10.5 m/s, airspeed limit 13 m/s
        FIELD:field-2  feasible  an unprepared level field, 146 m away at 8.0 m/s over the ground
        LAND_HERE      rejected  mapped ground below slopes 36 deg
```

## Architecture (high level)

```mermaid
flowchart LR
  MIS[Mission +<br/>preflight gate] --> DEC
  SEN[IMU · baro · compass · GNSS · flow<br/>lidar · cameras · battery] --> EST[State estimation<br/>pose + uncertainty]
  SEN --> PER[Perception<br/>occupancy map · tracks]
  EST --> JUD[Onboard judgement<br/>confidence · health · energy · wind]
  JUD --> DEC[Decision making<br/>supervisor · recovery evaluator<br/>→ explained decisions]
  PER --> PLAN[Planning<br/>3D search · re-plan · evasion]
  DEC --> PLAN --> TRJ[Trajectory<br/>smooth, feasible] --> CTL[Flight control<br/>cascaded loops → motors]
  EST --> CTL
  CTL --> PHY[6-DOF physics<br/>or PX4 / ArduPilot SITL] --> SEN
```

On a real aircraft the low-level estimator and controllers belong to the autopilot (PX4 or ArduPilot). dronecore
runs above them on a companion computer and talks to the autopilot over MAVLink.

## Read more

- **[GPS / GNSS-denied navigation](GNSS_DENIED_NAVIGATION.md)**: sensors, approach, long-range results, the
  coverage matrix and its limits.
- **[Technical report](REPORT.md)**: the problem, the approach, how it is validated, results by evidence tier, what
  failed and what I learned.
- **Recordings and images**: the [`media/`](media/) folder.

## About the code

The source is private. I am happy to give a live walkthrough of the code, the test suite and the simulator on a
call, or to run any demonstration on screen. Contact me through my GitHub profile.

## Licence

All content in this repository (text, images and videos) is © 2026 Manan7289, all rights reserved. See
[LICENSE](LICENSE).
