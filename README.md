# Crop Disease Prediction

## Project Overview

This project is an **Automated Crop Disease Prediction System** that uses machine learning and deep learning techniques to identify and classify diseases in crops from leaf images. The system aims to assist farmers and agricultural professionals in early disease detection, enabling timely intervention and reducing crop losses.

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [System Architecture](#system-architecture)
- [Installation](#installation)
- [Usage](#usage)
- [Dataset](#dataset)
- [Model Training](#model-training)
- [Results](#results)
- [Future Enhancements](#future-enhancements)
- [Contributors](#contributors)
- [License](#license)

## Introduction

Crop diseases are one of the major challenges faced by the agricultural sector, leading to significant economic losses and food security concerns. Traditional methods of disease identification rely on manual inspection by experts, which is time-consuming, expensive, and often inaccurate. 

This project proposes an automated solution using Convolutional Neural Networks (CNNs) to analyze images of crop leaves and predict the presence and type of disease. The system provides:

- **Accurate Disease Detection**: Leveraging deep learning for precise identification
- **Real-time Analysis**: Quick predictions for immediate decision-making
- **Scalable Solution**: Deployable across various platforms including mobile and web

## Features

- **Image-based Disease Detection**: Upload crop leaf images for instant disease prediction
- **Multi-crop Support**: Capable of detecting diseases across various crops
- **User-friendly Interface**: Easy-to-use web/mobile interface for farmers
- **Detailed Disease Information**: Provides information about detected diseases and recommended treatments
- **High Accuracy**: Trained on extensive datasets for reliable predictions

## Technologies Used

### Programming Languages
- Python 3.x

### Machine Learning & Deep Learning
- TensorFlow / Keras
- OpenCV
- NumPy
- Pandas
- Scikit-learn

### Web Framework
- Flask / FastAPI

### Frontend
- HTML, CSS, JavaScript

### Deployment
- Docker
- Cloud Services (AWS/Azure/GCP)

## System Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   User Input    │ ──▶ │  Image Upload   │ ──▶ │  Preprocessing  │
│  (Crop Image)   │     │    Interface    │     │    Pipeline     │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                         │
                                                         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│    Results &    │ ◀── │   Prediction    │ ◀── │   CNN Model     │
│ Recommendations │     │     Output      │     │   Inference     │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager
- Virtual environment (recommended)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/KrishnaHarish/CropDiseasePrediction.git
   cd CropDiseasePrediction
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies** *(when available)*
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application** *(when available)*
   ```bash
   python app.py
   ```

> **Note**: The source code files are currently under development. Installation instructions will be updated as the project progresses.

## Usage

1. Launch the application
2. Upload an image of the crop leaf
3. Click on "Predict" to analyze the image
4. View the predicted disease and recommendations

## Dataset

The model is trained on a comprehensive dataset containing images of various crop diseases including:

- **Healthy crops**: Reference images for comparison
- **Diseased crops**: Various disease categories per crop type

### Supported Crops
- Tomato
- Potato
- Corn
- Rice
- Wheat
- And more...

## Model Training

The CNN model architecture includes:

1. **Convolutional Layers**: Feature extraction from images
2. **Pooling Layers**: Dimensionality reduction
3. **Dropout Layers**: Prevention of overfitting
4. **Dense Layers**: Final classification

### Training Parameters
- **Optimizer**: Adam
- **Loss Function**: Categorical Cross-entropy
- **Batch Size**: 32
- **Epochs**: 50-100 (based on convergence)

## Results (Target Metrics)

The following are the target accuracy metrics for the CNN model:

| Metric | Target Value |
|--------|--------------|
| Training Accuracy | ~95% |
| Validation Accuracy | ~93% |
| Test Accuracy | ~92% |

> **Note**: Actual results will be updated once the model training is complete.

## Future Enhancements

- [ ] Mobile application development (Android/iOS)
- [ ] Support for more crop varieties
- [ ] Integration with IoT devices for automated monitoring
- [ ] Multi-language support for wider accessibility
- [ ] Offline prediction capability
- [ ] Integration with weather data for comprehensive analysis

## Contributors

- **Krishna Harish** - Developer

## License

This project is developed for educational purposes as part of the Master of Computer Applications (MCA) curriculum at Ramaiah Institute of Technology, Bengaluru.

---

**Department of Master of Computer Applications**  
Ramaiah Institute of Technology  
(Autonomous Institute, Affiliated to VTU)  
Bengaluru - 560054

---

*For queries and suggestions, please open an issue in the repository.*
