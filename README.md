# Stain Augmentation for Digital Pathology

A data augmentation pipeline for H&E-stained histopathology images using **color jittering** to simulate stain variability across different laboratories and scanners.

## Overview

Stain variation is a major challenge in computational pathology. Different labs use different staining protocols, reagent concentrations, and scanner hardware, leading to significant color differences in whole-slide images. This project applies **`ColorJitter`** from `torchvision` to randomly perturb brightness, contrast, saturation, and hue — effectively simulating these real-world stain variations for more robust model training.

## Augmentation Parameters

| Parameter    | Value  |
|-------------|--------|
| Brightness  | 0.35   |
| Contrast    | 0.5    |
| Saturation  | 0.5    |
| Hue         | 0.5    |

## Project Structure

```
├── stain augmentation.ipynb   # Main notebook (Colab-ready)
├── Stain_Normalization.pdf    # Reference document
├── original/                  # Input H&E stained images
│   ├── 1.png
│   ├── 2.png
│   ├── ...
│   └── 7.png
├── stain_augmentation/        # Output augmented images
│   ├── 1.png
│   ├── 2.png
│   ├── ...
│   └── 7.png
└── README.md
```

## Dependencies

- Python 3.x
- [Pillow](https://pillow.readthedocs.io/)
- [PyTorch / torchvision](https://pytorch.org/)

```bash
pip install Pillow torchvision
```

## Usage

1. Place your H&E-stained histopathology patches in the `original/` folder.
2. Run the notebook `stain augmentation.ipynb`.
3. Augmented images will be saved to `stain_augmentation/`.

## Results: Input vs Output

### Sample 1

| Original | Augmented |
|----------|-----------|
| ![Original 1](original/1.png) | ![Augmented 1](stain_augmentation/1.png) |

### Sample 2

| Original | Augmented |
|----------|-----------|
| ![Original 2](original/2.png) | ![Augmented 2](stain_augmentation/2.png) |

### Sample 3

| Original | Augmented |
|----------|-----------|
| ![Original 3](original/3.png) | ![Augmented 3](stain_augmentation/3.png) |

### Sample 4

| Original | Augmented |
|----------|-----------|
| ![Original 4](original/4.png) | ![Augmented 4](stain_augmentation/4.png) |

### Sample 5

| Original | Augmented |
|----------|-----------|
| ![Original 5](original/5.png) | ![Augmented 5](stain_augmentation/5.png) |

### Sample 6

| Original | Augmented |
|----------|-----------|
| ![Original 6](original/6.png) | ![Augmented 6](stain_augmentation/6.png) |

### Sample 7

| Original | Augmented |
|----------|-----------|
| ![Original 7](original/7.png) | ![Augmented 7](stain_augmentation/7.png) |

## How It Works

The pipeline uses `torchvision.transforms.ColorJitter` to apply random photometric distortions:

```python
from torchvision import transforms
from PIL import Image

transform = transforms.ColorJitter(
    brightness=0.35,
    contrast=0.5,
    saturation=0.5,
    hue=0.5
)

img = Image.open("original/1.png")
augmented = transform(img)
augmented.save("stain_augmentation/1.png")
```

The original **pink/purple H&E staining** is transformed into varied color appearances (e.g., green/cyan, blue/yellow tones), helping deep learning models generalize across different staining conditions.

## License

This project is for educational and research purposes.
