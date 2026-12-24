# Trustline

**Machine Learning–Based E-Commerce Seller Screening and Review Analysis**

An experimental machine learning system for identifying potentially suspicious e-commerce activity through binary classification, review similarity analysis and interactive visualizations.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Status](https://img.shields.io/badge/Status-Academic_Prototype-6366F1?style=flat-square)

## Overview

Trustline explores machine learning and text analysis techniques for identifying suspicious patterns in online reviews and supporting e-commerce seller screening.

The system combines a Multi-Layer Perceptron (MLP) binary classifier with review similarity and duplicate review detection. An interactive Streamlit dashboard provides access to screening results and visualizations.

## System Architecture

```mermaid
flowchart TD
    A["Input Data"]

    subgraph Classification["Machine Learning Pipeline"]
        B["32 Numerical Features"]
        C["MLP Binary Classifier"]
        D["Classification Output"]
        B --> C --> D
    end

    subgraph Analysis["Review Analysis Pipeline"]
        E["Customer Reviews"]
        F["Text Similarity Analysis"]
        G["Duplicate Review Detection"]
        E --> F --> G
    end

    A --> B
    A --> E

    D --> H["Screening Results"]
    G --> H
    H --> I["Streamlit Dashboard"]

    classDef input fill:#1E3A5F,stroke:#60A5FA,color:#FFFFFF
    classDef process fill:#312E81,stroke:#818CF8,color:#FFFFFF
    classDef output fill:#134E4A,stroke:#5EEAD4,color:#FFFFFF

    class A,B,E input
    class C,D,F,G process
    class H,I output
```

## Core Features

| Component | Functionality |
|---|---|
| Binary Classification | Identification of potentially suspicious patterns |
| Feature Processing | Analysis of 32 numerical input features |
| Neural Network | Multi-Layer Perceptron classification |
| Review Analysis | Text similarity analysis |
| Duplicate Detection | Identification of similar or duplicate reviews |
| Visualization | Interactive dashboard and analytical charts |
| Testing | Unit and integration testing |

## Dataset

The classification component uses YelpChi-based data to explore suspicious review patterns.

The model processes 32 numerical features for binary classification.

YelpChi is used as an experimental dataset for studying review fraud patterns. Its labels do not independently establish whether an e-commerce seller is fraudulent.

## Model Architecture

The classification model uses a Multi-Layer Perceptron with ReLU activation and dropout regularization.

```mermaid
flowchart LR
    A["32 Input Features"] --> B["Hidden Layers"]
    B --> C["ReLU Activation"]
    C --> D["Dropout Regularization"]
    D --> E["Binary Classification"]

    classDef model fill:#312E81,stroke:#818CF8,color:#FFFFFF
    class A,B,C,D,E model
```

### Technical Approach

- **Feature representation:** Numerical features serve as inputs to the classification model.
- **Multi-Layer Perceptron:** Learns nonlinear relationships between input features.
- **ReLU activation:** Introduces nonlinearity into the neural network.
- **Dropout:** Helps reduce overfitting during training.
- **Binary classification:** Predicts the target class based on learned patterns.

## Review Analysis

The review analysis component explores text similarity to identify potentially repetitive or duplicate customer reviews.

Similar reviews are treated as screening signals rather than definitive evidence of fraudulent activity.

## Technology Stack

| Layer | Technologies |
|---|---|
| Programming | Python |
| Machine Learning | PyTorch, Scikit-learn |
| Neural Network | Multi-Layer Perceptron |
| Data Processing | Pandas |
| Dashboard | Streamlit |
| Visualization | Plotly |

## Testing and Evaluation

The project includes unit and integration testing to evaluate application components.

Quantitative classification results, evaluation metrics and dashboard screenshots will be documented alongside the project implementation.

## Limitations

- Classification results depend on the quality and representativeness of the dataset.
- Similar or duplicate reviews do not necessarily indicate fraudulent activity.
- Review-level predictions cannot independently establish seller legitimacy.
- Further evaluation is required across different e-commerce platforms.

## Future Work

- Evaluation using larger and more diverse datasets.
- Exploration of advanced natural language processing techniques.
- Comparison with alternative machine learning classifiers.
- Improved explainability of screening predictions.
- Evaluation using real-world e-commerce seller data.

## Disclaimer

Trustline is an academic machine learning prototype intended for educational and experimental purposes. Screening results should not be treated as definitive evidence of fraudulent seller activity.
