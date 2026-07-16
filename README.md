# Gemini Prompt Design & AI Labs

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![Google Cloud](https://img.shields.io/badge/Google%20Cloud-Vertx%20AI-4285F4)](https://cloud.google.com/vertex-ai)

This repository contains a collection of Jupyter Notebooks designed to teach and demonstrate best practices for prompt engineering and building generative AI applications using Google's **Gemini** models on **Vertex AI**.

## 📚 Notebooks Overview

| Notebook | Description |
| :--- | :--- |
| `intro_prompt_design.ipynb` | An introductory guide to prompt engineering best practices. Learn how to write effective prompts by being concise, specific, asking one task at a time, and using few-shot examples to improve response quality. |
| `tagline-generator.ipynb` | A challenge lab that walks you through building a specialized AI application—a Tagline Generator. This notebook demonstrates multi-turn conversations, the use of system instructions, and how to provide few-shot examples to guide the model's output. |
| `image-analysis(1).ipynb` | Shows how to use Gemini's multimodal capabilities to analyze images. In this lab, you'll generate descriptive text, catchy ad phrases, and poetic descriptions from a product image stored in Google Cloud Storage. |
| `Analyze Customer Reviews with Gemini Using Python Notebooks.ipynb` | An end-to-end project demonstrating how to build a sentiment analysis pipeline. It uses BigQuery to load customer review data, a Gemini model to classify sentiment, and creates visualizations and reports based on the results. It also includes a section for analyzing audio customer feedback. |

## ✨ Key Concepts Covered

- **Prompt Design Best Practices:** Conciseness, specificity, task decomposition, and few-shot learning.
- **Multimodal AI:** Working with images and audio files alongside text prompts.
- **System Instructions:** Guiding the model's behavior and setting ethical guardrails.
- **In-Context Learning:** Providing examples (zero-shot, one-shot, few-shot) to steer model output.
- **Vertex AI Integration:** Using the `google-genai` SDK to interact with Gemini models.
- **Data Integration:** Combining LLMs with BigQuery and Google Cloud Storage for real-world data pipelines.

## 🚀 Getting Started

### Prerequisites

- A **Google Cloud Project** with the **Vertex AI API** enabled.
- A billing account attached to your project.
- Python 3.9 or later.

### Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/gemini-prompt-design-labs.git
    cd gemini-prompt-design-labs

🧑‍💻 Authors

    Polong Lin

    Karl Weinmeister
