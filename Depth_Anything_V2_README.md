# Depth Anything V2: Monocular Depth Estimation

A simple monocular depth-estimation pipeline that takes RGB images and generates corresponding depth-map visualizations. The project is implemented in Python and runs in Google Colab.

## Overview

This notebook uses the pretrained **Depth Anything V2 Small** model through Hugging Face Transformers to estimate depth from individual RGB images. It displays each input image alongside its predicted depth map using Matplotlib.

## Model

- **Model:** `depth-anything/Depth-Anything-V2-Small-hf`
- **Task:** Monocular depth estimation
- **Model source:** Hugging Face
- **Usage:** Pretrained-model inference (the model is not trained from scratch in this project)

## Inputs and Outputs

- **Input:** Exactly three image files uploaded through the Google Colab file-upload prompt. Images are converted to RGB before inference.
- **Output:** A predicted depth map for each image, displayed next to the original input image.
- **Visualization:** Matplotlib with the `plasma` color map.

The depth maps represent estimated relative scene depth. They should not be interpreted as calibrated measurements of physical distance.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Pillow (PIL)
- Matplotlib
- Google Colab

## How to Run

1. Open `Depth_Anything_V2_Depth_Estimation.ipynb` in Google Colab.
2. Run the cells from top to bottom.
3. When prompted, upload exactly three image files.
4. Wait for the model to generate and display the depth maps.

The first setup cell installs the required Python packages. The notebook downloads/loads the pretrained model when the model-loading cell runs, so an internet connection is required.

## Project Workflow

1. Install the required libraries.
2. Load the pretrained Depth Anything V2 Small model with the Transformers pipeline.
3. Upload three image files.
4. Convert each image to RGB.
5. Run depth-estimation inference.
6. Display the input image and predicted depth map side by side.

## Repository Contents

- `Depth_Anything_V2_Depth_Estimation.ipynb` — Google Colab notebook containing the implementation and visualizations.
- `README.md` — Project description and instructions.

## Notes

This repository documents an inference-based computer vision project. It does not claim that the model architecture was developed or that the model was trained from scratch.
