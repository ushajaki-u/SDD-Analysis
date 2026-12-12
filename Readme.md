# Spec-Driven Development (SDD): A Practical Evaluation & Comparative Study

> **Study Proposal & Research Outline:** This repository documents the scope, comparative framework, initial literature review observations, and open architectural gaps of Spec-Driven Development (SDD), to be validated through hands-on experiments (**Example 1** and **Example 2**).

## 1. What is Spec-Driven Development (SDD)?

**Spec-Driven Development (SDD)** is an AI-native software engineering methodology in which a structured, version-controlled **specification** is authored, reviewed, and approved before any implementation code is written.

In the era of AI coding agents, SDD acts as the **operational contract and single source of truth** between human stakeholders and AI models. Rather than relying on ad-hoc "vibe coding"—where developers prompt an LLM iteratively and lose architectural context across sessions—SDD enforces a repeatable, auditable pipeline:

```text
Constitution (Project Rules) ──▶️ Specify (Requirements & Acceptance Criteria) ──▶️ Plan (Architecture & Stack) ──▶️ Tasks (Atomic Units) ──▶️ Implement & Verify
```

---

## 2. Why Do We Need SDD? (Vibe Coding Limits, AI-SDLC & Role Evolution)

When AI agents can generate thousands of lines of code in minutes, **writing code is no longer the bottleneck—clarity, architectural alignment, bidirectional traceability, and maintainability are**. Without a formal specification upfront, AI agents hallucinate edge cases, violate system boundaries, and write tests that validate their own flawed assumptions rather than true business intent.

### A. Why Ad-Hoc "Vibe Coding" Breaks Down at Enterprise Scale

While conversational "vibe coding" works well for throwaway prototypes and solo scripts, it fails under enterprise engineering constraints:

| Enterprise Dimension | Ad-Hoc "Vibe Coding" | Spec-Driven Development (SDD) |
| :--- | :--- | :--- |
| **Context & Memory** | Relies on ephemeral chat history; architectural intent degrades as context windows fill or reset. | Version-controlled specs (`constitution.md`, `spec.md`) preserve permanent, machine-readable truth in Git. |
| **Code Quality & Maintainability** | Produces verbose, tightly coupled patches optimized for immediate output rather than modular architecture. | Enforces architectural guardrails, stack rules, and modularity upfront before code is generated. |
| **Verification & Testing** | Agents write tests after the fact that merely confirm their own assumptions and blind spots. | Locked acceptance criteria serve as an objective oracle to drive independent verification. |
| **Team & Audit Governance** | Unreproducible prompt threads offer zero audit trail for compliance, security reviews, or multi-engineer handoffs. | Explicit specs, plans, and atomic task breakdowns create reviewable human gates at every stage. |

### B. Traditional SDLC vs. AI-Driven SDLC (With SDD)

| Lifecycle Phase | Traditional SDLC | AI-Driven SDLC (With SDD) |
| :--- | :--- | :--- |
| **1. Requirements & Discovery** | Static PRDs/BRDs written in documents disconnected from the codebase; prone to ambiguity during handoffs. | Living, version-controlled Markdown specs (`spec.md`, `constitution.md`) stored directly in Git as machine-readable truth. |
| **2. System Design & Architecture** | Architecture diagrams and tech specs created manually; often fall out of sync once coding starts. | AI translates approved functional specs into technical design plans (`plan.md`), API contracts, and dependency maps before coding. |
| **3. Implementation & Coding** | Developers manually write boilerplate and business logic line-by-line over sprints. | Specs decompose into atomic tasks (`tasks.md`) executed by human-supervised AI coding agents against strict architectural guardrails. |
| **4. Testing & Quality Assurance** | QA writes test plans late in the cycle; unit tests and acceptance criteria frequently lag behind code. | Acceptance criteria in the spec directly drive automated unit, integration, UAT, and performance test generation. |
| **5. Maintenance, Traceability & Defect Resolution** | Enterprise ALM tools (e.g., DOORS, Jama) enforce multi-year requirement-to-test traceability, though manual maintenance is heavy. | **Open Research Gap:** Lacks automated bidirectional traceability (Req ↔️ Code ↔️ Test) and clear workflows for post-release hotfixes. |

### C. How Roles Evolve Across the Lifecycle Under SDD

SDD shifts every role from **manual artifact creation and late-stage firefighting** to **upfront intent definition, review gates, and verification**:

* **Product Manager (PM):** Co-authors the project **Constitution** and feature **Specifications**—locking in user outcomes, non-negotiable business rules, and scope boundaries before any code is generated.
* **Business Analyst (BA):** Translates complex domain rules, edge cases, and compliance requirements into structured, unambiguous acceptance criteria (`Given/When/Then`) that AI agents can parse deterministically.
* **Software Architect / Tech Lead:** Defines technical guardrails (stack, security, modularity, maintainability standards) in the constitution and reviews AI-generated technical plans (`plan.md`) before execution.
* **Developer:** Transitions from typing boilerplate to **agent orchestration, code review, and maintainability enforcement**—guiding AI agents, debugging complex issues, and keeping generated code clean and modular.
* **QA / Test Engineer:** Engages upfront during spec authoring; uses the locked specification as an objective oracle to validate AI-generated unit/integration tests and prevent self-fulfilling test suites.
* **User Acceptance Testing (UAT / SMEs):** Validates behavior directly against agreed-upon business scenarios in the spec, eliminating ambiguity over what "done" means.
* **Performance & Reliability Engineer:** Embeds non-functional requirements (latency SLAs, throughput, load thresholds) into the upfront spec so performance benchmarks are verified continuously.

### A. Traditional SDLC vs. AI-Driven SDLC (With SDD)

| Lifecycle Phase | Traditional SDLC | AI-Driven SDLC (With SDD) |
| :--- | :--- | :--- |
| **1. Requirements & Discovery** | Static PRDs/BRDs written in documents disconnected from the codebase; prone to ambiguity during handoffs. | Living, version-controlled Markdown specs (`spec.md`, `constitution.md`) stored directly in Git as machine-readable truth. |
| **2. System Design & Architecture** | Architecture diagrams and tech specs created manually; often fall out of sync once coding starts. | AI translates approved functional specs into technical design plans (`plan.md`), API contracts, and dependency maps before coding. |
| **3. Implementation & Coding** | Developers manually write boilerplate and business logic line-by-line over sprints. | Specs decompose into atomic tasks (`tasks.md`) executed by human-supervised AI coding agents against strict architectural guardrails. |
| **4. Testing & Quality Assurance** | QA writes test plans late in the cycle; unit tests and acceptance criteria frequently lag behind code. | Acceptance criteria in the spec directly drive automated unit, integration, UAT, and performance test generation. |
| **5. Maintenance, Traceability & Defect Resolution** | Enterprise ALM tools (e.g., DOORS, Jama) enforce multi-year requirement-to-test traceability, though manual maintenance is heavy. | **Open Research Gap:** Lacks automated bidirectional traceability (Req ↔️ Code ↔️ Test) and clear workflows for post-release hotfixes. |

### B. How Roles Evolve Across the Lifecycle Under SDD

SDD shifts every role from **manual artifact creation and late-stage firefighting** to **upfront intent definition, review gates, and verification**:

* **Product Manager (PM):** Co-authors the project **Constitution** and feature **Specifications**—locking in user outcomes, non-negotiable business rules, and scope boundaries before any code is generated.
* **Business Analyst (BA):** Translates complex domain rules, edge cases, and compliance requirements into structured, unambiguous acceptance criteria (`Given/When/Then`) that AI agents can parse deterministically.
* **Software Architect / Tech Lead:** Defines technical guardrails (stack, security, modularity, maintainability standards) in the constitution and reviews AI-generated technical plans (`plan.md`) before execution.
* **Developer:** Transitions from typing boilerplate to **agent orchestration, code review, and maintainability enforcement**—guiding AI agents, debugging complex issues, and keeping generated code clean and modular.
* **QA / Test Engineer:** Engages upfront during spec authoring; uses the locked specification as an objective oracle to validate AI-generated unit/integration tests and prevent self-fulfilling test suites.
* **User Acceptance Testing (UAT / SMEs):** Validates behavior directly against agreed-upon business scenarios in the spec, eliminating ambiguity over what "done" means.
* **Performance & Reliability Engineer:** Embeds non-functional requirements (latency SLAs, throughput, load thresholds) into the upfront spec so performance benchmarks are verified continuously.

---

## 3. SDD Methodologies & Frameworks in Scope

> *Current Study Status (Initial Literature Review Phase):*  
> To ensure deep, reproducible hands-on evaluation within a focused one-month study window, this benchmark prioritizes the top three foundational open-source SDD archetypes (**BMAD Method**, **OpenSpec**, and **GitHub Spec Kit**). Hands-on implementation status for **Example 1** and **Example 2** is marked *TBD* and will be updated as builds are completed.

| Methodology / Tool | Primary Archetype | License & Open-Source Status | Example 1 | Example 2 |
| :--- | :--- | :--- | :---: | :---: |
| **[BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD)** | Enterprise Agile Multi-Agent Framework | **Open Source** (MIT / Free) | TBD | TBD |
| **[OpenSpec](https://github.com/Fission-AI/OpenSpec)** | Brownfield Delta-Spec Framework | **Open Source** (MIT / Free) | TBD | TBD |
| **[GitHub Spec Kit](https://github.com/github/spec-kit)** | Official CLI Spec-to-Task Toolkit | **Open Source** (MIT / Free) | TBD | TBD |

> **Scope Note — Broader Ecosystem (Future Exploration)**  
> To establish a rigorous, apples-to-apples baseline within our current study window, hands-on benchmarking is intentionally scoped to the three core open-source archetypes above. Additional specialized tools are tracked below for future iterations (with more to be added as discovered):
> * **[Superpowers](https://github.com/obra/superpowers):** Agentic skills and subagent TDD workflows
> * **[AWS Kiro](https://kiro.dev/):** Proprietary spec-native IDE
> * **[Spec Kitty](https://github.com/Priivacy-ai/spec-kitty):** Parallel Git worktree orchestration
> * **[GSD / Open GSD](https://github.com/open-gsd/gsd-core):** Low-ceremony, context-engineered SDD
> * *Additional emerging SDD tools to be added as they are evaluated.*

---

## 4. Measurement Criteria & Evaluation Protocol *(Work in Progress — TBD)*

> **Current Study Status (WIP):** Designing a fair, lightweight, and non-biased measurement protocol for Spec-Driven Development is an active part of this research. Rather than locking into rigid metrics prematurely, the evaluation criteria and decision matrices below are structured as working drafts to be reviewed with my advisor and finalized during hands-on execution of **Example 1** and **Example 2**.

---

### 4.1 Experimental Run Telemetry *(Candidate Metrics — TBD)*

In Spec-Driven Development, a major risk is **author and agent tunnel vision**: if the same human or AI context writes the specification, generates the code, and authors the tests, the test suite simply validates the builder's own blind spots.

To enforce independent verification across **Example 1** and **Example 2** without heavy overhead, every framework run is evaluated against a **pre-locked, hidden Golden Test Suite** (written once upfront before any framework runs). Exact thresholds and composite formulas are **TBD**, with the following candidate metrics under evaluation:

| Candidate Metric | Working Definition / Formula *(Draft)* | Purpose / What It Measures | Status |
| :--- | :--- | :--- | :---: |
| **Token Cost** | `Total Tokens (Input + Output)` and `USD ($)` *(Spec + Code)* | Measures framework ceremony overhead and viability for $0 local open-weight LLMs. | Candidate |
| **Time Taken** | `Total Elapsed Time (Minutes)` *(Spec to Build)* | Measures end-to-end delivery speed before external QA verification. | Candidate |
| **Independent Defect Rate** | `Failed Golden Tests ÷ Total Golden Test Cases` | Measures true functional accuracy against blind, out-of-context tests to prevent confirmation bias. | Candidate |
| **Traceability Coverage (TR)** | `Linked Requirements (Spec ↔ Code ↔ Test) ÷ Total Spec Requirements` | Measures end-to-end auditability and impact-analysis readiness *(addressing Gap 1)*. | TBD |
| **Defect Density** | `Confirmed Defects ÷ KLOC (Thousand Lines of Code)` | Normalizes defect counts by codebase size so larger features are compared fairly. | TBD |
| **Human Rework Loops** | `Count of manual prompt corrections or spec patches needed` | Measures developer friction, spec clarity, and practical agent autonomy. | TBD |

> **Note:** Raw defect counts, total lines of code (LOC), and framework-generated test pass rates are also logged alongside the blind Golden Test results to contrast "self-graded" AI tests against independent verification.

---

### 4.2 Scenario-Based Decision Matrix *(Preliminary — Grades TBD)*

> *Note:* Initial fit recommendations are based on architectural review. Formal numeric grades (**0–4 scale**, aligned with Section 4.3) across **Student Accessibility**, **Enterprise Governance**, and **Local LLM ($0 Cost) Viability** will be scored after completing **Example 1** and **Example 2**.

| Scenario / Primary Goal | Recommended Tool | Why It Fits *(Initial Hypothesis)* | Student Accessibility Grade | Enterprise Governance Grade | Local LLM ($0) Viability Grade | Overall Grade |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **Full Enterprise Multi-Role Governance** *(Greenfield)* | **BMAD Method** | Separates PM, Architect, Scrum, Dev, and QA artifacts cleanly (single-operator simulation today). | TBD | TBD | TBD | TBD |
| **Updating Existing / Brownfield Codebases** | **OpenSpec** | Lightweight `ADDED` / `MODIFIED` / `REMOVED` delta specs avoid rewriting entire system docs. | TBD | TBD | TBD | TBD |
| **Standardized Git-Native Greenfield Workflow** | **GitHub Spec Kit** | Clean Constitution → Spec → Plan → Tasks flow with broad CLI/agent compatibility. | TBD | TBD | TBD | TBD |

> *Note: Additional scenarios and specialized tools—including **Superpowers** (strict TDD/subagents), **AWS Kiro** (visual IDE), **Spec Kitty** (parallel Git worktrees), and **GSD / Open GSD** (solo rapid prototyping)—will be benchmarked and added to this matrix in future iterations.*

---

### 4.3 Weighted Self-Service Scoring Matrix *(Work in Progress — TBD)*

The long-term objective is to develop a practical, self-service scoring matrix that helps developers, students, engineering teams, and enterprise architects select an SDD framework based on their individual needs. Users will be able to score frameworks against common evaluation dimensions, assign weights according to their priorities, and identify the framework that best fits their use case.

#### Preliminary Scoring Rubric *(0–4 Scale)*

| SDD Framework | Team Scalability | Enterprise Readiness | Workflow Coverage | Traceability | Licensing | Cost | Cloud Independence | Local LLM Support | Integrations | Total |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **BMAD Method** | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
| **GitHub Spec Kit** | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
| **OpenSpec** | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

**Scoring Scale:**
* **0** — Not supported
* **1** — Limited support
* **2** — Partially supported
* **3** — Well supported
* **4** — Strong, demonstrated support

**Planned Enhancements:**
* Define measurable indicators for each evaluation dimension.
* Allow users to enter their own scores and priorities.
* Calculate total and weighted scores automatically.
* Rank frameworks based on the selected priorities.
* Extend the matrix to include additional SDD frameworks in future iterations.

*Future Deliverable: An Excel-based evaluation tool with editable scoring cells, configurable weights, automatic calculations, and framework rankings.*

---

### 4.4 Preliminary Architectural & Multi-Lens Observations *(Initial Literature Read — Validation TBD)*

> *Note:* The observations below reflect initial documentation and architecture review only. They represent working hypotheses to be validated or revised once **Example 1** and **Example 2** are executed.

| Methodology / Tool | Traceability Hypothesis | Cost & Local LLM Hypothesis | Multi-Lens Hypothesis *(Student / SWE / Architect)* |
| :--- | :--- | :--- | :--- |
| **BMAD Method** | **Strongest forward artifact chain:** Links PRD → Architecture → Epics → Sharded Stories → Dev/QA checklists, though lacks automated bidirectional code sync. | **Token Load:** High (multi-persona artifacts).<br>**Local LLM:** CLI/prompt-driven; testable on local LLMs (Ollama/vLLM) with ≥32K–64K context. | • **Student:** Steepest learning curve; great for seeing full SDLC roles.<br>• **SWE:** Heavy ceremony for small tasks.<br>• **Architect:** Top pick for enterprise governance (single-operator simulation). |
| **OpenSpec** | **Strong change/delta traceability:** Tracks `ADDED` / `MODIFIED` / `REMOVED` spec deltas per change folder over time. | **Token Load:** Low-to-Moderate.<br>**Local LLM:** CLI-agnostic; strong candidate for $0 local LLMs. | • **Student:** Easy to grasp iterative spec evolution.<br>• **SWE:** Fast, minimal friction on existing repos.<br>• **Architect:** Clean audit trail without heavy ceremony. |
| **GitHub Spec Kit** | **Linear forward traceability:** Links Constitution → Specify → Plan → Tasks in Git without reverse impact analysis. | **Token Load:** Moderate.<br>**Local LLM:** Works with Copilot, Claude Code, Gemini CLI, and local OpenAI-compatible endpoints. | • **Student:** Clear, linear, textbook SDD pipeline.<br>• **SWE:** Clean Git workflow integration.<br>• **Architect:** Enforces a repo-wide Constitution. |

---

## 5. Preliminary Gaps & Open Research Questions *(Initial Literature Review — Pre-Experimentation)*

> **Status Disclaimer:** The six gaps below represent **preliminary hypotheses based solely on initial documentation and architectural review**—no hands-on experimentation has been executed yet. Each gap is structured consistently around its real-world impact, current tooling limitations, core research question, and proposed experiment to be empirically validated or refuted during **Example 1** and **Example 2**.

### Gap 1: Lack of True Bidirectional Traceability (Multi-Year / Automotive Standard)
- **Why It Matters:** In long-running, multi-year programs (such as automotive systems engineering), teams rotate over years while systems evolve continuously. Engineers must be able to trace every artifact bidirectionally (Requirement ID ↔️ Architecture ↔️ Code Commit ↔️ Verification Test) to perform safe impact analysis whenever requirements change or defects arise.
- **Current SDD Limitation:** While frameworks like **BMAD** (and external tools like *AWS Kiro*) offer forward artifact linking (PRD → Design → Stories/Tasks) and **OpenSpec** tracks spec deltas, none natively enforce automated bidirectional traceability down to code commits and test execution results—or alert teams when downstream code changes invalidate upstream requirements.
- **Core Research Question:** How can lightweight, Git-native SDD workflows maintain automated bidirectional traceability between specification IDs, code changes, and test results without the heavy overhead of legacy ALM tools?
- **Proposed Hypothesis / Experiment:** Introduce explicit, structured Requirement IDs (`REQ-XXX`) across specs, code comments/commits, and test assertions in **Example 1** and **Example 2** to evaluate automated impact tracking.

### Gap 2: "Single-Player Persona Simulation" vs. Distributed Multi-Human Enterprise Teams
- **Why It Matters:** Real global enterprise programs span thousands or millions of requirements and distributed specialists working concurrently across time zones—where dedicated **UX Designers**, **Performance Engineers**, **Security Architects**, and **QA Leads** each own distinct specification domains.
- **Current SDD Limitation:** Although **BMAD** models specialized enterprise roles thoroughly, it is built primarily from a single-operator perspective—one engineer sequentially switching agent personas inside a single local workspace rather than supporting concurrent, multi-human domain ownership.
- **Core Research Question:** How can single-operator multi-agent frameworks like BMAD be extended to support concurrent, distributed teams where separate specialists own and link independent specification modules?
- **Proposed Hypothesis / Experiment:** Prototype a federated specification structure where separate domain specs (e.g., UX, Performance, Architecture, QA) are authored independently and linked via shared Requirement IDs and cross-domain dependency contracts.

### Gap 3: The Defect & Hotfix Dilemma at Scale (1M+ Lines of Code)
- **Why It Matters:** Production systems inevitably encounter urgent defects and post-release hotfixes, often across massive codebases (1M+ lines of code) where regenerating entire modules from scratch is impractical and risky.
- **Current SDD Limitation:** Current SDD workflows are heavily optimized for greenfield feature creation (Spec → Plan → Code), leaving major ambiguity around post-release debugging—specifically whether engineers should patch specs first or code first, and how to prevent spec-to-code drift during urgent fixes.
- **Core Research Question:** When a production defect occurs in a large codebase, what is the optimal debugging and synchronization workflow (Spec-First vs. Code-First + Spec Back-Port) to fix bugs rapidly without breaking spec integrity?
- **Proposed Hypothesis / Experiment:** Simulate a realistic post-release defect and requirement change in **Example 2** across each framework to measure debugging speed, spec drift, and regression safety.

### Gap 4: Code Maintainability & Custom Engineering Skills as the Missing Link
- **Why It Matters:** Even with an unambiguous upfront specification, AI coding agents frequently generate verbose, tightly coupled, or poorly structured code that becomes nearly impossible for humans or agents to debug months later.
- **Current SDD Limitation:** Most SDD frameworks focus heavily on what to build (functional requirements and task breakdowns) but under-specify how to keep the resulting codebase modular, observable, and maintainable over time.
- **Core Research Question:** To what extent do explicit, reusable engineering "skills" (modularity, clean abstractions, structured logging, defensive error handling) improve long-term debuggability in SDD-generated code?
- **Proposed Hypothesis / Experiment:** Author a reusable maintainability skill (`skills/maintainability-guardrails.md`) and compare defect-resolution effort on code generated with vs. without architectural quality guardrails.

### Gap 5: Cloud Subscription Lock-In vs. Zero-Cost Local Open-Weight LLMs
- **Why It Matters:** Relying on paid cloud coding tools (Claude Code, ChatGPT Pro, or Cursor) creates recurring token paywalls and rate limits—especially for students, academic researchers, and cost-conscious teams running token-heavy multi-agent frameworks like BMAD.
- **Current SDD Limitation:** Nearly all SDD benchmarks and tutorials assume frontier commercial cloud models, leaving open whether free, locally hosted open-weight models can reliably follow complex multi-step SDD specifications.
- **Core Research Question:** Can SDD frameworks achieve reliable spec-to-code execution using 100% free, locally hosted open-weight LLMs—and where does local reasoning break down compared to frontier cloud models?
- **Proposed Hypothesis / Experiment:** Benchmark **NVIDIA Nemotron**, **Qwen Coder**, and **DeepSeek** open models locally via **Ollama / LM Studio** (laptop) and **vLLM** (NVIDIA GPU) using open-source harnesses (**OpenCode / Cline / Aider**), tracking token volume, latency, cloud dollar cost vs. $0 local cost, and spec compliance.

### Gap 6: The "Experience Paradox" — Onboarding New Graduates & Junior Engineers to SDD
- **Why It Matters:** SDD shifts engineering effort from writing boilerplate to defining unambiguous requirements, anticipating edge cases, and reviewing AI plans—skills that engineers with 20+ years of experience develop over decades, but fresh graduates have rarely practiced in enterprise settings.
- **Current SDD Limitation:** SDD tools assume the human author already knows what a complete specification looks like; when a novice writes a naive or incomplete spec, AI agents simply scale flawed assumptions faster.
- **Core Research Question:** How can progressive, checklist-driven scaffolding and iterative learning loops enable students and junior engineers with zero prior enterprise experience to author effective SDD specifications?
- **Proposed Hypothesis / Experiment:** Design a structured, role-based **Student SDD Starter Checklist** paired with Socratic agent questioning and tight iterative build-test-refine cycles, testing how effectively it catches missing edge cases.

---

## 6. Planned Repository Structure *(WIP)*

```text
├── docs/
│   └── images/
│       └── sdd-overview-placeholder.png    # End-to-end SDD architecture & traceability diagram
├── skills/
│   └── maintainability-guardrails.md       # Custom engineering skills for clean, debuggable code
├── templates/
│   └── student-sdd-checklist.md          # Progressive SDD checklist for students & junior devs
├── examples/
│   ├── bmad/                             # Example 1 & Example 2 + token/cost logs
│   ├── openspec/                         # Example 1 & Example 2 + token/cost logs
│   └── github-spec-kit/                  # Example 1 & Example 2 + token/cost logs
└── README.md
```
