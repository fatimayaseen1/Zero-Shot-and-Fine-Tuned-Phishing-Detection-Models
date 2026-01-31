# Zero-Shot-and-Fine-Tuned-Phishing-Detection-Models
This project explores the performance gap between general-purpose language understanding and domain-specific specialization in the context of cybersecurity. I implemented and compared two distinct approaches to identify malicious emails using Transformer-based models.

The system evaluates how effectively Large Language Models (LLMs) can distinguish between phishing and legitimate emails using two primary methodologies:

**Zero-Shot Classification**: I utilized pre-trained models via the Hugging Face pipeline to classify emails without any prior task-specific training. By providing a simple task description—"Classify this email as 'Phishing' or 'Legitimate'"—I tested the model's inherent reasoning capabilities.

**Fine-Tuning & Specialization**: Using labeled datasets from Kaggle and Hugging Face, I specialized the pre-trained models using the Hugging Face Trainer API. This involved training the models on thousands of labeled examples to learn the specific linguistic patterns and metadata typical of phishing attempts.
