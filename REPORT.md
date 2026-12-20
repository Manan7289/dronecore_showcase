# dronecore: technical report

*Public summary, December 2026. The source code is private; this report describes what the system does, how it was
validated and what the results were. It leaves out implementation details on purpose.*

---

## 1. The problem

Open autopilots such as PX4 and ArduPilot fly an aircraft very well. What they mostly lack is *judgement*: knowing
when the aircraft's own picture of the world has become unreliable, and choosing the safest response when several
things go wrong at once. A typical failsafe is one rule for one trigger ("battery low → return home"). That rule can
be the wrong choice: home may be upwind, past high ground, or out of reach on the energy left.

dronecore is an onboard layer that supplies this judgement and can **show its working**. It also comes with the
infrastructure to prove that it behaves correctly, reproducibly, across many combinations of failures, before any
hardware flies.

## 2. What was built

| Area | What it does |
|---|---|
| **Preflight gate** | checks the mission, the weather forecast, the energy needed against the battery, and geofences before arming, and refuses with every reason listed |
| **State estimation and confidence** | estimates pose together with its uncertainty, and grades navigation confidence (good, degraded, lost) so the rest of the system flies more carefully when the estimate is worse |
| **Health monitoring** | detects sensor, motor, battery and link faults from telemetry, with measured detection times |
| **Wind and energy** | estimates wind onboard, then predicts the ground speed and energy each option needs |
| **Recovery evaluator** | when something goes wrong, scores every option (return home, divert to another pad, land in a field, land here) and picks the safest feasible one, with a reason for each rejection |
| **Perception** | lidar occupancy mapping and camera tracking of moving objects such as birds |
| **Planning and trajectories** | 3D path search with re-planning around obstacles it was not told about, evasive manoeuvres, and smooth trajectories that respect the airframe's limits |
| **Flight control** | cascaded position, velocity, attitude and rate control down to motor commands, for the simulator |
| **Landing intelligence** | assesses the landing pad from a camera, holds or diverts if it is occupied, and lands precisely on a marker |
| **GNSS-free navigation** | stereo-inertial navigation for flight without satellite positioning, sent to the autopilot as an external position source, with an integrity guard that rejects bad updates |
| **6-DOF simulator** | rigid-body physics, motor and battery models, terrain, wind and gusts, and sensor models with realistic faults |
| **3D replay viewer** | a browser viewer that replays every flight and shows each decision on the timeline |
| **Autopilot integration** | a MAVLink backend for ArduPilot and PX4: mission upload with readback, confirmed mode changes, failsafe parameter checks, time synchronisation |

**Stack:** Python 3.11/3.12 (fully typed), numpy, shapely, pydantic, pymavlink, OpenCV, ROS 2 Jazzy, Gazebo,
three.js. Tested on Windows and Linux (WSL2).

## 3. How it is validated

Most robotics projects stop at "the demo worked once." I set a stricter bar and built the tooling for it:

1. **Required outcomes come first.** Every scenario states its required outcome (complete, refuse, or reach a safe
   state) before it runs. A safe abort only passes when the scenario requires one.
2. **Several seeds.** Each demonstration runs with several random seeds for sensor noise, wind and faults.
3. **Evidence tiers.** Each result is labelled with where it came from:
   - **model**: the 6-DOF digital twin and a faster kinematic scenario simulator;
   - **dataset**: recorded real-world sensor data (the public EuRoC MAV dataset);
   - **SITL**: the real autopilot firmware (ArduCopter 4.7.2, PX4 1.16) running in software, with dronecore
     connected over MAVLink;
   - **HITL, bench, flight**: need hardware; none reached yet, and the report says so.
4. **Signed records.** Each result is written as a signed record. The evidence matrix and the reports are generated
   from those records, so no number is typed in by hand.
5. **Statistical honesty.** Pass rates are reported as k/n with exact 95 % confidence intervals, not as bare
   percentages.
6. **Determinism.** The decisions of 66 flights and 78 scenarios are fingerprinted. Any change in behaviour shows up
   as a "golden" difference on either operating system.
7. **Tier agreement.** The same scenarios run on the simple simulator and on the 6-DOF twin, and every disagreement
   has to be explained.
8. **Misses are reported.** When a target is missed it is published as missed, with the measured value, instead of
   being tuned away or quietly dropped.

## 4. Results

### 4.1 Demonstration campaign (model)

14 demonstrations × 3 seeds: **42/42 required outcomes, 0 collisions.** All 266 mode changes in the campaign appear
in the decision logs.

| Demonstration | Result |
|---|---|
| Preflight refusal (gusts, insufficient energy) | refused 3/3 |
| Complete flight with precision landing | 3/3, landed 0.09 m from the pad centre |
| Urban 3D with unmapped obstacles | 3/3, 4.01 m minimum clearance |
| Mountain terrain with an unforecast wind front | safe 3/3; wind estimated at 10.2 m/s against a true 9.2 m/s |
| Wildlife (raptor, flock, head-on bird) | 3/3 complete, no contact |
| Eight single-failure scenarios | safe 24/24; faults detected within 0.4–5.1 s |
| Six simultaneous failures | safe 3/3 |

### 4.2 On real autopilot firmware (SITL)

| Capability | Result |
|---|---|
| Setpoint following through the MAVLink backend | 0.40 m RMS at 3 m/s |
| Mission contract on a real autopilot | 11/11 |
| Delivery missions | 10/10 |
| Path tracking on ArduCopter (cross-track RMS, median of 21) | 0.036 m |
| Failure recovery: companion kill, freeze, link cut, takeover, estimator reset | 27/27 |
| Landing, including occupied-pad divert | 39/42 |
| GNSS-free navigation fused by ArduCopter and PX4 | working on both; rendered-camera Gazebo runs 4/5 |

9 of the 11 required capabilities have reached SITL. The final demonstration script runs all 11 steps end to end:
campaign, regression suite, tier agreement, benchmark, goldens, SITL on both autopilots, safety tests and document
generation. All 11 pass.

### 4.3 GPS / GNSS-denied navigation

- Stereo-inertial odometry drifts **0.09–0.28 % of distance travelled** over 220 m on the digital twin, and runs on
  recorded real-world stereo and IMU data (EuRoC).
- On a **5.3 km route at 100 m without GNSS**, adding map and terrain fixes brings the worst error down to
  **10.1–13.9 m** on the development seeds (target < 15 m). On fresh seeds it was 12.2, 19.1 and 13.6 m: 2 of 3,
  a miss. Without any fixes the drift is **0.9–1.2 % of distance** on fresh seeds, after a correction to the
  downward odometry.
- The filter's reported uncertainty contains the true error 99.6–100 % of the time. The first version managed only
  15–22 %.
- A 12-condition coverage matrix (jamming, spoofing, night, fog, water, compass, failures, missing maps…): **9 of 12
  met** in 10-run campaigns.
- Both ArduCopter and PX4 accept and fuse it as an external navigation source in SITL. A **1 km out-and-back leg
  without GNSS on ArduCopter SITL passed 2 of 2**, with CPU stalls injected (autopilot error at most 12.6 m). The PX4
  and Gazebo legs still miss.
- **A harder simulation** (a realistic error in the filter's elevation map, and the aircraft flown by the 6-DOF
  physics in turbulence) shows the earlier terrain results were optimistic. High altitude falls from 10/10 to 0/10,
  and every 5 km run misses, on the flown aircraft and on the scripted path alike.
- **Making the filter honest** (simulation, judged once on fresh seeds and maps with the elevation error on, using
  options chosen in development and switched off by default): cold start **6/10** and water in wind **9/10** (10/10
  without the elevation error), both against a 10/10 target: **missed**. Worst map fix 33.0 m against 25 m:
  **missed**. 5.3 km with fixes: 2 of 3 under 15 m, **missed**. A second filter as a fix monitor raised 0 false
  alarms in 100 clean legs, but did not flag the case it was built for: **missed**. The options cost passes at high altitude when the elevation error is off (8/10 against 10/10).
- **SITL legs flown again (December, SITL):** the 1 km GNSS-denied leg on a route planned for navigability
  **missed** on all three: ArduCopter 0 of 2, PX4 0 of 2, Gazebo 0 of 1. In each, map fixes stopped partway along the
  leg or never came, the reported uncertainty grew past its margin, and the companion requested a landing. Marker landing at the
  end of a GNSS-denied leg: 2 of 10 within 0.5 m (0.09 and 0.13 m), **missed**.
- **Safety finding (SITL):** on one PX4 trial the position estimate kept diverging after the landing request and the
  aircraft touched down hard, at 5.03 m/s. A landing request alone does not keep the descent safe once the estimate
  has failed. Recorded, not tuned away.
- **Open issue (SITL):** in Gazebo, with GPS confirmed off, the autopilot's position error and the companion's
  disagree by hundreds of metres. The cause is not yet known.
- Details: [GNSS_DENIED_NAVIGATION.md](GNSS_DENIED_NAVIGATION.md).

### 4.4 What did not meet its target (yet)

These are published on purpose. They show where the hard problems are.

| Target | Outcome |
|---|---|
| Committed stop on PX4: halt short of a suddenly revealed wall | **missed**: 5 of 15. PX4 brakes later and more weakly than its parameters report |
| Committed stop on ArduCopter for walls revealed closer than ~7 m | physically impossible: the autopilot's own stopping distance is longer. Measured and documented |
| Onboard wind estimate at the decision point in a strong-wind SITL test | **missed**: 18.2–18.4 m/s against the true 21.0 (improved from 16.1) |
| Rotor-drag velocity update in turbulence | **missed**; kept switched off |
| Time synchronisation with the autopilot within 5 ms | **missed** |
| GNSS-denied: water / uniform ground and cold start without GNSS | **missed**: 0 of 10 each in the coverage campaign; with the new opt-in options, on fresh seeds and a harder simulation, water 9 of 10 and cold start 6 of 10, still missed |
| GNSS-denied: 5.3 km with map fixes on fresh seeds; map fixes by day | **missed**: 2 of 3 under 15 m; worst map fix 43.8 m against 25 m. Judged again on new seeds and maps with the elevation error: 2 of 3 again, worst fix 33.0 m |
| GNSS-denied 1 km legs on ArduCopter, PX4 and Gazebo SITL (flown again in December) | **missed** on all three: map fixes stopped partway along the leg, or never came. One PX4 trial also landed hard (5.03 m/s) after its estimate diverged |
| Marker landing at the end of a GNSS-denied leg (SITL) | **missed**: 2 of 10 within 0.5 m |
| GNSS-denied in a harder simulation (realistic elevation-map error, flown aircraft) | **missed**: high altitude 0 of 10 (was 10 of 10); every 5 km run, on the flown aircraft and on the scripted path |
| Full test suite in under 20 minutes | **missed**: 21 minutes with parallel shards (from 39 minutes) |
| Real-hardware validation (HITL, bench, flight) | **not started**: needs hardware |

A finding from this work that I find useful: an autopilot's *actual* braking performance can differ a lot from what
its parameters imply. dronecore now plans stops on each autopilot's measured braking.
Afterwards 17 of 18 planned stops landed within 15 % of the distance actually flown.

## 5. Engineering practice

- **Test suite:** 2,945 tests passing; 2 timing tests fail under full parallel load and pass when run alone (unit, protocol, property-based, architecture and SITL) across about 28,000
  lines. A 3-minute inner loop covers everything except the long tests.
- **Static checks:** `mypy --strict` over all 225 type-checked source modules, plus ruff lint and formatting.
- **Architecture rule:** a test stops onboard code from importing the simulator, and companion logic lives in its
  own onboard package. A recorded SITL flight replays through the onboard code bit for bit.
- **Security and supply chain:** pip-audit, gitleaks, CodeQL, a written threat model and a hazard log.
- **Release discipline:** staged versions (0.1 → 0.9), a changelog that records each stage's misses, and new
  behaviour switched off by default so the golden fingerprints stay stable.
- **Documentation:** about 20 handover documents covering architecture, the flight-control theory, safety
  limitations, an API guide and a commercial-readiness assessment.
- **Reproducibility:** fixed seeds, fingerprinted decisions, and a one-command final demonstration.

## 6. What I learned

- **Being honest about evidence makes it more useful.** Labelling every number by tier (model, dataset or SITL) made
  it clear what was proven and what was hoped. That forced work on real-firmware validation that I would otherwise
  have put off.
- **Simulators lie in specific, measurable ways.** Running the same scenario on two simulators and on two firmware
  stacks, and explaining each disagreement, surfaced bugs that no single simulator showed.
- **Explanations are a debugging tool.** A decision log that lists every rejected option made wrong decisions obvious
  at a glance, and it doubles as a report a human operator can trust.
- **Determinism pays for itself.** Golden fingerprints turned "did my change affect anything?" from a manual review
  into a check that finishes in minutes.

## 7. Status and next steps

- **Version 0.9.0** is released. GNSS-denied navigation stages G0–G7 are complete, with two follow-up attempts at
  the SITL legs. An improvement plan then delivered faster checks, a cleaner structure, opt-in onboard kernels at
  6.5–6.9 % of a core (median) and a harder simulation. Its filter-honesty stage is done and reported: cold start,
  water in wind and bad map fixes all improved and all still missed their targets (section 4.3). The last stage
  flew the 1 km GNSS-denied legs again in SITL: missed on ArduCopter, PX4 and Gazebo, with one hard landing on PX4
  recorded as a safety finding. Every stage of the plan now has its verdicts on record.
- **Next:** hardware-in-the-loop on a flight controller, then bench tests, then supervised flight tests. The safety
  limits for each step are already written down.

---

*All figures come from simulation, recorded datasets or software-in-the-loop on a single laptop. dronecore has not
flown on a real aircraft and is not certified for any aviation use.*

*© 2026 Manan7289. All rights reserved.*
