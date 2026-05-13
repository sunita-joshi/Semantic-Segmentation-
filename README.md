# Semantic Segmentation of Vegetation Types

## Introduction

This repository contains the code for a semester group project focused on semantic segmentation of vegetation types from aerial imagery. The aim of the project was to classify different vegetation and land-cover categories at the pixel level using a U-Net-based deep learning model.

Training labels were created manually from aerial images using Label Studio. The labelled dataset was then split into training, validation, and test datasets using a 70/15/15 split.

## Project Overview

The project implements a semantic segmentation workflow for classifying the following classes:

- Coniferous trees
- Broadleaf trees
- Shrubs
- Grass and cultivation
- Others

A U-Net model was used for image segmentation because it is commonly applied to pixel-wise classification tasks, especially in remote sensing and image analysis.

## Workflow

The general workflow of the project includes:

1. Preparing aerial image data.
2. Manually creating training labels using Label Studio.
3. Exporting and organizing the labelled data.
4. Splitting the dataset into training, validation, and test sets.
5. Training a U-Net model for semantic segmentation.
6. Evaluating the model outputs on vegetation-type classification.

## Repository Structure

```text
Semantic-Segmentation/
│
├── README.md
└── Semantic Segmentation/
    └── Semantic_Segmentation.ipynb
```
### Notebook Description
### Semantic_Segmentation.ipynb

This notebook contains the main code workflow for the semantic segmentation task. It includes the steps used for preparing the dataset, splitting the data, setting up the U-Net model, training the model, and generating segmentation outputs.

### Challenges

One of the main challenges in this project was the visual similarity between some vegetation classes. In particular, separating shrubs from grass and cultivation areas can be difficult using only colour, texture, and shape information from aerial imagery. These classes may have similar spectral and spatial characteristics, which can lead to classification uncertainty in the segmentation output.

### Notes

The full dataset and generated results are not included in this repository due to file size and storage limitations. This repository is intended to document and share the code workflow developed during the semester group project.

### Keywords

Semantic Segmentation, U-Net, Vegetation Classification, Aerial Imagery, Label Studio, Deep Learning, Remote Sensing, Pixel-wise Classification
