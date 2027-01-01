# Hi, I'm Lalith Kishore M 👋

AI & Machine Learning Developer building end-to-end computer vision, NLP Transformer
and FastAPI microservice projects.

📍 Based in Kochi, India | 🎓 Completed the Machine Learning Specialization
(DeepLearning.AI) and the Hugging Face LLM Course (Fundamentals & Fine-Tuning)

## 🛠️ Tech Stack & Core Skills

- **Deep Learning & NLP:** PyTorch, TensorFlow, Keras, KerasHub, Hugging Face Transformers, DistilBERT, DistilRoBERTa, MobileNetV3, Tokenization, Transfer Learning & Fine-Tuning
- **Optimization & Inference:** PyTorch Dynamic INT8 Quantization, TFLite Quantization, Confidence-Based Escalation, CPU/GPU Inference
- **Backend & Data:** Python, FastAPI, Pydantic, REST APIs, SQL, NumPy, Pandas, Scikit-Learn, Git/GitHub

## 🚀 Featured AI Engineering Projects

### 1. 🛡️ PromptVex: LLM Prompt Injection Firewall

- **Model:** Fine-tuned DistilRoBERTa on two prompt injection datasets.
- **Improvement:** Found that v1 over-blocked on outside data, then retrained. On an unseen jailbreak test, safe prompts blocked fell from 93% to 37%, with 97% of jailbreaks caught.
- **Optimization:** Dynamic INT8 quantization ran 1.3–1.6x faster on two CPU test sets with similar detection results.
- **API:** FastAPI service with `/scan` and a guarded `/chat` endpoint that forwards safe prompts to Groq.
- **Stack:** PyTorch · Hugging Face Transformers · FastAPI
- **Links:** [GitHub](https://github.com/lalithkishore6714-design/Promptvex) · [Model](https://huggingface.co/lalith6714/promptvex-distilroberta-v3)

### 2. 🎫 SupportFlow AI: Multi-Task Ticket Triage & Urgency Router

- **Architecture:** Two-head DistilBERT (6 layers, 768 hidden dim) that jointly predicts department (5 classes) and urgency (4 classes).
- **Features:** Automated SLA response timers, human-in-the-loop escalation below 65% confidence and a FastAPI `/triage` endpoint.
- **Stack:** TensorFlow · KerasHub · DistilBERT · FastAPI · Pydantic

### 3. 🌿 CropGuard AI: Edge-Optimized Plant Disease Detection API

- **Model:** MobileNetV3Small fine-tuned by transfer learning on 87,000+ leaf images across 38 disease classes.
- **Features:** TensorFlow Lite quantization for CPU inference, served through a FastAPI `/predict` endpoint.
- **Stack:** TensorFlow · MobileNetV3 · TFLite · FastAPI

## 🏆 Certifications

| Certification | Issuer | Credential |
| :--- | :--- | :--- |
| Machine Learning Specialization | DeepLearning.AI & Stanford Online (Andrew Ng) | [View Certificate](ML_LINK) |
| The LLM Course: Fundamentals of LLMs | Hugging Face | [View Certificate](FUNDAMENTALS%20OF%20LLMS.webp) |
| The LLM Course: Fine-tuning Language Models | Hugging Face | [View Certificate](FINE_TUNING_LINK) |

## 📈 Currently Learning & Building

- Mastering PyTorch and Hugging Face Transformer fine-tuning
- Moving into LLMs, embeddings, vector databases (FAISS/Qdrant) and RAG systems
- Open to AI / Machine Learning internships
