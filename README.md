# Real-Time SDN DDoS Detection and Mitigation Pipeline

An end-to-end machine learning and deep learning framework for detecting and mitigating Distributed Denial of Service (DDoS) attacks in Software-Defined Networking (SDN) environments.

## Overview
- **Primary Training Dataset:** Full **InSDN** dataset for model training.
- **Preprocessing & Feature Selection:** Leakage removal, data cleaning, and feature selection.
- **Models Evaluated:** Random Forest (**RF**), **XGBoost**, and **CNN-LSTM**.
- **Independent Testing:** Cross-dataset evaluation on **DDoS-SDN** and **DDOSDN2025-8**.
- **Real-Time Testbed:** Integrated with **Mininet** and the **Ryu** controller for real-time detection and mitigation.

## Pipeline Workflow
1. Load full **InSDN** dataset and remove data leakage.
2. Clean data and select relevant flow features.
3. Train and evaluate **RF**, **XGBoost**, and **CNN-LSTM**.
4. Perform independent testing on **DDoS-SDN** and **DDOSDN2025-8**.
5. Run real-time detection and mitigation using **Mininet** + **Ryu**.
