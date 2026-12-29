### Gourav Sathegala Somanna

AI engineer working on LLM agents, retrieval-augmented generation and computer vision, on a solid base of cloud data engineering. MSc Applied Data Science and AI at SRH University Heidelberg (3rd semester), based in Mannheim.

**Open to a Werkstudent role, an internship or a master's thesis in AI, data science or data engineering.**

[Portfolio](https://12gouravss.github.io) · [LinkedIn](https://www.linkedin.com/in/gourav-sathegala-somanna) · [Hugging Face](https://huggingface.co/Gouravss) · [Email](mailto:gouravgoutham23@gmail.com)

---

#### Projects

| Project | What it does | Result |
|---|---|---|
| [**VierAugen**](https://github.com/12gouravss/vieraugen) · [live](https://vieraugen-a8cbeddk3ovbhqurz7t9aq.streamlit.app/) · in progress | Safe approvals for AI agents: checks the action, compares free text with every company rule, and notices when the human reviewer is no longer paying attention | Finds e-invoices where the PDF and the hidden data differ (189 of 189 manipulated samples); EEG tiredness model at 79% on unseen people, after a first test with only four people gave 76% |
| [**Retention planner**](https://github.com/12gouravss/retention-planner) · [live](https://gourav-retention-planner.streamlit.app/) | Finds out who may leave, who is worth an offer and whose decision an offer can change. A person approves each offer. Also shows three stable customer groups (K-means) | On a real email test, uplift brought 7.3 extra visits per 100 emails, choosing by risk 4.5. A safe test check cuts false alarms from 32% to 2% |
| [**Power ledger**](https://github.com/12gouravss/power-ledger) · [live](https://gourav-power-ledger.streamlit.app/) | Daily dbt pipeline for German electricity data that keeps every version of every number and publishes only what passes its tests. Runs on DuckDB and on Databricks. Forecasts the power price with LightGBM, XGBoost and a linear model, and checks every day whether the plan was right | Tests noticed 78 of 84 deliveries I damaged on purpose, standard tests 12. On 728 unseen days my price forecast reached 96% of the possible saving, a simple calendar timer 91%, running at night 12% |
| [**Predictive maintenance platform on GCP**](https://github.com/12gouravss/gcp-predictive-maintenance-platform) · [live](https://gcp-predictive-maintenance-platform-8njlzcvaaohugblz6jsgfp.streamlit.app/) | Batch and streaming data platform: PySpark, Pub/Sub, Cloud Run, BigQuery star schema, live dashboard. Apache Airflow runs the batch path with checks before the fact table. Described in Terraform, with automatic tests | 90% of failures found in 10% of cycles; live and batch data share one table without overwriting each other |
| [**LabelLoop**](https://github.com/12gouravss/labelloop) | AI-assisted image annotation with SAM 2.1, SigLIP and OWLv2, for any image domain | In my own timed study on 63 images: actions per object from 30.3 to 4.7, time from 81 to 44 seconds. Missed objects rose from 4 to 12, so I added a check for them |
| [**Land cover from Sentinel-1 radar**](https://github.com/12gouravss/lulc-sentinel1) · [model](https://huggingface.co/Gouravss/lulc-sentinel1) | U-Net and LSTM that map land cover from radar alone, through clouds and at night | Accuracy on unseen regions from 0.818 with one month of images to 0.850 with a full year |
| [**BMW strategic intelligence agent**](https://github.com/12gouravss/bmw-strategic-intelligence) · [live](https://gouravss-bmw-strategic-intelligence.hf.space/) | Agentic RAG on local open-source LLMs, as a team of agents built with LangGraph. It judges its own confidence, searches again and argues against its own conclusions | Right article in the first five results for 91% of my test questions, keyword search 61%. A longer chain with a reranker was no better, so I kept the simple one. A small model fine-tuned with LoRA reads the tone of news: F1 0.85, word list 0.42. Built from 1,826 collected articles, the live demo shows a smaller saved set |
| [**Responsible security testing agent**](https://github.com/12gouravss/responsible-offensive-testing-agent) | Autonomous, sandbox-only vulnerability tester with an explainable classifier | ~99% of attacks told apart from normal input; 23 tests, one for a weak point I found in its own address check |

#### Experience

**Machine Learning Intern, Anurva Advanced Techserve Pvt. Ltd., Mysore, India** · Feb 2024 – May 2024  
Python, CatBoost, LightGBM, SHAP
- Worked on customer churn prediction: which customers are likely to leave, and why
- Cleaned and explored confidential company data in Python and built new features from it
- Trained and tuned CatBoost and LightGBM and compared them with cross-validation
- Handled the imbalanced data and chose ROC-AUC and recall, because accuracy alone hides the leaving customers a model misses
- Used SHAP to show which factors drove each prediction

**AI Internship Programme (online), Pantech Solutions** · May 2026 – Dec 2026
- Finished seven 30-day tracks with certificates: Python, data analytics, machine learning, deep learning, artificial intelligence, generative AI and brain-computer interfaces
- Used these skills in my own project, [VierAugen](https://github.com/12gouravss/vieraugen)

#### Tools I have used in these projects

**AI and ML:** large language models (LLM), retrieval-augmented generation (RAG), LangGraph, LangChain, multi-agent systems, LoRA fine-tuning (PEFT), MCP, PyTorch, Transformers, SAM 2.1, SigLIP, OWLv2, U-Net, LSTM, scikit-learn, LightGBM, XGBoost, CatBoost, clustering, time series forecasting, Optuna, SHAP, uplift modelling, MLflow, Ollama, Qwen, bge-m3, LanceDB, OpenTelemetry  
**Data and cloud:** ETL and ELT pipelines, SQL, dbt, Apache Airflow, Databricks, Delta Lake, PySpark, BigQuery, DuckDB, Pub/Sub, Cloud Run, Dataproc, Cloud Scheduler, Terraform, Kafka, Google Earth Engine  
**Apps and delivery:** FastAPI, n8n, Flask, React + TypeScript, PostgreSQL, Streamlit, Gradio, Docker, GitHub Actions, pytest

**Languages:** English (fluent), German (A2, learning)
