<p align="center">
  <a href="https://shubhamrchowta.pages.dev">
    <img src="./assets/header.svg" alt="Shubham R Chowta — Systems, AI Agent Safety & Distributed Deep Learning" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://shubhamrchowta.pages.dev/os.html"><img src="https://img.shields.io/badge/Boot_RuneOS_(Live_Wasm_Kernel)-2563eb?style=for-the-badge" alt="Boot RuneOS"></a>
  <a href="https://shubhamrchowta.pages.dev"><img src="https://img.shields.io/badge/Portfolio_%26_Case_Studies-0f172a?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://linkedin.com/in/shubham-chowta"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:shubhamchowt@gmail.com"><img src="https://img.shields.io/badge/shubhamchowt%40gmail.com-334155?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

I engineer **low-level systems**, **verifiable AI infrastructure**, and **resource-constrained machine learning pipelines**—from a monolithic C kernel compiled to WebAssembly that runs my portfolio as a real desktop OS, to formal Cedar authorization gates sitting between autonomous AI agents and production AWS accounts.

### Flagship Engineering

| System | What Makes It Interesting | Links |
| :--- | :--- | :--- |
| **Lockstep Recall (`AWSolotl`)** | **5-gate AI safety & reliability control plane on AWS.** Enforces 12 formal **Cedar** invariants (`INV-01`–`INV-12`) + signed postmortem-derived rules prior to agent execution (`20/20` unsafe plans blocked, `0/19` false positives, `<300ms` p95 gate latency, `250+` automated tests). Uses incident-scoped STS `ExecRole` brokering, MAD z-score trace anomaly triage, and hash-chained DynamoDB/S3 WORM audit ledgers across **6 AWS CDK stacks**. | [Code](https://github.com/lRunel/AWSolotl) · [Design](https://shubhamrchowta.pages.dev/projects/awsolotl/) |
| **RuneOS** | **Monolithic C99 kernel compiled to WebAssembly.** Implements Process Control Blocks (PCBs), a cooperative round-robin scheduler, 12 POSIX-style syscalls (`SPAWN`, `REAP`, `READ`, `WRITE`, `CHDIR`, …), and an in-memory tree VFS exposing live `/proc` and `/kernel/state` pseudo-filesystems to a vanilla JS window manager. | [Boot OS](https://shubhamrchowta.pages.dev/os.html) · [Code](https://github.com/lRunel/portfolio-website-RuneOS) · [Docs](https://shubhamrchowta.pages.dev/projects/runeos/) |
| **GEM** | **Framework-free multi-agent runtime.** Coordinates 6 concurrent local agents (Supervisor, Vision, Voice, Web, System, Knowledge) over a custom **JSON-over-Markdown Blackboard IPC** protocol (`create_blackboard_proxy()`), backed by 11-model fallback routing, `faster-whisper` STT, `openWakeWord`, `piper-tts`, and OpenCV vision. | [Code](https://github.com/lRunel/Gem) · [Design](https://shubhamrchowta.pages.dev/projects/gem/) |
| **MCP Data Security** | **Runtime DLP & structural guardrails for Model Context Protocol servers.** Hybrid C++ scanner and Python inspection layer preventing sensitive payload exfiltration across MCP tool invocations *(active development)*. | [Code](https://github.com/lRunel/mcp-data-security) |
| **Document Demystifier** | **Two-stage PDF/OCR & LLM analysis pipeline.** Attempts fast native stream extraction before falling back to OpenCV deskewing/thresholding + Tesseract OCR, paired with grounded clause and risk extraction. | [Live App](https://documentdemitsyfier.vercel.app) · [Code](https://github.com/lRunel/document-demystifier) |
| **Numerical Methods Workbench** | **Interactive scientific computing suite** implementing root-finding, interpolation, numerical integration, and ODE solvers with step-by-step convergence diagnostics. | [Code](https://github.com/lRunel/Numerical-Methods-Calculator) |

---

### Applied ML & Systems Research Highlights

- **Resource-Constrained Deep Learning (Amazon ML Challenge):** Engineered an FP16 mixed-precision + gradient-accumulated PyTorch pipeline with chunked streaming under strict hardware limits (4 GB VRAM, 8 GB RAM)—cutting peak VRAM usage by **45%** and achieving an evaluation **F0.5 score of 99.16%** *(surpassing the 98.7% Top-100 benchmark)*.
- **Heterogeneous Distributed Deep Learning *(Patent Filing in Progress)*:** Led a 4-engineer team designing a staleness-aware, Soft Actor-Critic (SAC) scheduled distributed training protocol across laptops and mobile nodes—reaching **94.07%** test accuracy within a 5-minute budget vs. **84.62%** synchronous FedAvg (**+9.45 pp**) while surviving **300+** thermal-throttling and disconnect events per session ([Distributed Worker Node](https://github.com/lRunel/worker)).
- **Edge Vision Deployment:** Trained and quantized a **98.5%**-accurate disease-classification CNN to **TFLite** for offline mobile inference and benchmarked mobile-camera to UAV-drone domain shift (**91.3%** accuracy · [Case Study](https://shubhamrchowta.pages.dev/projects/arecanut/)).

---

### Technical Stack

```text
Languages      C · C++ · Python · Java · SQL · JavaScript · Bash
Systems        POSIX Syscalls · VFS · Process Scheduling · IPC · Linux (gdb, strace, systemd) · WebAssembly (Emscripten)
AI / ML        PyTorch · CUDA / FP16 Optimization · Distributed Training · RL (SAC) · TFLite · Multi-Agent Systems · MCP
Cloud & Infra  AWS (IAM, STS, CDK, S3 Object Lock, DynamoDB, CloudWatch) · Cedar Policy · FastAPI · Docker · Pytest
```
