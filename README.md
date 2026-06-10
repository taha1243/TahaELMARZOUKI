# Taha El Marzouki

**AI & Data Engineer — Azure · Python · Fabric.**
I turn unstructured enterprise documents and multi-source data into automated pipelines, LLM-powered tools, and decision-ready dashboards.

---

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-412991?style=flat&logo=openai&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-F25022?style=flat&logo=microsoft&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)

---

## Featured Projects

| Project | What it does | Stack | Repo |
|---|---|---|---|
| **SAPCodePilot** | Ingests multi-sheet BEP Excel files and generates validated SAP project codes using semantic embeddings + GPT-4. Two-threshold routing (auto / suggest / unknown) keeps incorrect codes near zero; every approved decision enriches the knowledge base. | Python · FastAPI · Azure OpenAI · Embeddings · openpyxl | [sap-codepilot](https://github.com/TahaELMARZOUKI/sap-codepilot) |
| **BOMExtract** | Batch-processes ISO piping drawing PDFs through Azure Document Intelligence → consolidated BOM Excel. Handles split tables, OCR noise, and multi-line descriptions. ROI bounding-box config isolates BOM panels from drawing noise. | Python · FastAPI · Azure Document Intelligence · pandas | [bom-extract](https://github.com/TahaELMARZOUKI/bom-extract) |
| **DedupLaBSE** | Cross-lingual duplicate complaint detection (Arabic + French) using multilingual sentence embeddings. Threshold sweep on labelled dataset: **F1 = 0.93** at threshold 0.65, **precision = 1.00** at 0.75 — no keyword overlap needed. | Python · LaBSE · Sentence Transformers · FastAPI | [dedup-labse](https://github.com/TahaELMARZOUKI/dedup-labse) |
| **Fabric Medallion Demo** | Bronze → Silver → Gold pipeline on synthetic tourism data: region normalisation, multi-format date parsing, currency conversion, star-schema build. 14 DAX measures (YTD, YoY%, occupancy proxy) for Direct Lake Power BI. | Microsoft Fabric · Medallion · DAX · Power BI · pyarrow | [fabric-medallion-demo](https://github.com/TahaELMARZOUKI/fabric-medallion-demo) |
| **SparkForge** | Benchmarks the same BOM transformation pipeline in pandas vs PySpark across 10k → 100k → 1M rows. Crossover at ~100k; at 1M rows **Spark is 3.24× faster** on a single machine — documented honestly with warmup, cold-start methodology. | PySpark · pandas · Delta Lake · Parquet | [sparkforge](https://github.com/TahaELMARZOUKI/sparkforge) |

---

## In Active Development

| Project | What it does | Stack |
|---|---|---|
| **[DocAgent RAG](https://github.com/TahaELMARZOUKI/docagent-rag)** `WIP` | RAG assistant for technical engineering documents. Paragraph-aware chunker + pgvector retrieval. Eval on 20 labelled questions: **Recall@3 = 1.00, MRR = 0.975**. Citation-grounded GPT-4 synthesis optional. | FastAPI · pgvector · sentence-transformers · Azure OpenAI |
| **[FlowOps AI](https://github.com/TahaELMARZOUKI/flowops-ai)** `WIP` | Flagship: agentic document-to-ERP pipeline. ExtractionAgent → ValidationAgent → ActionAgent chained by an orchestrator that routes by confidence, feeds a HITL review queue, and logs every decision. Every pattern generalised from a prior production system. | Python · FastAPI · Embeddings · Azure OpenAI · Azure Document Intelligence · Docker |

---

## Certifications

| Certification | Issuer | Status |
|---|---|---|
| AZ-900 — Microsoft Azure Fundamentals | Microsoft | Passed |
| DP-700 — Microsoft Fabric Data Engineer | Microsoft | In progress |

---

## Contact

[LinkedIn](https://linkedin.com/in/taha-el-marzouki) · elmarzoukie@gmail.com

