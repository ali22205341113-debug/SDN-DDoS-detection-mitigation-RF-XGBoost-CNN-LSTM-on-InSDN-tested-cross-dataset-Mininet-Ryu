# Real-Time SDN DDoS Detection and Mitigation Pipeline

An end-to-end machine learning and deep learning framework for detecting and mitigating Distributed Denial of Service (DDoS) attacks in Software-Defined Networking (SDN) environments.

## Core Pipeline & Architecture
- **Primary Training Dataset:** Full **InSDN** dataset for baseline model training.
- **Preprocessing & Feature Selection:** Leakage removal, data cleaning, and feature selection (20 total features reduced to top 15 discriminative features).
- **Models Evaluated:** Random Forest (**RF**), **XGBoost**, and **Hybrid CNN-LSTM**.
- **Independent & Benchmark Testing:** Evaluated across **DDoS-SDN**, **DDOSDN2025-8**, and three 100,000-flow SDN datasets (300,000 total flows: Volumetric, Low-Rate, and Mixed Real-Time).
- **Real-Time Testbed:** Integrated with **Mininet** and the **Ryu** controller for real-time detection and mitigation.

## Benchmark Evaluation Summary (300,000 Flows Across 3 Datasets)
Each dataset contains **100,000 flows** (50,000 Normal, 50,000 DDoS Attack; 80% Train / 20% Test):
1. **Volumetric DDoS (100k)** — `dataset/custom_sdn_volumetric.csv`
2. **Low-Rate DDoS (100k)** — `dataset/custom_sdn_lowrate.csv`
3. **Mixed Real-Time (100k)** — `dataset/custom_sdn_mixed_realtime.csv`

### Overall Model Comparison (Average Across All 3 Datasets)
| Model | Accuracy (%) | F1-Score (%) | Avg. Train Time (sec) | Avg. Detection Latency (ms/flow) |
| :--- | :---: | :---: | :---: | :---: |
| **XGBoost** | 100.00% | 100.00% | ~0.30s | ~0.00060 ms |
| **Random Forest** | 100.00% | 100.00% | ~1.18s | ~0.00540 ms |
| **Hybrid CNN-LSTM** | 99.993% | 99.993% | ~18.10s | ~0.03291 ms |

## Pipeline Workflow
1. Load primary **InSDN** / benchmark datasets and remove data leakage.
2. Clean data and select top features (e.g., `Switch_Table_Miss_Rate`, `Flow_Bytes_s`, `Controller_Pkt_In_Rate`, `Port_Entropy`).
3. Train and evaluate **RF**, **XGBoost**, and **Hybrid CNN-LSTM**.
4. Perform independent testing on **DDoS-SDN**, **DDOSDN2025-8**, and 300k SDN flow benchmarks.
5. Deploy real-time detection and mitigation using **Mininet** + **Ryu**.
