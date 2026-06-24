# Automatic Traffic Violation Understanding

## Overview

This project presents an annotation-grounded traffic-event reasoning framework for Intelligent Transportation Systems (ITS). The framework combines structured traffic-scene annotations and vehicle trajectory data to generate interpretable proxy traffic-event analyses from publicly available datasets.

Unlike traditional traffic-violation detection systems that rely solely on deep learning predictions, this work focuses on transparency, explainability, and auditability. Since public traffic datasets do not provide legally verified traffic-violation labels, the framework introduces conservative proxy-event definitions based on observable annotation evidence and explicit rule-based reasoning.

The project was developed as part of a Bachelor Thesis in Software Engineering and investigates how structured annotations can be transformed into reproducible, evidence-based transportation analytics.

---

## Research Motivation

Modern intelligent transportation systems generate large amounts of traffic data through cameras, sensors, and vehicle-tracking systems. While machine learning models can detect traffic events with high accuracy, they often operate as black boxes and provide limited explanation of their decisions.

This project addresses three key challenges:

* Lack of legally verified traffic-violation labels in public datasets.
* Limited transparency in deep-learning-based traffic-event detection systems.
* Need for explainable and auditable transportation analytics.

The proposed framework focuses on evidence-based reasoning rather than legal enforcement.

---

## Datasets

### BDD100K

Used for scene-level traffic analysis.

Provides annotations for:

* Vehicles
* Traffic lights
* Lane markings
* Road infrastructure
* Weather conditions
* Time of day
* Scene attributes

Dataset Link:

https://www.kaggle.com/datasets/solesensei/solesensei_bdd100k


### UA-DETRAC

Used for trajectory-based behavioral analysis.

Provides:

* Vehicle tracks
* Vehicle positions
* Motion trajectories
* Temporal movement patterns

Dataset Link:

https://www.kaggle.com/datasets/bratjay/ua-detrac-orig

---

## Framework Architecture

The framework consists of four reasoning strategies:

### Baseline-V

Category-only reasoning using object annotations.

### Baseline-VT

Category reasoning enhanced with annotation attributes.

### Hybrid-VR

Rule-based spatial and temporal reasoning.

### Hybrid-VR + NLG

Rule-based reasoning with automatic explanation generation and audit traces.

---

## Proxy Traffic Events

Because public datasets do not contain legally verified violation labels, the framework generates conservative proxy events:

### RL – Red Light Proxy

Vehicle movement combined with traffic-light evidence and spatial crossing rules.

### LC – Lane Change Proxy

Vehicle movement across lane boundaries combined with trajectory evidence.

### SS – Stop / Low-Speed Proxy

Trajectory-derived low-speed behavior from vehicle tracks.

These proxy events are analytical constructs and should not be interpreted as legally confirmed violations.

---

## Key Features

* Annotation-grounded reasoning
* Rule-based decision making
* Vehicle trajectory analysis
* Leakage-safe evaluation
* Explainable AI integration
* Natural language explanations
* Uncertainty analysis
* Auditability assessment
* Reproducible experiments

---

## Evaluation

The framework is evaluated across multiple dimensions:

1. Annotation pipeline agreement
2. Leakage-safe trajectory classification
3. Rule encoding effectiveness
4. Domain robustness
5. Explanation faithfulness
6. Uncertainty sensitivity
7. Auditability analysis

Evaluation follows a GroupKFold strategy to prevent information leakage between training and testing data.

---

## Results

Major findings include:

* Significant reduction in false-positive traffic-event detections through rule-based reasoning.
* Improved interpretability compared to annotation-only approaches.
* High trajectory-classification performance using leakage-safe evaluation.
* Consistent performance across multiple traffic domains.
* Structured natural-language explanations linked directly to evidence.
* Complete reasoning-trace reproducibility for audit purposes.

---

## Technologies Used

* Python
* NumPy
* Pandas
* Scikit-Learn
* Matplotlib
* JSON Processing
* XML Processing
* Jupyter Notebook / Google Colab

---

## Research Contributions

This project contributes:

* A novel annotation-grounded proxy-event reasoning framework.
* Integration of scene annotations and vehicle trajectories.
* Explainable and auditable transportation analytics.
* Rule-faithful explanation generation.
* Reproducible traffic-event analysis without requiring legally verified violation labels.

---

## Future Work

Potential extensions include:

* Real-time traffic-event monitoring.
* Integration with autonomous driving systems.
* Multi-sensor perception and fusion.
* Large Language Model (LLM) assisted reasoning.
* Traffic-regulation knowledge graphs.
* Enhanced uncertainty quantification.
* Real-world deployment studies.

---

## Disclaimer

This framework does not perform legal traffic-violation detection and should not be used for enforcement purposes. All generated events are proxy-event representations derived from publicly available annotation evidence and predefined reasoning rules.
