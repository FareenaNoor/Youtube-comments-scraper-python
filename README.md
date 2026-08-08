readme_content = """# YouTube Comment Sentiment & Toxicity Classifier

A Python-based data mining pipeline designed to scrape comments from YouTube videos, classify them into domain-specific categories using a pre-trained Zero-Shot Transformer model, and export structured results for downstream text mining and content analysis.

---

## 📌 Project Overview

Online comment sections often contain vast amounts of unstructured text, ranging from normal discourse and constructive feedback to spam, offensive remarks, and hate speech. This project automates the extraction and categorization of YouTube comments to assist in text mining, content moderation, and audience feedback analysis without requiring labeled training datasets.

---

## 🚀 Key Features

* **Cloud-Friendly Extraction:** Uses lightweight API extraction (`youtube-comment-downloader`) that bypasses IP-blocking restrictions in cloud execution environments (e.g., Google Colab).
* **Zero-Shot NLP Classification:** Powered by Hugging Face's `facebook/bart-large-mnli` model, allowing dynamically defined target classes without explicit training.
* **Multi-Class Sentiment & Intent Categorization:** Labels comments into defined categories:
  * `normal`
  * `constructive feedback`
  * `offensive`
  * `hate speech`
  * `spam`
* **Automated Data Pipeline:** Processes extracted raw text, computes classification confidence scores, structures results in a pandas DataFrame, and auto-exports a ready-to-use CSV file (`youtube_comments_classified.csv`).

---

## 🛠️ Technology Stack

* **Language:** Python 3.x
* **NLP & Deep Learning:** Hugging Face `transformers`, `torch`
* **Data Scraping:** `youtube-comment-downloader`
* **Data Processing & Analytics:** `pandas`
* **Execution Environment:** Google Colab / Jupyter Notebook

---

## ⚙️ Installation & Prerequisites

To run this project locally or in a cloud environment, install the required dependencies:

```bash
pip install youtube-comment-downloader pandas transformers torch
