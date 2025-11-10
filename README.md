# 📅 Project Timeline  
### *Russian Telegram War Discourse Annotation and Analysis*  
**Extension of Middlebury CSCI 457 Final Project (Ellingwood, Collier, McMillan, May 2025)**

---

## Overview

This Winter Term independent research continues the spring 2025 project *“Topic Clustering of Russian-Language Telegram Channels Concerning the Russian War in Ukraine.”*  The January 2026 phase adds **manual binary and geolocation annotation** to a curated dataset of ~15,000 Russian-language Telegram news messages, and uses **transformer-based models (RuBERT or possibly XLM-R, I have the most experience with these two)** to predict war-related attributes and generate geospatial–semantic analyses.

---

## Timeline (November 2025 – January 2026)

| **Phase** | **Dates** | **Description & Activities** |
|------------|------------|------------------------------|
| **Preparation & Recruitment** | **Nov 24 – Dec 6 2025** | Submit funding applications (URSCA / independent study). Recruit Russian-proficient annotators with Ukrainian geography knowledge. Finalize binary + GPS labeling schema and annotation guidelines derived from the 457 centroid–keyword pipeline. Configure dataset storage and initialize annotation tool (Label Studio / Doccano). |
| **Technical Setup** | **Dec 7 – Dec 20 2025** | Clean Telegram corpus; verify de-duplication of 15k messages. Upload processed JSON to Middlebury server / Hugging Face Space. Prepare gazetteer of Ukrainian locations for GPS auto-fill. Conduct small dry-run of annotation interface. |
| *Independent Study Launch** | **Jan 3 – Jan 5 2026** | Orientation with advisor. Distribute documentation and credential access to annotators. Review data-handling ethics and privacy protocol. |
| **Week 1 – Pilot Annotation & Training** | **Jan 5 – Jan 10 2026** | Annotators label first messages. (Measure inter-annotator reliability?) Revise guidelines and location-entry standards. Establish Annotator Progess tracking |
| **Week 2 – Full Annotation Phase** | **Jan 12 – Jan 17 2026** | Expand labeling to 3k–5k messages. perform double-annotation for a subset for reliability. Begin embedding generation using RuBERT and multilingual SBERT for feature vectors (get a vauge sense of topic clustering). |
| **Week 3 – Model Development & Preliminary Analysis** | **Jan 19 – Jan 24 2026** | Conduct extended training runs. Fine-tune XLM-R for multi-label war-relevance, stance, and actor detection tasks. Evaluate on held-out test set; produce early geospatial visualizations and confusion matrices. |
| **Week 4 – Synthesis & Reporting** | **Jan 26 – Jan 30 2026** | Aggregate annotation results and model metrics. Completed draft of Winter Term report with maps / figures. Prepare reproducible Jupyter notebook and 3-page summary, writing and critique sessions with advisor. Submit deliverables by **Jan 30**. |
| **Feb Graduation Celebration** | **Jan 31 2026** | Graduation!!! |

---

## 🎯 Deliverables by January 30 2026

| **Output** | **Description** |
|-------------|----------------|
| **Annotated Dataset** | JSON + CSV corpus of 3 000–5 000 manually labeled Telegram messages with binary and GPS fields. |
| **Model Artifacts** | Fine-tuned RuBERT / XLM-R checkpoints, inference scripts, and evaluation metrics (F1, Recall, Precision; where my project from NLP was lacking). |
| **Visualization Notebook** | Interactive Jupyter notebook / or Gradio demo visualizing heat maps and stance clusters over Ukrainian geography. |
| **Methodology Summary** | 3-page LaTeX / Markdown brief outlining annotation design, transformer pipeline, and findings. |
| **Ethics & Data Statement** | Concise documentation ensuring compliance with ethical and privacy guidelines for public Telegram data and annotators. |

---
