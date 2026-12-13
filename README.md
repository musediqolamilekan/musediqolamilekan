
<div align="center">

# Olamilekan Musediq

### AI Researcher & Systems Engineer

**Reliable AI Systems · Uncertainty Quantification · Hallucination Detection · Agentic Systems · Distributed Systems**

[LinkedIn](https://linkedin.com) · [Widgion](https://widgion.com) · [Upwork](https://upwork.com) · [Email](mailto:musediqolamilekan567@gmail.com)

</div>

---

## About Me

I am an **AI Researcher and Systems Engineer** interested in understanding, building and improving reliable AI systems, particularly large language models and autonomous AI agents.

My research interests centre on how models represent uncertainty, how unreliable outputs can be detected, and how reasoning systems can become more dependable through evaluation, verification and controlled execution.

My current research focuses on **Out-of-Distribution Hallucination Detection**, investigating whether internal model representations and token-level uncertainty signals can be combined to identify unreliable outputs under distribution shifts.

Alongside my research interests, I bring over five years of software and systems engineering experience, building production AI applications, multi-tenant RAG architectures, agent orchestration pipelines and distributed backend systems.

I approach AI from both the model and systems perspectives: studying model behaviour while building the infrastructure required to evaluate and deploy reliable AI applications.

---

## Research Interests

| Research Area | Focus |
|---|---|
| **Uncertainty Quantification** | Token-level entropy, logit margins, hidden-state representations, confidence estimation and uncertainty calibration. |
| **Hallucination Detection** | Detecting factual errors and unreliable outputs, particularly under out-of-distribution conditions. |
| **AI Reliability & Safety** | Selective prediction, calibrated abstention, confidence estimation and reliable model behaviour. |
| **Agent Reasoning & Verification** | Agent planning, tool use, execution validation, error recovery and deterministic verification. |
| **Reinforcement Learning with Verifiable Rewards** | GRPO, reward design and deterministic evaluation using compilers, tests and structured verifiers. |
| **Adaptive Inference** | Uncertainty-guided reasoning, test-time compute allocation and adaptive verification. |
| **Retrieval-Augmented Generation** | Hybrid retrieval, cross-encoder reranking, evidence relevance and selective answering. |

---

## Current Research

### Out-of-Distribution Hallucination Detection with Internal Representations and Token-Level Uncertainty

**Research Domain:** Reliable AI Systems  
**Specialisation:** Uncertainty Quantification and Hallucination Detection  
**Approach:** Mathematical Modelling · Algorithm Development · Empirical Evaluation

I am investigating whether internal representations and token-level predictive uncertainty provide complementary signals for detecting hallucinations when language models encounter unfamiliar questions, domains or contexts.

**Research directions:**

- Token-level Shannon entropy and entropy distribution statistics.
- Top-1 and top-2 logit probability margins.
- Hidden-state representations from selected transformer layers.
- Representation normalisation and uncertainty estimation.
- Fusion methods for combining internal and output-distribution signals.
- Out-of-distribution evaluation and cross-domain generalisation.

**Central Research Question**

Can combining internal representations and token-level uncertainty improve the detection of out-of-distribution hallucinations beyond conventional uncertainty-based methods?

**Evaluation Criteria**

`AUROC` · `AUPRC` · `FPR@95%TPR` · `Calibration` · `Detection Latency` · `Cross-Domain Generalisation`

**Research Repository:** [`hallucination-circuit-breaker`](#)

*Status: Research and experimental development.*

---

## Research Projects

| Project | Research Area | Research Focus |
|---|---|---|
| **hallucination-circuit-breaker** | OOD Hallucination Detection | Internal representation probing, token-level uncertainty and hybrid hallucination detection. |
| **calibrated-rag-bench** | RAG Reliability | Selective prediction, retrieval confidence and abstention on answerable and unanswerable questions. |
| **rlvr-patch-reasoner** | Verifiable Reasoning | Reinforcement learning with deterministic code execution and test-based reward verification. |
| **adaptive-compute-verifier** | Adaptive Inference | Uncertainty-guided reasoning, additional inference computation and deterministic output verification. |

*These projects represent research directions and experimental work. Experimental claims and performance results will be reported when validated.*

---

## Production Systems & Engineering Experience

### [Widgion](https://widgion.com)
**Co-Founder & Lead AI Architect** · Multi-Tenant AI Customer Support Platform

Co-architected and built a multi-tenant AI customer support and workflow platform serving over **100 businesses**.

**Key Contributions**

- Designed the core backend architecture and tenant-isolated data access.
- Built asynchronous website crawling, document ingestion and RAG pipelines.
- Implemented hybrid retrieval, vector search and cross-encoder reranking.
- Developed confidence-gated response workflows and human escalation mechanisms.
- Built stateful tool-calling workflows for external APIs and business operations.
- Integrated WhatsApp, Facebook Messenger, Instagram, Slack, Zapier and other business services.
- Developed scalable APIs and background processing infrastructure.

**Technologies:** `Python` `FastAPI` `Qdrant` `PostgreSQL` `Redis` `Celery` `LangGraph` `Next.js` `Laravel`

### Xargis — Autonomous Software Reliability Engineering Agent
**Creator & Systems Architect**

Building an autonomous software reliability engineering system for incident diagnosis, root-cause analysis and code repair.

**Engineering Focus**

- Automated incident investigation and log analysis.
- Dependency mapping and AST-based code analysis.
- Root-cause discovery across interconnected components.
- Tool-assisted code modification and repair.
- Sandboxed execution and automated patch validation.
- Agent orchestration and structured execution workflows.

**Technologies:** `Python` `LangGraph` `MCP` `Docker` `PostgreSQL` `OpenTelemetry`

### Network Intrusion Detection System (NIDS)
**Systems & Machine Learning Engineer**

Developed a network traffic monitoring and anomaly detection system using statistical machine learning techniques.

**Engineering Focus**

- Network packet capture and traffic processing.
- Feature extraction and anomaly detection.
- Machine learning-based traffic classification.
- Integration with security monitoring and alerting systems.

**Technologies:** `Python` `Scikit-learn` `C++` `Linux`

---

## Technical Skills

**Machine Learning & Deep Learning**

`Python` `PyTorch` `Hugging Face Transformers` `Scikit-learn` `PEFT` `QLoRA` `TRL`

**LLM Research & Evaluation**

`Hidden-State Analysis` `Logit Analysis` `Token Entropy` `Uncertainty Estimation` `Calibration` `AUROC` `AUPRC` `LLM Evaluation`

**AI Agents & Retrieval Systems**

`LangGraph` `OpenAI Agents SDK` `MCP` `RAG` `Qdrant` `pgvector` `BM25` `Cross-Encoder Reranking` `Tool Calling`

**Reinforcement Learning & Verification**

`GRPO` `SFT` `DPO` `AST Analysis` `Sandboxed Execution` `Unit Testing` `Deterministic Verification`

**Systems & Infrastructure**

`FastAPI` `Go` `Node.js` `TypeScript` `PostgreSQL` `Redis` `Celery` `Docker` `Linux` `AWS` `Next.js`

---

## Research Philosophy

I am interested in research that connects mathematical ideas with working systems.

I want to understand why AI systems fail, identify measurable signals of unreliable behaviour, and develop methods that make models and autonomous agents more dependable.

I value:

- Rigorous experimentation over unsupported claims.
- Mathematical reasoning and algorithmic contributions.
- Reproducible research and transparent evaluation.
- Open-source collaboration and knowledge sharing.
- Practical systems that can be tested beyond controlled demonstrations.

**Research Interests:** Reliable AI · LLM Uncertainty · Hallucination Detection · AI Agents · Verifiable Reasoning · Distributed Systems

---

<div align="center">

**Building reliable AI systems through research, experimentation and engineering.**

</div>
