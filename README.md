<div align="center">

# 🧬 Awesome Medical Recursive Self-Improvement

### Papers, Datasets, Models, Environments, Evaluators, and Resources for Self-Improving Medical AI

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Medical AI](https://img.shields.io/badge/Medical-AI-red)
![Recursive Self-Improvement](https://img.shields.io/badge/Recursive-Self--Improvement-blue)
![Last Updated](https://img.shields.io/badge/Updated-2026-green)

</div>

---

**Medical Recursive Self-Improvement (Medical-RSI)** studies medical AI systems that use their own interactions, predictions, feedback, failures, clinical environments, generated data, or accumulated experience to improve future behavior.

# 📚 Overview

* [Surveys](#surveys)
* [Model Self-Improvement](#model-self-improvement)
* [Data Self-Improvement](#data-self-improvement)
* [Memory & Knowledge Self-Improvement](#memory-knowledge-self-improvement)
* [Tool, Skill & Workflow Self-Improvement](#tool-skill-workflow-self-improvement)
* [Evaluator, Verifier & Feedback Improvement](#evaluator-verifier-feedback-improvement)
* [Environment-Driven Self-Improvement](#environment-driven-self-improvement)
* [Recursive Meta-Improvement](#recursive-meta-improvement)
* [Safety, Reliability & Governance](#safety-reliability-governance)
* [Datasets](#datasets)

---

<a name="surveys"></a>

# 📖 Surveys

Research defining the foundations of medical agents, self-evolving clinical systems, medical reasoning, feedback, and reliability.

| Year | Paper                                                                                                                                                            | Venue        | RSI Relevance         |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------------- |
| 2026 | [AI Agents in Clinical Practice: An Evidence Map](https://www.nature.com/articles/s41746-026-02960-4) | npj Digital Medicine | Clinical-agent autonomy, deployment, and self-learning landscape `RSI-Enabler` |
| 2026 | [The Role of Agentic Artificial Intelligence in Healthcare: A Scoping Review](https://www.nature.com/articles/s41746-026-02517-5) | npj Digital Medicine | Agentic healthcare systems, autonomy, adaptation, and clinical deployment `RSI-Enabler` |
| 2026 | [Beyond Static Agents: A Six-Dimensional Taxonomy and Survey of Self-Evolving LLM Agents for Healthcare](https://ieeexplore.ieee.org/abstract/document/11641551) | IEEE Access | Classifies healthcare agents by the mechanisms that enable adaptation and persistent self-evolution `Medical-RSI Survey` |
| 2026 | [The Evolutionary Trajectory of Medical Multi-Agent Systems: A Survey](https://aclanthology.org/2026.findings-emnlp.1210/) | EMNLP Findings 2026 | Surveys the transition from predefined medical agent roles to dynamic collaboration and orchestration `RSI-Enabler` |
| 2026 | [Multimodal Artificial Intelligence Agents in Healthcare: A Scoping Review](https://www.nature.com/articles/s41746-026-03060-z) | npj Digital Medicine | Multimodal agents, tools, memory, orchestration, and clinical environments `RSI-Enabler` |
| 2026 | [The Path to Self-Evolving Clinical Systems: Scaling Medical Agents from Assistance to Autonomy](https://arxiv.org/abs/2607.11175)                               | arXiv        | `Medical-RSI Survey`  |
| 2025 | [A Survey of LLM-based Agents in Medicine: How Far Are We from Baymax?](https://aclanthology.org/2025.findings-acl.539/)                                         | ACL Findings | `RSI-Enabler`         |
| 2025 | [Can We Trust AI Doctors? A Survey of Medical Hallucination in Large Language and Large Vision-Language Models](https://aclanthology.org/2025.findings-acl.350/) | ACL Findings | `Safety / Evaluation` |

---

<a name="model-self-improvement"></a>

# 🧠 Model Self-Improvement

Methods that improve medical models through reinforcement learning, continual learning, self-correction, adaptation, curriculum learning, or learned reasoning policies.

### Reinforcement Learning & Verifiable Reasoning

| Year | Paper                                                                                                                                                                   | Venue        | Improvement Mechanism                                 |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ----------------------------------------------------- |
| 2026 | [MedVR: Annotation-Free Medical Visual Reasoning via Agentic Reinforcement Learning](https://openreview.net/pdf?id=cK35kNVm5r) [[Code](https://github.com/alibaba-damo-academy/MedVR)] | ICLR 2026 | Uses uncertainty to guide visual tool use and agreement among successful rollouts to reward intermediate actions `Persistent-SI` |
| 2026 | [Cura 1T: Healthcare Foundation Model via Recursive Self-Improvement](https://arxiv.org/abs/2607.15314) [[GitHub](https://github.com/actava-ai/Cura)] | NeurIPS 2026 Workshop (GenAI4Health) | Benchmark-driven failure analysis → targeted synthetic data generation → adaptive training mixture refinement → SFT, RL and self-distillation → human-gated model improvement `Persistent-SI` |
| 2026 | [FaithMed: Training LLMs For Faithful Evidence-Based Medical Reasoning](https://aclanthology.org/2026.emnlp-main.1619/) [[Code](https://github.com/cxcscmu/FaithMed)] | EMNLP 2026 | Trains reasoning policies with step-level rewards from clinician-designed and automatically refined evidence rubrics `Persistent-SI` |
| 2026 | [EvoClinician: A Self-Evolving Agent for Multi-Turn Medical Diagnosis via Test-Time Evolutionary Learning](https://arxiv.org/abs/2601.22964) [[Code](https://github.com/yf-he/EvoClinician)] | arXiv | Diagnose → Grade → Evolve loop updates diagnostic strategy and memory at test time `Persistent-SI` |
| 2026 | [Traj-Evolve: A Self-Evolving Multi-Agent System for Patient Trajectory Modeling in Lung Cancer Early Detection](https://arxiv.org/abs/2606.02812) | arXiv | Experience Pool + multi-agent reinforcement learning + reward-ranked fine-tuning `Persistent-SI` |
| 2026 | [EvoMDT: A Self-Evolving Multi-Agent System for Structured Clinical Decision-Making in Multi-Cancer](https://www.nature.com/articles/s41746-025-02304-8) [[Code](https://github.com/KesselZ/EvoMDT)] | npj Digital Medicine | Feedback/outcome-driven evolution of prompts, consensus weights, and retrieval scope `Persistent-SI` |
| 2026 | [MDTeamGPT: Mitigating Context Collapse and Enabling Self-Evolution in Medical Multi-Agent Reasoning](https://aclanthology.org/2026.findings-acl.1427/) [[Code](https://github.com/KaiChenNJ/MDTeamGPT)] | ACL Findings 2026 | Error reflection + structured experience accumulation in CorrectKB and ChainKB `Persistent-SI` |
| 2026 | [MedExAgent: Training LLM Agents to Ask, Examine, and Diagnose in Noisy Clinical Environments](https://arxiv.org/abs/2605.07058) | arXiv | SFT + reinforcement learning for adaptive questioning, examination, and cost-aware diagnosis `Persistent-SI` |
| 2026 | [Shifting Adaptation from Weight Space to Memory Space: A Memory-Augmented Agent for Medical Image Segmentation](https://arxiv.org/abs/2603.05873) | arXiv | Dynamic working-memory adaptation with frozen backbone; continual/test-time adaptation `Persistent-SI` |
| 2026 | [MedReasoner: Reinforcement Learning Drives Reasoning Grounding from Clinical Thought to Pixel-Level Precision](https://ojs.aaai.org/index.php/AAAI/article/view/38141) | AAAI 2026    | RL + grounding rewards `Persistent-SI`                |
| 2025 | [GMAI-VL-R1: Harnessing Reinforcement Learning for Multimodal Medical Reasoning](https://arxiv.org/abs/2504.01886)                                                      | arXiv        | RL + rejection-sampled reasoning data `Persistent-SI` |
| 2025 | [Fleming-R1: Toward Expert-Level Medical Reasoning via Reinforcement Learning](https://arxiv.org/abs/2509.15279)                                                        | arXiv        | RLVR + adaptive hard-example mining `Persistent-SI`   |

### Continual & Test-Time Adaptation

| Year | Paper                                                                                                                                                                                                                                                                   | Venue              | Improvement Mechanism                      |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ------------------------------------------ |
| 2026 | [Continual Alignment for SAM: Rethinking Foundation Models for Medical Image Segmentation in Continual Learning](https://openaccess.thecvf.com/content/CVPR2026F/html/Wang_Continual_Alignment_for_SAM__Rethinking_Foundation_Models_for_Medical_CVPRF_2026_paper.html) | CVPR 2026 Findings | Continual adaptation `Persistent-SI`       |
| 2026 | [SPEGC: Continual Test-Time Adaptation via Semantic-Prompt-Enhanced Graph Clustering for Medical Image Segmentation](https://openaccess.thecvf.com/content/CVPR2026/html/Du_SPEGC_Continual_Test-Time_Adaptation_via_Semantic-Prompt-Enhanced_Graph_Clustering_for_Medical_CVPR_2026_paper.html) [[Code](https://github.com/Jwei-Z/SPEGC-for-MIS)] | CVPR 2026 | Updates segmentation models on unlabeled test streams using semantic prompts and differentiable graph clustering `Persistent-SI` |
| 2026 | [Wake the Sleeping Weights: Sparsely-Activated Continual Test-Time Adaptation for Medical Image Segmentation](https://openaccess.thecvf.com/content/CVPR2026F/html/Ji_Wake_the_Sleeping_Weights_Sparsely-Activated_Continual_Test-Time_Adaptation_for_Medical_CVPRF_2026_paper.html) | CVPR Findings 2026 | Adapts near-zero weights to target-domain shifts and resets sample-specific refinements after inference `Persistent-SI` |
| 2025 | [Test-time Adaptation for Foundation Medical Segmentation Model Without Parametric Updates](https://openaccess.thecvf.com/content/ICCV2025/html/Chen_Test-time_Adaptation_for_Foundation_Medical_Segmentation_Model_Without_Parametric_Updates_ICCV_2025_paper.html)    | ICCV 2025          | Test-time latent adaptation `Inference-SI` |
| 2025 | [Progressive Test Time Energy Adaptation for Medical Image Segmentation](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_Progressive_Test_Time_Energy_Adaptation_for_Medical_Image_Segmentation_ICCV_2025_paper.html)                                         | ICCV 2025          | Progressive adaptation `Persistent-SI`     |

---

<a name="data-self-improvement"></a>

# 🗃️ Data Self-Improvement

Systems that automatically generate, critique, filter, repair, diversify, or prioritize medical training examples.

### Self-Generated & Synthetic Medical Data

| Year | Paper                                                                                                                                                                               | Venue      | Data Improvement                                             |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ------------------------------------------------------------ |
| 2026 | [Synthesizing High-Quality Visual Question Answering from Medical Documents with Generator-Verifier LMMs](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b250de41980b58d34d6aadc3f4aedd4c-Abstract-Conference.html) | ICLR 2026 | Builds MedSynVQA by generating medical visual questions and checking clinical validity, answer uniqueness, and image-text consistency `RSI-Enabler` |
| 2025 | [ReasonMed: A 370K Multi-Agent Generated Dataset for Advancing Medical Reasoning](https://aclanthology.org/2025.emnlp-main.1344/)                                                   | EMNLP 2025 | Generation → verification → error refinement `Persistent-SI` |
| 2025 | [A Modular Approach for Clinical SLMs Driven by Synthetic Data](https://aclanthology.org/2025.acl-long.950/)                                                                        | ACL 2025   | MediFlow synthetic clinical instructions `RSI-Enabler`       |
| 2025 | [MCQG-SRefine: Multiple Choice Question Generation and Evaluation with Iterative Self-Critique, Correction, and Comparison Feedback](https://aclanthology.org/2025.naacl-long.538/) | NAACL 2025 | Iterative data critique/correction `Inference-SI`            |

### Automated Annotation, Filtering & Hard Cases

| Year | Paper                                                                                                                                                                                                                                        | Venue     | Data Improvement                                     |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ---------------------------------------------------- |
| 2026 | [Source-Free Domain Adaptation for Medical Image Segmentation via LLM-Agent Collaboration](https://papers.miccai.org/miccai-2026/0975-Paper4948.html) [[Code](https://github.com/TianyuZhang-hdu/RaMA)] | MICCAI 2026 | RaMA combines multimodal semantic checks, agreement among segmentation models, and reliability-weighted pseudo-label training `Persistent-SI` |
| 2026 | [Towards Efficient Medical Reasoning with Minimal Fine-Tuning Data](https://openaccess.thecvf.com/content/CVPR2026/html/Zhuang_Towards_Efficient_Medical_Reasoning_with_Minimal_Fine-Tuning_Data_CVPR_2026_paper.html) [[Code](https://github.com/mihara-bot/DIQ)] | CVPR 2026 | Selects difficult reasoning examples with high estimated gradient influence for data-efficient fine-tuning `RSI-Enabler` |
| 2025 | [UKBOB: One Billion MRI Labeled Masks for Generalizable 3D Medical Image Segmentation](https://openaccess.thecvf.com/content/ICCV2025/html/Bourigault_UKBOB_One_Billion_MRI_Labeled_Masks_for_Generalizable_3D_Medical_ICCV_2025_paper.html) | ICCV 2025 | Automated labeling + quality filtering `RSI-Enabler` |
| 2025 | [Fleming-R1](https://arxiv.org/abs/2509.15279)                                                                                                                                                                                               | arXiv     | Adaptive hard-example mining `Persistent-SI`         |

---

<a name="memory-knowledge-self-improvement"></a>

# 🧾 Memory & Knowledge Self-Improvement

Systems that accumulate reusable clinical experiences, successful strategies, failure histories, or medical knowledge across tasks.

### Evolving Clinical Memory

| Year | Paper | Venue | Memory / Knowledge Mechanism |
| ---- | ----- | ----- | ---------------------------- |
| 2026 | [EMR: Self-Evolving Medical Multi-Agent System via Experience Mining and Reuse](https://arxiv.org/abs/2609.15161) | arXiv | Extracts diagnostic insights and warnings from prior reasoning trajectories and retains them as principles, patterns, and representative cases `Persistent-SI` |
| 2026 | [Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science](https://arxiv.org/abs/2612.24873) | arXiv | DiME: scientific experience collection → label-free methodological assessment → selective memory distillation and forgetting → reusable principle retrieval → continual biomedical agent improvement without weight updates `Persistent-SI` |
| 2026 | [A Self-Evolving Agent for Longitudinal Personal Health Management](https://arxiv.org/abs/2607.13940) [[Code](https://github.com/HC-Guo/Self-Evolving_HealthJev)] | arXiv | HealthJev distills lessons from completed encounters and uses a learned gate to select what enters longitudinal memory `Persistent-SI` |
| 2026 | [Evo-MedAgent: Beyond One-Shot Diagnosis with Agents That Remember, Reflect, and Improve](https://arxiv.org/abs/2604.14475) | arXiv | Retrospective Clinical Episodes + evolving procedural heuristics + tool-reliability memory `Persistent-SI` |
| 2026 | [TheraAgent: Multi-Agent Framework with Self-Evolving Memory and Evidence-Calibrated Reasoning for PET Theranostics](https://arxiv.org/abs/2603.13676) | arXiv | Self-Evolving Agentic Memory learns prognostic patterns from accumulated cases `Persistent-SI` |
| 2026 | [SkinGPT-X: A Self-Evolving Collaborative Multi-Agent System for Transparent and Trustworthy Dermatological Diagnosis](https://arxiv.org/abs/2603.26122) | arXiv | EvoDerma-Mem continually refines diagnostic guidance from accumulated experience `Persistent-SI` |
| 2026 | [ClinicalAgents: Multi-Agent Orchestration for Clinical Decision Making with Dual-Memory](https://arxiv.org/abs/2603.26182) | arXiv | Mutable working memory + experience memory + feedback-driven retrieval `RSI-Enabler` |
| 2025 | [EndoAgent: A Memory-Guided Reflective Agent for Intelligent Endoscopic Vision-to-Decision Reasoning](https://arxiv.org/abs/2508.07292) [[Code](https://github.com/Tyyds-ai/EndoAgent)] | arXiv | Short-term action memory + long-term experiential memory + reflection `Persistent-SI` |

### Evolving Medical Knowledge

| Year | Paper | Venue | Memory / Knowledge Mechanism |
| ---- | ----- | ----- | ---------------------------- |
| 2026 | [MedZERO: Self-Evolving Agents for Open-Ended Medical Reasoning Through Controlled Knowledge Accumulation](https://arxiv.org/abs/2610.08327) [[Code](https://github.com/IcecreamArtist/MedZERO)] | NeurIPS 2026 (accepted) | Generates frontier medical questions, investigates them with external evidence, and separates temporary findings from curated persistent knowledge `Persistent-SI` |
| 2026 | [MedKGent: A Large Language Model Agent Framework for Constructing Temporally Evolving Medical Knowledge Graph](https://www.nature.com/articles/s41746-026-03058-7) | npj Digital Medicine | Incremental temporal KG construction, confidence reinforcement, and conflict resolution `RSI-Enabler` |
| 2026 | [An Autonomous AI Agent for Knowledge and Data Cooperation in ED Clinical Decision Support](https://www.nature.com/articles/s41746-026-02869-y) | npj Digital Medicine | Dynamic clinical data + established knowledge graph → adaptive tool selection `RSI-Enabler` |
| 2026 | [MultiMed-RAG: Leveraging Multi-Source Knowledge and Agent Collaboration for Medical Tasks](https://www.nature.com/articles/s41746-026-02962-2) | npj Digital Medicine | Dynamic knowledge-source selection + evidence validation + multi-agent retrieval `RSI-Enabler` |

---

<a name="tool-skill-workflow-self-improvement"></a>

# 🛠️ Tool, Skill & Workflow Self-Improvement

Medical agents that improve tool use, clinical skills, planning strategies, workflow execution, or reusable procedural knowledge.

| Year | Paper                                                                                                                                            | Venue                | Improvement Mechanism                                           |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------- | --------------------------------------------------------------- |
| 2026 | [Evo-RAD: Navigating Rare Retinal Disease Diagnosis via Self-Evolving Agentic Retrieval](https://papers.miccai.org/miccai-2026/0360-Paper1081.html) [[Code](https://github.com/SDH-Lab/Evo-RAD)] | MICCAI 2026 | GRPO-trained graph-based retrieval policy → DELETE / INSERT / TERMINATE actions → iterative reference-set refinement → improved rare retinal disease diagnosis `Persistent-SI / Inference-SI` |
| 2026 | [MedSkill-E²: Evaluating and Evolving Skills for Medical Agents](https://arxiv.org/abs/2611.34250) | arXiv | Skill underutilization diagnosis → paired autonomous and guided execution → feedback-driven instruction refinement → transferable medical skill evolution `Persistent-SI` |
| 2026 | [Experience Makes Skillful: Enabling Generalizable Medical Agent Reasoning via Self-Evolving Skill Memory](https://arxiv.org/abs/2606.09365) | arXiv | SkeMex distills clinical trajectories into reusable skills and uses environment feedback to retrieve, promote, or remove them `Persistent-SI` |
| 2026 | [Toward Vibe Medicine: A Self-Evolving Multi-Agent Framework for Clinical Decision Support](https://doi.org/10.1016/j.metrad.2026.100223) | Meta-Radiology | VIBEMed distills feedback into memory, supports model fine-tuning, and generates and validates code for new workflow capabilities `Persistent-SI` |
| 2026 | [Evolving Medical Imaging Agents via Experience-Driven Self-Skill Discovery (MACRO)](https://arxiv.org/abs/2603.05860) | arXiv | Verified trajectories → recurring tool sequences → autonomous composite-tool synthesis → skill registration `Meta-RSI` |
| 2025 | [ReflecTool](https://aclanthology.org/2025.acl-long.663/)                                                                                        | ACL 2025             | Experience-guided tool selection + verification `Persistent-SI` |
| 2025 | [DrAgent: Empowering Large Language Models as Medical Agents for Multi-hop Medical Reasoning](https://aclanthology.org/2025.findings-emnlp.848/) | EMNLP Findings       | Clinical tools + recursive curriculum learning `Persistent-SI`  |

---

<a name="evaluator-verifier-feedback-improvement"></a>

# ✅ Evaluator, Verifier & Feedback Improvement

Evaluators and feedback systems are critical because recursive improvement is only useful when the system can reliably distinguish **better from worse**.

### Medical Verifiers

| Year | Paper                                                                                                                                              | Venue        | Mechanism                                                |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | -------------------------------------------------------- |
| 2026 | [Agentic Reward Modeling for Medical Reasoning](https://aclanthology.org/2026.findings-emnlp.766/) | EMNLP Findings 2026 | Med-TIV trains a tool-using reward model to retrieve medical evidence iteratively and verify reasoning traces `Persistent-SI` |
| 2026 | [MedS³: Towards Medical Slow Thinking with Self-Evolved Soft Dual-sided Process Supervision](https://ojs.aaai.org/index.php/AAAI/article/view/40395) [[Code](https://github.com/pixas/MedSSS)] | AAAI 2026 | Uses search-generated medical reasoning traces to train a policy and a process reward model for scoring candidate answers `Persistent-SI` |
| 2026 | [Route, Retrieve, Reflect, Repair: Self-Improving Agentic Framework for Visual Detection and Linguistic Reasoning in Medical Imaging](https://arxiv.org/abs/2601.08192) [[Code](https://github.com/faiyazabdullah/MultimodalMedAgent)] | arXiv | Router → Retriever → Reflector → Repairer + exemplar-memory accumulation `Inference-SI / Persistent-SI` |
| 2026 | [AutoMedBench: Towards Medical AutoResearch with Agentic AI Models](https://arxiv.org/abs/2606.01961) [[Code](https://github.com/AutoMedBench/AutoMedBench)] | arXiv | Stage-level Plan/Setup/Validate/Inference/Submit rubrics expose where agent workflows fail `RSI-Enabler` |
| 2026 | [Detecting Clinical Discrepancies in Health Coaching Agents: A Dual-Stream Memory and Reconciliation Architecture](https://proceedings.mlr.press/v340/pugh26a.html) | MLHC 2026 | EHR-vs-patient-memory reconciliation + discrepancy severity detection `Safety / RSI-Enabler` |
| 2025 | [Towards Medical Complex Reasoning with LLMs through Medical Verifiable Problems](https://aclanthology.org/2025.findings-acl.751/)                 | ACL Findings | Medical verifier + verifier-guided RL `RSI-Enabler`      |

### Generator–Evaluator–Reflector Loops

| Year | Paper                                                                                                                                | Venue        | Mechanism                                                      |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------ | -------------------------------------------------------------- |
| 2025 | [FRAME: Feedback-Refined Agent Methodology for Enhancing Medical Research Insights](https://aclanthology.org/2025.findings-acl.400/) | ACL Findings | Generator → evaluator → reflector feedback loop `Inference-SI` |
| 2025 | [MCQG-SRefine](https://aclanthology.org/2025.naacl-long.538/)                                                                        | NAACL 2025   | Self-critique → correction → evaluation `Inference-SI`         |

---

<a name="environment-driven-self-improvement"></a>

# 🌍 Environment-Driven Self-Improvement

Systems that learn through interaction with executable clinical, biomedical, EHR, FHIR, simulation, or research environments.

| Year | Paper / Environment                                                                                                         | Venue                | Role                                                                |
| ---- | --------------------------------------------------------------------------------------------------------------------------- | -------------------- | ------------------------------------------------------------------- |
| 2026 | [ResidencyRL: Reinforcement Learning in Simulated Clinical Environments](https://arxiv.org/abs/2608.07418) | arXiv | Trains a clinical policy in multi-turn simulations using rewards for diagnosis, management, communication, documentation, and safety `Persistent-SI` |
| 2026 | [Towards Autonomous Medical Artificial Intelligence Agents](https://www.nature.com/articles/s41586-026-10675-5) | Nature | Evaluates MIRA in a sandboxed EHR environment for history taking, test ordering and interpretation, and sequential clinical decisions `RSI-Enabler` |
| 2026 | [HealthAgentBench: A Unified Benchmark Suite of Realistic Agentic Healthcare Environments for Challenging Frontier AI Agents](https://arxiv.org/abs/2606.31179) [[Code](https://github.com/microsoft/HealthAgentBench)] | arXiv / Microsoft Research | 54 executable healthcare tasks across 7 environments with task-specific verifiers `RSI-Enabler` |
| 2026 | [AgentClinic: A Multimodal Benchmark for Tool-Using Clinical AI Agents](https://www.nature.com/articles/s41746-026-02674-7) | npj Digital Medicine | Sequential multimodal clinical environment `RSI-Enabler`            |
| 2025 | [MedAgentGym](https://arxiv.org/abs/2506.04405)                                                                             | arXiv                | Executable environment + scalable trajectories + RL `Persistent-SI` |
| 2025 | [MedAgentBench: A Realistic Virtual EHR Environment to Benchmark Medical LLM Agents](https://arxiv.org/abs/2501.14654)      | arXiv                | FHIR-compliant EHR environment `RSI-Enabler`                        |
| 2025 | [MedAgentSim: Self-Evolving Multi-Agent Simulations for Realistic Clinical Interactions](https://papers.miccai.org/miccai-2025/0537-Paper2575.html) | MICCAI 2025 | Doctor–patient–measurement simulation + experience retrieval + iterative diagnostic improvement `Persistent-SI` |

---

<a name="recursive-meta-improvement"></a>

# 🔁 Recursive Meta-Improvement

The highest level of Medical-RSI. Instead of only improving answers or model weights, the system improves **how it learns, plans, evaluates, selects tools, constructs curricula, or modifies its own improvement strategy**.

```text
Experience_t
     ↓
Failure / Success Analysis
     ↓
Evaluator / Verifier
     ↓
Improvement Strategy
     ↓
┌────────────────────────────────┐
│ Model / Data / Memory / Tools  │
│ Workflow / Planner / Evaluator │
└────────────────────────────────┘
     ↓
Improved System_(t+1)
     ↓
Meta-Evaluation
     ↓
Improved Improvement Strategy_(t+1)
     ↺
```

| Year | Paper | Venue | Meta-Improvement Role |
| ---- | ----- | ----- | --------------------- |
| 2026 | [MedicalRSI: Medical Recursive Self-Improving Agents via Clinical Model-Harness Co-Evolution](https://arxiv.org/abs/2611.26806) [[Code](https://github.com/REAL-Lab-NU/MedicalRSI)] | arXiv | Clinical execution failures → failure-grounded harness generation → counterfactual gain rewards → joint Solver–Improver GRPO optimization → recursive model–harness co-evolution `Meta-RSI` |
| 2026 | [RSI-ICD: Recursive Self-Improvement of Multi-Agent Workflows for Clinical Coding](https://arxiv.org/abs/2612.21618) | arXiv | Clinical evidence-based error adjudication → teacher-driven prompt and program revision → paired parent–successor verification → reusable revision experience → validation-selected workflow evolution with frozen model weights `Meta-RSI` |
| 2026 | [AutoCon: A Multi-Agent System for Autonomous Clinical Model Post-Training](https://arxiv.org/abs/2612.02354) | arXiv | Researcher-driven experiment proposal → budget-aware admission → autonomous post-training execution → outcome diagnosis → feedback-guided refinement of training methods, rewards and hyperparameters `Meta-RSI / RSI-Enabler` |
| 2026 | [Can Its Own Misses Teach an MLLM to Find Small Brain Metastases?](https://arxiv.org/abs/2611.33836) | arXiv | LANTERN: lesion-level failure attribution → LLM-guided multi-level pipeline modification → fixed-rule validation and acceptance → recursive medical imaging model improvement `Meta-RSI` |
| 2026 | [CoTaP: Co-Evolving Tools and Policy for Medical VLM Agents](https://arxiv.org/abs/2612.09415) | arXiv | Failure-driven joint optimization → autonomous tool generation, rewriting and deletion → guided pilot rollouts → reinforcement learning → recursive tool–policy co-evolution `Meta-RSI` |
| 2026 | [Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem](https://arxiv.org/abs/2612.02356) [[Code](https://github.com/uni-medical/Sage-Med-Harness)] | arXiv | Component-graph-guided harness assembly → independent execution evaluation → targeted harness refinement and component synthesis → verified ecosystem consolidation → improved future agent construction `Meta-RSI` |
| 2026 | [RSIMed: Scaling Medical Foundation Models beyond Limited Clinical Data via Retrieval-Grounded Self-Evolution](https://arxiv.org/abs/2611.18646) | arXiv | Retrieval-grounded question generation → evidence-based validation → solver-feedback-driven curriculum adaptation → reinforcement learning → improved diagnostic solver `Meta-RSI` |
| 2026 | [MedRSI: Recursive Self-Improvement for Medical Agents via Clinically Aligned Self-Evolution](https://arxiv.org/abs/2609.24838) [[Code](https://github.com/ImprintLab/MedRSI)] | arXiv | Diagnostic failure → clinical-cost prioritization → capability invention → validation → conservative registration → persistent capability expansion `Meta-RSI` |
| 2026 | [BaT: Towards Self-Evolving Medical Research Agent with Stage Rubrics](https://arxiv.org/abs/2608.16211) [[Code](https://github.com/AutoMedBench/Benchmark-as-Teacher)] | arXiv | Benchmark failure → stage curriculum selection → rubric-verified GRPO → checkpoint update → re-evaluation `Meta-RSI` |
| 2026 | [HealthFlow: Automating Electronic Health Record Analysis via a Strategically Self-Evolving Multi-Agent Framework](https://www.nature.com/articles/s41746-026-03097-0) | npj Digital Medicine | Success/failure experience → strategic knowledge → improved future planning `Meta-RSI` |
| 2026 | [Evolving Medical Imaging Agents via Experience-Driven Self-Skill Discovery (MACRO)](https://arxiv.org/abs/2603.05860) | arXiv | Experience → skill discovery → composite-tool synthesis → tool registration → learned reuse `Meta-RSI` |
| 2026 | [Empowering AI Data Scientists Using a Multi-Agent LLM Framework with Self-Evolving Capabilities for Autonomous, Tool-Aware Biomedical Data Analyses](https://www.nature.com/articles/s41551-026-01634-6) | Nature Biomedical Engineering | Interactive exploration → workflow/tool learning → memory accumulation → improved future biomedical analysis `Meta-RSI` |
| 2025 | [STELLA: Self-Evolving LLM Agent for Biomedical Research](https://arxiv.org/abs/2507.02004) [[Code](https://github.com/zaixizhang/STELLA)] | arXiv / bioRxiv | Experience → reasoning-template evolution + autonomous tool creation → expanded future capability `Meta-RSI` |

---

<a name="safety-reliability-governance"></a>

# 🛡️ Safety, Reliability & Governance

Self-improving medical AI must ensure that improvement does not introduce new clinical risks, amplify hallucinations, propagate erroneous experience, or degrade previously acquired capabilities. Medical-RSI therefore requires **continuous safety evaluation, grounding verification, failure detection, uncertainty-aware behavior, no-regression mechanisms, and governed model updates**.

### Hallucination, Grounding & Clinical Error Detection

| Year | Paper / Resource                                                                                                                                                 | Venue             | Safety / Reliability Role                                                                             |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- | ----------------------------------------------------------------------------------------------------- |
| 2026 | [Addressing Benchmarking Gaps in Large Language Models for Health and Medicine with Dynamic Red-Teaming](https://www.nature.com/articles/s44360-026-00152-8) | Nature Health | Generates adaptive medical stress tests across robustness, privacy, fairness, and hallucination `RSI-Enabler` |
| 2025 | [MedHallu: A Comprehensive Benchmark for Detecting Medical Hallucinations in Large Language Models](https://aclanthology.org/2025.emnlp-main.143/)               | EMNLP 2025        | Controlled medical hallucination detection with 10K QA pairs `RSI-Enabler`                            |
| 2025 | [Localizing Before Answering: A Benchmark for Grounded Medical Visual Question Answering](https://www.ijcai.org/proceedings/2025/853)                            | IJCAI 2025        | HEAL-MedVQA evaluates visual grounding and hallucination robustness using 67K VQA pairs `RSI-Enabler` |
| 2025 | [MEDEC: A Benchmark for Medical Error Detection and Correction in Clinical Notes](https://aclanthology.org/2025.findings-acl.1159/)                              | ACL Findings 2025 | Medical error detection and correction across major clinical error categories `RSI-Enabler`           |

### Robustness, Forgetting & Safe Updating

| Year | Paper                                                                                                                                                                                                                                                                   | Venue                | Safety / Reliability Role                                                                    |
| ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | -------------------------------------------------------------------------------------------- |
| 2026 | [Benchmarking Large Language Model-Based Agent Systems for Clinical Decision Tasks](https://www.nature.com/articles/s41746-026-02443-6)                                                                                                                                 | npj Digital Medicine | Evaluates clinical-agent reliability, tool use, hallucinations, and safeguards `RSI-Enabler` |
| 2026 | [MedForge-RSI: Medical Deepfake Detection via Recursive Self-Improvement](https://arxiv.org/abs/2609.36549) | arXiv | Verified detection errors → structured experience accumulation → autonomous image-analysis tool generation and repair → replay and independent acceptance testing → safe deployment-time adaptation with frozen model weights `Persistent-SI / Safety` |

### Governance & Lifecycle Control

| Year | Guideline / Paper                                                                                                                                                    | Venue   | Governance Role                                                                                                          |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------ |
| 2025 | [FUTURE-AI: International Consensus Guideline for Trustworthy and Deployable Artificial Intelligence in Healthcare](https://www.bmj.com/content/388/bmj-2024-081554) | The BMJ | Lifecycle governance across fairness, universality, traceability, usability, robustness, and explainability `Governance` |

---

<a name="datasets"></a>

# 🗂️ Datasets

Medical-RSI requires more than static medical QA datasets. Particularly relevant resources provide **reasoning trajectories, generated-and-refined examples, verifiable feedback, failure annotations, executable environments, persistent interactions, or longitudinal evaluation**.

### Training & Self-Improvement Datasets

| Year    | Dataset                                                             | Scale                                                                          | Medical-RSI Role                                                                                           | Associated Work                                                       |
| ------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| 2025    | [ReasonMed](https://aclanthology.org/2025.emnlp-main.1344/)         | 370K curated reasoning examples distilled from 1.75M generated reasoning paths | Multi-agent generation → verification → error refinement `Persistent-SI`                                   | [ReasonMed](https://aclanthology.org/2025.emnlp-main.1344/)           |
| 2025/26 | [MedAgentGym](https://arxiv.org/abs/2506.04405)                     | 72,413 executable tasks across 129 categories                                  | Interactive feedback, trajectory generation, SFT, and continued RL `Persistent-SI`                         | [MedAgentGym](https://arxiv.org/abs/2506.04405)                       |
| 2026    | [U-MRG-14K](https://ojs.aaai.org/index.php/AAAI/article/view/38141) | 14K multimodal reasoning-grounding samples                                     | Clinical reasoning traces + pixel-level masks + verifiable grounding rewards `Persistent-SI / RSI-Enabler` | [MedReasoner](https://ojs.aaai.org/index.php/AAAI/article/view/38141) |

### Safety, Hallucination & Verification Datasets

| Year | Dataset                                                   | Scale                   | Medical-RSI Role                                                                             | Associated Work                                                           |
| ---- | --------------------------------------------------------- | ----------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| 2026 | [ClinHallu](https://arxiv.org/abs/2606.14697) | 7,031 validated instances | Localizes hallucinations to visual recognition, knowledge recall, or reasoning integration and tests stage-level corrections `RSI-Enabler` | [ClinHallu: A Benchmark for Diagnosing Stage-Wise Hallucinations in Medical MLLM Reasoning](https://arxiv.org/abs/2606.14697) |
| 2025 | [MedHallu](https://aclanthology.org/2025.emnlp-main.143/) | 10,000 medical QA pairs | Controlled hallucination detection and evaluator development `RSI-Enabler`                   | [MedHallu](https://aclanthology.org/2025.emnlp-main.143/)                 |
| 2025 | [HEAL-MedVQA](https://www.ijcai.org/proceedings/2025/853) | 67K VQA pairs           | Physician-annotated pathological-region grounding and hallucination evaluation `RSI-Enabler` | [Localizing Before Answering](https://www.ijcai.org/proceedings/2025/853) |
| 2025 | [MEDEC](https://aclanthology.org/2025.findings-acl.1159/) | 3,848 clinical texts    | Medical error detection and correction across five clinical error categories `RSI-Enabler`   | [MEDEC](https://aclanthology.org/2025.findings-acl.1159/)                 |

### Interactive Environments & Agent Benchmarks

| Year    | Dataset / Environment                                              | Scale / Coverage                                                                        | Medical-RSI Role                                                                                             |
| ------- | ------------------------------------------------------------------ | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| 2026 | [MMedAgentBench](https://aclanthology.org/2026.emnlp-main.469/) | Over 150 de-identified clinical cases and 500+ clinical stages | Evaluates diagnostic accuracy, examination planning, and resource efficiency as clinical information is progressively disclosed `RSI-Enabler` |
| 2026 | [PatientAgentBench](https://arxiv.org/abs/2607.25485) [[Code](https://github.com/amazon-science/PatientAgentBench)] | 1,200 simulated patient-facing scenarios | Evaluates tool use, clinical safety, triage, and task completion in patient conversations `RSI-Enabler` |
| 2026    | [EHRFlowBench](https://www.nature.com/articles/s41746-026-03097-0) | 100 expert-curated EHR analysis tasks across 10 categories                              | Planning, execution, verification, recovery, and governed reuse of prior experience `Meta-RSI / RSI-Enabler` |
| 2026    | [AgentClinic](https://www.nature.com/articles/s41746-026-02674-7)  | Multimodal simulated clinical interactions across 9 specialties and 7 languages         | Sequential clinical reasoning, multimodal evidence collection, and tool-use evaluation `RSI-Enabler`         |
| 2025    | [MedAgentBench](https://doi.org/10.1056/AIdbp2500144)              | 300 physician-written EHR tasks; 100 patient profiles with more than 700K data elements | FHIR-based interactive EHR environment for medical-agent evaluation `RSI-Enabler`                            |
| 2025/26 | [MedAgentGym](https://arxiv.org/abs/2506.04405)                    | 72,413 executable medical and biomedical tasks                                          | Environment feedback + verifiable outcomes + scalable training trajectories `Persistent-SI`                  |

---
