# AI Tasks

Repository for deep learning and AI assignments and experiments.

## Task 1: Brain Tumor Classification (`DAY1.ipynb`)

- **Model:** Sequential Convolutional Neural Network (`Conv2D`, `MaxPooling2D`, `Flatten`, `Dense` with `sigmoid` output for binary classification)
- **Input Size:** `224 x 224` RGB images (`batch_size = 32`, rescaled by `1/255` with an `80/20` train/validation split)
- **Training:** `Adam` optimizer, `binary_crossentropy` loss, `5` epochs
- **Saved Model & Inference:** Saved to `/content/drive/MyDrive/brain_tumor.h5` and tested on sample MRI imagery
