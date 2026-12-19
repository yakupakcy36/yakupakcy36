# Yakup Akçay

I study Information Systems Engineering at Sakarya University and work on data science and AI engineering. My projects explore how sensor readings, images and text can help people decide what to inspect, repair or retrieve.

During a summer internship at Türkiye’s General Directorate of Highways (KGM), I built a question-answering application using retrieval-augmented generation (RAG).

## Selected projects

| Project | Question | Evaluation |
| --- | --- | --- |
| [Turbofan Maintenance Planner](https://github.com/yakupakcy36/turbofan-maintenance-planner) | Which engines need a maintenance review first? | Sensor history cut mean absolute error from 28.39 to **15.53 cycles** compared with an age-only baseline on 100 simulated NASA FD001 engines. |
| [Line Damage Inspector](https://github.com/yakupakcy36/line-damage-inspector) | Where does a circuit board differ from an intact reference? | **91.28% F1** for defect localization in five-fold validation with entire DeepPCB groups held out. |
| [Hydraulic Fault Stream](https://github.com/yakupakcy36/hydraulic-fault-stream) | Can a stream of sensor readings reveal component faults? | Flagged **298 of 299 faulty cycles** in the stable test subset from one UCI laboratory rig. |
| [Turkish Product Search](https://github.com/yakupakcy36/turkish-product-search) | Does combining keyword and semantic search improve Turkish product rankings? | Hybrid search scored **0.858 nDCG@10** versus 0.824 for BM25 on 18 test queries across 36 sample products. |

## Tools and methods

- **Data analysis** — Python, SQL, pandas, NumPy
- **Machine learning** — scikit-learn, feature engineering, time series, grouped cross-validation
- **Computer vision and language** — OpenCV, LangChain, LangGraph, semantic search

## Learning notebooks

[Machine Learning Fundamentals](https://github.com/yakupakcy36/machine-learning-fundamentals) collects 12 exercises in classification, regression and neural networks. Start with [credit card fraud](https://github.com/yakupakcy36/machine-learning-fundamentals/tree/main/credit-card-fraud) for imbalanced data or [rainfall classification](https://github.com/yakupakcy36/machine-learning-fundamentals/tree/main/rainfall-classification) for cross-validation.
