# Vesuvius Challenge - 3D U-Net Deep Learning (Fixed)

This repository contains a **fixed version** of the Vesuvius Challenge notebook with the TypeError resolved.

## What Was Fixed

**Problem**: The original notebook crashed with:
```
TypeError: expected np.ndarray (got MetaTensor)
```

**Solution**: Updated the `__getitem__` method in the `VesuviusDataset` class to handle both numpy arrays and PyTorch tensors (MetaTensors from MONAI transforms).

### Changed Code

**Before** (line ~38 in Dataset cell):
```python
return torch.from_numpy(img), torch.from_numpy(label)
```

**After**:
```python
# FIX: Handle both tensor and numpy array types
if isinstance(img, torch.Tensor):
    img_tensor = img
else:
    img_tensor = torch.from_numpy(img)

if isinstance(label, torch.Tensor):
    label_tensor = label
else:
    label_tensor = torch.from_numpy(label)

return img_tensor, label_tensor
```

## How to Use on Kaggle

### Option 1: Link from GitHub (Recommended)

1. **Push this repo to your GitHub account**
2. **Go to Kaggle** → Create New Notebook
3. **Click "File" → "Link to GitHub"**
4. **Select this repository**
5. **Enable GPU P100** in Session options
6. **Click "Run All"**

### Option 2: Direct Upload

1. **Download** `vesuvius-3d-u-net-fixed.ipynb`
2. **Go to Kaggle** → Your notebook
3. **Click "File" → "Import Notebook"**
4. **Upload the file**
5. **Enable GPU P100** in Session options
6. **Click "Run All"**

## Training Details

- **Model**: 3D U-Net (4.8M parameters)
- **Dataset**: Vesuvius Challenge - Surface Detection
- **Training Time**: 2-4 hours (50 epochs on GPU P100)
- **Target Score**: 0.45+ (goal: beat 0.404)

## Competition

[Vesuvius Challenge - Surface Detection](https://www.kaggle.com/competitions/vesuvius-challenge-surface-detection)

## License

Apache 2.0
