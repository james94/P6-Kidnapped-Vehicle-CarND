# Problem Statement

## Section 1: Background and Context

This project implements a C++ backend for 2D vehicle localization in the Udacity Self-Driving Car Engineer Nanodegree Kidnapped Vehicle simulator (Udacity 2D particle filter car simulator scene). The backend is built with C++11 and CMake, runs as an executable process, and communicates with the simulator through a uWebSockets server on port 4567. At runtime, the simulator streams noisy vehicle state and landmark observation telemetry, and the backend responds with the best estimated vehicle pose.

The localization engine uses a particle filter with a fixed-size particle set and map-based landmark references loaded from data/map_data.txt. The implementation performs iterative Bayesian state estimation under uncertainty by combining motion updates and observation likelihoods in a closed-loop telemetry pipeline.

## Section 2: Core Problem

The core engineering problem is to design and implement a real-time backend localization service that can recover and maintain accurate vehicle pose estimates after kidnapping (unknown initial displacement) using noisy inputs only. The backend must continuously infer the most probable global pose (x, y, theta) from:

- Noisy initial/global pose estimate: sense_x, sense_y, sense_theta
- Motion control history: previous_velocity, previous_yawrate
- Relative landmark observations: sense_observations_x, sense_observations_y

The backend must transform these uncertain inputs into stable, simulator-consumable best-particle outputs while satisfying runtime constraints and maintaining estimator robustness over long trajectories.

## Section 3: Why This Problem Matters for Autonomous Driving

Reliable localization is a prerequisite for safe autonomous behavior. Planning and control depend on accurate global pose; localization errors directly degrade lane-level trajectory generation, obstacle reasoning, and motion safety margins. A production-relevant backend must therefore manage uncertainty explicitly, converge quickly after initialization errors, and remain numerically stable during continuous operation.

This project models that requirement in a realistic integration setting: asynchronous simulator telemetry, map-grounded probabilistic estimation, and strict pass/fail performance criteria.

## Section 4: Functional Requirements

1. Establish and maintain WebSocket communication with the simulator using uWebSockets on port 4567.
2. Parse simulator telemetry JSON events and consume the fields sense_x, sense_y, sense_theta, previous_velocity, previous_yawrate, sense_observations_x, and sense_observations_y.
3. Load static map landmark references from data/map_data.txt as the global frame for association and weighting.
4. Initialize particle set from noisy GPS-like pose inputs using Gaussian sampling.
5. Predict each particle state using the kinematic motion model with delta_t and yaw-rate/velocity controls, including process noise.
6. Transform landmark observations from vehicle coordinates to map coordinates for each particle.
7. Perform nearest-neighbor data association between transformed observations and predicted in-range map landmarks.
8. Compute per-particle likelihood using a multivariate Gaussian measurement model and update particle weights.
9. Resample particles proportional to weight distribution to focus computation on high-probability hypotheses.
10. Publish best_particle_x, best_particle_y, and best_particle_theta back to simulator each cycle.
11. Optionally publish debug payloads best_particle_associations, best_particle_sense_x, and best_particle_sense_y.

## Section 5: Non-Functional Requirements (accuracy, runtime, robustness, maintainability)

Accuracy:

- Achieve localization precision sufficient to satisfy simulator scoring thresholds for x, y, and yaw error.
- Maintain consistent pose quality over approximately 2400 simulator steps with changing heading and position.

Runtime:

- Complete simulator pass criteria within 100 seconds.
- Sustain low-latency telemetry-to-estimate turnaround suitable for real-time simulation loop execution.

Robustness:

- Tolerate noisy initialization and observation inputs without divergence.
- Handle variable yaw-rate conditions, including near-zero turning-rate motion updates.
- Preserve estimator stability when observation sets or in-range landmarks vary across time.

Maintainability:

- Keep filter lifecycle modular (initialization, prediction, association, weighting, resampling).
- Preserve clear interface boundaries between transport handling (main.cpp), filter API (particle_filter.h), and probabilistic logic (particle_filter.cpp).
- Maintain compatibility with current CMake/C++11 build and link dependencies (uWS, ssl, uv, z).

## Section 6: Constraints and Assumptions

1. The estimator operates in a 2D planar environment with pose state (x, y, theta).
2. Landmark map is static and trusted as ground reference.
3. Telemetry schema and key names from simulator are fixed and must be respected.
4. Sensor and process uncertainty are represented with Gaussian models.
5. Baseline runtime constants are delta_t = 0.1 s, sensor_range = 50 m, sigma_pos = [0.3, 0.3, 0.01], sigma_landmark = [0.3, 0.3].
6. The backend process is single executable service, not a distributed microservice deployment.
7. Build target remains C++11 with CMake and listed native libraries.

## Section 7: Success Criteria and Evaluation Metrics

1. Functional integration success:
	Backend connects to simulator, processes telemetry continuously, and returns best-particle outputs without protocol errors.
2. Localization accuracy success:
	Simulator reports successful localization with acceptable average weighted error behavior.
3. Runtime success:
	End-to-end scenario completes inside 100-second limit.
4. Stability success:
	No runtime crashes or sustained estimator divergence during full simulation run.
5. Debug observability success:
	Optional association and sensed-coordinate outputs are available for diagnostics when needed.

## Section 8: Scope Boundaries (in scope vs out of scope)

In scope:

- C++ backend localization service for the Udacity 2D particle filter simulator scene.
- WebSocket telemetry integration, map ingestion, particle filter state estimation pipeline, and simulator response publishing.
- Meeting simulator-defined runtime and accuracy pass conditions.

Out of scope:

- Perception stack development beyond provided telemetry (for example, raw camera, LiDAR, or radar signal processing).
- Multi-object tracking, semantic mapping, SLAM, or dynamic map updates.
- Vehicle planning, behavior decision-making, and low-level control algorithms.
- Production cloud deployment, distributed scaling, cybersecurity hardening, and hardware-in-the-loop validation.
