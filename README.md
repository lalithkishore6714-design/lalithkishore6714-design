Hi, I'm Lalith Kishore M 👋

AI & Machine Learning Developer focused on building end-to-end Computer Vision, NLP Transformer and production FastAPI microservice projects.
📍 Based in Kochi, India | 🎓 Completed the Machine Learning Specialization (DeepLearning.AI) and the Hugging Face LLM Course (Fundamentals & Fine-Tuning)

🛠️ Tech Stack & Core Skills

• Deep Learning & NLP: PyTorch, TensorFlow, Keras, KerasHub, Hugging Face Transformers, DistilBERT, DistilRoBERTa, MobileNetV3, Tokenization, Transfer Learning & Fine-Tuning
• Model Optimization & Inference: PyTorch Dynamic INT8 Quantization, TFLite Quantization, ONNX, Confidence-Based Escalation, CPU/GPU Inference
• Backend & Data Engineering: Python, FastAPI, Pydantic, REST APIs, SQL, NumPy, Pandas, Scikit-Learn, Git/GitHub

🚀 Featured AI Engineering Projects


1. 🛡️ PromptVex: LLM Prompt Injection Firewall

• Architecture: Fine-tuned DistilRoBERTa on deepset/prompt-injections with a custom PyTorch training loop (AdamW, linear warmup, gradient clipping).
• Results: 90.5% accuracy, 100% precision, 81.7% recall and 0.90 F1 on held-out data.
• Optimization: Dynamic INT8 quantization cut CPU latency from 64.33 ms to 39.60 ms (1.62x faster).
• Production Features: FastAPI gateway with a standalone /scan endpoint (no API key needed) and a protected /chat endpoint that forwards safe prompts to Groq or Hugging Face.
• Stack: PyTorch · Hugging Face Transformers · FastAPI
• Links: GitHub · Model

2. 🎫 SupportFlow AI: Multi-Task Ticket Triage & Urgency Router

• Architecture: Fine-tuned a custom two-head DistilBERT Transformer (6 layers, 768 hidden dim) with parallel softmax output heads to jointly predict department routing (5 classes) and urgency priority (4 classes).
• Production Features: Automated SLA response timers, human-in-the-loop confidence thresholding (< 65%) and real-time inference via FastAPI (/triage).
• Stack: TensorFlow · KerasHub · DistilBERT · FastAPI · Pydantic
• Links: GitHub

3. 🌿 CropGuard AI: Edge-Optimized Plant Disease Detection API

• Architecture: Fine-tuned MobileNetV3Small via transfer learning on 87,000+ plant leaf images across 38 disease classes.
• Production Features: Compressed the model with TensorFlow Lite quantization for fast, low-memory CPU inference, served through FastAPI (/predict).
• Stack: TensorFlow · MobileNetV3 · TFLite · FastAPI · Computer Vision
• Links: GitHub

🏆 Certifications


## 🏆 Certifications

| Certification | Issuer | Credential |
| :--- | :--- | :--- |
| **Machine Learning Specialization** | DeepLearning.AI & Stanford Online (Andrew Ng) | [View Certificate](https://github.com) |
| **The LLM Course: Fundamentals of LLMs** | Hugging Face | [View Certificate](https://github.com) |
| **The LLM Course: Fine-tuning Language Models** | Hugging Face | [View Certificate](https://github.com) |


🏆 CertificationsExport to Sheets

📈 Currently Learning & Building

• Mastering PyTorch and Hugging Face Transformer fine-tuning
• Moving into LLMs, embeddings, vector databases (FAISS/Qdrant) and RAG systems
• Open to AI / Machine Learning internships 
