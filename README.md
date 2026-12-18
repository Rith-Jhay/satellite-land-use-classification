# Land Use Classification from Satellite Imagery

## Project Overview
This project focuses on solving a remote sensing problem using Convolutional Neural Networks (CNNs). The goal is to classify satellite images into 10 different land use categories such as forest, river, residential, industrial, and agricultural areas.

The project explores how deep learning models can process and analyze satellite imagery to automatically extract meaningful patterns and perform classification.

Two models were implemented and compared:
- Custom Convolutional Neural Network (CNN)
- Pretrained EfficientNet-B0 (Transfer Learning)

---

## Problem Definition
Satellite image classification is a challenging task due to:
- Similar visual patterns between classes
- Variations in lighting and environmental conditions
- Complex spatial features in satellite images

This project aims to develop an efficient CNN-based solution to accurately classify land use from satellite imagery.

---

## Dataset
- Dataset: EuroSAT RGB
- Total Images: ~27,000
- Number of Classes: 10
- Image Size: 64 × 64

Classes include:
Annual Crop, Forest, Herbaceous Vegetation, Highway, Industrial, Pasture, Permanent Crop, Residential, River, Sea/Lake

Dataset Source:
https://zenodo.org/records/7711810

---

## Data Preprocessing
The dataset was preprocessed using the following steps:
- Image resizing and normalization
- Data augmentation:
  - Horizontal flipping
  - Rotation
  - Color transformations
- Dataset split:
  - 70% Training
  - 15% Validation
  - 15% Testing

These steps improve model generalization and performance.

---

## Model Design

### Custom CNN
- Built from scratch
- Convolutional layers for feature extraction
- Batch Normalization and ReLU activation
- Max Pooling for dimensionality reduction
- Dropout for overfitting prevention
- Fully connected layers for classification

### EfficientNet-B0
- Pretrained deep learning model
- Transfer learning approach
- Initial layers frozen
- Final layers fine-tuned for classification

---

## Training Approach
- Optimizer: Adam
- Loss Function: CrossEntropyLoss
- Custom CNN trained for 20 epochs
- EfficientNet-B0 trained for 15 epochs

---

## Evaluation Metrics
The models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score

Additional analysis:
- Confusion matrix
- Prediction visualization

---

## Results

| Model | Validation Accuracy | Test Accuracy |
|------|--------------------|--------------|
| Custom CNN | 95.2% | 93.5% |
| EfficientNet-B0 | 92.0% | 91.3% |

The custom CNN outperformed the pretrained model, indicating better adaptation to domain-specific data.

### Model comparison
![Validation and test accuracy for both models](images/model-comparison.png)

### Training curves (Custom CNN)
![Training and validation accuracy and loss for the custom CNN](images/training-curves-custom-cnn.png)

### Confusion matrix (Custom CNN, test set)
![Confusion matrix for the custom CNN on the test set](images/confusion-matrix-custom-cnn.png)

### Sample predictions (Custom CNN)
![Sample test images with the custom CNN predictions](images/sample-predictions-custom-cnn.png)

---

## How to Run the Project

### Step 1: Install Requirements

Install dependencies using:

pip install -r requirements.txt

### Step 2: Download Dataset 
wget https://zenodo.org/records/7711810/files/EuroSAT_RGB.zip
unzip EuroSAT_RGB.zip

### Step 3: Open Notebook

Open the Jupyter Notebook or Google Colab file:

Code.ipynb

### Step 4: Run the Code

Run all cells sequentially to:

Load dataset
Train models
Evaluate performance
Generate visualizations

---

## Group Contributions

| Member | Contributions |
|--------|--------------|
| Rithick Jayaseelan (Project Lead) | Overall project coordination, model design (Custom CNN & EfficientNet), training pipeline implementation, evaluation and results analysis, report writing (methodology & results), README preparation |
| Chinni Venkata Sai Karthik Maddipatla | Dataset acquisition, preprocessing pipeline, data augmentation, dataset organization, report writing (dataset section) |
| Sudhit Jalay | Literature review, research analysis, model comparison study, report writing (literature review) |
| Abhishek Debarki | Model training support, hyperparameter tuning, validation process, evaluation metrics analysis |
| Komirelly Kranthi Reddy | Results visualization, confusion matrix generation, presentation preparation, conclusion & future scope |

---

## AI Usage Declaration

The content and implementation of this project were fully developed by the team members. Artificial Intelligence (AI) tools were used only for basic grammar checking and minor language refinement in the report and documentation. No AI tools were used to generate the core technical content, model implementation, results, or analysis. 
