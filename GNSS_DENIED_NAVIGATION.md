# GPS / GNSS-denied navigation

*Public summary, December 2026. The source code is private; this page explains what the GNSS-denied navigation
does and what it measured. Implementation details are left out on purpose.*

**Evidence level:** model (simulation and synthetic imagery), recorded datasets and SITL. **Not flown.**

---

## Why it matters

Most drones depend on satellite positioning (GPS / GNSS). Jamming, spoofing, urban canyons, indoor flight and remote
areas take it away. Without it, a normal drone either drifts or falls back to a crude failsafe.

The goal here is a drone that can:
1. **notice** that GNSS is lost or lying;
2. **keep navigating** on onboard sensors;
3. **know how wrong its position might be**, and say so honestly;
4. **act on that uncertainty**: refuse a route it can't navigate, turn back, or land before it gets lost.

Over open water or featureless ground, position error *will* grow with time, and no software can remove that. What
software can do is measure the growth honestly and plan around it. That is the design rule throughout.

## Sensors and approach (high level)

The onboard sensors are a stereo camera, an IMU, a downward camera, a rangefinder, a barometer, a compass and
(optionally) a thermal camera. They feed a filter that runs on a companion computer and passes its estimate to the
autopilot (PX4 or ArduPilot) as an *external navigation* source.

| Layer | What it gives |
|---|---|
| **Stereo visual-inertial odometry** | accurate local motion at low altitude over textured ground |
| **Downward optical odometry** | ground speed at higher altitude |
| **Height and heading aiding** | barometer, rangefinder and compass, each checked before it is used |
| **Map matching** | an absolute position fix by matching the downward camera to a reference map from a *different date*, robust to changes in lighting and season |
| **Terrain matching** | an absolute fix by comparing the measured ground profile with an elevation model, which works where imagery is poor |
| **Visual gate** | detects when vision has nothing useful to see (water, uniform ground, thick fog) and keeps bad visual updates out |
| **Drag-based dead reckoning** | when vision is unusable, keeps navigating on the remaining onboard sensors and reports the growing uncertainty |
| **Integrity and safety** | GNSS spoof detection (including faked Doppler), a confidence grade, a GNSS-denied preflight, route planning that predicts position uncertainty in advance, and in-flight continue / turn back / land rules |
| **Map packs** | offline map tiles with integrity hashes and licence records; a route that leaves the pack is refused before take-off |

## Results

### Long-range flight without GNSS (simulation, 5.3 km route at 100 m above ground)

<p align="center"><img src="media/images/gnss-denied-error.png" alt="Bar chart: worst horizontal error on a 5.3 km GNSS-denied route. Downward odometry only: 307, 112 and 105 m. With an error model: 58, 69 and 70 m. With map and terrain fixes: 10.1, 13.9 and 10.6 m, under the 15 m target" width="90%"></p>

| Configuration | Worst error on route | Final error | Uncertainty honest? (truth inside reported 3σ) |
|---|---|---|---|
| Downward odometry, first version | 105–307 m | 1.5–1.7 % of distance | **no**: only 15–22 % of the time |
| + an error model for the odometry | 58–70 m | **1.0–1.3 % of distance** (target ≤ 2 %) | **yes**: 100 % |
| + map and terrain fixes | **10.1–13.9 m** (target < 15 m) | 0.6–0.8 m | **yes**: 99.6–100 % |

The first version met its drift target but was *overconfident*. It said it knew its position better than it did,
so it then rejected the good absolute fixes. Making the filter honest about its own error came first, and that is
what let the fixes work.

The chart and the table above come from the development seeds. The same runs on **fresh seeds and fresh maps**,
never used during development, came out worse, and both are kept on record:

| Fresh seeds and maps (simulation) | Result | Verdict |
|---|---|---|
| 5.3 km with map and terrain fixes | worst error 12.2, 19.1 and 13.6 m | **missed**: 2 of 3 under 15 m |
| 5.3 km without fixes | drift 1.38–1.55 %, truth inside 3σ at least 99.36 % of the time | met |
| same, with a later correction to the downward odometry | drift **0.92–1.18 %**, truth inside 3σ 100 % | met |
| Map fixes by day (169 fixes) | 98.8 % within 10 m; worst 43.8 m against a 25 m limit | **missed** |

### Individual capabilities (simulation)

| Capability | Result |
|---|---|
| Map-matching fixes (1,200 frames over 5 maps) | 100 % within 10 m, worst 1.5 m. Voting rejected the one bad single-frame match (42.7 m) |
| Over water and repetitive ground | 0 false fixes on all 5 maps |
| Terrain-matching fixes over hills | 100 % within 15 m, worst 5.1 m. Flat ground correctly gives none |
| Downward odometry, 100 m altitude at 10 m/s | velocity error 3.5 % by day, 3.9 % in fog, 4.7 % at night |
| Visual gate | 0 % of water and uniform-ground frames let through; 97.8 % of land frames used |
| 1.2 km water crossing with 5 m/s wind | truth inside the reported uncertainty for the whole crossing on all seeds |
| Compass interference (30°) | 94–100 % of bad readings rejected; heading error held under 9° |
| Barometer drift over 300 s | height error inside the reported 3σ 100 % of the time |
| GNSS spoofing with faked Doppler (0.5 m/s drag) | caught within 20 s on 20/20 seeds |
| Stereo-inertial odometry on the twin | 0.09–0.28 % drift over 220 m |
| Recorded real-world data | runs on the public EuRoC MAV stereo/IMU dataset |
| Real autopilots (SITL) | ArduCopter 4.7.2 and PX4 1.16 both fuse it as external navigation; rendered-camera Gazebo runs 4/5; see the 1 km legs below |

### Coverage matrix: every condition has a tested answer

Twelve conditions, each with a detection method, a position source and a fallback. Each one has to name its tests
and a 10-run campaign result, and an automated check fails the build if any row is missing either.

| Condition | Fallback when the main source is unavailable | Campaign (10 runs) |
|---|---|---|
| GNSS jamming or outage | switch to onboard navigation | ✅ 10/10 |
| GNSS spoofing, including faked Doppler | reject GNSS for the rest of the flight | ✅ 10/10 |
| High altitude, long range | terrain matching, then dead reckoning with reported uncertainty | ✅ 10/10 |
| Night | thermal matching, then terrain matching | ✅ 10/10 |
| Fog, cloud, smoke | terrain matching, then dead reckoning | ✅ 10/10 |
| Repetitive ground | reject ambiguous fixes, then dead reckoning | ✅ 10/10 |
| Compass disturbance | heading from map fixes, then gyro | ✅ 10/10 |
| Camera, IMU or computer failure | autopilot failsafe; the companion stops and the aircraft lands | ✅ 10/10 |
| Map missing or stale | refused before take-off | ✅ 10/10 |
| Low altitude, textured ground | velocity-only mode, then lost | ⚠️ 9/10 (one seed slightly under-confident) |
| Water, snow, sand, uniform ground | continue, turn back or land; route refused in planning | ❌ 0/10 (9/10 with new opt-in options in a harder test, still missed; below) |
| Cold start without GNSS | refuse take-off | ❌ 0/10 (6/10 with new opt-in options in a harder test, still missed; below) |

**9 of 12 conditions met.** The misses are published as they stand. See below for how the high-altitude row fares in
a harder simulation.

### On real autopilot firmware (SITL)

The downward chain was flown as a 1 km leg with GNSS switched off, inside ArduCopter 4.7.2 SITL, PX4 1.16 SIH and
ArduCopter in Gazebo. Each attempt states its pass rule before it flies.

| Attempt | Result |
|---|---|
| First attempt (all three autopilots) | **missed**. The downward odometry was biased under a real autopilot's manoeuvres, so the filter grew overconfident. In every miss the safety chain worked: the companion saw its uncertainty grow and landed the aircraft |
| Second attempt: that bias corrected | the overconfidence is gone (truth inside 3σ 100 %, was 69 %). LAND commanded 0.03–0.14 s after it was needed. ArduCopter 1 km out and back: 1 of 2. PX4 and Gazebo: **missed** (no map fixes on parts of the route) |
| Third attempt: a busy companion computer no longer mistaken for a camera failure | ArduCopter 1 km out and back with 2 s CPU stalls injected: **met 2 of 2**. Autopilot error at most 11.9 and 12.6 m; touchdowns 6.5 m and 0.01 m from take-off |

A fourth attempt in December, on a route planned for navigability, missed on all three autopilots (below).

### Making the simulation harder (December)

A simulator that is too kind makes results look better than they are. So the twin was made harder on purpose, and
the runs were repeated with no retuning:

| Change to the simulation | What happened |
|---|---|
| The filter's elevation map given a realistic error instead of the exact ground | high altitude **10/10 → 0/10**; 5.3 km with fixes 2/3 → 1/3; without fixes 3/3 → 2/3. With the corrected downward odometry, 5.3 km without fixes stays 3/3 |
| The aircraft flown by the 6-DOF physics and controller, with turbulence and gusts, instead of a scripted path | map-fix segments still fine (202 fixes, all within 10 m). Every 5 km run now misses, and the same runs on the scripted path miss too |
| A new correction for the flown aircraft's attitude (an option) | 5 km without fixes: 2 of 3 seeds honest, 1 still diverges |
| More realistic camera and IMU errors | built and tested, each off by default |

Every terrain-related result above was optimistic, and these runs show by how much.

### Making the filter honest (December, simulation)

The next stage tried several new methods to make the filter honest under these conditions, aimed at the cold
start, water crossings and bad map fixes. The options were chosen on development maps only, then
judged once on seeds and maps never seen before, with the elevation error on. Each option is off by default.

| Test (fresh seeds and maps, elevation error on) | Result | Verdict |
|---|---|---|
| Cold start without GNSS | **6/10** (options off 0/10) | **missed** (target 10/10) |
| Water crossing in wind | **9/10**; 10/10 without the elevation error (options off 0/10) | **missed** (target 10/10) |
| Map fixes by day (171 fixes) | 98.8 % within 10 m; worst **33.0 m** | **missed** (limit 25 m) |
| 5.3 km with map fixes | worst error 10.3, 7.8 and 15.6 m: 2 of 3 under 15 m (options off also 2 of 3) | **missed** |
| Bad-fix monitor | 0 false alarms in 100 clean 1 km legs; it did not flag the case it was built for | **missed** on its case |
| New fix check | as many right fixes and no more wrong ones than before | met |
| Every option off by default | 66 golden flights and 78 scenarios replay with zero differences on Windows and Linux | met |

Without the elevation error, the options also cost passes at high altitude (8/10 against 10/10 with them off).

### The SITL legs again (December)

The 1 km GNSS-denied leg was flown again on ArduCopter, PX4 and Gazebo in SITL, on a route planned for navigability,
with a marker landing at the end of a shorter leg. The pass rules were written before any code, and each trial was
flown once.

| Test (SITL) | Result | Verdict |
|---|---|---|
| 1 km leg, ArduCopter | on the first trial map fixes stopped about 400 m out; the reported uncertainty passed its margin and the companion requested a landing (0 of 2) | **missed** |
| 1 km leg, PX4 | landing requested after 178 m on one trial; on the other no map fix came and the estimate diverged (0 of 2) | **missed** |
| 200 m leg, Gazebo | GPS confirmed off in the autopilot's own reports; no map fix; the companion requested a landing | **missed** |
| Marker landing after a GNSS-denied leg | 2 of 10 within 0.5 m (0.09 and 0.13 m); with the marker hidden, the landing fell back to the old rule as designed | **missed** |
| Route planner | chose a route its prediction rated navigable; in flight the predicted fixes did not all come | met (the plan); the prediction failed |

**Safety finding.** On the PX4 trial whose estimate diverged, the error kept growing after the landing request and
the aircraft touched down hard, at 5.03 m/s. A landing request alone does not keep the descent safe once the
estimate has failed. **Open issue.** In Gazebo the autopilot's position error and the companion's disagree by
hundreds of metres; the cause is not yet known.

### Ready for hardware

There is no aircraft yet, so I prepared the software for the first bench session and the first flight:
- a camera-IMU calibration file format with strict validation;
- a ROS 2 topic contract for the vendors' camera and IMU drivers;
- a GNSS-denied preflight in which "unknown" never counts as "good";
- external-navigation parameter files for ArduPilot and PX4, checked against the SITL setup;
- a flight-data logger whose replay reproduces the estimate bit for bit;
- a recorded SITL flight that replays through the onboard code bit for bit;
- timing measured on a laptop core as a stand-in for a Raspberry Pi 5.

## How it was built

The work ran in eight stages (G0–G7), then two follow-up attempts at the SITL legs and an improvement plan (speed,
structure, a harder simulation, an honest filter). Each stage wrote its acceptance criteria down **before** any code
or measurement. Every behaviour started with a failing test. New behaviour stayed switched off by default, so the
existing 66 golden flights and 78 scenarios replayed with zero differences after every stage. Results were judged on
seeds and maps not used in development. Misses were reported as misses, not tuned away.

## Honest limits

- All imagery is synthetic, rendered from synthetic maps. Real cameras, real maps and real weather will be harder.
- In a harder simulation (realistic elevation-map error, a physically flown aircraft) several results that passed
  before now miss. The filter-honesty stage improved them but met none of its main targets.
- The onboard loop takes about 6.5–6.9 % of a laptop core with the faster image kernels (target 10 %). The 95th
  percentile is above 10 % in two of three runs. Without the kernels it takes about 22–27 %.
- No 1 km GNSS-denied leg has yet been met on PX4 or in Gazebo, and the December attempt missed on ArduCopter too.
- Cold start without GNSS (6/10) and long crossings over water in wind (9/10) are still missed.
- Night and thermal performance has no target yet. Targets will be set from real data, not guessed.
- Nothing here has flown.

---

*© 2026 Manan7289. All rights reserved.*
