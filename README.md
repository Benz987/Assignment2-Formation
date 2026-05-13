# Assignment 2: Formation Control Extensions

This README focuses exclusively on the extensions developed for Assignment 2, building upon the baseline student-formation repository.

## Implemented Extensions

### Task 1: Core Geometry & Rewards
* **SDF Shape Interface**: Implemented Signed Distance Field (SDF) support for three shape families: Circles, Polygons (Convex/Non-convex), and Star polygons.
* **Geometry Observations**: Extended agent sensory input to include the unit normal and tangent at the closest boundary point to improve navigation.
* **Reward Redesign**: Replaced circle-specific logic with SDF-based boundary accuracy and added a radial velocity penalty to stabilize agents on the boundary.

### Task 2 & 3: Assignment & Scenarios
* **Target Assignment**: Implemented and compared Periodic Hungarian assignment (globally optimal) versus Distributed Greedy assignment (local/fast).
* **Multi-Shape Scenes**: Support for episodes containing multiple distinct shapes where agents are partitioned according to required counts.
* **Dynamic Reconfiguration**: Added a mid-episode switch event where shapes or parameters change, evaluating the team's ability to reform.

### Task 4: Research Metrics
The system evaluates and reports three key research metrics to Weights & Biases:
* **Boundary Error**: Mean absolute distance to the shape boundary.
* **Uniformity Coefficient**: Variance of spacing between agents along the perimeter.
* **Collisions**: Total count and rate of agent-to-agent overlaps.

---

## Experimental Results & Analysis

The following terminal commands were used to generate the results in the report across three random seeds (42, 100, 200).

### 1. Assignment Strategy Ablation
Tests the stability and collision impact of Hungarian vs. Greedy matching.
`python main.py -m env.assignment_method=hungarian,greedy base.seed=42,100,200`

**Summary of Findings:**
* **Hungarian**: Maintained low collision rates and stable uniformity across all seeds by resolving target conflicts globally.
* **Greedy**: Achieved faster initial convergence but resulted in significantly higher collision rates due to agents fighting for the closest local targets.

### 2. Geometry Signal Ablation
Measures performance differences when surface normals and tangents are toggled.
`python main.py -m +env.use_geometry_features=True,False base.seed=42,100,200`

**Summary of Findings:**
* **With Geometry**: Agents utilized tangent vectors to slide smoothly along the boundary, improving the uniformity coefficient and reducing jitter.
* **Without Geometry**: Agents relied solely on distance, often oscillating across the boundary line and struggling to distribute themselves evenly around sharp corners (e.g., Star shapes).

### Failure Analysis
During the Assignment Strategy ablation (specifically on Seed 200), the Greedy assignment method demonstrated a catastrophic performance collapse after 400 iterations. This failure was characterized by "collision clusters." Because the greedy algorithm lacks global conflict resolution, multiple agents aggressively computed the same target coordinate as their optimal local choice. This deadlock led to over 4,000 overlapping collisions in a single episode, entirely preventing the team from stabilizing on the perimeter.

---

## Visualization & Reproducibility
WandB project link: 
https://wandb.ai/bence-nagykaldi-e-tv-s-lor-nd-university/marl_formation_torchrl-torchrl_formations/reports/Assignment2--VmlldzoxNjg2MTk5OA?accessToken=v1rj092d8zhdooq2hq1qqqtdksqk0dj20s0meynj5dpkpymsbq0runzmi20kfans

### Quick Start (Docker)
The project is containerized for full reproducibility, bypassing local dependency conflicts. To verify the environment and run a local smoke test:
```powershell
docker build -t formation-task .
docker run --rm -e WANDB_MODE=offline formation-task

