### Gourav Sathegala Somanna

Hi, I'm Gourav. I'm in the 3rd semester of my MSc in Applied Data Science and AI at SRH University Heidelberg, and I live in Mannheim. I build LLM agents, retrieval-augmented generation (RAG) and computer vision projects, and the cloud data pipelines behind them.

**I'm looking for an internship, a master's thesis in a company or a Werkstudent role in AI, data science or data engineering.**

[Portfolio](https://12gouravss.github.io) · [LinkedIn](https://www.linkedin.com/in/gourav-sathegala-somanna) · [Hugging Face](https://huggingface.co/Gouravss) · [Email](mailto:gouravgoutham23@gmail.com)

---

#### Projects

| Project | What it does | Result |
|---|---|---|
| [**VierAugen**](https://github.com/12gouravss/vieraugen) · [live](https://vieraugen-a8cbeddk3ovbhqurz7t9aq.streamlit.app/) · in progress | Before an AI agent does something risky, a person approves it. The app checks the action, compares the text with every company rule and notices when the reviewer is tired. A local LLM reads PDF invoices into checked fields | Found all 189 manipulated e-invoices, where the PDF and the hidden data differ. The invoice reader got 87 of 96 fields right on samples I had kept aside, simple rules 47. My EEG model for tiredness gets 79% on people it has never seen. The first test gave 76%, but with only four people |
| [**Retention planner**](https://github.com/12gouravss/retention-planner) · [live](https://gourav-retention-planner.streamlit.app/) | I worked on customer churn at Anurva and built the idea again with public data. It shows which customers may leave, who is worth an offer and who would stay because of it. A person approves each offer. I also found three stable customer groups (K-means). On Azure a daily job scores new customer files from Blob Storage, next to a REST API | 7.3 extra visits per 100 emails with my uplift model on a real email test, 4.5 when choosing by risk. False alarms in A/B tests went from 32% to 2% |
| [**Power ledger**](https://github.com/12gouravss/power-ledger) · [live](https://gourav-power-ledger.streamlit.app/) | Daily dbt pipeline for German electricity data that keeps every version of every number and publishes only what passes its tests. Runs on DuckDB and on Databricks. Forecasts the power price with LightGBM, XGBoost and a linear model, and checks every day whether the plan was right | Tests noticed 78 of 84 deliveries I damaged on purpose, standard tests 12. On 728 unseen days my price forecast reached 96% of the possible saving, a simple calendar timer 91%, running at night 12% |
| [**Predictive maintenance platform on GCP**](https://github.com/12gouravss/gcp-predictive-maintenance-platform) · [live](https://gcp-predictive-maintenance-platform-8njlzcvaaohugblz6jsgfp.streamlit.app/) | Machine data comes in as files and as a live stream (PySpark, Pub/Sub, Cloud Run), goes into a BigQuery star schema and is shown on a dashboard. Later I added Apache Airflow for the batch path, Terraform and automatic tests | If you check 10% of the cycles, you find 90% of the failures. Live and batch data share one table and don't overwrite each other |
| [**LabelLoop**](https://github.com/12gouravss/labelloop) | AI-assisted image annotation with SAM 2.1, SigLIP and OWLv2, for any image domain | I timed myself on 63 images: 30.3 actions and 81 seconds per object by hand, 4.7 actions and 44 seconds with the tool. I also missed more objects (12, before 4), so I added a check for them |
| [**Land cover from Sentinel-1 radar**](https://github.com/12gouravss/lulc-sentinel1) · [model](https://huggingface.co/Gouravss/lulc-sentinel1) | U-Net and LSTM that map land cover from radar alone, through clouds and at night | Accuracy on unseen regions from 0.818 with one month of images to 0.850 with a full year |
| [**BMW strategic intelligence agent**](https://github.com/12gouravss/bmw-strategic-intelligence) · [live](https://gouravss-bmw-strategic-intelligence.hf.space/) | Reads news about BMW and suggests what the CEO should do next. Agentic RAG on local open-source LLMs, with a team of agents in LangGraph. When it is not sure, it searches again | A right article in the first five results for 91% of my test questions, keyword search 61%. A longer chain with a reranker was no better, so I kept the simple one. I also fine-tuned a small model with LoRA to read the tone of news (F1 0.85, word list 0.42). I collected 1,826 articles, the live demo shows a smaller saved set |
| [**Responsible security testing agent**](https://github.com/12gouravss/responsible-offensive-testing-agent) | Tests a web app for five common attacks, only in its own sandbox, and explains what it found | About 99% accuracy in telling attacks from normal input. 23 tests, one of them for a weak point I found in its address check |

#### Experience

**Machine Learning Intern, Anurva Advanced Techserve Pvt. Ltd., Mysore, India** · Feb 2024 – May 2024  
Python, SQL, CatBoost, LightGBM, SHAP, feature engineering, hyperparameter tuning, cross-validation, imbalanced data
- I developed an end-to-end customer churn workflow on real, confidential company data, from SQL data preparation to an explained risk for each customer
- I cleaned and explored the customer data and engineered new features in SQL and Python
- I tuned the hyperparameters of two gradient boosting models, CatBoost and LightGBM, and compared them with cross-validation
- The data was imbalanced, so I used ROC-AUC and recall. Accuracy can look good even when a model misses many of the customers who leave
- I explained each prediction with SHAP (explainable AI), so people can see why a customer has a high risk, and I presented my results

**AI Internship Programme (online), Pantech Solutions** · May 2026 – Dec 2026
- I finished 30-day tracks with certificates in Python, data analytics, machine learning, deep learning, artificial intelligence and generative AI, and a masterclass on brain-computer interfaces
- My project there: [VierAugen](https://github.com/12gouravss/vieraugen), an approval system for AI agents. I am still adding to it

#### Tools I have used in these projects

**AI and ML:** large language models (LLM), retrieval-augmented generation (RAG), LangGraph, LangChain, multi-agent systems, LoRA fine-tuning (PEFT), MCP, PyTorch, Transformers, SAM 2.1, SigLIP, OWLv2, U-Net, LSTM, scikit-learn, LightGBM, XGBoost, CatBoost, clustering, time series forecasting, Optuna, SHAP, uplift modelling, MLflow, Ollama, Qwen, bge-m3, LanceDB, OpenTelemetry  
**Data and cloud:** ETL and ELT pipelines, SQL, dbt, Apache Airflow, Databricks, Delta Lake, PySpark, BigQuery, DuckDB, Pub/Sub, Cloud Run, Dataproc, Cloud Scheduler, Terraform, Azure (Container Apps, Blob Storage, managed identities, Bicep), Kafka, Google Earth Engine  
**Apps and delivery:** FastAPI, n8n, Flask, React + TypeScript, PostgreSQL, Streamlit, Gradio, Docker, GitHub Actions, pytest

**Languages:** English (fluent), German (A2, learning)
