# AI-Based Autonomous Navigation System Using Machine Learning and Reinforcement Learning

A hybrid autonomous navigation framework integrating Machine Learning (ML) for environmental perception and Reinforcement Learning (RL) for intelligent navigation decision-making. The system combines lane detection, obstacle detection, and Q-Learning to simulate autonomous vehicle navigation, obstacle avoidance, and goal-oriented movement.

## Overview

Autonomous navigation requires vehicles to interpret their surroundings and make appropriate driving decisions. This project explores a hybrid ML + RL approach that separates environmental perception from navigation decision-making.

The perception layer uses classical machine learning classifiers to identify lane conditions and obstacles from benchmark driving datasets. The decision-making layer uses a Q-Learning agent to determine navigation actions based on the combined perception outputs.

The integrated system is validated through an animated 8×8 grid-based autonomous navigation simulation.

## Key Features

- **Lane Detection:** Classification of lane conditions using Decision Tree, Random Forest, and Support Vector Machine models.
- **Obstacle Detection:** Identification of obstacle conditions using supervised machine learning classifiers.
- **Machine Learning Benchmarking:** Comparative evaluation of three classification algorithms across two autonomous driving datasets.
- **Reinforcement Learning:** Q-Learning-based navigation policy for decision-making.
- **Navigation Simulation:** Animated grid-based simulation demonstrating obstacle avoidance, lane switching, and goal-oriented navigation.
- **Decision Integration:** Combines lane and obstacle predictions to determine navigation actions.

## System Architecture

The system follows a five-stage architecture:

1. Raw Input Acquisition
2. Data Preprocessing and Feature Extraction
3. ML-Based Perception (Lane and Obstacle Classification)
4. Reinforcement Learning Decision Module
5. Navigation Output and Simulation

### Architecture Workflow

```text
           BENCHMARK DATASETS
                    |
          +---------+---------+
          |                   |
          v                   v
     TuSimple Dataset    Self-Driving Cars
          |                   |
          v                   v
    Lane Preprocessing  Obstacle Preprocessing
          |                   |
          v                   v
    Feature Extraction  Feature Extraction
          |                   |
          v                   v
     ML CLASSIFIERS      ML CLASSIFIERS
    Decision Tree        Decision Tree
    Random Forest        Random Forest
    SVM                  SVM
          |                   |
          v                   v
    Lane Prediction     Obstacle Prediction
          |                   |
          +---------+---------+
                    |
                    v
             STATE MAPPING
                    |
                    v
          Q-LEARNING AGENT
                    |
                    v
          NAVIGATION DECISION
                    |
          +---------+---------+
          |         |         |
          v         v         v
       FORWARD    STOP    SLOW/ADJUST
                    |
                    v
          GRID-BASED SIMULATION
                    |
                    v
         AUTONOMOUS NAVIGATION
```

## Datasets

Two benchmark datasets were used:

### 1. TuSimple Lane Detection Dataset

Used for lane detection and classification.

- Contains annotated highway driving images.
- Uses JSON-based lane annotations.
- 2,858 annotated samples from the selected label split were used.
- Images were resized and converted into numerical feature vectors.

Dataset: [TuSimple Lane Detection Benchmark](https://github.com/TuSimple/tusimple-benchmark)

### 2. Self-Driving Cars Dataset

Used for obstacle detection.

- Contains vehicle, pedestrian, and cyclist annotations.
- Includes bounding-box information in CSV format.
- Contains 132,406 annotation records before preprocessing.
- Missing records were removed during data cleaning.

Dataset: [Self-Driving Cars Dataset – Kaggle](https://www.kaggle.com/datasets/alincijov/self-driving-cars)

## Data Preprocessing and Feature Extraction

Both datasets follow separate preprocessing pipelines.

The implementation includes:

- Loading and inspecting image and annotation data.
- Handling missing values.
- Resizing images to 32×32 pixels.
- Normalizing pixel values to the range [0, 1].
- Flattening RGB images into 3,072-dimensional feature vectors.
- Preparing classification labels.
- Performing stratified 80:20 training and testing splits.

Pandas, NumPy and OpenCV were used for data preparation and image processing.

## Machine Learning Models

Three supervised learning algorithms were evaluated for both lane and obstacle detection.

### Decision Tree

A tree-based classification algorithm that recursively partitions input features based on impurity reduction.

### Random Forest

An ensemble learning algorithm that combines multiple decision trees using majority voting to improve classification performance and reduce prediction variance.

The obstacle detection model used 100 decision trees.

### Support Vector Machine (SVM)

A linear SVM classifier was implemented to identify class boundaries in the high-dimensional feature space.

## Model Evaluation and Results

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC Curve

### Lane Detection Results

Dataset: TuSimple

| Model | Accuracy |
|---|---:|
| Decision Tree | 45.54% |
| Random Forest | 47.52% |
| SVM | **59.41%** |

SVM achieved the highest accuracy among the evaluated lane detection classifiers.

### Obstacle Detection Results

Dataset: Self-Driving Cars

| Model | Accuracy |
|---|---:|
| Decision Tree | 91.09% |
| SVM | 96.04% |
| Random Forest | **99.01%** |

Random Forest achieved the best obstacle detection performance, with precision, recall and F1-score of approximately 0.99.

## Reinforcement Learning – Q-Learning

The navigation decision module uses Q-Learning, a model-free reinforcement learning algorithm.

The system combines binary lane and obstacle predictions to generate four navigation states.

| Lane | Obstacle | State | Interpretation |
|---|---|---|---|
| 0 | 0 | 0 | Safe / Move |
| 0 | 1 | 1 | Obstacle only |
| 1 | 0 | 2 | Lane switch |
| 1 | 1 | 3 | Critical / Stop |

The Q-Learning agent learns navigation decisions through a reward-based mechanism.

**Parameters used:**

- Learning rate (α): 0.1
- Discount factor (γ): 0.9
- Positive reward: +1 for safe states
- Negative reward: −1 for obstacle states

The Q-table is updated using the Bellman equation:

```text
Q(s,a) = Q(s,a) + α [
    r + γ max Q(s',a') - Q(s,a)
]
```

## Navigation Decision Logic

The combined perception predictions are used to determine navigation actions.

| Lane Condition | Obstacle Condition | Decision |
|---|---|---|
| Detected | Not detected | Move Forward |
| Detected | Detected | Stop |
| Not detected | Not detected | Slow / Adjust Lane |
| Not detected | Detected | Stop – Critical State |

The simulation also incorporates obstacle avoidance logic to move left or right when a path is blocked.

## Autonomous Navigation Simulation

The navigation environment is implemented using an animated 8×8 grid.

**Simulation configuration:**

- Starting position: (0, 3)
- Goal position: (7, 3)
- Static obstacles: (3, 2), (4, 3), (5, 4)
- Visualization: Matplotlib FuncAnimation

The simulation demonstrates:

- Navigation towards a designated goal.
- Obstacle avoidance.
- Lane switching.
- Collision prevention.
- Re-alignment with the target lane.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python 3.10 |
| Machine Learning | Scikit-learn |
| Algorithms | Decision Tree, Random Forest, SVM |
| Reinforcement Learning | Q-Learning |
| Data Processing | Pandas, NumPy |
| Computer Vision | OpenCV |
| Visualization | Matplotlib, Seaborn |
| Development Environment | Kaggle Notebooks |

## Limitations

- Lane detection accuracy is limited by low-resolution image resizing and flattened pixel features.
- The navigation agent uses a small discrete state space.
- The current implementation uses pre-recorded dataset images rather than live video streams.
- Real-world LiDAR, radar and GPS integration is not implemented.
- The system is a research prototype validated through simulation, not a production-ready autonomous driving system.

## Future Enhancements

- Introduce CNN-based image feature extraction for improved lane detection.
- Explore YOLO-based real-time object detection.
- Implement Deep Q-Networks or PPO for advanced navigation policies.
- Integrate real-time sensor data.
- Extend simulation using CARLA or AirSim.

## Author

**Anagha Naik**

Department of Computer Engineering and Technology  
MIT World Peace University, Pune

---

*An academic research project exploring the integration of classical Machine Learning and Reinforcement Learning for explainable autonomous navigation.*
