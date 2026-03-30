# COPILOT PROMPT: Problem Statement Generator for C++ Particle Filter Backend

Use this prompt with GitHub Copilot to generate a professional engineering problem statement grounded in this codebase.

Prompt to Copilot:

You are a senior autonomous systems engineer and technical writer.
Write a formal Problem Statement for a C++ Particle Filter Backend Application that integrates with the Udacity Self-Driving Car Nanodegree Kidnapped Vehicle simulator (Unity 2D particle filter car simulator scene).

Base your response on these implementation-backed facts:

- Language and runtime: C++11 backend executable built with CMake.
- Communication stack: uWebSockets server that listens on port 4567 and exchanges JSON telemetry messages with the simulator.
- Telemetry input fields consumed by backend:
	1. sense_x, sense_y, sense_theta
	2. previous_velocity, previous_yawrate
	3. sense_observations_x, sense_observations_y
- Telemetry output fields produced by backend:
	1. best_particle_x, best_particle_y, best_particle_theta
	2. best_particle_associations (debug)
	3. best_particle_sense_x, best_particle_sense_y (debug)
- Particle filter processing pipeline:
	1. Initialize particles from noisy GPS estimate
	2. Predict motion using velocity and yaw rate with delta_t
	3. Transform observations from vehicle frame to map frame
	4. Associate transformed observations to nearest in-range landmarks
	5. Update particle weights using multivariate Gaussian likelihood
	6. Resample proportional to particle weights
- Typical runtime parameters used in this project:
	- delta_t = 0.1 s
	- sensor_range = 50 m
	- sigma_pos = [0.3, 0.3, 0.01]
	- sigma_landmark = [0.3, 0.3]
- Map reference source: data/map_data.txt loaded as global landmark ground truth.
- Performance target: satisfy simulator localization accuracy criteria and complete within 100 seconds.
- Build/link constraints include uWS, ssl, uv, z libraries.

Required output structure:

Title: Problem Statement

Section 1: Background and Context
Section 2: Core Problem
Section 3: Why This Problem Matters for Autonomous Driving
Section 4: Functional Requirements
Section 5: Non-Functional Requirements (accuracy, runtime, robustness, maintainability)
Section 6: Constraints and Assumptions
Section 7: Success Criteria and Evaluation Metrics
Section 8: Scope Boundaries (in scope vs out of scope)

Quality requirements:

- Use concise, technical engineering language.
- Emphasize backend-simulator integration, real-time probabilistic localization, and uncertainty handling.
- Keep the perspective at backend system design level (not tutorial style).
- Do not add unsupported capabilities (for example, do not claim additional sensors or algorithms unless explicitly listed above).

Output only the final Problem Statement document.

---

## Notes from code and README review

- WebSocket telemetry loop and message handling are implemented in src/main.cpp.
- Particle filter interface and lifecycle are defined in src/particle_filter.h.
- Core localization and probabilistic update logic are in src/particle_filter.cpp.
- Gaussian probability, distance math, and map parsing helpers are in src/helper_functions.h.
- Landmark map data model is defined in src/map.h.
- Build and link settings are defined in CMakeLists.txt.
- Simulator pass criteria and runtime objective are documented in README.md.
