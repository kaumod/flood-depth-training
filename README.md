# 🌊 Flood Depth Training

Water-aware GPU training for the flood depth estimator model.  
Train on **free Google Colab GPU** — no local hardware needed.

---

## 📁 Folder Structure

```
flood-depth-training/
└── colab_training/
    ├── Flood_Depth_Google_Colab.ipynb   ← open this in Colab
    ├── config/
    │   └── config.yaml                  ← training hyperparameters
    ├── src/
    │   ├── dataset.py                   ← data loader
    │   ├── train.py                     ← base training engine
    │   ├── train_water_aware.py         ← water-aware trainer
    │   └── water_region_detector.py     ← detects water pixels in images
    └── models/                          ← trained models saved here
```

---

## 🚀 Quick Start (10 minutes)

1. **Open the notebook in Google Colab**
   - Go to [colab.research.google.com](https://colab.research.google.com)
   - File → Upload notebook → select `colab_training/Flood_Depth_Google_Colab.ipynb`

2. **Enable GPU**
   - Runtime → Change runtime type → GPU → Save

3. **Run cells in order** (Steps 1–11)

---

## 📸 Image Naming Convention

Your training images **must** include the water depth in the filename:

```
flood_depth25cm.jpg     →  25 cm water depth
road_depth50cm.png      →  50 cm water depth
street_depth10cm.jpeg   →  10 cm water depth
```

Images without `depthXXcm` in the name default to 0 cm.

---

## ⚙️ What the Training Does

- Loads **EfficientNet-B0** with ImageNet weights
- Detects water regions in each image (HSV + RGB + contrast analysis)
- Computes loss **weighted by water coverage** — focuses on flooded areas
- Handles partial flooding: one side water, one side dry
- Saves best model as `models/best_flood_model_water_aware.pth`
- Uses early stopping to prevent overfitting

**Expected improvement:** −20 to −40% MAE over the base model

---

## 🕐 Training Time

| Dataset size | Time on Colab T4 GPU |
|---|---|
| 50 images | ~30 min |
| 200 images | ~1 hour |
| 400+ images | ~2-3 hours |

---

## 🔗 Main Repository

Full flood depth estimator: [Mishra-Kaumod/flood-depth-estimator](https://github.com/Mishra-Kaumod/flood-depth-estimator)
