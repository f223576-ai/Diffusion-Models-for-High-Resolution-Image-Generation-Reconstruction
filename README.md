# Diffusion-Models-for-High-Resolution-Image-Generation-Reconstruction
# Diffusion Models for High-Resolution Image Generation & Reconstruction (DDPM)

## Overview

This project implements a **Denoising Diffusion Probabilistic Model (DDPM)** from scratch using PyTorch. The model learns to generate high-resolution images by progressively removing noise and can also reconstruct images by reversing the diffusion process.

---

## Key Features

* Full DDPM implementation (no pretrained models)
* Custom U-Net architecture with residual blocks
* Forward (noising) and reverse (denoising) processes
* High-resolution image generation (128×128 / 256×256)
* Image reconstruction from random noise
* Mixed precision training for efficiency
* Visualization of diffusion steps
* Evaluation using PSNR and SSIM

---

## Model Architecture

### Diffusion Process

**Forward Process (Noising)**

* Adds Gaussian noise to images over multiple timesteps

**Reverse Process (Denoising)**

* Neural network predicts noise at each step
* Gradually reconstructs the image

---

### U-Net Backbone

* Input: Noisy image + timestep embedding
* Output: Predicted noise
* Channel progression: 64 → 128 → 256
* Includes:

  * Residual blocks
  * Downsampling and upsampling layers
  * Skip connections
  * Time embeddings

---

## Dataset

Datasets used include:

* CelebA-HQ
* FFHQ
* WikiArt

Preprocessing:

* Resize to 128×128 or 256×256
* Normalize pixel values to [-1, 1]

---

## Training Details

| Component     | Value        |
| ------------- | ------------ |
| Loss Function | MSE          |
| Optimizer     | Adam / AdamW |
| Timesteps     | 200–500      |
| Batch Size    | 16–32        |
| Precision     | Mixed        |
| Scheduler     | Optional     |

---

## Implementation

### Forward Diffusion

* Noise schedule defined
* Progressive noising applied
* Visualization of multiple timesteps

### Reverse Diffusion

* U-Net predicts noise
* Iterative denoising process

### Image Reconstruction

* Start from random noise
* Reconstruct a target image

### Image Generation

* Generate multiple new images from noise

---

## Results

* Generated images from pure noise
* Reconstruction of target image
* Side-by-side comparisons
* Training loss curve

---

## Evaluation Metrics

* PSNR (Peak Signal-to-Noise Ratio)
* SSIM (Structural Similarity Index)

---

## Visualization

* Forward diffusion steps
* Reverse diffusion steps
* Final generated outputs

---

## App Deployment

Interactive app built using Gradio or Streamlit:

* Generate images from noise
* Visualize denoising steps

---

## Tech Stack

* Python
* PyTorch
* NumPy
* Matplotlib
* Gradio / Streamlit

---

## How to Run

```bash
git clone https://github.com/your-username/ddpm-image-generation.git
cd ddpm-image-generation
pip install -r requirements.txt
python train.py
python sample.py
```

---

## Constraints Followed

* No pretrained diffusion models used
* No external diffusion libraries
* Implemented entirely using base PyTorch

---

## Future Work

* Faster sampling methods
* Improved noise schedules
* Conditional diffusion models
* Higher resolution outputs

---

## Author

Hafsa Tanveer
