# 🎧 BEATs on BEANs — Evaluating a Self-Supervised Audio Transformer

> Fine-tuning **BEATs (Bidirectional Encoder Representation from Audio Transformers)**  
> on **BEANs (Benchmark of Animal Sounds)** datasets to evaluate model adaptability for **marine bioacoustics classification**.  
> Conducted as part of *AI Project 2* in the **Erasmus Mundus MIR Programme** at Université de Toulon (2025).

---

## 🎯 Objective

The project explored how a **general-purpose self-supervised audio model** (BEATs)  
can be fine-tuned for specialized domains like **marine animal sound recognition**.  
By training BEATs on BEANs datasets, we evaluated how **sample rate, learning rate, and dataset type**  
affect accuracy on diverse bioacoustic signals (Watkins, Dogs, and Bats datasets).

---

## 📂 Repository Structure

| Path | Description |
|------|--------------|
| **AI_project2_report_Hyejoo_Kwon.pdf** | Full report on model setup, experiments, and results |
| **Presentation_AI2_hyejooKwon.pdf** | Presentation slides summarizing the findings |
| **README.md** | Project overview and documentation (this file) |
| **Papers/** | Reference papers (BEATs & BEANs original works) |

---

## ⚙️ Experimental Setup

| Parameter | Value |
|------------|--------|
| **Datasets** | Watkins (marine mammals), Dogs, Bats |
| **Learning Rates** | 1×10⁻⁵, 5×10⁻⁵, 1×10⁻⁴ |
| **Epochs** | 50 |
| **Batch Size** | 32 |
| **Sample Rates** | 16 kHz (pretraining) / 44.1 kHz (original audio) |
| **Hardware** | NVIDIA A100 GPU (40 GB) |
| **Pretrained Model** | `BEATs_iter2.pt` checkpoint |

---

## 📊 Key Results

| Dataset | Sample Rate | Val. Accuracy | Test Accuracy |
|----------|--------------|----------------:|----------------:|
| **Watkins (Marine Mammals)** | 16 kHz | 0.867 | 0.879 |
| | 44.1 kHz | **0.932** | **0.899** |
| **Dogs** | 16 kHz | **0.971** | **0.949** |
| **Bats** | 16 kHz | 0.696 | 0.685 |

🔹 Increasing audio resolution from **16 kHz → 44.1 kHz** improved marine dataset accuracy (+6.5%).  
🔹 Dog dataset maintained high accuracy despite downsampling — key features lie below 8 kHz.  
🔹 Bat dataset accuracy dropped due to **loss of ultrasonic frequencies** when downsampled.

---

## 💡 Insights

- Higher sampling rates retain critical spectral information for marine bioacoustics.  
- BEATs shows **strong transferability** to underwater domains despite being pretrained on general audio.  
- Sample rate choice significantly affects feature richness and classification stability.  
- Demonstrated potential of **self-supervised transformers** for domain adaptation in sound analysis.

---

## 🧩 Tools & Frameworks

- **PyTorch** · HuggingFace Transformers · Librosa · Scikit-learn  
- **BEATs Iter2 checkpoint (SS Audio Pretrained)**  
- **Matplotlib** for visualization of accuracy curves  

---

## 👩‍💻 Author

**Hyejoo Kwon**  
📍 Erasmus Mundus Master’s in *Marine & Maritime Intelligent Robotics (MIR)*  
📅 Submitted: May 2025  

🔗 [GitHub Repository](https://github.com/S1194789/AI-Project-2---BEATs-on-BEANs)
