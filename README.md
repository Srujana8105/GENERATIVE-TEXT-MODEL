GENERATIVE TEXT MODEL

Company: CODTECH IT SOLUTIONS

Name: Srujana Kondamudi

Intern ID: CTIS2483

Domain: Artificial Intelligence

Duration: 16 Weeks

Mentor: Neela Santhosh

# Generative Text Model using GPT-2

## Project Overview
This project implements a Generative Text Model using GPT-2. The model generates coherent and meaningful text based on user-provided prompts. It demonstrates how transformer-based models can be used for natural language generation tasks.

---

## Objective
- To generate human-like text from a given prompt  
- To understand the working of transformer-based models  
- To explore prompt-based text generation  

---

## Technologies Used
- Python  
- Hugging Face Transformers  
- GPT-2 Model  
- PyTorch  

---

## How It Works
1. A prompt is provided as input  
2. The GPT-2 model processes the prompt  
3. The model predicts the next sequence of words  
4. A complete paragraph is generated  

---

## Features
- Generate text from custom prompts  
- Supports multiple prompt examples  
- Controlled text generation using parameters like:
  - temperature  
  - top_k  
  - top_p  
  - repetition_penalty  
- Saves generated output to a file  

---

## Sample Output
<img width="1388" height="748" alt="Image" src="https://github.com/user-attachments/assets/fe9a8d01-e76c-4982-a4be-88e56d8eb9ed" />
**Prompt:**  
Explain Artificial Intelligence in education in a simple paragraph:

**Generated Text:**  
Artificial Intelligence is transforming education by enabling personalized learning experiences, automating administrative tasks, and providing intelligent tutoring systems. It helps students learn at their own pace while assisting teachers in identifying learning gaps and improving overall teaching efficiency.

---

## How to Run the Project

### Install Dependencies
```bash
pip install transformers torch
