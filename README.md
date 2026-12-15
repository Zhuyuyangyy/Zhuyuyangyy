<div align="center">
  <img src="./assets/cover.png" width="100%" alt="Zhuyuyangyy | Research-minded. Thoughtfully built." />
</div>

<p align="center">
  <a href="#selected-work">Selected work</a> &nbsp; / &nbsp;
  <a href="#research-note">Research note</a> &nbsp; / &nbsp;
  <a href="#collaboration">Collaboration</a> &nbsp; / &nbsp;
  <a href="https://github.com/Zhuyuyangyy?tab=repositories">All repositories</a>
</p>

### About

I'm a **Data Science and Big Data Technology undergraduate** (Class of 2028) building **AI Agent and LLM applications** with a research-first mindset.

My current focus is the engineering layer around agents: **orchestration, tool calling, runtime governance, evaluation, tracing, and failure recovery**. I enjoy taking an idea from experiment to a system others can inspect, reproduce, and use.

`AI Agent engineering` &nbsp; / &nbsp; `LLM applications` &nbsp; / &nbsp; `Research & evaluation`

> Currently open to winter-break internships in AI Agent development, AI application development, and Python backend engineering.

---

### Selected work

**01 &nbsp; / &nbsp; [EduMind 智学星枢](https://github.com/Zhuyuyangyy/EduMind)** &nbsp; <sub>AGENT APPLICATION / EDUCATION</sub>

A personalized learning platform led by me, connecting learner profiles, retrieval-supported tutoring, learning-path planning, and assessment into a traceable multi-agent workflow. A Node.js orchestrator coordinates seven role-based modules with unified JSON outputs, `requestId` tracing, hybrid retrieval, retries, and rule-based fallbacks.

**National Second Prize, 15th China Software Cup.**

<sub>Node.js &nbsp; / &nbsp; TypeScript &nbsp; / &nbsp; Vue 3 &nbsp; / &nbsp; LLM API &nbsp; / &nbsp; Agent orchestration</sub>

**02 &nbsp; / &nbsp; AgentShield V3** &nbsp; <sub>AGENT SAFETY / TOOL GOVERNANCE</sub>

A pre-execution governance layer for agent tool calls. It parses parameter sources and context trust levels, then applies **allow / human-review / block** decisions before execution, with behavior-graph risk propagation, traceable audit records, and log replay.

Offline regression: **922 passed / 2 skipped**. The repository is currently private; I'm happy to walk through the design and evaluation in conversation.

<sub>Python &nbsp; / &nbsp; FastAPI &nbsp; / &nbsp; pytest &nbsp; / &nbsp; Tool calling &nbsp; / &nbsp; Trace audit</sub>

**03 &nbsp; / &nbsp; [PhytoSkill-Spark](https://github.com/Zhuyuyangyy/PhytoSkill-Spark)** &nbsp; <sub>AGENT SKILLS / RUNTIME GOVERNANCE</sub>

Composable Agent Skills for medicinal-plant analysis, with a SkillSpec compile gate, Ed25519 signature verification, and runtime governance for permissions, budgets, and trace auditing.

Offline test suite: **558 pytest tests passed**.

<sub>Python &nbsp; / &nbsp; Agent Skills &nbsp; / &nbsp; Runtime design &nbsp; / &nbsp; Testing</sub>

**04 &nbsp; / &nbsp; [TCM-SD42](https://github.com/Zhuyuyangyy/TCM-SD42-Public-Reproducibility)** &nbsp; <sub>RESEARCH / MEDICAL NLP</sub>

A controlled comparison of four language models for syndrome differentiation, with reproducibility materials, statistical analysis, data-leakage auditing, and documented limitations. The experiment uses a **fixed 42-class task derived from TCM-SD**. First-author manuscript in preparation for submission.

<sub>Python &nbsp; / &nbsp; PyTorch &nbsp; / &nbsp; Transformers &nbsp; / &nbsp; Evaluation</sub>

**05 &nbsp; / &nbsp; [Qwen2609-Evaluation](https://github.com/Zhuyuyangyy/Qwen2609-Evaluation)** &nbsp; <sub>TOOLING / REPRODUCIBILITY</sub>

Read-only benchmark result aggregation. Preserves the grader's verdicts and refuses to publish a formal rate for partial runs.

<sub>Python &nbsp; / &nbsp; Evaluation tooling &nbsp; / &nbsp; Result provenance</sub>

**06 &nbsp; / &nbsp; [Zhiguang-Planting](https://github.com/Zhuyuyangyy/Zhiguang-Planting)** &nbsp; <sub>PRODUCT / 3D WEB</sub>

A dental education prototype bringing together spatial visualization, question-answering, and a Spring Boot service layer.

<sub>Vue 3 &nbsp; / &nbsp; Three.js &nbsp; / &nbsp; Spring Boot</sub>

---

### Research note

In the **TCM-SD42 controlled comparison**, the domain-specific encoder ZY-BERT achieved **75.77% accuracy** and **66.51% macro-F1** on the clean held-out split (**N = 4,218**). These results describe the study's historical, fixed **TCM-SD-derived 42-class task**, *not* the official normalized 148-class TCM-SD benchmark.

[Methods, statistical tests, and reproducibility materials &rarr;](https://github.com/Zhuyuyangyy/TCM-SD42-Public-Reproducibility)

### Collaboration

I also contribute to shared codebases. A few merged PRs in the collaborator-owned public repository [`tangjue3/v4`](https://github.com/tangjue3/v4):

[Frontend and backend APIs &middot; #1](https://github.com/tangjue3/v4/pull/1) &nbsp; / &nbsp; [Homepage redesign &middot; #7](https://github.com/tangjue3/v4/pull/7) &nbsp; / &nbsp; [Local deployment, MySQL, RAG &middot; #11](https://github.com/tangjue3/v4/pull/11)

### Working toolkit

**Agents & LLM apps:** Tool calling / workflow orchestration / structured output / hybrid retrieval / evaluation  
**Backend & systems:** Python / FastAPI / Node.js / TypeScript / REST API / MySQL / SQLite / Docker / Linux  
**Research:** PyTorch / Transformers / statistical testing / reproducibility  
**Products:** Vue 3 / React / Spring Boot / Three.js

---

<p align="center">
  <sub>Build carefully. Measure honestly. Keep learning.</sub>
  <br />
  <a href="https://github.com/Zhuyuyangyy?tab=repositories">Explore the work &rarr;</a>
</p>
