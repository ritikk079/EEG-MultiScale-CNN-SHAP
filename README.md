# EEG Classification with CNN & SHAP

> **Known limitations:** the reported accuracies are not valid measures of EEG classification performance. See [Known Limitations](#known-limitations).

## Data & Quick Test (works locally or in Colab)

We do **not** redistribute PhysioNet data.

⚠️ Due to the dataset size and CNN training requirements, meaningful results require the full PhysioNet dataset. Running on a very small subset will only verify code execution, not produce valid accuracy numbers.

## 📌 Overview
An academic exercise in EEG preprocessing, feature extraction, a 1D residual CNN, and SHAP plots.

- Pipeline: filter and epoch EEG → extract features → train CNN → plot SHAP values
- Target: low/medium/high alpha power, derived from the features rather than from the movement event labels
- Not suitable for clinical use

## 🧠 Dataset
- Source: **PhysioNet EEG** (109 subjects; Sharbrough/64-channel montage)  
- 109 recorded subjects; the 109 additional "subjects" are synthetic augmentations
- NOTE: Access dataset directly from PhysioNet (follow their license/terms)

## ⚙️ Pipeline
1. **Preprocessing:**  
   Bandpass (0.5–40 Hz), 50 Hz notch, **ICA** for artifacts, re-referencing, epoching  
2. **Feature extraction (multi-domain):**  
   - **Time:** mean, variance, skewness, kurtosis  
   - **Frequency:** mean PSD, band powers (delta→gamma)  
   - **Wavelet:** DWT energy and entropy  
3. **Models:**  
   - Baselines: **SVM**, **Random Forest**  
   - Main: **1D residual CNN** (sequential blocks, kernel size 3; GAP + dense head)  
4. **Explainability:**  
   - **SHAP** to understand feature contributions per prediction (global + local)

## Known Limitations
- **Target leakage:** CNN labels are tertiles of `Alpha_Power`, which is also a model input.
- **Different tasks:** the RF/SVM baselines predict `Alpha_Power > Theta_Power` (2 classes), so they are not comparable with the 3-class CNN.
- **No subject-level split:** rows are split randomly, after augmentation.
- **Test set reuse:** the scaler is fitted before the split, and the test set is used for early stopping.
- **Synthetic events:** missing event types are filled with generated events.
- **Augmentation noise:** noise with a standard deviation of 0.01 is added to data that MNE stores in volts, which is far above typical EEG amplitudes.
- **No cross-validation**, and NumPy/TensorFlow seeds are not set.

The plots in `/results` come from this pipeline and should be read with these limitations in mind. The saved confusion matrix corresponds to 77.8% accuracy.

## 🛠 Tech Stack
**Python**, **MNE**, **NumPy/Pandas**, **Scikit-learn**, **TensorFlow/Keras**, **SHAP**, **Matplotlib**





## 📂 Project Structure
```text
EEG-MultiScale-CNN-SHAP/
├─ notebooks/
│  └─ EEG_SHAP.ipynb
├─ results/
│  ├─ confusion_matrix.png
│  ├─ training_curves.png
│  ├─ shap_class0.png
│  ├─ shap_class1.png
│  └─ shap_class2.png
├─ requirements.txt
└─ README.md
```


## ▶️ Quick Start


1) Create a virtual env and install deps:

```bash
python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

2) Open the notebooks in /notebooks .

3) Place your raw data where the notebook expects it (update paths in the first cell).

4) Export plots to /results from the notebooks.

🖼 Key Figures
• results/confusion_matrix.png — test performance overview

• results/training_curves.png — training/validation accuracy vs epochs

• results/shap_class0.png — global feature importance (SHAP)

• results/shap_class1.png — global feature importance (SHAP)

• results/shap_class2.png — global feature importance (SHAP)


📜 License
This repo is for academic/educational use. Follow PhysioNet terms for original data.

---


## 🔎 Quick Preview

<p align="center">
  <img src="results/confusion_matrix.png" width="420" />
  <img src="results/training_curves.png" width="420" />
</p>

<p align="center">
 <img src="results/shap_class0.png" width="420" />
 <img src="results/shap_class1.png" width="420" />
 <img src="results/shap_class2.png" width="420" />

</p>



