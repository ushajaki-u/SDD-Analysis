# Spec-Driven Development (SDD): A Practical Evaluation & Comparative Study

> **Study Proposal & Research Outline:** This repository documents the
> scope, comparative framework, initial literature review observations,
> and open architectural questions surrounding Spec-Driven Development
> (SDD). The selected frameworks will be evaluated through hands-on
> experiments (**Example 1** and **Example 2**).

## 1. What is Spec-Driven Development (SDD)?

**Spec-Driven Development (SDD)** is an AI-native software engineering
methodology in which a structured, version-controlled **specification**
is authored, reviewed, and approved before implementation code is
written.

In the era of AI coding agents, SDD acts as the **operational contract
and single source of truth** between human stakeholders and AI models.
Rather than relying on ad-hoc "vibe coding"---where developers prompt an
LLM iteratively and risk losing architectural context across
sessions---SDD establishes a repeatable, reviewable workflow:

``` text
Constitution (Project Rules)
        |
        v
Specify (Requirements & Acceptance Criteria)
        |
        v
Plan (Architecture & Technology Stack)
        |
        v
Tasks (Atomic Units of Work)
        |
        v
Implement & Verify
```

------------------------------------------------------------------------

## 2. Why Do We Need SDD? (Vibe Coding Limits, AI-SDLC & Role Evolution)

When AI agents can generate thousands of lines of code in minutes,
**writing code is no longer the only bottleneck---clarity, architectural
alignment, traceability, and maintainability become increasingly
important**. Without a formal specification, AI agents can miss edge
cases, violate system boundaries, or generate tests that validate their
own assumptions rather than the intended business behavior.

### A. Why Ad-Hoc "Vibe Coding" Breaks Down at Enterprise Scale

Conversational "vibe coding" can be effective for throwaway prototypes
and solo scripts, but enterprise engineering introduces additional
constraints:

  -----------------------------------------------------------------------
  Enterprise Dimension    Ad-Hoc "Vibe Coding"    Spec-Driven Development
                                                  (SDD)
  ----------------------- ----------------------- -----------------------
  **Context & Memory**    Relies on               Version-controlled
                          conversational history; specifications
                          architectural intent    (`constitution.md`,
                          can degrade as context  `spec.md`) preserve
                          windows fill or reset.  project intent in Git.

  **Code Quality &        Can produce tightly     Can establish
  Maintainability**       coupled patches         architectural
                          optimized for immediate guardrails, technology
                          output rather than      choices, and modularity
                          long-term architecture. expectations before
                                                  code generation.

  **Verification &        Tests written after     Acceptance criteria can
  Testing**               implementation may      provide an independent
                          reflect the same        basis for verification.
                          assumptions used to     
                          generate the code.      

  **Team & Audit          Prompt threads alone    Explicit
  Governance**            provide limited support specifications, plans,
                          for reproducibility,    and task breakdowns
                          auditability, and       create reviewable
                          multi-engineer          artifacts and human
                          handoffs.               checkpoints.
  -----------------------------------------------------------------------

### B. Traditional SDLC vs. AI-Driven SDLC (With SDD)

  -----------------------------------------------------------------------
  Lifecycle Phase         Traditional SDLC        AI-Driven SDLC (With
                                                  SDD)
  ----------------------- ----------------------- -----------------------
  **1. Requirements &     PRDs/BRDs are often     Version-controlled
  Discovery**             maintained in documents specifications
                          separate from the       (`spec.md`,
                          codebase and can become `constitution.md`) can
                          disconnected from       keep requirements and
                          implementation.         project rules alongside
                                                  the code.

  **2. System Design &    Architecture diagrams   AI agents can help
  Architecture**          and technical           translate approved
                          specifications are      functional
                          created and maintained  specifications into
                          by engineering teams.   technical plans
                                                  (`plan.md`), API
                                                  contracts, and
                                                  dependency maps for
                                                  human review.

  **3. Implementation &   Developers write        Specifications can be
  Coding**                boilerplate and         decomposed into atomic
                          business logic,         tasks (`tasks.md`) for
                          typically within an     execution by
                          iterative sprint        human-supervised AI
                          process.                coding agents.

  **4. Testing & Quality  QA develops test plans  Acceptance criteria can
  Assurance**             and validates           inform automated unit,
                          implementation against  integration, UAT, and
                          requirements and        performance test
                          acceptance criteria.    generation. Independent
                                                  verification remains
                                                  necessary.

  **5. Maintenance,       Enterprise ALM tools    **Open Research
  Traceability & Defect   (e.g., DOORS, Jama)     Question:** How well do
  Resolution**            support                 SDD workflows support
                          requirement-to-test     bidirectional
                          traceability, though    traceability and
                          maintaining links can   post-release defect or
                          require substantial     hotfix management?
                          effort.                 
  -----------------------------------------------------------------------

### C. How Roles Evolve Across the Lifecycle Under SDD

SDD can shift engineering effort from manual artifact creation toward
**upfront intent definition, review, orchestration, and verification**:

-   **Product Manager (PM):** Helps define project rules and feature
    specifications, including user outcomes, business rules, and scope
    boundaries before implementation.
-   **Business Analyst (BA):** Translates domain rules, edge cases, and
    compliance requirements into structured acceptance criteria, such as
    `Given/When/Then` scenarios.
-   **Software Architect / Tech Lead:** Defines technical guardrails
    (technology stack, security, modularity, and maintainability
    standards) and reviews AI-generated technical plans.
-   **Developer:** Moves beyond writing boilerplate to include agent
    orchestration, code review, debugging, and maintainability
    enforcement.
-   **QA / Test Engineer:** Participates earlier in specification
    development and validates generated tests against agreed
    requirements and independent test scenarios.
-   **User Acceptance Testing (UAT / SMEs):** Validates behavior against
    agreed business scenarios and acceptance criteria.
-   **Performance & Reliability Engineer:** Defines non-functional
    requirements (latency SLAs, throughput, load thresholds) and
    validates them through performance testing.

------------------------------------------------------------------------

## 3. SDD Methodologies & Frameworks in Scope

> **Current Study Status --- Initial Literature Review:** Based on an
> initial review of the SDD landscape, this study selects three
> frameworks for focused comparison and hands-on evaluation: **BMAD
> Method, GitHub Spec Kit, and OpenSpec**. The selection is intended to
> provide a manageable starting point for deeper study; it is not a
> claim that these are objectively the three most popular or
> comprehensive SDD approaches.

**Evidence Types:** D = Documentation / Literature; H = Hands-on
Observation; M = Measured Finding.

  -------------------------------------------------------------------------------------------------------------------------------------------------
  Methodology / Tool                                        Primary Archetype               License &     Evidence Type   Example 1     Example 2
                                                                                            Open-Source                               
                                                                                            Status                                    
  --------------------------------------------------------- ------------------------------- ------------- ------------- ------------- -------------
  **[BMAD                                                   Role-based, multi-agent         Open Source         D            TBD           TBD
  Method](https://github.com/bmad-code-org/BMAD-METHOD)**   development workflow            (MIT / Free)                              

  **[OpenSpec](https://github.com/Fission-AI/OpenSpec)**    Change-oriented specification   Open Source         D            TBD           TBD
                                                            workflow                        (MIT / Free)                              

  **[GitHub Spec Kit](https://github.com/github/spec-kit)** Specification-to-plan-to-task   Open Source         D            TBD           TBD
                                                            workflow                        (MIT / Free)                              
  -------------------------------------------------------------------------------------------------------------------------------------------------

> **Scope Note --- Broader Ecosystem (Future Exploration)**\
> Hands-on benchmarking is initially scoped to the three selected
> frameworks above. Other approaches and tools remain relevant to the
> broader SDD landscape and may be considered in future iterations:
>
> -   **[Superpowers](https://github.com/obra/superpowers):** Agentic
>     skills and subagent TDD workflows.
> -   **[AWS Kiro](https://kiro.dev/):** Commercial, spec-oriented IDE.
> -   **[Spec Kitty](https://github.com/Priivacy-ai/spec-kitty):**
>     Parallel Git worktree orchestration.
> -   **[GSD / Open GSD](https://github.com/open-gsd/gsd-core):**
>     Low-ceremony, context-engineered SDD.
> -   Additional emerging SDD approaches and tools may be added as they
>     are identified and evaluated.

------------------------------------------------------------------------

## 4. Measurement Criteria & Evaluation Protocol *(Work in Progress --- TBD)*

> **Current Study Status (WIP):** Designing a fair, lightweight, and
> non-biased evaluation protocol for SDD is an active part of this
> research. The evaluation criteria and decision matrices below are
> working drafts. They will be reviewed and refined as the selected
> frameworks are explored through **Example 1** and **Example 2**.

### 4.1 Experimental Run Telemetry *(Candidate Metrics --- TBD)*

In SDD, a potential evaluation risk is **author and agent tunnel
vision**: if the same human or AI context writes the specification,
generates the code, and authors the tests, the resulting test suite may
validate the builder's own assumptions.

To support independent verification across **Example 1** and **Example
2**, one proposed approach is to define a **pre-locked Golden Test
Suite** before running the frameworks. The exact test cases, thresholds,
and composite formulas remain TBD.

  ------------------------------------------------------------------------
  Candidate Metric Working          Purpose / What It        Status
                   Definition /     Measures          
                   Formula                            
                   *(Draft)*                          
  ---------------- ---------------- ----------------- --------------------
  **Token Cost**   Total input and  Measures               Candidate
                   output tokens;   framework         
                   estimated USD    overhead and cost 
                   cost for         implications,     
                   specification    including         
                   and code         potential use     
                   generation       with local        
                                    open-weight LLMs. 

  **Time Taken**   Total elapsed    Measures               Candidate
                   time from        end-to-end        
                   specification to delivery time     
                   completed build  before            
                                    independent QA    
                                    verification.     

  **Independent    Failed Golden    Measures               Candidate
  Defect Rate**    Test cases ÷     functional        
                   Total Golden     accuracy against  
                   Test cases       tests defined     
                                    independently of  
                                    the               
                                    implementation    
                                    process.          

  **Traceability   Linked           Measures                  TBD
  Coverage (TR)**  requirements     end-to-end        
                   (Spec ↔ Code ↔   traceability and  
                   Test) ÷ Total    potential         
                   Spec             impact-analysis   
                   Requirements     readiness         
                                    (related to Gap   
                                    1).               

  **Defect         Confirmed        Normalizes defect         TBD
  Density**        Defects ÷ KLOC   counts by         
                   (Thousand Lines  codebase size to  
                   of Code)         support           
                                    comparison.       

  **Human Rework   Count of manual  Measures                  TBD
  Loops**          prompt           developer effort, 
                   corrections,     specification     
                   specification    clarity, and      
                   revisions, or    practical agent   
                   intervention     autonomy.         
                   cycles                             
  ------------------------------------------------------------------------

**Additional data to capture:** Raw defect counts, total lines of code
(LOC), and framework-generated test pass rates. These can be compared
with independent Golden Test results to examine differences between
generated tests and independent verification.

### 4.2 Scenario-Based Decision Matrix *(Preliminary --- Grades TBD)*

> **Note:** The initial fit recommendations below are hypotheses based
> on documentation and architectural review. Formal numeric grades using
> the 0--4 scale in Section 4.4 will be considered after hands-on
> evaluation.

  -----------------------------------------------------------------------------------------------------
  Scenario /       Initial        Why It May Fit       Student      Enterprise   Local LLM    Overall
  Primary Goal     Framework to   *(Initial         Accessibility   Governance   Viability     Grade
                   Evaluate       Hypothesis)*                                              
  ---------------- -------------- ---------------- --------------- ------------ ----------- -----------
  **Full           **BMAD         Separates PM,          TBD           TBD          TBD         TBD
  Enterprise       Method**       Architect,                                                
  Multi-Role                      Scrum, Dev, and                                           
  Governance**                    QA activities                                             
  *(Greenfield)*                  into distinct                                             
                                  roles and                                                 
                                  artifacts.                                                

  **Updating       **OpenSpec**   Uses `ADDED`,          TBD           TBD          TBD         TBD
  Existing /                      `MODIFIED`, and                                           
  Brownfield                      `REMOVED` change                                          
  Codebases**                     specifications                                            
                                  rather than                                               
                                  requiring a                                               
                                  complete rewrite                                          
                                  of system                                                 
                                  specifications                                            
                                  for every                                                 
                                  change.                                                   

  **Standardized   **GitHub Spec  Provides a             TBD           TBD          TBD         TBD
  Git-Native       Kit**          structured                                                
  Greenfield                      Constitution →                                            
  Workflow**                      Specify → Plan →                                          
                                  Tasks workflow.                                           
  -----------------------------------------------------------------------------------------------------

> Additional scenarios and specialized tools---including
> **Superpowers**, **AWS Kiro**, **Spec Kitty**, and **GSD / Open
> GSD**---may be considered in future iterations.

### 4.3 Hands-On Evaluation & Experimental Results *(WIP --- TBD)*

The hands-on evaluation will capture qualitative observations from
installing, configuring, and using each selected framework. These
observations will be kept separate from quantitative measurements so
that practical experience is not confused with measured performance.

**Hands-on observations**

  ---------------------------------------------------------------------------------
  Framework   Example     Installation /  Workflow     Strengths /   Evidence Type
                          Configuration   Experience   Limitations   
                                                       Observed      
  ----------- ----------- --------------- ------------ ------------- --------------
  BMAD Method Example 1   TBD             TBD          TBD                 H

  GitHub Spec Example 1   TBD             TBD          TBD                 H
  Kit                                                                

  OpenSpec    Example 1   TBD             TBD          TBD                 H

  BMAD Method Example 2   TBD             TBD          TBD                 H

  GitHub Spec Example 2   TBD             TBD          TBD                 H
  Kit                                                                

  OpenSpec    Example 2   TBD             TBD          TBD                 H
  ---------------------------------------------------------------------------------

**Measured experimental results**

  -----------------------------------------------------------------------------
  Framework   Example     Token     Execution     Test    Defects /   Evidence
                          Usage       Time      Results     Rework      Type
  ----------- --------- ---------- ----------- ---------- ---------- ----------
  BMAD Method Example 1    TBD         TBD        TBD        TBD         M

  GitHub Spec Example 1    TBD         TBD        TBD        TBD         M
  Kit                                                                

  OpenSpec    Example 1    TBD         TBD        TBD        TBD         M

  BMAD Method Example 2    TBD         TBD        TBD        TBD         M

  GitHub Spec Example 2    TBD         TBD        TBD        TBD         M
  Kit                                                                
  -----------------------------------------------------------------------------

*The Evidence Type column identifies the provenance of the information
in each table. It does not represent a permanent classification or
rating of a framework.*

### 4.4 Weighted Self-Service Scoring Matrix *(Work in Progress --- TBD)*

The long-term objective is to develop a practical, self-service scoring
matrix that helps developers, students, engineering teams, and
enterprise architects select an SDD framework based on their individual
needs.

Users should be able to score frameworks against common evaluation
dimensions, assign weights according to their priorities, and identify
which framework best fits their use case. The intent is not to prescribe
one universally best framework, but to make the selection process
transparent and repeatable.

#### Preliminary Scoring Matrix *(0--4 Scale)*

  --------------------------------------------------------------------------------------------------------------------------------------
  SDD Framework      Team       Enterprise   Workflow   Traceability   Licensing   Cost      Cloud      Local LLM  Integrations   Total
                  Scalability   Readiness    Coverage                                     Independence   Support                 
  -------------- ------------- ------------ ---------- -------------- ----------- ------ -------------- --------- -------------- -------
  **BMAD              TBD          TBD         TBD          TBD           TBD      TBD        TBD          TBD         TBD         TBD
  Method**                                                                                                                       

  **GitHub Spec       TBD          TBD         TBD          TBD           TBD      TBD        TBD          TBD         TBD         TBD
  Kit**                                                                                                                          

  **OpenSpec**        TBD          TBD         TBD          TBD           TBD      TBD        TBD          TBD         TBD         TBD
  --------------------------------------------------------------------------------------------------------------------------------------

#### Scoring Scale

   Score  Definition
  ------- ------------------------------
   **0**  Not supported
   **1**  Limited support
   **2**  Partially supported
   **3**  Well supported
   **4**  Strong, demonstrated support

#### Planned Enhancements

-   Define measurable indicators for each evaluation dimension before
    assigning scores.
-   Allow users to enter their own scores and priorities.
-   Allow users to assign weights based on their context and
    requirements.
-   Calculate total and weighted scores automatically.
-   Rank frameworks based on the selected priorities.
-   Extend the matrix to include additional SDD frameworks in future
    iterations.

**Future Deliverable:** An Excel-based evaluation tool with editable
scoring cells, configurable weights, automatic calculations, and
framework rankings.

### 4.5 Preliminary Architectural & Multi-Lens Observations *(Initial Literature Review --- Validation TBD)*

> **Note:** The observations below reflect initial documentation and
> architectural review. They are working hypotheses, not measured
> results, and will be validated or revised after **Example 1** and
> **Example 2**.

  ------------------------------------------------------------------------------------
  Methodology /  Traceability      Cost & Local    Multi-Lens          Evidence Type
  Tool           Hypothesis        LLM Hypothesis  Hypothesis         
                                                   *(Student / SWE /  
                                                   Architect)*        
  -------------- ----------------- --------------- ------------------ ----------------
  **BMAD         Forward artifact  **Token Load:** **Student:** May          D
  Method**       chain linking PRD Potentially     provide exposure   
                 → Architecture →  higher due to   to multiple SDLC   
                 Epics → Sharded   multiple        roles, with a      
                 Stories →         role-based      potentially        
                 Development / QA  artifacts.      steeper learning   
                 checklists.       **Local LLM:**  curve. **SWE:**    
                 Automated         Compatibility   May involve more   
                 bidirectional     and context     process overhead   
                 code              requirements    for small tasks.   
                 synchronization   need hands-on   **Architect:**     
                 remains an area   testing.        Potentially useful 
                 to investigate.                   for examining      
                                                   governance and     
                                                   role separation.   

  **OpenSpec**   Uses `ADDED`,     **Token Load:** **Student:**              D
                 `MODIFIED`, and   Expected to be  Provides an        
                 `REMOVED` change  lower to        opportunity to     
                 specifications to moderate        study iterative    
                 track proposed    relative to     specification      
                 changes over      more elaborate  changes. **SWE:**  
                 time. The         workflows;      May offer a        
                 relationship to   requires        lightweight        
                 code and test     measurement.    workflow for       
                 execution needs   **Local LLM:**  existing           
                 further           A candidate for repositories.      
                 investigation.    testing with    **Architect:**     
                                   local models.   Provides a         
                                                   change-oriented    
                                                   specification      
                                                   structure to       
                                                   evaluate for       
                                                   auditability.      

  **GitHub Spec  Establishes a     **Token Load:** **Student:**              D
  Kit**          forward workflow  Requires        Offers a           
                 through           measurement.    structured,        
                 Constitution →    **Local LLM:**  sequential SDD     
                 Specify → Plan →  Model and agent workflow. **SWE:** 
                 Tasks. Reverse    compatibility   Git-based workflow 
                 impact analysis   should be       integration is a   
                 and code/test     verified during useful evaluation  
                 linkage require   hands-on        dimension.         
                 further           evaluation.     **Architect:**     
                 investigation.                    Provides a         
                                                   repository-level   
                                                   Constitution to    
                                                   examine as an      
                                                   architectural      
                                                   guardrail.         
  ------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 5. Preliminary Gaps & Open Research Questions *(Initial Literature Review --- Pre-Experimentation)*

> **Status Disclaimer:** The six gaps below represent **preliminary
> hypotheses based on initial documentation and architectural review**.
> They are not yet validated research findings. Each gap is structured
> around its real-world impact, potential tooling limitations, core
> research question, and proposed experiment. The research will evaluate
> whether these gaps are confirmed, refined, or refuted through
> **Example 1** and **Example 2**.

### Gap 1: Lack of True Bidirectional Traceability (Multi-Year / Automotive Standard)

-   **Why It Matters:** In long-running, multi-year programs (such as
    automotive systems engineering), teams rotate over time while
    systems evolve continuously. Engineers need to trace artifacts
    bidirectionally (Requirement ID ↔ Architecture ↔ Code Commit ↔
    Verification Test) to perform impact analysis when requirements
    change or defects arise.
-   **Current SDD Limitation --- Preliminary Observation:** The degree
    to which current frameworks support automated bidirectional
    traceability down to code commits and test execution results is
    unclear. Forward artifact linking and change-oriented specifications
    do not necessarily provide automated reverse impact analysis.
-   **Core Research Question:** How can lightweight, Git-native SDD
    workflows maintain automated bidirectional traceability between
    specification IDs, code changes, and test results without the heavy
    overhead of legacy ALM tools?
-   **Proposed Hypothesis / Experiment:** Introduce explicit, structured
    Requirement IDs (`REQ-XXX`) across specifications, code comments or
    commits, and test assertions in **Example 1** and **Example 2**.
    Evaluate the feasibility of automated impact tracking.

### Gap 2: "Single-Player Persona Simulation" vs. Distributed Multi-Human Enterprise Teams

-   **Why It Matters:** Real global enterprise programs span large
    numbers of requirements and distributed specialists working
    concurrently across time zones. Dedicated **UX Designers**,
    **Performance Engineers**, **Security Architects**, and **QA Leads**
    may each own distinct specification domains.
-   **Current SDD Limitation --- Preliminary Observation:** Some
    multi-agent workflows model specialized roles, but role-based agent
    simulation is not necessarily equivalent to concurrent ownership by
    multiple human specialists working across a shared system.
-   **Core Research Question:** How can single-operator multi-agent
    frameworks like BMAD be extended to support concurrent, distributed
    teams where separate specialists own and link independent
    specification modules?
-   **Proposed Hypothesis / Experiment:** Prototype a federated
    specification structure where separate domain specifications (e.g.,
    UX, Performance, Architecture, QA) are authored independently and
    linked through shared Requirement IDs and cross-domain dependency
    contracts.

### Gap 3: The Defect & Hotfix Dilemma at Scale (1M+ Lines of Code)

-   **Why It Matters:** Production systems inevitably encounter urgent
    defects and post-release hotfixes, often across large codebases
    where regenerating entire modules from scratch is impractical and
    risky.
-   **Current SDD Limitation --- Preliminary Observation:** SDD
    workflows commonly emphasize specification-to-implementation
    activities. The appropriate workflow for post-release debugging and
    urgent fixes needs further investigation---particularly whether
    engineers should patch specifications first or code first, and how
    to prevent specification-to-code drift.
-   **Core Research Question:** When a production defect occurs in a
    large codebase, what is the optimal debugging and synchronization
    workflow (Spec-First vs. Code-First + Spec Back-Port) to fix bugs
    rapidly without breaking specification integrity?
-   **Proposed Hypothesis / Experiment:** Simulate a post-release defect
    and a requirement change in **Example 2** across each framework.
    Evaluate debugging effort, specification drift, and regression
    safety.

### Gap 4: Code Maintainability & Custom Engineering Skills as the Missing Link

-   **Why It Matters:** Even with a clear upfront specification, AI
    coding agents can generate verbose, tightly coupled, or poorly
    structured code that becomes difficult for humans or agents to debug
    and maintain.
-   **Current SDD Limitation --- Preliminary Observation:** The extent
    to which SDD frameworks explicitly enforce long-term code quality
    practices---such as modularity, observability, structured logging,
    and defensive error handling---needs investigation.
-   **Core Research Question:** To what extent do explicit, reusable
    engineering "skills" (modularity, clean abstractions, structured
    logging, defensive error handling) improve long-term debuggability
    in SDD-generated code?
-   **Proposed Hypothesis / Experiment:** Author a reusable
    maintainability skill (`skills/maintainability-guardrails.md`) and
    compare code quality and defect-resolution effort with and without
    the additional engineering guardrails.

### Gap 5: Cloud Subscription Lock-In vs. Local Open-Weight LLMs

-   **Why It Matters:** Reliance on paid cloud coding tools and model
    APIs can create recurring costs and rate limits, especially for
    students, academic researchers, and cost-conscious teams running
    token-intensive multi-agent frameworks.
-   **Current SDD Limitation --- Preliminary Observation:** The extent
    to which locally hosted open-weight models can reliably follow
    complex, multi-step SDD specifications remains an open evaluation
    question. Local execution is not necessarily zero-cost: hardware,
    electricity, setup, and operational overhead also matter.
-   **Core Research Question:** Can SDD frameworks achieve reliable
    specification-to-code execution using locally hosted open-weight
    LLMs, and where does local reasoning break down compared with
    commercial cloud models?
-   **Proposed Hypothesis / Experiment:** Benchmark selected open-weight
    models (for example, NVIDIA Nemotron, Qwen Coder, and DeepSeek)
    using suitable local or hosted inference environments. Potential
    environments include **Ollama**, **LM Studio**, and **vLLM**,
    depending on hardware availability. Evaluate token usage, latency,
    infrastructure cost, cloud cost, and specification compliance.

### Gap 6: The "Experience Paradox" --- Onboarding New Graduates & Junior Engineers to SDD

-   **Why It Matters:** SDD shifts engineering effort from writing
    boilerplate to defining unambiguous requirements, anticipating edge
    cases, and reviewing AI-generated plans. These are skills that
    experienced engineers may have developed over years, while new
    graduates may have had limited exposure to enterprise engineering
    practices.
-   **Current SDD Limitation --- Preliminary Observation:** SDD tools
    may assume that the human author already knows what a complete
    specification should contain. If a novice writes an incomplete
    specification, AI agents may accelerate implementation of flawed
    assumptions.
-   **Core Research Question:** How can progressive, checklist-driven
    scaffolding and iterative learning loops enable students and junior
    engineers with limited enterprise experience to author effective SDD
    specifications?
-   **Proposed Hypothesis / Experiment:** Design a structured,
    role-based **Student SDD Starter Checklist** paired with Socratic
    agent questioning and iterative build-test-refine cycles. Evaluate
    how effectively the approach helps identify missing requirements and
    edge cases.

------------------------------------------------------------------------

## 6. Planned Repository Structure *(WIP)*

``` text
├── docs/
│   └── images/
│       └── sdd-overview-placeholder.png    # End-to-end SDD architecture & traceability diagram
├── skills/
│   └── maintainability-guardrails.md       # Custom engineering skills for clean, debuggable code
├── templates/
│   └── student-sdd-checklist.md            # Progressive SDD checklist for students & junior developers
├── examples/
│   ├── bmad/                               # Example 1 & Example 2 + token/cost logs
│   ├── openspec/                           # Example 1 & Example 2 + token/cost logs
│   └── github-spec-kit/                    # Example 1 & Example 2 + token/cost logs
└── README.md
```
