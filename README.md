# Hi, I'm Prapanjan Ilangovan

**AI & Security Engineer | Machine Learning Researcher**  
*Amrita School of Artificial Intelligence, Amrita Vishwa Vidyapeetham, Coimbatore, India*

[![Email](https://img.shields.io/badge/Email-prapanjanilangovan%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:prapanjanilangovan@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Prapanjan07-181717?style=flat&logo=github&logoColor=white)](https://github.com/Prapanjan07)

I build **AI-driven security systems**, **agentic cloud tooling**, and **edge-optimized computer vision pipelines** — bridging rigorous empirical evaluation with production engineering and human-in-the-loop safety guardrails.

---

## Core Focus Areas

- **Cloud Security & Agentic FinOps:** Model Context Protocol (MCP) tooling, 168-hour telemetry pattern classification, dry-run Terraform HCL remediation, and human-in-the-loop approval guards.
- **ML Security & Intrusion Detection:** Privacy-preserving Federated Learning with CatBoost ensembles, multi-agent alert triage (`RandomForest` + `LogisticRegression` disagreement screening + $k$-NN + LLM narration), and Explainable AI (SHAP, LIME).
- **Edge Computer Vision:** Lightweight `YOLOv11-LH` architectures, EigenCAM visual attribution, and ONNX / TensorRT INT8 deployment on Raspberry Pi 5 and NVIDIA Jetson Orin Nano.
- **Digital Signal Processing (DSP):** Software-defined communication pipelines with Butterworth filtering, envelope detection, and adaptive thresholding.

---

## Featured Public Projects

### [CloudGuard AI](https://github.com/Prapanjan07/cloudguard-ai) — *Autonomous FinOps & Security Guardrails*
**Stack:** `TypeScript` · `Node.js` · `NitroStack MCP` · `Zod` · `Terraform HCL`
- Classifies **168-hour** hourly CPU telemetry into `flat_idle`, `periodic_burst`, `steady_load`, and `spiky` patterns to eliminate zombie compute waste without terminating scheduled ETL/batch workloads.
- Enriches severity-ranked cloud security findings (`CRITICAL`–`LOW`) with employee directory ownership status (`active` / `departed`).
- Generates non-destructive `DRY_RUN_ONLY` Terraform remediation plans (S3 public access blocks, SSH CIDR restrictions, IAM guardrails) with blast-radius and rollback metadata, gated by `HumanApprovalGuard`.

### [Morse Code SDCS](https://github.com/Prapanjan07/morse-code-sdcs) — *Software-Defined Morse Communication Pipeline*
**Stack:** `Python` · `NumPy` · `SciPy` · `Matplotlib` · `DSP`
- End-to-end **Transmission & Reception** pipelines operating at `44,100 Hz` over an `800 Hz` sine-wave carrier (`0.1 s` dot unit / `0.3 s` dash).
- Implements a **6th-order Butterworth bandpass filter (700–900 Hz)**, amplitude envelope extraction, and adaptive thresholding for symbol/gap reconstruction down to `+10 dB SNR`.

---

## Research Highlights *(Q1 Journal Manuscripts — Private Repositories)*

- **Federated Learning IDS with Ensemble CatBoost & Explainable AI** *(Neural Computing and Applications)*
  - Four-tier leakage-free FL framework across 4 edge partitions with 2 communication rounds: collaborative top-20 feature selection and probability-space model-level aggregation of 8 light/deep CatBoost sub-models (no raw or synthetic samples leave edge devices).
  - Achieved **97.94 ± 0.19% accuracy** and **93.46 ± 1.45% macro-F1** across 10 trials on `CICIDS2017` (`56,580` flows, 7 classes), audited with Nadeau–Bengio corrected resampled *t*-tests, Kernel SHAP, and LIME.
- **Multi-Agent Intrusion Detection Pipeline for IoMT**
  - Five-agent detection-to-triage pipeline (`RandomForest` detector → `LogisticRegression` disagreement critic → 16-feature $k$-NN retriever → `google-genai` Explainer & JSON Severity/Triage agents → Gradio analyst UI) evaluated on the full `CICIoMT2024` WiFi/MQTT test partition (`1,612,117` flows).
  - Reached **99.25% accuracy** (`0.9259` macro-F1) on 6 categories and **99.24% accuracy** (`0.8919` balanced accuracy) across 19 classes, with **83.16% error capture** via disagreement screening and **0.871–0.981 AUROC** in leave-one-class-out checks.
- **YOLOv11-LH: Lightweight PCB Defect Detection & Edge Deployment** *(Elsevier CAS)*
  - Compact hybrid detector (`1.60M` params, `5.3 GFLOPs`) with `C3k2` blocks, `FPN–PAN`, EigenCAM XAI, and fuzzy-logic severity grading evaluated on the PKU PCB dataset (`10,668` images, 6 defect classes) at **98.2%–98.7% mAP@0.5**.
  - Benchmarked on **Raspberry Pi 5** (`111.36 ms` via ONNX Runtime CPU, `>2.6×` faster than PyTorch CPU) and **NVIDIA Jetson Orin Nano** (`23.17 ms` / **43.16 FPS** with TensorRT INT8 at `15 W`).

---

## Technical Toolkit

| Domain | Technologies |
| :--- | :--- |
| **Languages** | Python, TypeScript, JavaScript, SQL, LaTeX |
| **ML / Deep Learning** | CatBoost, scikit-learn, PyTorch, YOLOv11, imbalanced-learn, NumPy, SciPy |
| **Explainability & LLM Agents** | SHAP, LIME, EigenCAM, NitroStack (MCP), Google GenAI SDK, Gradio |
| **Edge & Cloud / IaC** | NVIDIA TensorRT (FP32/FP16/INT8), ONNX Runtime, Terraform HCL, Node.js, Git |

---

## Connect

- **Email:** [prapanjanilangovan@gmail.com](mailto:prapanjanilangovan@gmail.com)
- **GitHub:** [github.com/Prapanjan07](https://github.com/Prapanjan07)
