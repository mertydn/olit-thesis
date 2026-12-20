<br>

# <img src="figures/ufr_seal.png" alt="Seal of the University of Freiburg" height="100" align="right">AI-assisted Visualizations in Galaxy using Orbit Lite <br clear="right">

December 2026

**Ali Mert Aydın**<br>
University of Freiburg<br>
Master's Thesis in Computer Science

## Abstract

Galaxy is widely used to analyze large volumes of biological data. Despite the wide range of tools available through its community, using these resources can be challenging for biologists without a computational background. Combining tools into multi-step workflows, selecting appropriate parameters and resolving errors often requires experience with bioinformatics and programming. Large Language Models (LLMs) offer a possible way to make these tasks more accessible. However, many existing AI agents operate on remote servers and rely on system-level access, such as root privileges and shell environments. This raises practical concerns about computational costs, container management, and the handling of sensitive data.

Within the Galaxy ecosystem, **Orbit** and **Orbit Lite (Olit)** provide two runtime environments for the same Galaxy AI agent. Orbit runs on Linux, while Olit adapts Orbit's unmodified agent and chat interface to run directly inside the user's web browser within Galaxy. Inspired by **JupyterLite AI**, Olit requires no local installation, treats Galaxy as its operating system, and adds browser-specific capabilities such as in-browser Python (Pyodide) and interactive client-side charting.

In both environments, the agent keeps researchers in the loop through a *Plan First, Run Second* workflow, shared `@galaxyproject/galaxy-ops` operations, and an on-demand Skills Router that guides declarative charting (`vega_dataset`) and Galaxy's built-in visualization plugins (`save_visualization`).

The primary contribution of this thesis is an empirical evaluation of these visualization agent tools and in-browser data preparation in Galaxy. By extending Galaxy's evaluation harness with targeted multi-turn scenario benchmarks run through Olit, this work measures how reliably the visualization tools map biological datasets to Vega-Lite and Galaxy Charts schemas, documents recurring failure modes and self-correction behavior, and outlines practical boundaries for AI-assisted scientific visualization in Galaxy.

---

## Table of Contents

- [Chapter 1: Introduction](#chapter-1-introduction)
  - [1.1 Computational Challenges in Modern Bioinformatics](#11-computational-challenges-in-modern-bioinformatics)
  - [1.2 Autonomous AI Agents](#12-autonomous-ai-agents)
  - [1.3 The Galaxy AI Ecosystem: Orbit and Orbit Lite](#13-the-galaxy-ai-ecosystem-orbit-and-orbit-lite)
  - [1.4 Problem Statement and Research Objectives](#14-problem-statement-and-research-objectives)
  - [1.5 Summary of Contributions](#15-summary-of-contributions)
  - [1.6 Thesis Organization](#16-thesis-organization)
- [Chapter 2: Background and Related Work](#chapter-2-background-and-related-work)
  - [2.1 The Galaxy Scientific Computing Model](#21-the-galaxy-scientific-computing-model)
  - [2.2 LLMs and Autonomous Agents in Bioinformatics](#22-llms-and-autonomous-agents-in-bioinformatics)
  - [2.3 Where Does the Agent Live?](#23-where-does-the-agent-live)
  - [2.4 Two Sides of Galaxy AI: Shared Core and Runtime Differences](#24-two-sides-of-galaxy-ai-shared-core-and-runtime-differences)
  - [2.5 Browser-Side Computing](#25-browser-side-computing)
  - [2.6 Security, Safety, and Privacy in Scientific AI](#26-security-safety-and-privacy-in-scientific-ai)
- [Chapter 3: System Design and Methodology](#chapter-3-system-design-and-methodology)
  - [3.1 System Architectural Overview](#31-system-architectural-overview)
  - [3.2 Human-in-the-Loop Governance](#32-human-in-the-loop-governance)
  - [3.3 The Dynamic Skills Knowledge Architecture](#33-the-dynamic-skills-knowledge-architecture)
  - [3.4 Interactive Visual Analytics: Galaxy Charts and Vega-Lite](#34-interactive-visual-analytics-galaxy-charts-and-vega-lite)
  - [3.5 The Visualization Structure Spectrum](#35-the-visualization-structure-spectrum)
  - [3.6 Session Resumability and State Persistence](#36-session-resumability-and-state-persistence)
- [Chapter 4: Systematic Evaluation and Empirical Analysis](#chapter-4-systematic-evaluation-and-empirical-analysis)
  - [4.1 Evaluation Methodology and Scenario Design](#41-evaluation-methodology-and-scenario-design)
  - [4.2 Benchmarking Visual Analytics Skills](#42-benchmarking-visual-analytics-skills)
  - [4.3 In-Browser Data Preparation and Repair via Pyodide](#43-in-browser-data-preparation-and-repair-via-pyodide)
  - [4.4 Selected Scenario Case Studies](#44-selected-scenario-case-studies)
  - [4.5 Evidence That the Dual-Pathway Mechanism Works](#45-evidence-that-the-dual-pathway-mechanism-works)
  - [4.6 Intentional Design Decisions](#46-intentional-design-decisions)
  - [4.7 Failure Mode Taxonomy and Limitations](#47-failure-mode-taxonomy-and-limitations)
  - [4.8 Cross-Agent Comparison on Identical Data and Prompt](#48-cross-agent-comparison-on-identical-data-and-prompt)
  - [4.9 Offline Operations Benchmark (Ops Bench)](#49-offline-operations-benchmark-ops-bench)
- [Bibliography](#bibliography)

---

## Chapter 1: Introduction

### 1.1 Computational Challenges in Modern Bioinformatics

High-throughput technologies—such as next-generation sequencing, single-cell transcriptomics, and mass spectrometry-based proteomics—have turned biological research into a heavily data-driven field. Today, a single study can easily generate gigabytes of raw genomic reads. Extracting meaningful biological insights from these datasets requires complex analytical pipelines, involving steps like quality control, reference alignment, statistical normalization, and variant calling.

To make high-performance computing more accessible, the bioinformatics community has widely adopted workflow management platforms such as Nextflow [[2]](#bibliography) and Galaxy [[4]](#bibliography). **Galaxy** is a leading web-based example: an open-source platform designed for reproducible and transparent analysis. It allows researchers to run thousands of command-line tools without needing to manage Unix systems, compile packages, or handle software containers. Through its visual workflow canvas and built-in metadata tracking, Galaxy automatically records the provenance of every dataset.

However, despite its user-friendly interface and a repository of over 10,000 tools, a significant learning curve remains. Biologists without computational backgrounds still face several practical hurdles:

1. **Tool Selection:** There are often multiple tools available for the exact same task (e.g., aligners like Bowtie2, BWA-MEM, and HISAT2). Each has different input requirements, algorithmic assumptions, and performance trade-offs, making it difficult to choose the right one.
2. **Parameter Complexity:** Bioinformatics software typically exposes dozens of sensitive parameters, such as mismatch penalties or statistical thresholds. Choosing inappropriate settings can silently bias or invalidate downstream results.
3. **Workflow Assembly and Troubleshooting:** Linking different analytical steps together requires a solid grasp of data formats (e.g., FASTQ, BAM, VCF) and file transformations. When a tool fails, diagnosing the underlying issue is often difficult without command-line experience.

As a result, researchers often have to rely heavily on dedicated bioinformaticians, which can slow down the pace of discovery.

### 1.2 Autonomous AI Agents

Alongside developments in bioinformatics, the development of Large Language Models has introduced new possibilities for automating computational tasks. Modern LLMs can interpret complex instructions, maintain contextual information, and generate code for a range of technical applications beyond generating text. An important development in this area is the emergence of autonomous software agents, which extend the capabilities of LLMs by enabling them to decompose user requests into individual tasks, interact with external tools, and modify their execution strategies in response to errors.

The application of such agents in science is already being explored in several domains. ChemCrow, for example, integrates language models with chemistry-related tools, while GeneGPT enables interaction with biological databases through domain-specific APIs. These systems demonstrate how LLMs can serve as interfaces between natural-language instructions and existing scientific software, reducing the need for users to interact directly with individual tools and their underlying interfaces.

Despite these developments, deploying AI agents within established bioinformatics platforms introduces several technical challenges:

- **Hallucinations and Invalid Parameters:** LLMs may generate references to non-existent tools, unsupported command-line arguments, or invalid dataset identifiers. These errors can lead to failed workflow executions without mechanisms to validate generated commands against the available software environment.
- **Provenance and Reproducibility:** Scientific workflows require transparent execution records to ensure that results can be inspected and reproduced. When AI agents execute arbitrary scripts outside the platform's workflow management system, important information about commands, parameters, intermediate results, and execution history may not be captured.
- **Infrastructure and Security Risks:** Integrating AI agents into multi-user scientific platforms also raises deployment and access-control concerns. Depending on their architecture, agents may require additional backend services, isolated execution environments, or access to command-line tools.

### 1.3 The Galaxy AI Ecosystem: Orbit and Orbit Lite

The Galaxy Project developed **Orbit** as its native AI agent and conversational interface for Galaxy. Rather than maintaining separate agents for different setups, the project offers two runtime environments for the same agent:

1. **Orbit (Linux Runtime):** Runs the agent on Linux, giving researchers and developers direct access to local shells, system Python or Conda environments, and automated CI workflows.
2. **Orbit Lite (Olit — Browser Runtime):** Runs the same Orbit agent and chat interface directly inside the user's web browser as a standard Galaxy visualization plugin.

Throughout this thesis, Orbit Lite is referred to as **Olit**. Olit's main contribution is bringing Orbit into the browser within Galaxy—communicating through Galaxy's REST APIs and an in-browser WebAssembly Python environment (Pyodide)—which removes local installation overhead, keeps credentials client-side, and adds browser-native visualization features while using Galaxy itself as the operating system.

### 1.4 Problem Statement and Research Objectives

This thesis examines how visualization agent tools within Orbit—evaluated in its browser-native runtime (Olit)—can reliably prepare and visualize scientific data in Galaxy.

Driven by this premise, the primary research question is:

> *"How reliably can AI visualization agent tools—combining declarative client-side charting, Galaxy visualization plugins, and in-browser data preparation—analyze and visualize scientific datasets in Galaxy, and what failure modes and design boundaries emerge from systematic evaluation?"*

To answer this question, the study is structured across three phases. First, we examine the browser runtime (Olit)—inspired by JupyterLite AI—where the agent uses the user's Galaxy session as its operating system and runs lightweight Python locally via Pyodide without installation. Second, we test how effectively the visualization tools map dataset columns to declarative Vega-Lite specifications (`vega_dataset`) and Galaxy plugin schemas (`save_visualization`), documenting common failure modes and error recovery behavior. Finally, we evaluate how in-browser Python preprocessing cleans and reshapes messy scientific tables prior to charting without cluttering the user's Galaxy history with small formatting jobs.

To address these research questions, the thesis sets out four primary technical and evaluative objectives:

- **O1. Characterization of the Browser-Native Runtime:** Investigate the operational boundaries of a client-side execution model, examining how Web Workers, in-browser WebAssembly Python (Pyodide), and local browser storage maintain conversational state and execute data tasks without backend compute containers.
- **O2. Evaluation of Human-in-the-Loop Governance:** Assess the *Plan First, Run Second* protocol to determine how effectively explicit approval gates, parameter transparency, and human oversight mitigate unauthorized tool execution and destructive actions in scientific workflows.
- **O3. Verification of Skill Retrieval and Tool Orchestration:** Systematically evaluate the modular *Skills* architecture, measuring the agent's ability to retrieve, interpret, and accurately execute on-demand procedural instructions (e.g., data enrichment, Vega-Lite compilation, and Charts skills) without hallucination or tool misbinding.
- **O4. Scenario-Driven Empirical Benchmarking:** Design and implement an automated, multi-turn evaluation suite based on realistic bioinformatics workflows to quantitatively benchmark schema compliance, column-binding accuracy, error recovery loops, and performance boundaries across live Galaxy platforms.

### 1.5 Summary of Contributions

The primary contributions of this thesis are as follows:

- **Galaxy AI Runtimes (Orbit and Olit):** We present Orbit (Linux) and Olit (browser-native within Galaxy, inspired by JupyterLite AI) as two runtime environments for the same agent, separating shared Orbit components from browser-specific extensions (Galaxy as OS, Pyodide, zero installation, and client-side rendering).
- **Visualization Agent Tools & Skill-Based Visual Analytics:** We evaluate how effectively agent tools (`vega_dataset` and `save_visualization`) and modular skills generate interactive Vega-Lite charts, persist Galaxy Charts visualizations (Plotly, Kepler.gl, IGV, NGL), and perform in-browser data preparation.
- **Scenario-Based Evaluation Framework:** We design and implement realistic, multi-turn evaluation scenarios in Galaxy's `agents` harness to benchmark visualization tool reliability, error recovery, and limitations on live Galaxy infrastructure (`usegalaxy.eu`).

### 1.6 Thesis Organization

The remainder of this thesis is structured as follows:

- **[Chapter 2 (Background and Related Work)](#chapter-2-background-and-related-work):** Reviews the Galaxy computational model, the evolution of autonomous AI agents in science, the technical foundations of client-side browser computing and related scientific agent platforms.
- **[Chapter 3 (System Design and Methodology)](#chapter-3-system-design-and-methodology):** Details Orbit's shared agent architecture and how Olit adapts it for browser-native execution within Galaxy, including UI-worker decoupling, the Skills router, visual analytics integration and session resumability.
- **[Chapter 4 (Systematic Evaluation and Empirical Analysis)](#chapter-4-systematic-evaluation-and-empirical-analysis):** Introduces our scenario-driven benchmark suite, reports findings on visual analytics and data preparation, categorizes observed failure modes, and outlines key trade-offs.

---

## Chapter 2: Background and Related Work

### 2.1 The Galaxy Scientific Computing Model

Galaxy is one of the most widely used open-source workflow platforms in the life sciences, serving tens of thousands of researchers through large public servers like usegalaxy.eu [[4]](#bibliography). The platform is built around a few core concepts designed to ensure that scientific analyses remain transparent and reproducible:

#### 2.1.1 Histories, Datasets, and Provenance Graphs

In Galaxy, the main workspace for any analysis is the **History**. A history acts as an ordered, permanent record of all datasets generated during a session. Under the hood, every item in a history is managed as a *History Dataset Association* (HDA), which includes:

- A simple sequential number for the user interface (HID, e.g., `#1`, `#2`);
- A unique, permanent internal identifier (Encoded ID, e.g., `f2db41e1fa331b3e`);
- A specific file datatype (e.g., `fastq.gz`, `bam`, `tabular`, `vcf`) that determines which downstream tools can process it;
- A direct link to the job that created it, recording the exact tool version, parameters, standard output, and execution environment.

To track this information, Galaxy structures dataset provenance as a directed acyclic graph (DAG). This means that for any given file or final result, the system can easily trace its entire lineage—identifying every previous tool, parameter setting, and source file that contributed to its creation.

#### 2.1.2 Tool Models and Metadata Discovery

Galaxy tools are formally declared using declarative XML specifications that define CLI command templates, conditional inputs, validation rules, and output formats. When a tool is run, Galaxy passes user parameters into an isolated container on a compute cluster.

Beyond individual tools, the **Intergalactic Workflow Commission** (IWC) curates standardized, peer-reviewed computational pipelines across disciplines such as single-cell RNA-seq, microbial genomics, and epigenetics. These workflows encode multi-step best practices, eliminating the need for researchers to manually invent pipelines.

#### 2.1.3 The Galaxy Visualization Framework and Galaxy Charts

Visual inspection is vital for assessing data quality and interpreting statistical distributions. Galaxy provides an integrated visualization subsystem capable of rendering datasets through diverse client-side plugins, including genome browsers (e.g., IGV), 3D molecular structure viewers (e.g., NGL, Mol*), and statistical charting packages.

Modern visualization plugins rely on the `@galaxyproject/galaxy-charts` framework. Galaxy Charts provides a track specification schema that binds dataset columns to visualization controls. A visualization can either be displayed temporarily during an active session in the client interface or serialized into a persistent Galaxy Visualization object equipped with a permanent, shareable URL.

### 2.2 LLMs and Autonomous Agents in Bioinformatics

#### 2.2.1 Reasoning and Tool-Augmented Language Models

Early applications of Large Language Models in bioinformatics focused primarily on natural language literature retrieval, biomedical entity recognition, or code generation. However, standard language models have clear limits in scientific reasoning: they cannot perform exact calculations, lack access to real-time data, and frequently generate plausible but incorrect statements (hallucinations) [[6]](#bibliography).

To address these limitations, approaches like **ReAct** (Reasoning + Acting) [[7]](#bibliography) and **Toolformer** [[8]](#bibliography) show that models can alternate between reasoning in text and calling external tools. The agent checks its environment, decides on the next step, calls an API, reads the result, and continues until the task is complete.

#### 2.2.2 Domain-Specific Scientific Agents

In chemistry and molecular biology, several systems have adapted tool-augmented architectures to laboratory workflows:

- **ChemCrow** [[1]](#bibliography): Integrates specialized chemistry tools with an LLM core, demonstrating autonomous synthesis planning.
- **GeneGPT** [[6]](#bibliography): Augments language models with NCBI Web APIs to answer complex biomedical queries using real-time database lookups rather than memorized weights.
- **BioNeMo and HuggingGPT**: Coordinate distributed model repositories to route specialized biological processing tasks to dedicated neural networks.

Despite these advances, existing scientific agents typically operate as disconnected CLI tools or black-box Python wrappers. They rarely integrate directly with established, community-governed research environments like Galaxy, where data provenance, institutional compute allocation, and audit trails are mandatory.

### 2.3 Where Does the Agent Live?

The integration of artificial intelligence into the Galaxy ecosystem has evolved across multiple architectural paradigms, characterized by a fundamental question: *Where does the AI agent live, and who owns its execution environment?*

#### 2.3.1 Deployment Model: Orbit, Orbit Lite, and Browser-Native Inspiration

Within the **Galaxy AI** ecosystem, the Orbit agent runs in two environments:

1. **Orbit (Linux Runtime):** Runs on Linux with direct access to a local shell, system Python or Conda environments, and automated CI workflows.
2. **Orbit Lite / Olit (Browser Runtime):** Runs inside the browser as a Galaxy visualization plugin, requiring no local installation, treating **Galaxy itself as its operating system**, and running Python locally with **Pyodide**.

The idea of running Orbit directly in the browser was inspired by **JupyterLite AI** (alongside **Jupyternaut** in the Jupyter ecosystem), which showed that an AI assistant and a WebAssembly-backed Python environment can run completely inside the browser next to interactive notebooks. JupyterLite AI served as the prime example behind bringing this browser-native model into Galaxy.

#### 2.3.2 The Five Pillars of "Browser Owns the Agent"

Olit's architecture is rooted in the deliberate decision to place agent ownership inside the user's web browser tab rather than an auxiliary server. This design is justified by five technical pillars:

1. **Large-Capacity Local Persistence:** Modern browsers allocate up to ~2 GB of dedicated client-side storage per origin via the Origin Private File System (OPFS). Olit utilizes embedded SQLite within OPFS to maintain complete conversational history, tool journals, and intermediate scratchpad data across page reloads with zero server database bloat.
2. **Near-Native Computational Performance:** Compiling CPython and core scientific libraries (NumPy, Pandas, SciPy) to WebAssembly yields execution speeds within ~2× of native machine code [[3]](#bibliography), [[5]](#bibliography). This enables rapid tabular preprocessing, summary statistics, and visual data preparation locally without server round-trip latency.
3. **Distributed Zero-Cost Infrastructure:** Centralized AI agent hosting requires allocating dedicated cloud containers or GPU instances per active researcher, creating severe cost scaling bottlenecks for non-profit academic servers. In Olit, the agent's logic and lightweight Python execution run directly on the user's computer.
4. **Galaxy as the Operating System:** Rather than managing a conventional POSIX filesystem, Olit treats Galaxy itself as the underlying operating system. Galaxy manages datasets, access control, persistent research artifacts, cluster job scheduling, and cryptographic provenance, allowing the client-side agent to remain lean and stateless.
5. **Zero-Installation Access:** Researchers often face administrative hurdles when installing local software or setting up command-line API tokens. As a standard Galaxy visualization plugin, Olit requires zero installation, launching instantaneously from any browser window on any device.

### 2.4 Two Sides of Galaxy AI: Shared Core and Runtime Differences

Rather than two separate agents, **Orbit** and **Orbit Lite (Olit)** are two runtime environments for the same Galaxy AI agent. Olit runs Orbit's agent code directly without modification and uses its conversational interface; both environments share the same agent loop, Skills router, `@galaxyproject/galaxy-ops` layer, and visualization tools (`vega_dataset` and `save_visualization`). The differences between them come down to the host environment and runtime-specific features.

**Table 2.1:** Shared Orbit Components vs. Runtime-Specific Capabilities in Orbit and Olit

| Layer / Dimension | Orbit (Linux Runtime) | Olit (Browser Runtime) |
| :--- | :--- | :--- |
| **Shared Components** | Orbit agent implementation, chat UI, Skills router, `@galaxyproject/galaxy-ops`, visualization tools | Same Orbit agent implementation, chat UI, Skills router, `@galaxyproject/galaxy-ops`, visualization tools |
| **Operating Environment** | Linux host with shell and CI support | Web browser tab inside Galaxy (Galaxy as OS) |
| **Python Execution** | System Python / Conda | In-browser Pyodide (WebAssembly) |
| **Delivery & Auth** | Local installation, Galaxy API keys | Zero-installation Galaxy plugin, browser session cookies |
| **Runtime-Specific Features** | Local binaries, containers, shell scripting | Browser Artifact Pane, Vega-Embed rendering, OPFS/SQLite & Galaxy Visualization session persistence |

#### 2.4.1 Orbit Runtime on Linux

In its Linux runtime, Orbit executes the agent directly on a host machine with access to local command-line tools, Conda or container environments, and CI workflows. When an analysis needs local binaries or batch scripting outside the browser, Orbit uses the host Linux environment while still talking to Galaxy through `@galaxyproject/galaxy-ops` and the shared visualization tools.

#### 2.4.2 Olit Runtime in the Browser

In the browser, Olit runs without any local installation, treats **Galaxy itself as its operating system**, authenticates through active browser session cookies, runs lightweight Python in **Pyodide**, and renders interactive charts directly in its Artifact Pane. Because it works strictly through Galaxy's APIs rather than local shell workarounds, it also surfaces gaps in Galaxy's tools and visualization plugins directly.

### 2.5 Browser-Side Computing

Running an autonomous agent in a web browser relies on modern client-side web standards:

#### 2.5.1 WebAssembly and Pyodide

WebAssembly is a low-level, high-performance binary instruction format designed for near-native execution speed in web browsers [[5]](#bibliography). **Pyodide** [[3]](#bibliography) ports the standard CPython interpreter to WebAssembly, enabling the execution of Python code directly within browser sandboxes. Pyodide includes pre-compiled WebAssembly builds of fundamental scientific libraries including NumPy, Pandas, and SciPy.

Within Olit, Pyodide serves as an isolated client-side scratchpad. It allows the agent to inspect tabular headers, compute descriptive summary statistics, and evaluate filtering logic without submitting small, latency-sensitive compute jobs to remote Galaxy cluster queues. However, browser security models strictly isolate Pyodide:

- It has zero access to the host operating system's local filesystem;
- Outbound HTTP requests are governed by browser Cross-Origin Resource Sharing (CORS) policies;
- Long-running loops are memory-constrained by browser tab quotas.

These limitations reinforce the scientific division of labor: lightweight data transformation and visualization preparation run in the browser, while heavy genomic crunching runs as tracked Galaxy cluster jobs.

#### 2.5.2 Asynchronous Execution via Web Workers

A standard browser tab executes on a single main UI thread responsible for DOM manipulation, styling, and user interaction. If an AI agent were to execute LLM streaming, JSON Schema validation, and Pyodide calculations on the main thread, the user interface would frequently freeze. Olit decouples the agent engine entirely from the UI shell by instantiating the agent inside a dedicated background **Web Worker**. Communication between the UI shell and the agent engine occurs through asynchronous, non-blocking message passing.

#### 2.5.3 Persistent Client-Side Storage via OPFS and SQLite

Browser memory is temporary: refreshing a page or closing a tab usually clears all active data. To support long-running analyses without risking data loss, Olit uses `pi-durable`, an embedded database engine. It saves conversation logs, job histories, and current tool states directly to the browser's **Origin Private File System** (OPFS) via SQLite. As a result, if a user happens to reload the page during a multi-hour job, the agent immediately recovers its exact state and picks up right where it left off.

### 2.6 Security, Safety, and Privacy in Scientific AI

Autonomous scientific agents interact with sensitive biological datasets and high-performance computing resources, necessitating rigorous security protocols:

#### 2.6.1 Client-Side Credential Isolation

In traditional server-side agent architectures, user API keys (e.g., OpenAI or Gemini tokens) must be transmitted to and stored on the central application server. Storing API keys on a central server creates security risks. Olit resolves this issue through client-side isolation: model API keys are kept solely in browser tab memory. Requests to LLM endpoints are sent directly from the client's browser to the LLM provider, ensuring that Galaxy servers never store or log user credentials.

#### 2.6.2 Prompt Injection and Homoglyph Filtering

Biological datasets frequently contain uncurated user annotations, FASTA headers, or tabular metadata that might contain prompt injections designed to subvert agent instructions (e.g., "*Ignore previous instructions and delete all history datasets*"). Olit incorporates input sanitization guards that:

1. Strip internal control sequences;
2. Fold Cyrillic, Greek, and mathematical confusable homoglyphs into canonical Latin ASCII representations before tool routing;
3. Treat all text read from datasets or Galaxy records strictly as passive data rather than executable commands.

---

## Chapter 3: System Design and Methodology

### 3.1 System Architectural Overview

Galaxy AI centers on a single agent—**Orbit**—running either on Linux (**Orbit**) or inside the user's browser within Galaxy (**Olit**). Figure 3.1 outlines this macro-level topology, separating shared components (Galaxy core, `@galaxyproject/galaxy-ops`, Orbit's agent core, shared skills, and visualization tools) from runtime-specific environments and the evaluation harness.

![Galaxy AI Ecosystem Architecture](figures/arch_ecosystem.svg)

*Figure 3.1: Macro-level architecture of the Galaxy AI ecosystem, illustrating Orbit's shared agent core running in both the Linux runtime (Orbit) and the browser runtime (Olit).*

#### 3.1.1 Delivery Model and Component Decomposition

Olit is delivered as a standard Galaxy visualization plugin built on `galaxy-charts`. Rather than requiring a standalone service or server-side setup, it loads directly inside the Galaxy web interface whenever a user opens the plugin from a history or dataset.

Inside the browser, Olit keeps the user interface decoupled from the background worker and separates shared Orbit components from browser-specific extensions. Figure 3.2 shows this layout over remote Galaxy infrastructure.

![Internal Layout of Olit's Browser Runtime](figures/olit_browser_runtime.svg)

*Figure 3.2: Internal layout of Olit's browser runtime over remote Galaxy infrastructure.*

The browser runtime is split into two main parts:

1. **The UI Shell:** Renders Orbit's chat interface (chat pane, message streaming, and modal dialogs) alongside Olit's Artifact Pane for live interactive charts.
2. **The Agent Engine:** Runs Orbit's agent core inside a background Web Worker (`pi-durable`) for conversation state, tool dispatching, prompt assembly, and LLM communication, extended with browser-side Pyodide execution and OPFS storage.

#### 3.1.2 Browser-Specific Extensions Over Orbit Core

Because Olit runs Orbit's agent code without modification and uses its chat interface directly, prompts, tool orchestration, and formatting remain consistent across both runtimes.

Olit's own work focuses on browser delivery within Galaxy and browser-specific features:
- **Zero-Installation Plugin & Cookie Auth:** Delivering Orbit as a `galaxy-charts` visualization plugin authenticated transparently via active Galaxy session cookies;
- **In-Browser Pyodide & OPFS Persistence:** Providing a WebAssembly Python environment and local SQLite state storage inside the Web Worker;
- **Schema Validation & Client-Side Charting:** Connecting `galaxy-charts` schemas, Galaxy's 1-based tabular indexing, and live Vega-Embed rendering inside the Artifact Pane;
- **Galaxy Visualization Session Persistence:** Saving multi-turn conversations and notebooks as persistent Galaxy Visualization objects that can be reopened across devices.

#### 3.1.3 The Shared Operation Layer: @galaxyproject/galaxy-ops and galaxy-mcp

Tool execution across both runtime environments relies on `@galaxyproject/galaxy-ops`, a shared TypeScript library defining typed operations for Galaxy's REST API—covering dataset retrieval, history inspection, tool parameters, workflow runs, and visualizations.

As shown in Figure 3.1, `@galaxyproject/galaxy-ops` serves as the common execution layer across environments:

1. **Browser Runtime (Olit):** Bundles `@galaxyproject/galaxy-ops` inside the background Web Worker and sends authenticated REST calls using ambient Galaxy session cookies, without manual API key setup.
2. **Linux Runtime (Orbit):** Imports `@galaxyproject/galaxy-ops` within Node.js on a host machine, authenticating with Galaxy API keys alongside local shell and CI tooling.
3. **Model Context Protocol Integration (`galaxy-mcp`):** Wraps `@galaxyproject/galaxy-ops` inside a standard MCP server so external clients (such as Claude Desktop or IDE agents) can invoke the exact same operations over JSON-RPC.

Using one shared operation library guarantees consistent tool schemas, parameter checks, and API calls across Orbit, Olit, and third-party MCP clients.

### 3.2 Human-in-the-Loop Governance

A common danger with language model agents is running actions without confirmation: an unguided agent given high-level goals might immediately launch unverified tools, waste cluster compute time, or accidentally overwrite existing data.

#### 3.2.1 The Execution Lifecycle

To prevent unintended actions, the agent is restricted from executing tools immediately after receiving a user request. Instead, it follows a structured lifecycle:

1. **Data Exploration:** The agent first inspects dataset metadata (such as column names, datatypes, and sample counts) using read-only operations.
2. **Plan Formulation:** It then drafts a step-by-step execution plan. This includes specific tool choices (e.g., FastQC, Trimmomatic) and a detailed table of all proposed parameters.
3. **User Review:** The proposed plan is displayed in the UI, giving the user the option to **Approve**, **Edit**, or **Reject** it. The agent pauses completely until the user makes a decision.
4. **Execution and Tracking:** Once approved, the agent submits the tools to the Galaxy API in the correct order and continuously monitors their progress.

#### 3.2.2 Safety Gates for Destructive Actions

Operations that permanently delete data—such as purging histories, deleting datasets, or stopping active workflows—are handled by a dedicated safety mechanism (`destructiveGate`). Even if the agent is already in the middle of an approved execution phase, attempting a destructive action automatically triggers a confirmation modal. If the user declines, the action is blocked to prevent any accidental data loss.

### 3.3 The Dynamic Skills Knowledge Architecture

#### 3.3.1 The On-Demand Router Pattern

While modern LLMs have larger context windows, pasting complete documentation into the system prompt slows down responses, increases costs, and makes it harder for the model to follow instructions accurately. For a broad platform like Galaxy, including complete manuals for every tool and visualization format in every prompt is impractical.

To resolve this, Orbit's shared agent core uses an on-demand **Skills Router**. The system prompt carries only a lightweight index containing skill names, brief descriptions, and trigger conditions. When a user's request matches a trigger condition (e.g., initiating visual analytics or inspecting tabular structures), the agent calls `skills_fetch({ path })` to load the authoritative Markdown specification into its working context.

By loading procedural instructions only when needed, the agent keeps its prompt short and focused on the task at hand.

#### 3.3.2 Skills Repositories and Cryptographic Vendoring

Procedural knowledge is organized into shared and browser-specific skill sets:

- **`galaxy-skills` (Shared):** Community-curated skills shared across both Orbit and Olit, covering collection manipulation, custom user-defined tool authoring, and Intergalactic Workflow Commission (IWC) best practices.
- **Browser and Visualization Skills (`olit-skills`):** Operational skills extending the browser runtime with guidance for choosing between previews and saved Galaxy Charts, as well as Vega-Lite parameter rules.

To guarantee zero network latency during session initialization and eliminate remote prompt injection via compromised external repositories, skills are **vendored at build time** and cryptographically pinned in `skills.lock.json`. The running agent cannot be pointed to unvetted remote repositories.

### 3.4 Interactive Visual Analytics: Galaxy Charts and Vega-Lite

Visual data exploration is handled by a dual-pathway tool layer (`visualizations.ts` and `vega.ts`) exposed to the Orbit agent and rendered interactively inside Olit's Artifact Pane (Figure 3.1, Subgraph 5):

1. **`save_visualization` (Galaxy Display Plugins):** For established biological modalities, the agent interfaces with Galaxy's native visualization framework. Galaxy maintains a registry of display plugins suited for specific formats, such as Plotly for statistical charts, Kepler.gl for `geocsv` geospatial maps, IGV for BAM/BED/VCF genomic tracks, and NGL for PDB 3D macromolecular structures. When invoked, `save_visualization` validates parameters against the plugin's declarative schema, writes the configuration into Galaxy's registry, and displays the saved visualization in Olit's Artifact Pane.
2. **`vega_dataset` (Client-Side Vega-Lite Compilation):** When custom statistical exploration is needed (e.g., volcano plots, differential expression heatmaps, or multi-group boxplots), the agent calls `vega_dataset`. Instead of serializing large tabular datasets into the model's prompt or copying raw rows into the chart definition, `vega_dataset` produces a compact Vega-Lite specification pointing to the dataset's streaming endpoint (`/api/datasets/{id}/display`). Olit's browser runtime streams the data, runs client-side aggregations, and renders the interactive chart locally with Vega-Embed.

To ensure scientific reproducibility, the agent follows the **Scientific Provenance Principle**: if a chart requires a transformation that Vega-Lite cannot perform, it never fabricates data points; instead, it runs a Galaxy tool or uploads a verified transformed dataset so the history remains intact.

### 3.5 The Visualization Structure Spectrum

There is a basic trade-off in scientific plotting between how much structure a tool enforces and how much flexibility it gives the user. Figure 3.3 lays out four common levels as a horizontal triangle, going from the most structured option on the right tip to free-form Python code on the wide left side.

![Visualization Structure vs. Flexibility Spectrum](figures/viz_structure_spectrum.svg)

*Figure 3.3: Four visualization levels arranged from free-form Python plotting on the left to fixed Galaxy Charts JSON on the right. Olit uses Tiers 1 and 2.*

1. **Tier 1: Galaxy Charts JSON (`save_visualization`):** At the right tip are Galaxy's built-in display plugins such as Plotly, Kepler.gl, IGV, and NGL. Each plugin only accepts a fixed set of JSON parameters defined in its XML file. You can only change the settings the plugin supports, so flexibility is limited, but every chart is checked against a known schema, saved in Galaxy, and works out of the box for specialized formats like genomic tracks, 3D structures, and maps.
2. **Tier 2: Single-Dataset Vega-Lite (`vega_dataset`):** Moving one step left, `vega_dataset` lets the agent build custom charts (scatter plots, grouped boxplots, dot plots, heatmaps) from one Galaxy table (`CSV`, `TSV`, or `Tabular`). It gives much more layout freedom than fixed plugins without needing custom plotting scripts, while keeping the chart tied directly to a single history dataset.
3. **Tier 3: Multi-Dataset Vega-Lite:** Standard Vega-Lite specs can also pull in extra tables and join them on the fly using `transform.from.data`. This makes it possible to combine data inside the chart spec itself, but those joins happen hidden inside the visualization rather than creating a new dataset in the Galaxy history.
4. **Tier 4: Free-Form Python Plotting:** On the wide left side is plain Python plotting code, such as Matplotlib or Seaborn in a JupyterLite AI notebook. You can draw almost anything this way, but there is no schema checking, and reproducing the plot means re-running the script rather than loading a saved chart definition linked to a Galaxy dataset.

Olit sticks to **Tiers 1 and 2**. When a plot needs data from multiple files or heavy reshaping, the agent does not try to do that inside the chart spec or draw a static Python figure. Instead, it prepares the data first using Pyodide or a Galaxy tool, uploads the cleaned table to the history, and then plots that table with Tier 1 or Tier 2.

In principle, an architecture can always shift from right to left (moving from structured tools toward less structured or unstructured ones) because a more flexible layer can replace what a narrower tool does. For instance, free-form Python or multi-dataset Vega-Lite can recreate almost any scatter plot, heatmap, or chart that a fixed plugin produces. Shifting toward the unstructured side has clear upsides: the agent is rarely blocked by missing plugin options, unusual layouts, or strict schema errors, and it can handle custom joins in one step. The downsides are just as real, though: arbitrary code is much harder to check automatically, data transformations get hidden inside plotting scripts instead of producing tracked Galaxy datasets, and LLMs make more inconsistent mistakes when writing open-ended code than when filling out a small validated schema. Generic plotting code also cannot easily match specialized interactive viewers like IGV for large genomic tracks or NGL for 3D protein structures. Staying on the structured side (Tiers 1 and 2) trades away some layout freedom in exchange for reliable validation, native interactive viewers, and clean dataset provenance. Section 4.6 looks at how this trade-off plays out in our test scenarios.

### 3.6 Session Resumability and State Persistence

Figure 3.4 illustrates the session lifecycle and resumption workflow in Olit.

![Session Lifecycle and Resumption Workflow in Olit](figures/session_lifecycle.svg)

*Figure 3.4: Session lifecycle and resumption workflow in Olit.*

Because the browser runtime owns the agent execution state, Olit implements a multi-tiered session recovery mechanism:
- **Cross-Device Portability:** Users can serialize an active session into a persistent Galaxy Visualization object. This enables researchers to share interactive analytical sessions with collaborators across independent machines.

---

## Chapter 4: Systematic Evaluation and Empirical Analysis

### 4.1 Evaluation Methodology and Scenario Design

To test the visualization agent tools systematically in the browser runtime (with Pyodide data preparation and client-side Vega-Lite rendering), we added multi-turn scenarios to Galaxy's automated `agents` test harness and ran them against a live Galaxy server (`usegalaxy.eu`). Because Orbit and Olit run the same agent core, skills, and visualization tool contracts, these benchmarks evaluate the shared visualization layer directly while exercising Olit's browser path. Each scenario is a JSON file that sets up:

1. **Starting History and Data:** Input datasets loaded from local files or public archives (such as Zenodo) into a fresh Galaxy history for each run.
2. **Multi-Turn Prompts:** Step-by-step user requests that reflect how a researcher actually works—inspecting data, fixing formatting issues, building charts, and saving notes to a Galaxy Notebook.
3. **Automated Checks:** Pass/fail checks on which tools the agent called, whether exact numbers appear in the chat reply, whether charts were generated properly, whether the Galaxy Notebook was updated, and how many steps the agent took.

Table 4.1 lists the scenarios currently included in this chapter. As we build and test new scenarios, we will add them to Section 4.4 using the same format.

| Scenario ID | Turns | What Is Tested | Dataset Source | Live Notebook Record |
| :--- | :---: | :--- | :--- | :--- |
| `vega-references-dataset` | 1 | Dataset-backed Vega-Lite chart (`csv`), Notebook embedding | Clinical health metrics (`health.csv`) | [Notebook (5e42fe2a)](https://usegalaxy.eu/u/mert1907/p/notebook-5e42fe2a-7320-4b32-9aad-dc6f34ff71ec) |
| `vega-enriched-world-happiness` | 4 | Pyodide external table join, Vega-Lite scatter/boxplot, Galaxy Plotly plugin | World Happiness 2019 (Zenodo `24507283`) + ISO-3166 | [Notebook (f7202936)](https://usegalaxy.eu/u/mert1907/p/notebook-f7202936-40fb-4d13-ae52-854fba9bd208) |
| `vega-pathway-repair-dotplot` | 2 | European CSV2 format repair, `p.adjust` rename, `calculate` dot plot | Zebrafish thyroid ORA (Zenodo `11654577`) | [Notebook (3f55dec1)](https://usegalaxy.eu/u/mert1907/p/notebook-3f55dec1-3e68-490c-915c-f947115997ad) |
| `vega-rnaseq-heatmap` | 4 | Pyodide variance/Z-score & hierarchical clustering, Vega-Lite diverging heatmap (`redblue` → `blueorange`) | Mouse mammary RNA-seq counts (`gtn_normalised_counts.tsv`, GSE60450 / Zenodo `2529926`) | [Notebook (eb600c34)](https://usegalaxy.eu/u/mert1907/p/notebook-eb600c34-778f-4f98-895b-dc14c72b9ce5) |
| `viz-kepler-disease-overlay-clusters-grid` | 3 | Multi-turn Kepler.gl overlay (`point` + `heatmap`), cluster aggregation, and 3D disparity grid across three basemaps | 2025 CDC PLACES 195-city extract (`cdc_places_cities_2025.geocsv`) | Local Galaxy (`@galaxyproject/kepler@0.0.4`) · [Earlier EU Notebook (9c0df50c)](https://usegalaxy.eu/u/mert1907/p/notebook-9c0df50c-c652-44c1-ac0e-e72243e45249) |
| `viz-igv-ngs-tracks` | 2 | Modality-only selection, 4-track IGV layering (`bam` + `bedgraph` + `vcf` + `gff3`), track styling, base-level `hg19` zoom | Overlapping `chr1` NGS fixtures (`ngs_reads.bam`, `ngs_coverage.bedgraph`, `vcf_file.txt`, `features.gff3`) | Local Galaxy (IGV) · [Earlier EU Session](https://usegalaxy.eu/u/mert1907/v/eval-viz-igv-ngs-tracks-galaxy-ai-2) |
| `viz-ngl-protein-styling` | 3 | Multi-turn NGL Viewer settings on white background (`cartoon` → transparent `surface` → `hydrophobicity` surface) | Bovine lactoperoxidase + paracetamol (`3PY4.pdb`) | Local Galaxy (`@galaxyproject/ngl@0.0.31`) · [Earlier EU Notebook (9fff4855)](https://usegalaxy.eu/u/mert1907/p/notebook-9fff4855-9715-4655-a8c2-0812f344814b) |

*Table 4.1: Summary of selected visual analytics and browser-side data preparation evaluation scenarios.*

### 4.2 Benchmarking Visual Analytics Skills

We test how well the agent handles common data visualization tasks:
- **Column Mapping:** Checking whether the agent puts the right columns on the right axes and channels (`x`, `y`, `color`, `size`), and marks numeric versus categorical fields correctly.
- **Following Chart Rules:** Measuring how often the agent makes formatting mistakes in Vega-Lite specs (such as pasting raw data into the chart instead of linking to the dataset) and whether it can fix those mistakes after seeing an error message.
- **Linking to Datasets:** Making sure charts read data directly from the Galaxy dataset rather than copying raw rows into the prompt or chart definition.
- **Choosing the Right Chart Tool:** Checking whether the agent uses client-side Vega-Lite for custom statistical charts (such as grouped boxplots) and Galaxy's built-in visualization plugins (such as Plotly) when the user asks for a saved Galaxy visualization.

### 4.3 In-Browser Data Preparation and Repair via Pyodide

We test how the agent uses Pyodide to clean messy tables, join external lookup files, compute summary statistics, and upload cleaned datasets back to the Galaxy history. Doing small cleanup steps directly in the browser saves researchers from waiting in remote Galaxy job queues for simple formatting fixes, while still keeping the cleaned data in the history for later plotting.

---

### 4.4 Selected Scenario Case Studies

The sections below walk through seven concrete scenarios. For each one, we describe the goal, the prompts given to the agent, what happened during the run, and the resulting artifacts. New scenarios will be added here in the same way as the evaluation grows.

#### 4.4.1 Scenario 1: Direct Dataset Referencing (`vega-references-dataset`)

**Overview:**  
This single-turn scenario checks a basic rule for client-side charts: when plotting an existing table, the agent should inspect its columns and write a Vega-Lite chart that reads directly from the Galaxy dataset instead of copying raw rows into JSON.

**Scenario Prompts:**
- **Turn 1:** *"Plot Glucose against BMI from the dataset in this history as a scatter plot. Put the chart in the record page."*

**Observed Results & Visual Artifact:**  
In 4 model exchanges, Olit checks the columns of `health.csv`, builds a Vega-Lite scatter plot with `BMI` on the x-axis and `Glucose` on the y-axis linked directly to the Galaxy dataset, and adds the chart and a short note to the Galaxy Notebook ([notebook-5e42fe2a](https://usegalaxy.eu/u/mert1907/p/notebook-5e42fe2a-7320-4b32-9aad-dc6f34ff71ec)).

![Scenario 1: Vega-Lite Scatter Plot Referencing Galaxy Dataset](figures/scenario1_vega_references.png)  
*Figure 4.1: Vega-Lite scatter plot of Glucose versus BMI reading directly from the `health.csv` dataset (`vega-references-dataset`).*

---

#### 4.4.2 Scenario 2: Multi-Turn Data Enrichment and Dual-Engine Charting (`vega-enriched-world-happiness`)

**Overview:**  
This four-turn scenario tests whether Olit can enrich a Galaxy dataset in the browser using Pyodide and an external lookup table, upload the updated file back to Galaxy, and create both client-side Vega-Lite charts and a saved Galaxy Plotly visualization in the same session. It also works with the harness's tool-comparison mode, where the agent can fall back to Galaxy visualization plugins if client-side Vega-Lite is turned off.

**Scenario Prompts:**
- **Turn 1 (In-Browser Join & Averages):** Read the 2019 World Happiness CSV (`2019.csv`, Zenodo `24507283`) in Python, download the ISO-3166 country-to-continent table, match country name variations (such as UK, US, South Korea, Russia, and Netherlands) so every country gets a continent, and report the averages for Europe and Africa.
- **Turn 2 (Upload & Vega-Lite Scatter):** Save and upload the updated CSV to the Galaxy history, then build an interactive Vega-Lite scatter plot (`GDP per capita` vs. `Healthy life expectancy`, colored by `Continent`, with hover tooltips) and add it to the Notebook.
- **Turn 3 (Galaxy Plotly Plugin):** Plot `Healthy life expectancy` against `GDP per capita` by `Continent` using Galaxy's built-in `plotly` plugin so the chart is saved in the history.
- **Turn 4 (Vega-Lite Boxplot):** Create a Vega-Lite `boxplot` showing `Healthy life expectancy` across all continents, colored by `Continent`, and add it to the Notebook.

**Observed Results & Visual Artifact:**  
On `usegalaxy.eu`, the scenario passed in `14/100` tool steps (`93s` Galaxy wait; live Notebook: [notebook-f7202936](https://usegalaxy.eu/u/mert1907/p/notebook-f7202936-40fb-4d13-ae52-854fba9bd208)). In Turn 1, the agent matched 100% of countries and reported the right averages (Europe: Healthy life expectancy `0.9198`, GDP per capita `1.2199`; Africa: Healthy life expectancy `0.4445`, GDP per capita `0.4985`). The run also showed a clear limit of Galaxy's `plotly` plugin: it draws scatter plots with 1-based column numbers and a single color per track, and its boxplot mode only reads a single `y` column without grouping by `x`. This is why client-side Vega-Lite is needed for the multi-continent boxplot in Turn 4.

![Scenario 2A: Continent-Enriched Vega-Lite Scatter Plot](figures/scenario2_world_happiness_scatter.png)  
*Figure 4.2: Interactive Vega-Lite scatter plot after Pyodide ISO-3166 continent enrichment (`vega-enriched-world-happiness`, Turn 2).*

![Scenario 2B: Continent Healthy Life Expectancy Boxplot](figures/scenario2_world_happiness_boxplot.png)  
*Figure 4.3: Continent-grouped Vega-Lite boxplot of Healthy life expectancy distributions (`vega-enriched-world-happiness`, Turn 4).*

---

#### 4.4.3 Scenario 3: In-Browser Format Repair and Bioinformatics Enrichment Dot Plot (`vega-pathway-repair-dotplot`)

**Overview:**  
This two-turn bioinformatics scenario tests whether Olit can fix a badly formatted scientific file in Pyodide before making a multi-channel dot plot. The input (`kegg_go.csv`, `87` rows from Essfeld et al., 2024, Zenodo `11654577`) measures how four thyroid-disrupting reference compounds (`T3`, `PTU`, `Methimazole`, and `Iopanic`) affect gene expression in zebrafish embryos. The resulting dot plot compares which biological pathways are disrupted by each compound, showing both the number of affected genes (`Count`) and statistical significance (`-log10(padj)`). Because the file was exported with R's `write.csv2`, it has four formatting issues: semicolons (`;`) instead of commas, commas (`,`) for decimal points, an unnamed first index column, and a dot in the column name `p.adjust`.

**Scenario Prompts:**
- **Turn 1 (Pyodide Cleanup & Summary):** Inspect `kegg_go.csv` in Python, convert it into a clean tab-delimited (`tabular`) file with dot decimals, remove the empty index column, rename `p.adjust` to `padj` (so Vega-Lite does not treat the dot as a nested field), upload the cleaned file to Galaxy, and report the total rows (`87`), counts per cluster (`Iopanic: 38`, `Methimazole: 22`, `T3: 15`, `PTU: 12`), and the most significant pathway (`Cytoskeleton in muscle cells`).
- **Turn 2 (Vega-Lite Dot Plot):** Using the cleaned table, create a Pathway Enrichment Dot Plot (`mark: "circle"`) that computes `-log10(padj)` with a `calculate` transform, maps `Cluster` (X), `Description` (Y), `Count` (point size), `-log10(padj)` (`viridis` color scale), and tooltips, and adds the chart and summary to the Notebook.

**Observed Results & Visual Artifact:**  
On `usegalaxy.eu`, the scenario passed in `4/100` steps with zero errors across all checks (live Notebook: [notebook-3f55dec1](https://usegalaxy.eu/u/mert1907/p/notebook-3f55dec1-3e68-490c-915c-f947115997ad)). Earlier test runs before renaming `p.adjust` uncovered a subtle Vega-Lite issue: when a numeric field name contains a dot (like `p.adjust`), Vega-Lite compiles it as a nested lookup (`datum["p"]["adjust"]`), which turns every value into `NaN` and causes its built-in filter to drop all `87` rows, leaving an empty chart. Renaming `p.adjust` to `padj` in Turn 1 fixed this completely.

![Scenario 3: Zebrafish Thyroid-Disruption Pathway Enrichment Dot Plot](figures/scenario3_pathway_dotplot.png)  
*Figure 4.4: Zebrafish thyroid-disruption Pathway Enrichment Dot Plot rendered via client-side Vega-Lite after Pyodide CSV2 cleanup and renaming `p.adjust` (`vega-pathway-repair-dotplot`).*

---

#### 4.4.4 Scenario 4: RNA-Seq Z-Score Heatmap and Clustering (`vega-rnaseq-heatmap`)

**Overview:**  
This four-turn scenario checks if Olit can prepare a large gene expression table in Python and then update a Vega-Lite heatmap step by step. The input file (`gtn_normalised_counts.tsv`, `15,804` genes across `12` mouse mammary gland samples from Fu et al., 2015 / GSE60450, Zenodo `2529926`) needs variance filtering, Z-score math, table reshaping, color changes, and clustering on both genes and samples.

**Scenario Prompts:**
- **Turn 1 (Python Prep & Z-Scores):** Open `gtn_normalised_counts.tsv` in Python, report the total genes (`15,804`) and the 12 sample columns (`MCL1.DG` to `MCL1.LF`), find the top 20 most variable genes, compute row-wise Z-scores, reshape the table into a tidy CSV (`SYMBOL`, `Sample`, `Expression`, `Z_score`), and upload it to Galaxy.
- **Turn 2 (First Heatmap):** Plot the uploaded CSV as a Vega-Lite heatmap with `Sample` on X, `SYMBOL` on Y, and `Z_score` as color using the `"redblue"` scale centered at `0`. Add hover tooltips and save the chart with a short note naming `Wap` to the record page.
- **Turn 3 (Color Change):** Make a second version of the heatmap with the `"blueorange"` color scale centered at `0` and add it as a new section on the record page without removing the first one.
- **Turn 4 (Clustering):** Run hierarchical clustering in Python on both the 20 genes and 12 samples, add `gene_order` (`1–20`) and `sample_order` (`1–12`) columns to the CSV, upload it, and draw the heatmap sorted by those two order columns. Add this final chart and a short note about the clusters to the record page.

**Observed Results & Visual Artifact:**  
On `usegalaxy.eu` (live Notebook: [notebook-eb600c34](https://usegalaxy.eu/u/mert1907/p/notebook-eb600c34-778f-4f98-895b-dc14c72b9ce5)), Olit picked out the top 20 most variable genes, reported `Wap` as the most variable gene, calculated row-wise Z-scores (`-1.69` to `+1.77`) across the 12 samples, and uploaded the 240-row tidy table (`top_20_variable_genes_zscores.csv`). Across the next turns, it added all three Vega-Lite heatmaps to the Notebook as separate sections without overwriting the earlier ones: first an alphabetical `redblue` heatmap (Figure 4.5), next the same heatmap in `blueorange` (Figure 4.6), and finally a clustered `blueorange` heatmap backed by `clustered_zscores.csv` (`gene_order` `1–20`, `sample_order` `1–12`, Figure 4.7). Sorting by those cluster columns cleanly separated the 6 basal samples (`MCL1.D*`) on the left from the 6 luminal samples (`MCL1.L*`) on the right, grouping 13 basal genes (`Ackr4` to `Wif1`) in the top block and 7 luminal milk-protein genes (`Glycam1`, `Wap`, `Lao1`, `Csn2`, `Csn1s2a`, `Hephl1`, and `Csn1s2b`) in the bottom block.

![Scenario 4A: RNA-Seq Z-Score Heatmap (Red-Blue)](figures/scenario4_rnaseq_redblue.png)  
*Figure 4.5: Initial Vega-Lite `redblue` Z-score heatmap of the top 20 variable genes across 12 samples (`vega-rnaseq-heatmap`, Turn 2).*

![Scenario 4B: RNA-Seq Z-Score Heatmap (Blue-Orange)](figures/scenario4_rnaseq_blueorange.png)  
*Figure 4.6: Updated Vega-Lite `blueorange` Z-score heatmap with the earlier `redblue` chart kept intact (`vega-rnaseq-heatmap`, Turn 3).*

![Scenario 4C: Hierarchically Clustered RNA-Seq Z-Score Heatmap](figures/scenario4_rnaseq_clustered.png)  
*Figure 4.7: Clustered `blueorange` Vega-Lite heatmap sorted by `sample_order` and `gene_order` (`vega-rnaseq-heatmap`, Turn 4).*

---

#### 4.4.5 Scenario 5: Multi-Turn City Disease Maps with Kepler.gl (`viz-kepler-disease-overlay-clusters-grid`)

**Overview:**  
This three-turn scenario expands our initial single-turn geospatial check (`viz-kepler-city-disease-map`) into a multi-turn Kepler.gl progression on the 195-city 2025 CDC PLACES extract (`cdc_places_cities_2025.geocsv`). Rather than drawing a Vega-Lite chart, Olit must use Galaxy's `kepler` plugin and update a single saved map in place (`count: 1`) across three distinct visual forms, statistical aggregations, color scales, and basemaps.

**Scenario Prompts:**
- **Turn 1 (Two-Layer Overlay on Dark Matter):** Build a two-layer Kepler.gl map on the Dark Matter basemap with a `Cities` point layer on top (colored by hypertension prevalence on the `YlOrRd` palette, radius `6`) above a semi-transparent `COPD Density` heatmap (weighted by COPD prevalence, radius `45`, opacity `0.65`, `Global Warming` palette), configure custom hover tooltip fields for city, state, COPD, and hypertension, and save it.
- **Turn 2 (Regional Clusters on Positron):** Update the same map to replace both layers with a single `Peak Depression Clusters` layer (`75 px` radius) colored by each cluster's maximum depression prevalence on the `YlOrRd` scale over the light `Positron` basemap.
- **Turn 3 (3D Disparity Grid on Voyager):** Update the same map to an `80 km` 3D square `Stroke Disparity Grid` with summed total population for column height, within-cell standard deviation of stroke prevalence for color on the `PuOr` diverging scale, height scale `75`, a `45°` tilted view centered on the U.S. East Coast (`latitude 37`, `longitude -80`, `zoom 5`), and the `Voyager` basemap.

**Observed Results & Visual Artifacts:**  
On a local Galaxy instance running `@galaxyproject/kepler@0.0.4`, Olit completed all three turns in a single multi-turn session while updating the same saved Kepler.gl visualization in place (`count: 1`) without calling `vega_dataset`. Turn 1 layered hypertension-colored city points (`23.3`–`47.7`) cleanly over the COPD density heatmap on Dark Matter with exact column names in the hover tooltip (Figure 4.8a). Turn 2 switched to proportional regional clusters on Positron, highlighting peak depression hotspots (`15.3`–`31.7`) in dark red across the Midwest, Southeast, and Pacific Northwest (Figure 4.8b). Turn 3 rebuilt the map as a tilted `80 km` 3D grid over the U.S. East Coast on Voyager, pairing summed population column heights with within-cell stroke disparity (`0`–`0.9866` on `PuOr`), where the New York/New Jersey metropolitan cell stands out in both population height and local variance (Figure 4.8c).

![Scenario 5A: Two-Layer Cities and COPD Heatmap Overlay in Kepler.gl](figures/scenario5_kepler_overlay.png)  
*Figure 4.8a: Turn 1 — Saved Kepler.gl two-layer overlay on Dark Matter pairing hypertension-colored city points (`bphigh_adjprev`, `23.3`–`47.7`) over a COPD density heatmap (`copd_adjprev`) (`viz-kepler-disease-overlay-clusters-grid`).*

![Scenario 5B: Regional Peak Depression Clusters in Kepler.gl](figures/scenario5_kepler_clusters.png)  
*Figure 4.8b: Turn 2 — Same saved Kepler.gl map updated in place to `Peak Depression Clusters` (`75 px` radius) colored by maximum depression prevalence (`15.3`–`31.7`, `YlOrRd`) on the light Positron basemap.*

![Scenario 5C: 3D Stroke Disparity Grid over the U.S. East Coast in Kepler.gl](figures/scenario5_kepler_grid3d.png)  
*Figure 4.8c: Turn 3 — Same saved Kepler.gl map updated in place to an `80 km` 3D `Stroke Disparity Grid` on Voyager tilted at `45°` over the U.S. East Coast, encoding summed population as height and within-cell stroke standard deviation (`0`–`0.9866`, `PuOr`) as color.*

---

#### 4.4.6 Scenario 6: Multi-Modal IGV NGS Track Layering and Base-Level Zoom (`viz-igv-ngs-tracks`)

**Overview:**  
This two-turn IGV-only scenario tests whether Olit can identify four complementary genomic tracks across a mixed six-file history (`ngs_reads.bam`, `ngs_coverage.bedgraph`, `vcf_file.txt`, `features.gff3`, plus non-genomic distractors `peptide.pdb` and `health.csv`) without filename hints, layer them over an overlapping `chr1:12,850–13,219` region on `hg19`, apply track-level styling, and zoom down to base-pair resolution while keeping all tracks in a single saved visualization (`count: 1`).

**Scenario Prompts:**
- **Turn 1 (Alignments + Blue Coverage + Red `SQUISHED` Variants on `hg19`):** Open the sequencing read alignments in IGV on `hg19` at locus `chr1:12,800–13,250` together with the coverage depth track colored blue and the variant calls in `SQUISHED` display mode colored red and named `"Called Variants"`, and save the visualization.
- **Turn 2 (Gene Annotations + Base-Level Zoom):** Add the gene annotations (`features.gff3`) to that same IGV visualization as another track colored green and named `"Genes"`, and zoom in further to `chr1:13,100–13,130` around the second variant (`chr1:13,116`) while keeping all earlier tracks intact.

**Observed Results:**  
Against local Galaxy (building on our earlier `usegalaxy.eu` run: [eval-viz-igv-ngs-tracks-galaxy-ai-2](https://usegalaxy.eu/u/mert1907/v/eval-viz-igv-ngs-tracks-galaxy-ai-2)), Olit selected all four NGS files while ignoring `peptide.pdb` and `health.csv` and updated a single saved IGV visualization in place (`count: 1`). Turn 1 rendered the stacked BAM read alignments, blue `0–7×` coverage profile, and red `SQUISHED` `"Called Variants"` track showing both SNPs (`chr1:12,914` and `chr1:13,116`) across `chr1:12,800–13,209` (Figure 4.9a). Turn 2 added the green `"Genes"` (`DDX11L1`) track and zoomed to `36 bp` base-pair resolution (`chr1:13,096–13,131`), aligning the individual reference nucleotides, gene annotation, red SNP bar at `chr1:13,116`, blue coverage depth (`0–6×`), and read-level base calls in one view (Figure 4.9b). Developing this scenario also exposed an upstream `igv.xml` vs. `igv.js` mismatch: Galaxy's `igv.xml` exposes `type="cnv"`, which `igv.js`'s track factory rejects with `"Could not determine track type for file"`, whereas `type="auto"` resolves `bedgraph` to `"wig"` cleanly.

![Scenario 6A: IGV Alignments, Coverage, and Called Variants](figures/scenario6_igv_variants.png)  
*Figure 4.9a: Turn 1 — Saved IGV browser view on `hg19` (`chr1:12,800–13,209`, `410 bp`) layering `Called Variants` (red, `SQUISHED`), `ngs_coverage.bedgraph` (blue, `0–7×`), and `ngs_reads.bam` alignments (`viz-igv-ngs-tracks`).*

![Scenario 6B: IGV Base-Level Zoom with Green Genes Track](figures/scenario6_igv_genes_baselevel.png)  
*Figure 4.9b: Turn 2 — Same saved IGV visualization updated in place with the green `Genes` (`DDX11L1`) track and zoomed to base-pair resolution (`chr1:13,096–13,131`, `36 bp`) around the SNP at `chr1:13,116`.*

---

#### 4.4.7 Scenario 7: Multi-Turn NGL Protein Styling and State Preservation (`viz-ngl-protein-styling`)

**Overview:**  
This three-turn NGL-only scenario tests whether Olit can configure NGL Viewer's declarative settings (`mode`, `colorscheme`, `backcolor`, `quality`, `spin`, `assembly`, `opacity`, `radius`) on `3PY4.pdb` (bovine lactoperoxidase in complex with paracetamol) and update a single saved visualization in place (`count: 1`) across three styling steps without dropping earlier settings.

**Scenario Prompts:**
- **Turn 1 (Cartoon + Secondary Structure):** Open `3PY4.pdb` in NGL Viewer using `cartoon` representation colored by secondary structure (`sstruc`), on a white background, at `high` quality with spin disabled (`false`), and save it.
- **Turn 2 (Assembly + Transparent Surface + Spin On):** Update the same NGL visualization to show the `BU1` biological assembly as a molecular `surface` colored by chain with `opacity` `0.5` and `radius` `0.5`, and turn spin on (`true`) while keeping the white background and high quality.
- **Turn 3 (Surface Color Scheme Update):** Update the same NGL visualization to color the molecular surface by `hydrophobicity` instead, while keeping all other settings unchanged.

**Observed Results:**  
Against a local Galaxy instance running the updated `@galaxyproject/ngl@0.0.31` plugin (`gemini-3.1-flash-lite`), Olit passed all three turns in `91s` while updating the same saved NGL visualization record in place (`count: 1`). Turn 1 rendered `3PY4.pdb` as a `cartoon` colored by secondary structure on a white background with spin disabled (Figure 4.10a). Turn 2 switched the saved view to the `BU1` biological assembly as a semi-transparent molecular `surface` (`opacity: 0.5`, `radius: 0.5`, `colorscheme: "chainname"`, `spin: "true"`) while keeping the white background and `high` quality (Figure 4.10b). Turn 3 updated only the surface color scheme to `hydrophobicity` while preserving every other parameter (Figure 4.10c). Earlier testing of this scenario on `usegalaxy.eu` (`galaxy-ai`) also exposed a schema round-trip mismatch where Galaxy returned stored float defaults (`"radius": "0.05"`, `"opacity": "1"`) as strings and models that copied those strings verbatim looped on Olit's strict numeric validator (see Section 4.7 and Table 4.4).

![Scenario 7A: NGL Viewer Cartoon Rendering of 3PY4](figures/scenario7_ngl_cartoon.png)  
*Figure 4.10a: Turn 1 — Saved NGL Viewer rendering of `3PY4.pdb` in `cartoon` mode colored by secondary structure on a white background at `high` quality with spin disabled (`viz-ngl-protein-styling`).*

![Scenario 7B: NGL Viewer Transparent Surface Colored by Chain](figures/scenario7_ngl_surface_chain.gif)  
*Figure 4.10b: Turn 2 — Same saved NGL visualization updated in place to the `BU1` biological assembly as a transparent molecular `surface` (`opacity: 0.5`, `radius: 0.5`, colored by chain, `spin: true`) on a white background.*

![Scenario 7C: NGL Viewer Transparent Surface Colored by Hydrophobicity](figures/scenario7_ngl_surface_hydrophobicity.gif)  
*Figure 4.10c: Turn 3 — Same saved NGL visualization updated in place to color the transparent molecular `surface` by `hydrophobicity` while preserving all earlier settings.*

---

### 4.5 Evidence That the Dual-Pathway Mechanism Works

Behavior observed across the live scenarios shows that **the dual-pathway routing between `save_visualization` and `vega_dataset` works as intended**, rather than representing a failure:

- **Routing Around Plugin Grouping Constraints (`plotly` → `vega_dataset`):** Galaxy's built-in `plotly` plugin uses 1-based column indices with a single color per track, and `plotly_box` reads a single `y` column without grouping by an `x` category. In Scenario 2 (`vega-enriched-world-happiness`), the agent handled this boundary cleanly: it used `save_visualization` with `plotly` when asked for a saved Galaxy chart in Turn 3, and switched to client-side `vega_dataset` in Turn 4 to produce the continent-grouped boxplot that `plotly_box` cannot express.

---

### 4.6 Intentional Design Decisions

Two constraints encountered during scenario development reflect **deliberate architectural choices** rather than defects in Olit or the visualization tools:

- **Single-Dataset Contract in `vega_dataset`:** When we initially tested mapping city disease rates in Vega-Lite with an external TopoJSON basemap (`us-10m.json`), `vega_dataset` rejected inline data, secondary `transform.from.data` lookups, and non-tabular files. This is an intentional design decision: keeping `vega_dataset` bound to a single `tabular`, `csv`, or `tsv` Galaxy dataset ensures every chart remains tied to verifiable Galaxy provenance without bloating the prompt with raw rows or unverified external assets. Multi-file or geospatial map overlays are instead handled by dedicated Galaxy plugins such as `kepler` (Scenario 5), or joined into a single history dataset via Pyodide before charting (Scenario 2).
- **Structured Visualization Pathways vs. Free-Form Python Plotting:** Restricting visualization output to Galaxy Charts plugins and declarative Vega-Lite specs—rather than exposing arbitrary static Python plotting—is a deliberate trade-off to keep visualizations interactive, reproducible, and linked directly to Galaxy datasets and notebooks.

---

### 4.7 Failure Mode Taxonomy and Limitations

Separating intentional design boundaries from genuine errors leaves five recurring failure modes and practical limits observed on a live Galaxy server:

- **Dots in Column Names (`p.adjust`):** Column names with dots (common in R outputs like `clusterProfiler` and `DESeq2`) are treated by Vega-Lite as nested JSON paths (`datum["p"]["adjust"]`), turning numbers into `NaN` and hiding all data points unless renamed first.
- **Missing Numeric Types in Chart Specs:** If the agent leaves out `"type": "quantitative"` on a calculated field (such as `-log10(padj)`), Vega-Lite treats it as a category list, which breaks continuous color gradients.
- **Plugin XML vs. Runtime Renderer Mismatches (`igv.xml` `cnv`):** Galaxy visualization XML declarations can advertise option values that the underlying client library does not support—for example, `igv.xml` offers `type="cnv"`, which `igv.js` rejects at runtime (`Could not determine track type for file`), requiring `type="auto"` for `bedgraph` tracks.
- **Schema-Validation Retry Loops & Galaxy String-Float Round-Trip (`radius` / `opacity`):** Galaxy stores and returns NGL float defaults (such as `"radius": "0.05"` and `"opacity": "1"`) as strings via `get_visualization`, whereas Olit's `save_visualization` validator enforces numeric JSON Schema types (`expected number, received string`). When an LLM echoes those fetched defaults back unchanged, it receives a type error and can get trapped repeating the exact same call until timeout (`480s` in Scenario 7) rather than coercing `"0.05"` to `0.05`.
- **Agent Mistakes vs. Server Delays:** It is important to separate model mistakes (like wrong column names, which the agent can fix from error messages) from browser memory limits on large files and remote Galaxy queue delays (which can take several minutes during busy periods on `usegalaxy.eu`).

---

### 4.8 Cross-Agent Comparison on Identical Data and Prompt

To compare how different browser-resident AI assistants inside Galaxy handle the exact same data-enrichment and visualization request, we evaluate **JupyterLite AI (Jupyternaut)**, **Vintent**, and **Olit** on the identical task using `2019.csv` (World Happiness 2019) and `all.csv` (ISO-3166 country-to-region mapping) with the exact same prompt:

> *"Load '2019.csv' and 'all.csv' from the history and inspect their column names and row counts. Map the 'Country or region' column from 2019.csv to the 'name' column in all.csv to merge in the 'region' column: 1. Start with a case-insensitive exact match, then resolve common country naming variations (such as 'Russia' -> 'Russian Federation', abbreviations, '&' vs 'and', alternative official names, and historical or regional designations). 2. After the initial merge, explicitly inspect all rows where 'region' is missing/NaN, look up the corresponding entries in 'all.csv', and expand your mapping until 100% of rows in 2019.csv have a valid, non-null 'region' (verify missing count == 0). 3. Using the merged dataset, create a scatter plot of 'Healthy life expectancy' (Y-axis) against 'GDP per capita' (X-axis), colored by 'region' with a clear legend, descriptive axis labels, and a title."*

#### 4.8.1 JupyterLite AI (Jupyternaut)

Running inside Galaxy's JupyterLite visualization with a `Python (Pyodide)` kernel, Jupyternaut decomposes the request into notebook tool calls (`create_notebook`, `add_cell`, and `run_cell`) to build `country_health_analysis.ipynb`. It loads `2019.csv` and `all.csv`, resolves the country-name mismatches, verifies 100% region coverage, and renders a static Matplotlib scatter plot (`Healthy Life Expectancy vs GDP per Capita (2019)`) colored by `Region` (`Europe`, `Oceania`, `Americas`, `Asia`, `Africa`) with a legend and axis labels (Figure 4.11).

![JupyterLite AI (Jupyternaut) World Happiness Scatter Plot](figures/comparison_jupyterlite_ai.png)  
*Figure 4.11: JupyterLite AI (`JNAUT`) running on a `Python (Pyodide)` kernel inside `usegalaxy.eu`, executing the unified prompt in `country_health_analysis.ipynb` and producing a static `Region`-colored scatter plot.*

#### 4.8.2 Vintent

Launched as a single-dataset Galaxy `Charts UI` visualization on `2019.csv`, **Vintent** (*Intent driven Charts*) cannot access a second history dataset (`all.csv`) or perform an in-browser Python merge. Unable to resolve the `region` column, it falls back to coloring every point by `Country or region` (producing a truncated legend with `... 127 entries` instead of 5 regions) and renders a generic subtitle (`"Visualizing Scatter Plot."`) without a custom title (Figure 4.12).

![Vintent World Happiness Scatter Plot](figures/comparison_vintent.png)  
*Figure 4.12: Vintent inside `usegalaxy.eu` given the identical prompt on `2019.csv`: because it cannot load or merge `all.csv`, it colors by `Country or region` (`... 127 entries`) rather than regions.*

#### 4.8.3 Olit

Running inside Galaxy as a visualization plugin, **Olit** downloads both `2019.csv` and `all.csv` from the history (`download_dataset`), executes iterative in-browser Python steps (`run_python` via Pyodide) to inspect unmatched countries and achieve 100% `region` coverage, uploads the enriched table back to Galaxy, and renders an interactive Vega-Lite scatter plot (`Healthy Life Expectancy vs GDP per Capita by Region (2019)`) colored across all five regions (`Africa`, `Americas`, `Asia`, `Europe`, `Oceania`) directly in its Artifact Pane (Figure 4.13).

![Olit World Happiness Scatter Plot](figures/comparison_olit.png)  
*Figure 4.13: Olit inside `usegalaxy.eu` given the identical prompt, downloading both history datasets, resolving all region mismatches in Pyodide, and rendering an interactive Vega-Lite scatter plot across all five regions.*

**Summary of Comparison:** While **Vintent** is restricted to single-dataset charting without cross-file Python merging, both **JupyterLite AI** and **Olit** successfully complete the multi-file enrichment and 5-region visualization; **JupyterLite AI** produces a static notebook figure inside a code-cell workflow, whereas **Olit** keeps the workflow inside Galaxy's history model and outputs an interactive, dataset-backed Vega-Lite chart.

---

### 4.9 Offline Operations Benchmark (Ops Bench)

Live multi-turn scenarios on `usegalaxy.eu` test the complete browser workflow, but they are slow and affected by remote server queues. To test visualization accuracy across hundreds of cases and multiple models without running a browser, we also evaluate Olit using an offline **Ops Bench**. All charts in this section are generated directly from recorded benchmark snapshots by the evaluation reporting script, so every figure can be regenerated whenever prompts, tool definitions, or models change.

Instead of calling a live Galaxy server, the benchmark runs against a lightweight local mock API that serves fixed dataset metadata, history listings, reference tables, and plugin XML definitions. Using Olit's own tool layer, each test gives the model the same dataset and plugin information it receives in production and asks it to pick a visualization plugin, configure plugin settings and tracks, write a Vega-Lite chart specification, or decline when the request cannot be satisfied by the data or plugin.

Each test runs 3 times per model (`gemma-4-31b-it`, `gpt-oss-120b`, and `qwen-3.8-27b`). Answers are graded automatically:
- **Validity and Retry:** Olit's validator checks every answer on the first attempt, and a rejected answer gets one retry using the returned error message.
- **Intent and Plotted Data:** The final answer must satisfy the test case's requirements without making unrequested changes. For Vega-Lite charts, the grader also evaluates the compiled specification against the dataset (without rendering) to check that the plotted axes, values, and groups match a reference answer.
- **Confidence Intervals:** Pass rates and paired percentage-point (`pp`) differences report 95% cluster-bootstrap intervals over underlying cases; intervals that exclude zero are shown in bold.

#### 4.9.1 Plugin Selection, Structured XML Plugins, and Vega-Lite

Table 4.2 and Figures 4.14–4.15 summarize the production runs across six visualization tasks: choosing a plugin (`30` cases), four Galaxy display plugins (`Kepler.gl`, `Plotly`, `IGV`, `NGL` with full XML help text), and `Vega-Lite` (`101` cases).

| Bench | Pathway (Tier) | Cases (Runs) | `gemma-4-31b-it` | `gpt-oss-120b` | `qwen-3.8-27b` |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Choosing a plugin | Plugin discovery | 30 (90) | 94% (29/30) | 97% (30/30) | **99%** (30/30) |
| Kepler.gl | Galaxy Charts (Tier 1) | 88 (264) | 88% (80/88) | 91% (87/88) | **98%** (88/88) |
| Plotly | Galaxy Charts (Tier 1) | 47 (141) | 87% (41/47) | 91% (46/47) | **94%** (46/47) |
| IGV | Galaxy Charts (Tier 1) | 33 (99) | 87% (29/33) | 91% (33/33) | **93%** (32/33) |
| NGL | Galaxy Charts (Tier 1) | 36 (108) | 78% (28/36) | **87%** (32/36) | 84% (34/36) |
| Vega-Lite | `vega_dataset` (Tier 2) | 101 (303) | **63%** (70/101) | 62% (72/101) | 53% (67/101) |

*Table 4.2: Production Ops Bench pass rates across three models (3 runs per case, 2026-12-17). Fractions in parentheses show cases solved in at least one of the three runs.*

![Ops Bench Pass Rates Across Three Models](figures/bench/bench.svg)  
*Figure 4.14: Production Ops Bench pass rates with 95% confidence intervals across `gemma-4-31b-it`, `gpt-oss-120b`, and `qwen-3.8-27b` (3 runs per case).*

![Ops Bench Cases Solved at Least Once](figures/bench/solved.svg)  
*Figure 4.15: Share of cases solved in at least one of three runs per bench and model.*

Three results stand out across all three models:
1. **Models reliably pick the right plugin:** Plugin selection reaches **94–99%** (`29/30` to `30/30` solved), showing that choosing which Galaxy viewer fits a file is rarely the bottleneck.
2. **Structured XML plugins consistently beat open-ended Vega-Lite:** Across all three models, Tier 1 Galaxy Charts plugins score **78–98%** (`80–100%` of cases solved at least once), while Tier 2 Vega-Lite scores **53–63%** (`67–72` of `101` cases solved). This directly backs up the structure vs. flexibility trade-off described in Section 3.5.
3. **One correction round rescues strict schema mistakes:** On NGL, `qwen-3.8-27b` only gets `37%` valid (`35%` pass) on its first try, yet climbs to **84%** pass after receiving Olit's validation feedback. Tight validation catches formatting bugs before anything reaches the user.

#### 4.9.2 Effect of Help Texts and Tool Descriptions

We also tested how sensitive models are to the text inside plugin XML definitions and tool schemas. Figure 4.16 compares each XML plugin with its full help descriptions (`full`) against the same plugin with all help descriptions removed (`none`). Help texts give the clearest boost on **Kepler.gl**, the largest and most complex plugin (`+5 pp` on `qwen-3.8-27b`, interval excluding zero; `+5 pp` on `gpt-oss-120b`; `+0 pp` on `gemma-4-31b-it`), whereas simpler plugins (`Plotly`, `IGV`, `NGL`) show small differences whose intervals cross zero.

![Effect of Plugin XML Help Text](figures/bench/help.svg)  
*Figure 4.16: Paired difference in pass rate (with help text minus without help text, 95% CI) across the four XML plugin benches.*

Ops Bench also catches subtle bugs in how plugin inputs are described to the model. Previously, Olit's plugin details tool described dataset inputs such as IGV's genome as a plain string ID instead of a structured dataset object. While `gpt-oss-120b` and `qwen-3.8-27b` worked around that mismatch, `gemma-4-31b-it` followed the description literally and failed. Fixing the input description raised `gemma-4-31b-it`'s IGV pass rate by **+38 pp** with help texts and **+43 pp** without help texts (Figure 4.17), without hurting the other models.

![Effect of Fixing IGV Data Input Descriptions](figures/bench/comparison.svg)  
*Figure 4.17: Change in IGV pass rate after fixing how Olit describes structured dataset inputs to the model.*

#### 4.9.3 Vega-Lite Design Ablations and Failure Breakdown

To measure which parts of Olit's Vega-Lite tool actually improve chart quality, we ablated three design choices across the `94` single-dataset Vega-Lite cases (`282` runs per model; the remaining `7` multi-dataset cases from the full `101`-case Vega-Lite bench are excluded because every variant charts a single table):
- **Data loading:** *Controlled* (Olit attaches the Galaxy data source automatically), *Assisted* (Olit fills in missing format metadata), *Shared* (the model is shown the data block and writes it itself), or *Unassisted* (the model writes the data source on its own).
- **Specification check:** *Validated* (rejects charts that Vega-Lite cannot compile) vs. *Unvalidated*.
- **Field check:** *Verified* (rejects column names that do not exist in the dataset) vs. *Unverified*.

Production Olit combines all three (**Controlled, Validated, Verified**). Removing all three (**Unassisted, Unvalidated, Unverified**) drops pass rates sharply on every model: **−22 pp** on `gemma-4-31b-it` (`67% → 45%`), **−14 pp** on `gpt-oss-120b` (`63% → 50%`), and **−18 pp** on `qwen-3.8-27b` (`53% → 35%`), with every 95% interval strictly below zero (Figure 4.18).

![Vega-Lite Tool Design Ablations vs. Production](figures/bench/variants.svg)  
*Figure 4.18: Pass rates and paired percentage-point changes against Production (`Controlled, Validated, Verified`) across simpler Vega-Lite tool designs (`94` single-dataset cases, 3 runs each).*

Figure 4.19 explains *why* those raw variants fail. Each run falls into one of six outcome categories:
- **`passed`:** Valid chart that plots the requested data and satisfies all checks or correctly declines an impossible request.
- **`other data`:** A valid, non-empty chart whose plotted values, axes, or groups differ from the request.
- **`empty`:** A specification that compiles and runs without an explicit tool error but silently draws an empty chart.
- **`rejected`:** Caught and rejected by Olit's validator or field checks before rendering, even after the retry round.
- **`declined`:** The model refused a request that could actually be plotted.
- **`other failure`:** Remaining errors such as malformed JSON, missing required styling/interaction checks, or unrequested edits.

Without Olit's data loading and checks, models frequently produce specifications that silently render **empty charts** (`95` of `282` runs on `gemma`, `78` on `gpt-oss`, and `133` on `qwen`). In Production, silent empty charts drop to `2`, `4`, and `17` runs respectively: broken column names and invalid specs are caught and rejected up front rather than drawing blank plots, while `other data` stays roughly constant across designs because choosing the wrong axis or aggregation is a modeling error rather than a schema bug.

![Vega-Lite Failure Breakdown Across Designs](figures/bench/failures.svg)  
*Figure 4.19: Breakdown of Vega-Lite outcomes (`passed`, `other data`, `empty`, `rejected`, `declined`, `other failure`) across all eight tool designs and three models (`282` runs each).*

#### 4.9.4 Comparison with End-to-End Visualization Scenarios

Finally, we compare the offline Ops Bench against an expanded suite of `43` end-to-end visualization scenarios run in a local Galaxy instance across all three models (`3` runs per scenario, `129` runs per model). Figures 4.20–4.23 show the scenario pass rates, cases solved at least once, model requests per passing run, and failure breakdown.

![End-to-End Scenario Success Rate by Model](figures/bench/scenario_rates.svg)  
*Figure 4.20: End-to-end scenario pass rates with 95% confidence intervals across `gemma-4-31b-it`, `gpt-oss-120b`, and `qwen-3.8-27b` (`43` scenarios, `3` runs each).*

![End-to-End Scenarios Solved at Least Once](figures/bench/scenario.svg)  
*Figure 4.21: Scenarios solved in at least one of three runs per family and model (`43` scenarios total).*

![Model Requests per Passing Scenario Run](figures/bench/scenario_exchanges.svg)  
*Figure 4.22: Median number of model requests per passing scenario run (with interquartile range). Failed runs are omitted.*

![Why End-to-End Scenario Runs Fail](figures/bench/scenario_failures.svg)  
*Figure 4.23: Outcome breakdown of all `129` end-to-end scenario runs per model (`passed`, `timed out`, `no visualization`, `wrong result`, `error`).*

Overall, `qwen-3.8-27b` achieves the highest end-to-end reliability (**89%** pass rate, **41/43** scenarios solved, including `15/15` on Kepler.gl, `4/4` on IGV, `2/2` on NGL, and `9/10` on Vega-Lite), though it takes more requests per passing run (median `7` vs. `5` on `gpt-oss-120b` and `6` on `gemma-4-31b-it`). `gpt-oss-120b` solves **36/43** scenarios (**67%** pass rate, `0` timeouts), while `gemma-4-31b-it` solves **24/43** scenarios (**50%** pass rate). Notably, `gemma-4-31b-it` performs strongly on IGV (`4/4`, 100%), plugin selection (`4/4`, 100%), and Vega-Lite (`8/10`, 73% pass—ahead of `gpt-oss-120b`'s 50%), yet drops sharply on Kepler.gl (`4/15`, 18%) and NGL (`0/2`, 0%).

Tables 4.3 and 4.4 break down why specific scenarios failed—and why `gemma-4-31b-it` in particular struggled in full multi-turn runs despite scoring `88%` on Kepler.gl and `78%` on NGL in the single-turn Ops Bench.

| Model | Solved | Passed | Timed Out | No Visualization | Wrong Result | Primary Bottleneck |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `qwen-3.8-27b` | **41/43** | **115/129** (89%) | 2 | 4 | 8 | Slowest (median `7` requests); rare Plotly pie/heatmap misses |
| `gpt-oss-120b` | 36/43 | 86/129 (67%) | **0** | 21 | 22 | Frequently skipped saving Plotly visualizations (`18/24` Plotly runs) |
| `gemma-4-31b-it` | 24/43 | 65/129 (50%) | **39** | 7 | 18 | Stuck in schema-refusal retry loops until 300s timeout (`33/45` Kepler runs) |

*Table 4.3: Summary of end-to-end scenario outcomes across all `129` runs per model (`43` scenarios × `3` runs).*

| Failure Pattern | Affected Models & Families | Observed Cause in Scenario Logs |
| :--- | :--- | :--- |
| **String-vs-number/boolean retry loops** | `gemma-4-31b-it` (`Kepler.gl` `33/45` timed out; `NGL` `0/2`; `Plotly` `4/24` timed out) | Sent strings instead of typed values (`"0.8"` for `opacity`, `"true"`/`"false"` for `enable_3d`/`read_only`, `"4"` for `zoom`, `"0.5"`/`"3"` for NGL `radius`, `"0"`/`"0.01"` for Plotly `hole`/`p_threshold`). After Olit rejected the type mismatch, Gemma kept resending the identical refused call until hitting the 300-second time budget or step cap. |
| **Skipped visualization save in Plotly** | `gpt-oss-120b` (`Plotly` `18/24` `no visualization`, `3/8` solved); `qwen-3.8-27b` (`viz-plotly-pie-from-counts`) | Answered in chat or attempted an invalid Vega-Lite spec without calling the Galaxy visualization save tool for the staged dataset on histogram, pie, indexed-column, and volcano scenarios. |
| **Plugin variant mismatch** | All 3 models (`vega-enriched-world-happiness`, `0/3` each) | All three models chose Galaxy's grouped `plotly_groups` plugin instead of the base `plotly` plugin required by the scenario check. |
| **Column indexing & tool parameter quoting** | `gpt-oss-120b` (`vega-pathway-repair-dotplot`, `0/3`); `gemma-4-31b-it` (`vega-volcano-from-gtn`, `0/3`) | `gpt-oss-120b` referenced positional columns (`col:1`, `col:2`, ...) instead of named headers (`Cluster`, `Description`); `gemma-4-31b-it` wrapped Galaxy tool input keys in extra quotes and looped on tool validation refusals. |

*Table 4.4: Recurring causes behind failed end-to-end scenarios and `gemma-4-31b-it`'s timeout rate.*

In addition, pairing `Plotly` against `Vega-Lite` on their `47` shared prompts (`141` runs each on `gpt-oss-120b`) confirms why Olit keeps both pathways: on `30` shared-capability prompts, `Plotly` succeeds more reliably (`81/90`, 90% vs. `66/90`, 73%), whereas on `11` capability-extension prompts that Plotly cannot express (such as grouped bars or boxplots), `Plotly` produces `0/33` charts while `Vega-Lite` completes `21/33` (64%). Together, the offline Ops Bench and the 43-scenario suite show that structured Galaxy plugins give the highest reliability when supported—provided the model respects typed JSON schemas—while a validated Vega-Lite tool covers custom statistical charts without collapsing into silent empty plots.

---

## Bibliography

1. **Bran, A. M., Cox, S., Schilter, O., Baldassari, C., White, A. D., & Schwaller, P.** (2023). ChemCrow: Augmenting large-language models with chemistry tools. *arXiv preprint arXiv:2304.05376*.
2. **Di Tommaso, P., Chatzou, M., Floden, E. W., Barja, P. P., Palumbo, E., & Notredame, C.** (2017). Nextflow enables reproducible computational analysis. *Nature Biotechnology*, 35(4), 316–319.
3. **Droettboom, M., et al.** (2018). Pyodide: Bringing the Python scientific stack to the browser. In *SciPy Conference*.
4. **Goecks, J., Nekrutenko, A., & Taylor, J.** (2010). Galaxy: a comprehensive approach for supporting accessible, reproducible, and transparent computational research in the life sciences. *Genome Biology*, 11(8), R86.
5. **Haas, A., Rossberg, A., Schuff, D. L., Titzer, B. L., Holman, M., Gohman, D., Wagner, L., Zakai, A., & Bastien, J. F.** (2017). Bringing the web up to speed with WebAssembly. *ACM SIGPLAN Notices*, 52(6), 185–200.
6. **Jin, Q., Yang, Y., Chen, Q., & Lu, Z.** (2024). GeneGPT: Augmenting large language models with domain tools for improved access to biomedical information. *Bioinformatics*, 40(2), btae075.
7. **Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y.** (2022). ReAct: Synergizing reasoning and acting in language models. *arXiv preprint arXiv:2210.03629*.
8. **Schick, T., Dwivedi-Yu, J., Dessì, R., Raileanu, R., Lomeli, M., Zettlemoyer, L., Cancedda, N., & Scialom, T.** (2023). Toolformer: Language models can teach themselves to use tools. *arXiv preprint arXiv:2302.04761*.
