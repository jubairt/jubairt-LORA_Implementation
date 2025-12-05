# 🚀 LoRA Fine-Tuning GPT-2 (Minimal Educational Project)

This project demonstrates how to **fine-tune a large language model (GPT-2) efficiently using LoRA (Low-Rank Adaptation)** with a very small dataset and minimal compute.

It is designed for **learning purposes** to understand:
- How LoRA works
- How parameter-efficient fine-tuning saves memory
- How to run real training with backpropagation

---

## ✅ What This Project Does

- Loads **GPT-2** using Hugging Face Transformers
- Attaches **LoRA adapters** using PEFT
- Verifies that **only a tiny % of parameters are trainable**
- Fine-tunes the model on **strongly biased text**
- Shows **before vs after training output**
- Uses a real **optimizer and loss backpropagation**

---

## 🧠 Key Concept: What is LoRA?

LoRA trains only **small adapter layers instead of all model weights**, which gives:

- ✅ Massive memory savings
- ✅ Faster training
- ✅ No damage to original model weights
- ✅ Production-grade fine-tuning method

In this project:

- Total parameters: **124M**
- Trainable parameters: **~295K**
- Only **0.23%** of the model is trained!

---

## 🛠️ Installation

Make sure you have Python 3.9+ and install dependencies:

```bash
pip install torch transformers peft accelerate
