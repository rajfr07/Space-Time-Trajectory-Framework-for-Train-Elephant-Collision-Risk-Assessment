# An Early Warning Spatiotemporal Trajectory Framework for Train–Elephant Collision Risk Assessment

An AI-based research framework exploring joint elephant and train trajectory prediction for early identification of potential collision risks in railway corridors.

## Overview

Railway corridors passing through wildlife habitats create significant challenges for both railway safety and elephant conservation.

Traditional animal monitoring systems primarily focus on detecting animals within predefined danger zones. However, detecting an elephant near a railway track does not necessarily mean that a collision is imminent.

The timing and movement of both the elephant and the approaching train are important factors.

This research proposes a spatiotemporal framework that considers the future trajectories of elephants and trains, estimates their arrival times at a potential conflict location, and incorporates prediction uncertainty into collision-risk assessment.

The framework builds upon an existing YOLOv11n and ByteTrack-based elephant detection and tracking pipeline, alongside railway data from the Open Sensor Data for Rail 2023 (OSDaR23) dataset.

## Research Objective

To investigate whether jointly predicting elephant and train trajectories, while considering their estimated arrival times and prediction uncertainty, can improve collision-risk assessment compared with an animal-only danger-zone approach.

## Key Research Components

- Elephant detection and tracking using computer vision.
- Railway vehicle motion analysis using railway sensor data.
- Future trajectory estimation for both elephants and trains.
- Identification of potential spatial conflict locations.
- Estimation of arrival times at potential conflict locations.
- Uncertainty-aware collision-risk assessment.
- Comparison with an animal-only danger-zone baseline.

## Proposed System Architecture

The framework consists of three major components.

### 1. Elephant Monitoring Branch

The animal monitoring component uses computer vision to detect and track elephants.

**Technologies:**
- YOLOv11n for elephant detection.
- ByteTrack for object tracking.
- OpenCV for video processing.
- NumPy and Pandas for movement analysis.

The tracked positions are used to estimate elephant movement and construct a future trajectory.

### 2. Railway Monitoring Branch

The railway component uses the Open Sensor Data for Rail 2023 (OSDaR23) dataset.

OSDaR23 provides multimodal railway data, including:

- RGB camera recordings.
- Infrared camera recordings.
- LiDAR data.
- Radar data.
- Localization information.
- Inertial Measurement Unit (IMU) data.

The dataset provides railway observations for investigating train movement and sensor-based motion analysis.

**Important:** OSDaR23 is a separate railway dataset. It does not provide synchronized elephant–train collision footage.

### 3. Spatiotemporal Risk Assessment

The proposed fusion component considers the estimated future positions of elephants and trains.

Its main stages are:

1. Identify a potential spatial conflict location.
2. Estimate the elephant's arrival time at that location.
3. Estimate the train's arrival time at the same location.
4. Consider uncertainty in the predicted trajectories and arrival times.
5. Assess whether their predicted arrival windows overlap.
6. Generate an early-warning risk assessment.

## Datasets

### Elephant Video Data

The animal monitoring component uses elephant video footage processed through the YOLOv11n and ByteTrack pipeline.

| Attribute | Details |
|---|---|
| Target Object | Elephant |
| Video Resolution | 720 × 1280 |
| Frame Rate | Approximately 29.97 FPS |
| Detection Model | YOLOv11n |
| Tracking Algorithm | ByteTrack |
| Processing | OpenCV |

The available elephant video used in the earlier detection pipeline is approximately 13 MB in size.

### Railway Dataset: OSDaR23

The railway component uses the Open Sensor Data for Rail 2023 dataset.

| Attribute | Details |
|---|---|
| Dataset | OSDaR23 |
| Railway Sequences | 45 |
| Data Type | Multimodal sensor data |
| Modalities | RGB, Infrared, LiDAR, Radar, Localization and IMU |
| Application | Railway observation and motion analysis |
| License | CC BY-SA 3.0 DE |

The downloaded calibration subset is intended for sensor calibration and should not be treated as a complete train-motion dataset.

### Data Synchronisation

The elephant footage and OSDaR23 railway sequences are independent datasets.

They do not represent synchronized real-world elephant–train encounters.

Consequently, joint collision-risk evaluation requires controlled scenarios or separately acquired synchronized data. Results from independent datasets must not be interpreted as real collision observations.

## Elephant Detection Model

The elephant monitoring branch builds upon a YOLOv11n object detection model.

**Training configuration:**

| Parameter | Value |
|---|---|
| Model | YOLOv11n |
| Training Epochs | 50 |
| Image Size | 640 × 640 |
| Batch Size | 16 |
| Framework | PyTorch / Ultralytics |
| GPU | NVIDIA T4 |

### Detection Performance

The inherited detector validation results are:

| Metric | Result |
|---|---:|
| Precision | 92.1% |
| Recall | 85.7% |
| mAP@50 | 92.6% |
| mAP@50–95 | 71.8% |
| Calculated F1-score | 88.8% |

Elephant-specific performance:

| Metric | Result |
|---|---:|
| Precision | 88.6% |
| mAP@50 | 97.8% |

*These figures describe the elephant detection model. They do not represent the performance of the proposed joint trajectory prediction or collision-risk assessment framework.*

## Trajectory Prediction Methodology

The research investigates a constant-velocity trajectory prediction approach.

The basic mathematical representation is:

\[
P(t)=P_0+Vt
\]

Where:

- \(P(t)\) represents the estimated future position.
- \(P_0\) represents the current position.
- \(V\) represents the estimated velocity.
- \(t\) represents the prediction horizon.

The approach can be applied independently to elephant and train movement estimates.

The resulting trajectories can be examined to identify potential spatial conflict locations.

## Arrival-Time Estimation

The framework considers the estimated time required for both the elephant and train to reach a potential conflict location.

The central idea is to compare:

- Estimated elephant arrival time.
- Estimated train arrival time.
- Uncertainty associated with both estimates.

A possible collision-risk situation occurs when the predicted arrival windows overlap at a shared spatial location.

This provides a more informative assessment than relying only on whether an animal enters a predefined danger zone.

## Uncertainty-Aware Risk Assessment

Trajectory predictions are inherently uncertain because animal movement and train motion may change over time.

The proposed framework explores uncertainty-aware risk estimation using Monte Carlo simulation.

The intended process is:

1. Generate multiple possible future trajectory samples.
2. Estimate arrival times for each sample.
3. Identify samples in which both trajectories occupy the potential conflict region within an overlapping time window.
4. Estimate the proportion of samples representing potential conflicts.
5. Use the resulting estimate to support risk classification.

A conceptual risk calculation is:

\[
R=\frac{N_{\text{conflict}}}{N_{\text{total}}}\times100
\]

Where:

- \(N_{\text{conflict}}\) is the number of simulated samples indicating a potential conflict.
- \(N_{\text{total}}\) is the total number of simulated samples.

This represents the proposed estimation approach and should not be interpreted as a validated collision probability until the complete methodology is implemented and evaluated.

## Baseline Comparison

An important part of the research is comparing the proposed joint spatiotemporal approach with an animal-only danger-zone baseline.

| Animal-Only Baseline | Proposed Joint Framework |
|---|---|
| Considers animal location and movement | Considers both animal and train movement |
| Uses predefined danger zones | Considers potential shared conflict locations |
| Does not require train arrival-time estimation | Estimates both arrival times |
| Primarily rule-based risk assessment | Explores uncertainty-aware risk estimation |

The comparison is intended to investigate whether considering both trajectories provides more useful early-warning information.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Object Detection | YOLOv11n |
| Deep Learning | PyTorch |
| Detection Framework | Ultralytics |
| Object Tracking | ByteTrack |
| Video Processing | OpenCV |
| Numerical Computing | NumPy |
| Data Analysis | Pandas |
| Railway Dataset | OSDaR23 |
| Development Environment | Google Colab |

## Suggested Repository Structure

```text
Train-Elephant-Collision-Risk-Assessment/
│
├── notebooks/
│   ├── elephant_detection_tracking.ipynb
│   ├── elephant_trajectory_analysis.ipynb
│   ├── railway_motion_analysis.ipynb
│   └── joint_risk_assessment.ipynb
│
├── datasets/
│   └── README.md
│
├── outputs/
│   ├── trajectories/
│   └── visualizations/
│
├── architecture/
│   └── system_architecture.png
│
├── README.md
└── requirements.txt
```

*This is a suggested structure. Update the filenames to match the actual notebooks and outputs uploaded to the repository.*

## Current Scope and Limitations

- Elephant detection and tracking are based on an existing computer vision pipeline.
- The elephant detector's reported metrics are not joint collision prediction metrics.
- OSDaR23 and elephant footage are independent datasets.
- The available data does not establish synchronized real-world elephant–train encounters.
- Constant-velocity prediction is a simplified motion model.
- The uncertainty-aware Monte Carlo approach requires implementation and experimental validation before performance claims can be made.
- No validated joint collision-risk accuracy or arrival-time prediction error is currently reported.

## Future Research

Potential extensions include:

- Improved elephant trajectory prediction using temporal models.
- Train speed and motion estimation from railway sensor observations.
- Uncertainty quantification for both trajectory branches.
- More realistic spatial and temporal conflict modelling.
- Evaluation using synchronized railway and wildlife monitoring footage.
- Comparative evaluation using ADE, FDE, arrival-time error and risk-classification metrics.
- Integration with railway warning systems for early intervention.

## Research Significance

This framework explores a shift from animal-presence-based railway monitoring towards joint spatiotemporal collision-risk assessment.

By considering where and when an elephant and train may reach a potential conflict location, the research aims to provide a stronger foundation for early-warning systems that support railway safety and wildlife conservation.

Team Members-
1)Priyasha Priyadarshini
2)Raj Ankit 
