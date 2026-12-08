# Parking Space Occupancy Classification

## Overview
This project uses Computer Vision and a Region-based Convolutional Neural Network (R-CNN) to classify parking spaces as occupied or vacant.

The model analyzes parking lot images and predicts the occupancy status of predefined parking space regions.

## Dataset
The project uses the Action-Camera Parking Dataset (ACPDS).

The dataset contains 293 images captured using a GoPro camera.

Dataset split:
- Training: 231 images
- Validation: 35 images
- Testing: 27 images

Each image includes parking space regions of interest (ROIs) and their occupancy labels.

## Model Architecture
The project uses an R-CNN-inspired architecture with:
- ResNet50 backbone
- ROI Pooling
- Binary Classification Layer

The model classifies each parking space into one of two categories:
- Occupied
- Vacant

## Model Evaluation
The model was evaluated on the test dataset.

**Test Accuracy: 91.74%**

## Visualization
The project includes visualizations of parking space regions and their predicted occupancy scores.

## Technologies Used
- Python
- PyTorch
- Torchvision
- NumPy
- Jupyter Notebook
- Requests

## Project Structure

```text
parking-space-occupancy-classification/
│
├── J5.ipynb
├── parking-space-occupancy/
│   ├── dataset/
│   ├── models/
│   ├── utils/
│   ├── weights.pt
│   └── README.md
```

## How to Run
1. Clone this repository.
2. Install the required libraries.
3. Open the Jupyter Notebook.
4. Run all cells to download the dataset and model weights, load the model, and evaluate it on the test dataset.

Install dependencies:

```bash
pip install torch torchvision requests matplotlib
```

## Reference
This project is based on the research:

**Image-Based Parking Space Occupancy Classification: Dataset and Baseline**

https://arxiv.org/abs/2107.12207

## Author

**Sara Bayrami**

---

*This project is for educational purposes only.*