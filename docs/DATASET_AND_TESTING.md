
# ALMOST – Dataset and Testing Strategy

## 1. Initial Prototype Scope

The first prototype will focus on identifying
potentially dangerous interactions between
pedestrians and forklifts in warehouse environments.

## 2. Data Collection Strategy

We will investigate three types of data:

- Publicly available warehouse and industrial videos.
- Object detection and tracking datasets.
- Controlled synthetic scenarios for simulation testing.

All selected data will be checked for licensing,
relevance and suitability before use.

## 3. Detection Targets

The initial system will identify:

- Pedestrians
- Forklifts
- Movement paths
- Distance between detected objects
- Entry into predefined safety zones

## 4. Initial Risk Analysis

The system will examine:

- Distance between pedestrian and forklift.
- Relative movement.
- Whether they are approaching each other.
- Potential collision paths.
- Duration of risky interactions.

Potential incidents will be flagged for human review.

## 5. Testing Strategy

The prototype will be tested using manually
reviewed video examples and controlled scenarios.

We will evaluate:

- Detection precision
- Detection recall
- False positive rate
- Processing speed
- Correct identification of repeated incidents
- Changes in simulated risk after interventions

## 6. Simulation Testing

The initial What-If experiment will compare:

- Original forklift movement.
- Reduced forklift speed.

The system will compare estimated risk indicators
between the two scenarios.

## 7. Expected Outcome

A working prototype that demonstrates video-based
object detection, potential near-miss analysis,
incident storage and a basic safety simulation.

## 8. Current Status

Dataset selection and testing strategy in progress.


## 9. Selected Initial Dataset

Primary dataset:
NVIDIA PhysicalAI SDG-Warehouse.

Source:
https://huggingface.co/datasets/nvidia/PhysicalAI-WorldModel-Synthetic-Warehouse-Operations-Scenes

Selected scenario:
Forklift-Human Near-Miss.

Purpose:
- Test worker and forklift detection.
- Analyse pedestrian-forklift interactions.
- Study near-miss scenarios.
- Evaluate risk analysis logic.

Dataset type:
Synthetic warehouse video.

Important limitation:
Synthetic results will not be treated as proof
of real-world safety performance.

A separate real-world validation set will
be investigated.

Dataset licence:
OpenMDW 1.1. Check the applicable terms before
redistributing any dataset files.

