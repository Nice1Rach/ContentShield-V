# 🎥 ContentShield-V: Multimodal Harmful Video Detection

<p align="center">
  <img src="images/dashboard_overview.png" alt="ContentShield-V Dashboard" width="900">
</p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red)
![Transformers](https://img.shields.io/badge/HuggingFace-Transformers-yellow)
![Whisper](https://img.shields.io/badge/OpenAI-Whisper-green)
![OpenCLIP](https://img.shields.io/badge/OpenCLIP-ViT--B/32-purple)
![Gradio](https://img.shields.io/badge/Gradio-Dashboard-ff69b4)

</p>

---

# 📌 Overview

**ContentShield-V** is a multimodal AI prototype that analyses short-form videos by combining speech recognition, natural language processing, computer vision, and multimodal fusion to classify uploaded videos as **Harmful** or **Non-Harmful**.

Unlike traditional moderation systems that analyse only text or images, ContentShield-V integrates multiple AI model families to provide a more accurate and explainable moderation workflow.

The prototype processes uploaded videos by:

- 🎥 Extracting representative video frames
- 🎙 Generating transcripts using Whisper ASR
- 📝 Analysing transcripts using Machine Learning, Deep Learning, and Transformer models
- 🖼 Analysing visual content using CLIP
- 🧠 Combining predictions using a Learned Fusion model
- 📊 Producing explainable moderation results through an interactive Gradio dashboard

---

# ✨ Key Features

- Multimodal harmful video detection
- Whisper Automatic Speech Recognition (ASR)
- Machine Learning transcript classification
- Deep Learning transcript classification
- Transformer-based NLP
- CLIP visual analysis
- Learned multimodal fusion
- Explainable AI outputs
- Interactive Gradio dashboard
- Confidence scoring
- Risk level estimation
- Model agreement analysis
- AI-generated moderation review
- Downloadable prediction reports

---

# 🏗 System Architecture

<p align="center">
<img src="images/system_architecture.png" width="900">
</p>

The system analyses uploaded videos through separate transcript and visual pipelines before combining model predictions using multimodal fusion.

---

# 🧠 AI Pipeline

```text
Video Upload
      │
      ▼
Frame Extraction ─────────────► CLIP Visual Analysis
      │
      ▼
Audio Extraction
      │
      ▼
Whisper Speech Recognition
      │
      ▼
Transcript
      │
      ├────────► Logistic Regression
      ├────────► BiLSTM
      └────────► DistilBERT
                    │
                    ▼
           Learned Fusion Model
                    │
                    ▼
       Harmful / Non-Harmful Prediction
                    │
                    ▼
        Explainable Dashboard Output
```

---

# 📊 Dataset

<p align="center">
<img src="images/dataset_distribution.png" width="700">
</p>

The project was developed using the **VidHarm** dataset and evaluated using the **TikHarm** dataset to assess generalisation performance on unseen harmful video content.

---

# 🤖 Models Used

## Machine Learning

- Logistic Regression
- Linear Support Vector Machine (SVM)
- XGBoost

## Deep Learning

- BiLSTM
- GRU
- CNN-BiLSTM

## Transformer Models

- DistilBERT
- RoBERTa
- DeBERTa-v3-small

## Computer Vision

- CLIP (ViT-B/32)

## Speech Recognition

- OpenAI Whisper

## Fusion Models

- Fixed-Weight Fusion
- **Learned Fusion (Final Model)**

---

# 🖼 CLIP Visual Analysis

<p align="center">
<img src="images/clip_visual_workflow.png" width="850">
</p>

Representative video frames are extracted and analysed using CLIP to estimate harmful visual content probabilities.

---

# 🔀 Multimodal Fusion

<p align="center">
<img src="images/multimodal_fusion_workflow.png" width="850">
</p>

Transcript-based predictions and visual predictions are combined using a Learned Fusion model to generate the final moderation decision.

---

# 💻 Interactive Dashboard

<p align="center">
<img src="images/dashboard_prediction.png" width="900">
</p>

The dashboard provides:

- Video upload
- Whisper transcript generation
- Visual evidence
- Model probability comparison
- Learned Fusion prediction
- Confidence score
- Risk level
- Explainability
- AI Agent Review
- Downloadable prediction reports

---

# 📈 Performance

<p align="center">
<img src="images/final_model_results.png" width="800">
</p>

The Learned Fusion model achieved the strongest overall performance by combining transcript and visual information into a single multimodal prediction.

---

## Confusion Matrix

<p align="center">
<img src="images/learned_fusion_confusion_matrix.png" width="500">
</p>

---

## ROC Curve

<p align="center">
<img src="images/roc_curve.png" width="700">
</p>

---

## Precision–Recall Curve

<p align="center">
<img src="images/precision_recall_curve.png" width="700">
</p>

---

# 📂 Repository Structure

```text
ContentShield-V
│
├── figures/
├── images/
├── models/
├── notebooks/
├── outputs/
├── sample_videos/
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# 📒 Notebook Workflow

| Notebook | Description |
|-----------|-------------|
| 00 | Main project pipeline |
| 01 | Data exploration and preprocessing |
| 02 | Machine Learning models |
| 03 | Deep Learning models |
| 04 | Transformer and visual models |
| 05 | Multimodal fusion |
| 06 | Gradio dashboard |
| 07 | Final evaluation |
| 08 | Explainability and analysis |

---

# 🚀 Running the Prototype

1. Clone the repository.

```bash
git clone https://github.com/Nice1Rach/ContentShield-V.git
```

2. Open the notebooks in **Google Colab**.

3. Install the required libraries (if needed).

4. Run the notebooks in numerical order.

5. Launch the Gradio dashboard notebook to analyse uploaded videos.

---

# 📁 Project Highlights

- Multimodal AI
- Natural Language Processing
- Computer Vision
- Speech Recognition
- Explainable AI (XAI)
- Machine Learning
- Deep Learning
- Transformer Models
- Gradio Dashboard
- Learned Fusion Ensemble

---

# 🔮 Future Improvements

- Multiclass harmful-content classification
- Multilingual speech recognition
- Additional video transformer architectures
- Larger-scale datasets
- Real-time video moderation
- Improved explainability techniques

---

# 👩‍💻 Author

**Rachel Heke**

Bachelor of Software Engineering (Artificial Intelligence)

GitHub: https://github.com/Nice1Rach

---

## ⭐ If you found this project interesting, consider giving it a star!