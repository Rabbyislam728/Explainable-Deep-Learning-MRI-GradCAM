# Explainable-Deep-Learning-MRI-GradCAM

Explainable deep learning framework for multiclass classification from MRI using Grad-CAM — hybrid ConvNeXt Tiny + Swin Transformer (AstraNetBT), 4 classes, 95% test accuracy on 1,600 test images.

## Model

- **AstraNetBT** — a hybrid architecture combining **ConvNeXt Tiny** and **Swin Tiny** (Swin Transformer).
- **Task:** multiclass classification from MRI scans (4 classes).
- **Explainability:** **Grad-CAM** and **Grad-CAM++** visualisations highlight the MRI regions that most influence each prediction.
- **Training:** 30 epochs.
- **Test accuracy:** **95%** on 1,600 test images.

## Tech stack

- **PyTorch**
- **timm** (for ConvNeXt Tiny and Swin Tiny backbones)
- Grad-CAM / Grad-CAM++
- Jupyter Notebook

## Notebook

The main notebook is [`Explainable_Deep_Learning_Framework_for_Multiclass_Classification_from_MRI_using_Grad_CAM.ipynb`](Explainable_Deep_Learning_Framework_for_Multiclass_Classification_from_MRI_using_Grad_CAM.ipynb). It covers data preparation, training AstraNetBT for 30 epochs, evaluation (95% test accuracy on 1,600 test images), and Grad-CAM / Grad-CAM++ explainability visualisations.

## How to run it in Colab

1. Open the notebook in Google Colab: go to [colab.research.google.com](https://colab.research.google.com), choose **GitHub**, and enter this repository (`Rabbyislam728/Explainable-Deep-Learning-MRI-GradCAM`), then select the notebook — or use **File > Open notebook > GitHub** from within Colab.
2. In Colab, select **Runtime > Change runtime type** and choose a **GPU** (T4 or better recommended).
3. Install the dependencies (if not already installed in the notebook):

   ```bash
   pip install torch torchvision timm
   ```

4. Upload or mount your MRI dataset as described in the notebook, then run the cells in order: data preparation, training (30 epochs), evaluation, and Grad-CAM / Grad-CAM++ visualisation.
