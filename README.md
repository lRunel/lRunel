<p align="center">
  <a href="https://shubhamrchowta.pages.dev">
    <img src="./assets/header.svg" alt="Shubham R Chowta: Systems, AI Agent Safety & Distributed Deep Learning" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://shubhamrchowta.pages.dev/os.html"><img src="https://img.shields.io/badge/Boot_RuneOS_(Live_Wasm_Kernel)-2563eb?style=for-the-badge" alt="Boot RuneOS"></a>
  <a href="https://shubhamrchowta.pages.dev"><img src="https://img.shields.io/badge/Portfolio_%26_Case_Studies-0f172a?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/shubham-chowta"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:shubhamchouta@gmail.com"><img src="https://img.shields.io/badge/shubhamchouta%40gmail.com-334155?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

I build low-level systems, AI agent guardrails, and ML pipelines: a monolithic C99 kernel compiled to WebAssembly, an offline C++17 and INT8 ONNX PII firewall for MCP tool traffic, and formal Cedar authorization gates sitting between autonomous AI agents and AWS.

### Flagship Engineering

| System | Summary | Links |
| :--- | :--- | :--- |
| **StructGuard (`mcp-data-security`)** | Offline PII and secret firewall for MCP and LangGraph tool calls. Combines a C++17 pybind11 scanner (Unicode offsets + Shannon entropy) with a 4-layer INT8 ONNX DeBERTa-v3 model and a reversible TTL vault. Runs in `4.08 ms` median (`8.45 ms` p99) on CPU at `272.2 MB` RAM, cutting false positives from `35.16%` (Microsoft Presidio with spaCy NER) to `0.26%` (`0.9844` F1) on a 100-case adversarial suite, with `0.84%` FPR and documented OOD limits (`FAILURE_MODES.md`) on 24 unseen MCP schemas. | [Code](https://github.com/lRunel/mcp-data-security) |
| **Lockstep Recall (`AWSolotl`)** | 5-gate AI safety and reliability control plane on AWS. Enforces 12 Cedar invariants (`INV-01` through `INV-12`) plus signed postmortem rules before agent execution (`20/20` unsafe plans blocked, `0/19` false positives, `<300 ms` p95 Gate 2 latency, `262` passing tests). Uses incident-scoped STS `ExecRole` brokering, MAD z-score trace triage, and hash-chained DynamoDB/S3 WORM audit ledgers across 6 AWS CDK stacks. | [Code](https://github.com/lRunel/AWSolotl) · [Design](https://shubhamrchowta.pages.dev/projects/awsolotl/) |
| **RuneOS** | Monolithic C99 kernel compiled to WebAssembly. Implements Process Control Blocks (PCBs), a cooperative round-robin scheduler, 12 syscalls (`SPAWN`, `REAP`, `READ`, `WRITE`, `CHDIR`, ...), and an in-memory tree VFS exposing live `/proc` and `/kernel/state` pseudo-filesystems to a vanilla JS window manager. | [Boot OS](https://shubhamrchowta.pages.dev/os.html) · [Code](https://github.com/lRunel/portfolio-website-RuneOS) · [Docs](https://shubhamrchowta.pages.dev/projects/runeos/) |
| **GEM** | Framework-free local multi-agent runtime. Coordinates 5 sub-agents (Vision, Voice, Web/SearxNG, System, SQLite Knowledge) via a JSON blackboard protocol (`create_blackboard_proxy()`), backed by an 11-model fallback chain, `faster-whisper` STT, `openWakeWord`, `piper-tts`, and OpenCV vision. | [Code](https://github.com/lRunel/Gem) · [Design](https://shubhamrchowta.pages.dev/projects/gem/) |
| **Document Demystifier** | Two-stage PDF/OCR and LLM analysis pipeline combining native text extraction with OpenCV deskewing/thresholding, Tesseract OCR, and clause risk extraction. | [Live App](https://documentdemitsyfier.vercel.app) · [Code](https://github.com/lRunel/document-demystifier) |
| **Numerical Methods Workbench** | Scientific computing suite implementing root-finding, interpolation, numerical integration, and ODE solvers with step-by-step convergence diagnostics. | [Code](https://github.com/lRunel/Numerical-Methods-Calculator) |

---

### Applied ML and Systems Research

- **Heterogeneous Distributed Deep Learning (Patent Application Being Filed):** Led a 4-person team building a staleness-aware, Soft Actor-Critic (SAC) scheduled distributed PyTorch framework across 6 devices (3 laptops and 3 Android phones), reaching `94.07%` MNIST accuracy in a 5-minute budget vs. `84.62%` synchronous FedAvg (`94.36%` hand-tuned heuristic) ([Worker Node Repo](https://github.com/lRunel/worker)).
- **Business Entity Resolution (Amazon ML Challenge):** Matched Indian business records against a 10M-candidate pool using RapidFuzz string features, building-number mismatch signals, and a fine-tuned bi-encoder with FAISS retrieval scored by LightGBM (`F0.5 0.985` on a 10k sample after fixing `-1.0` missing-value target leakage).
- **On-Device Crop Diagnosis:** Led a 4-person team training a 9-class MobileNetV2 classifier on ~11k images (`99.95%` test accuracy) and quantizing to full-INT8 TFLite (`<100 ms` per image offline on React Native · [Case Study](https://shubhamrchowta.pages.dev/projects/arecanut/)).

---

### Technical Stack

```text
Languages      C · C++17 (pybind11) · Python · Java · SQL · JavaScript · Bash
Systems        POSIX Syscalls · VFS · Process Scheduling · IPC · Linux · WebAssembly (Emscripten)
AI / ML        PyTorch · Transformers (DeBERTa-v3) · ONNX Runtime (INT8) · Distributed Training · RL (SAC) · TFLite · MCP
Cloud & Infra  AWS (IAM, STS, CDK, ECS, S3 Object Lock, DynamoDB) · Cedar Policy · FastAPI · Docker · Pytest
```
