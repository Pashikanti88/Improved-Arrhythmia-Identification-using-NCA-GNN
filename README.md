# Improved-Arrhythmia-Identification-using-NCA-GNN
We propose a novel hybrid pipeline that combines: - **Wavelet-based denoising** - **Neighborhood Components Analysis (NCA)** for supervised feature selection - **Graph Neural Networks (GNNs)** for arrhythmia classification  Our approach achieves **99.6% accuracy** on the MIT-BIH and PTB ECG datasets using patient-level 10-fold cross-validation.
## 📊 Key Results

| Dataset   | Accuracy (%) | Precision (%) | Recall (%) | F1-score (%) |
|-----------|--------------|---------------|------------|--------------|
| MIT-BIH   | 99.6 ± 0.4   | 98.9 ± 0.6    | 99.1 ± 0.5 | 99.0 ± 0.5   |
| PTB       | 99.4 ± 0.5   | 98.7 ± 0.7    | 98.9 ± 0.6 | 98.8 ± 0.6   |

---

## 📂 Repository Structure
- `data/` → Scripts for dataset preprocessing  
- `src/` → Model definitions and training scripts  
- `results/` → Figures, logs, and outputs  
- `notebooks/` → Jupyter notebooks for quick demo  

---

## ⚙️ Installation

```bash
# Clone the repo
git clone https://github.com/YourUsername/NCA-GNN-Arrhythmia.git
cd NCA-GNN-Arrhythmia

# Create a virtual environment
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

# Install dependencies
pip install -r requirements.txt
