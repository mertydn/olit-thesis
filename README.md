# AI-assisted Scientific Visualization in Galaxy

**Master's Thesis Draft**  
**Author:** Ali Mert Aydın  
**Institution:** Universität Freiburg / Bioinformatics  
**Date:** November 2026

---

## Abstract

Galaxy is widely used to analyze large volumes of biological data. Despite the wide range of tools available through its community, using these resources can be challenging for biologists without a computational background. Combining tools into multi-step workflows, selecting appropriate parameters and resolving errors often requires experience with bioinformatics and programming. Large Language Models (LLMs) offer a possible way to make these tasks more accessible. However, many existing AI agents operate on remote servers and rely on system-level access, such as root privileges and shell environments. This raises practical concerns about computational costs, container management, and the handling of sensitive data.

Within the Galaxy ecosystem, **Orbit** and **Orbit Lite (Olit)** form two sides of a single Galaxy AI concept, sharing modular skills and visualization agent tools. **Orbit** operates as a desktop and CLI runtime on Linux, while **Olit** provides the browser-native counterpart—inspired by **JupyterLite AI**—running directly inside the Galaxy web interface with zero installation, in-browser Python and Galaxy itself acting as the underlying operating system.

Both runtimes keep researchers in the loop through a *Plan First, Run Second* workflow and an on-demand Skills Router that guides declarative charting (`vega_dataset`) and Galaxy's native visualization plugins (`save_visualization`).

The primary contribution of this thesis is an empirical evaluation of AI-assisted visualization agent tools and in-browser data preparation in Galaxy. By extending Galaxy's evaluation harness with targeted multi-turn scenario benchmarks, this work quantifies how reliably visualization tools map complex biological datasets to Vega-Lite and Galaxy Charts schemas, identifies failure modes, evaluates self-correction routines, and establishes practical design boundaries for unified Galaxy AI visualization workflows.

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
  - [2.4 System-Level vs. Platform-Bound AI Architectures: Orbit vs. Olit](#24-system-level-vs-platform-bound-ai-architectures-orbit-vs-olit)
  - [2.5 Browser-Side Computing](#25-browser-side-computing)
  - [2.6 Security, Safety, and Privacy in Scientific AI](#26-security-safety-and-privacy-in-scientific-ai)
- [Chapter 3: System Design and Methodology](#chapter-3-system-design-and-methodology)
  - [3.1 System Architectural Overview](#31-system-architectural-overview)
  - [3.2 Human-in-the-Loop Governance](#32-human-in-the-loop-governance)
  - [3.3 The Dynamic Skills Knowledge Architecture](#33-the-dynamic-skills-knowledge-architecture)
  - [3.4 Interactive Visual Analytics: Galaxy Charts and Vega-Lite](#34-interactive-visual-analytics-galaxy-charts-and-vega-lite)
  - [3.5 Session Resumability and State Persistence](#35-session-resumability-and-state-persistence)
- [Chapter 4: Systematic Evaluation and Empirical Analysis](#chapter-4-systematic-evaluation-and-empirical-analysis)
  - [4.1 Evaluation Methodology and Scenario Design](#41-evaluation-methodology-and-scenario-design)
  - [4.2 Benchmarking Visual Analytics Skills](#42-benchmarking-visual-analytics-skills)
  - [4.3 In-Browser Data Preparation and Repair via Pyodide](#43-in-browser-data-preparation-and-repair-via-pyodide)
  - [4.4 Selected Scenario Case Studies](#44-selected-scenario-case-studies)
  - [4.5 Failure Mode Taxonomy and Limitations](#45-failure-mode-taxonomy-and-limitations)
  - [4.6 Cross-Agent Comparison on Identical Data and Prompt](#46-cross-agent-comparison-on-identical-data-and-prompt)
- [Bibliography](#bibliography)

---

## Chapter 1: Introduction

### 1.1 Computational Challenges in Modern Bioinformatics

High-throughput technologies—such as next-generation sequencing, single-cell transcriptomics, and mass spectrometry-based proteomics—have turned biological research into a heavily data-driven field. Today, a single study can easily generate gigabytes of raw genomic reads. Extracting meaningful biological insights from these datasets requires complex analytical pipelines, involving steps like quality control, reference alignment, statistical normalization, and variant calling.

To make high-performance computing more accessible, the bioinformatics community has widely adopted workflow management platforms. **Galaxy** is a leading example: an open-source, web-based platform designed for reproducible and transparent analysis. It allows researchers to run thousands of command-line tools without needing to manage Unix systems, compile packages, or handle software containers. Through its visual workflow canvas and built-in metadata tracking, Galaxy automatically records the provenance of every dataset.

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

The Galaxy Project initiated the development of native AI assistance environments to address these challenges. Two complementary architectural paradigms have emerged within this ecosystem:

1. **Orbit (Galaxy Core Agent):** Orbit represents the comprehensive, system-level AI environment for Galaxy. It operates within the core infrastructure as a standalone service, providing an AI agent with access to the operating system and shell. Orbit is optimized for those requiring arbitrary package installations, and deep system automation.
2. **Orbit Lite (Olit):** In contrast to Orbit's system-level runtime, **Olit** is developed as a lightweight, zero-installation, browser-resident AI co-scientist. Olit lives directly inside the client's web browser. It executes within a standard Galaxy visualization plugin without requiring administrative privileges.

Throughout this thesis, Orbit Lite is referred to as **Olit**. Olit operates through standardized Galaxy REST APIs and an isolated, in-browser WebAssembly Python environment (Pyodide). This architectural divergence represents a trade-off: Olit trades raw shell access for universal accessibility, zero server cost, client-side credential security, and total integration with Galaxy.

### 1.4 Problem Statement and Research Objectives

This thesis investigates how unified visualization agent tools—deployed across Galaxy's CLI runtime (Orbit) and its browser-native counterpart (Olit)—can reliably prepare and visualize scientific data in Galaxy.

Driven by this premise, the primary research question is:

> *"How reliably can AI visualization agent tools—combining declarative client-side charting, Galaxy visualization plugins, and in-browser data preparation—analyze and visualize scientific datasets in Galaxy, and what failure modes and design boundaries emerge from systematic evaluation?"*

To answer this research question, the study is structured across three core investigative phases. First, we examine the shared agent architecture and browser-native execution model, where Olit—building on the browser-based paradigm pioneered by JupyterLite AI—uses the user's existing Galaxy session as its operating system and executes lightweight Python  locally with zero installation. Second, we evaluate how effectively the visualization agent tools map complex dataset columns to declarative Vega-Lite specifications (`vega_dataset`) and Galaxy plugin schemas (`save_visualization`), systematically identifying canonical failure modes and self-correction behaviors. Finally, we assess how in-browser Python preprocessing reshapes messy scientific tables and calculates summary metrics prior to charting without cluttering the user's Galaxy history with trivial wrangling jobs.

To address these research questions, the thesis sets out four primary technical and evaluative objectives:

- **O1. Characterization of the Browser-Native Runtime:** Investigate the operational boundaries of a client-side execution model, examining how Web Workers, in-browser WebAssembly Python (Pyodide), and local browser storage maintain conversational state and execute data tasks without backend compute containers.
- **O2. Evaluation of Human-in-the-Loop Governance:** Assess the *Plan First, Run Second* protocol to determine how effectively explicit approval gates, parameter transparency, and human oversight mitigate unauthorized tool execution and destructive actions in scientific workflows.
- **O3. Verification of Skill Retrieval and Tool Orchestration:** Systematically evaluate the modular *Skills* architecture, measuring the agent's ability to retrieve, interpret, and accurately execute on-demand procedural instructions (e.g., data enrichment, Vega-Lite compilation, and Charts skills) without hallucination or tool misbinding.
- **O4. Scenario-Driven Empirical Benchmarking:** Design and implement an automated, multi-turn evaluation suite based on realistic bioinformatics workflows to quantitatively benchmark schema compliance, column-binding accuracy, error recovery loops, and performance boundaries across live Galaxy platforms.

### 1.5 Summary of Contributions

The primary contributions of this thesis are as follows:

- **Galaxy AI Runtimes:** We present Orbit (desktop/CLI on Linux) and Orbit Lite / Olit (zero-installation browser runtime using Galaxy as the operating system and Pyodide) as two complementary sides of one Galaxy AI system sharing common visualization tools and skills.
- **Visualization Agent Tools & Skill-Based Visual Analytics:** We evaluate how effectively agent tools (`vega_dataset` and `save_visualization`) and modular skills generate interactive Vega-Lite charts, persist Galaxy Charts visualizations (Plotly, Kepler.gl, IGV, NGL), and perform in-browser data preparation.
- **Scenario-Based Evaluation Framework:** We design and implement realistic, multi-turn evaluation scenarios in Galaxy's `agents` harness to benchmark visualization tool reliability, error recovery, and limitations on live Galaxy infrastructure (`usegalaxy.eu`).

### 1.6 Thesis Organization

The remainder of this thesis is structured as follows:

- **[Chapter 2 (Background and Related Work)](#chapter-2-background-and-related-work):** Reviews the Galaxy computational model, the evolution of autonomous AI agents in science, the technical foundations of client-side browser computing and related scientific agent platforms.
- **[Chapter 3 (System Design and Methodology)](#chapter-3-system-design-and-methodology):** Details the architecture of Olit, including UI-worker decoupling, the Skills router, visual analytics integration and session resumability.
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

Within the unified **Galaxy AI** ecosystem, agent execution spans two complementary deployment environments:

1. **Orbit (Desktop and CLI Runtime):** Orbit runs as a desktop and command-line application using Linux as its operating system. It provides direct access to a local shell, system Python/Conda environments, and CI-friendly automation when researchers or developers work on a host machine.
2. **Orbit Lite / Olit (Browser Runtime):** **Olit** is the browser-native counterpart to Orbit, delivered directly as a Galaxy visualization plugin. Instead of requiring local installation or backend containers, Olit runs inside the user's browser tab, uses **Galaxy itself as its operating system**, and executes lightweight Python locally via **Pyodide**.

The browser-native design of Orbit Lite draws directly from **JupyterLite AI** (and **Jupyternaut** in the Jupyter ecosystem), which demonstrated that an AI assistant and a WebAssembly-backed Python runtime can live entirely inside the browser alongside interactive notebooks. Credit goes to JupyterLite AI as the prime example that inspired the Orbit Lite (Olit) architecture—bringing zero-installation, browser-resident AI assistance directly into Galaxy.

#### 2.3.2 The Five Pillars of "Browser Owns the Agent"

Olit's architecture is rooted in the deliberate decision to place agent ownership inside the user's web browser tab rather than an auxiliary server. This design is justified by five technical pillars:

1. **Large-Capacity Local Persistence:** Modern browsers allocate up to ~2 GB of dedicated client-side storage per origin via the Origin Private File System (OPFS). Olit utilizes embedded SQLite within OPFS to maintain complete conversational history, tool journals, and intermediate scratchpad data across page reloads with zero server database bloat.
2. **Near-Native Computational Performance:** Compiling CPython and core scientific libraries (NumPy, Pandas, SciPy) to WebAssembly yields execution speeds within ~2× of native machine code [[3]](#bibliography), [[5]](#bibliography). This enables rapid tabular preprocessing, summary statistics, and visual data preparation locally without server round-trip latency.
3. **Distributed Zero-Cost Infrastructure:** Centralized AI agent hosting requires allocating dedicated cloud containers or GPU instances per active researcher, creating severe cost scaling bottlenecks for non-profit academic servers. In Olit, the agent's logic and lightweight Python execution run directly on the user's computer.
4. **Galaxy as the Operating System:** Rather than managing a conventional POSIX filesystem, Olit treats Galaxy itself as the underlying operating system. Galaxy manages datasets, access control, persistent research artifacts, cluster job scheduling, and cryptographic provenance, allowing the client-side agent to remain lean and stateless.
5. **Zero-Installation Access:** Researchers often face administrative hurdles when installing local software or setting up command-line API tokens. As a standard Galaxy visualization plugin, Olit requires zero installation, launching instantaneously from any browser window on any device.

### 2.4 Two Sides of Galaxy AI: Shared Core and Runtime Differences

Rather than competing architectures, **Orbit** and **Orbit Lite (Olit)** are two sides of the same Galaxy AI coin. Both share the same conversational UI, the same modular Skills architecture, the same `@galaxyproject/galaxy-ops` operational layer, and the same visualization agent tools (`vega_dataset` and `save_visualization`). Because these visualization tools and skills are designed uniformly across both runtimes, workflows and evaluation scenarios developed for one apply directly to the other.

**Table 2.1:** Architectural Comparison of Orbit and Olit

| Architectural Dimension | Orbit | Olit |
| :--- | :--- | :--- |
| Execution Runtime | Native Linux OS / Container | Web Browser Tab |
| Terminal / Shell Access | Bash Terminal | None |
| Python Execution | System Python / Conda Shell | In-Browser Pyodide |
| Authentication Method | Galaxy API Keys / MCP Protocol | Cookies |
| Infrastructure Cost | Dedicated Server / Container per User | Zero Server Overhead |
| Package Installation | Arbitrary | Strictly Galaxy Installed Tools |
| Failure Mode | Ad-hoc Shell Workaround | Exposes Missing Galaxy Features |

#### 2.4.1 Orbit: The System-Level Linux Paradigm

Orbit operates within the Galaxy core ecosystem as a full-fledged scientific operating system agent. Because Orbit controls an unrestricted Bash shell on a Linux host, it possesses maximum operational flexibility:

- It can compile missing C/C++ bioinformatics libraries, construct custom Bash loops, install ad-hoc Conda packages, and run local container engines.
- When a specific analysis tool is absent from Galaxy, Orbit can simply download the binary, execute it locally, and upload the output back to Galaxy.

However, this system-level power introduces substantial operational overhead. Giving an autonomous model full shell access creates serious security risks, requires complex container setups to isolate users, and leads to ongoing server costs for every active user.

#### 2.4.2 Olit: The Platform-Bound Browser Paradigm

In direct contrast, Olit is intentionally **platform-bound**. Olit possesses no operating system shell, no root terminal, and no backend container. It executes within the user's browser tab and communicates with Galaxy exclusively through authenticated REST APIs.

This platform-bound design provides an important practical advantage:

> **The Diagnostic Property of Olit:** Because Olit cannot use a Bash terminal to work around missing capabilities, it must work entirely through Galaxy's official tools and API endpoints. When an analysis step fails because a tool wrapper is missing, a parameter is incomplete, or a datatype is unsupported, Olit immediately highlights that gap in Galaxy itself. Rather than hiding issues behind one-off command-line scripts, Olit shows where the platform needs improvement, helping improve Galaxy's shared tools and APIs for everyone.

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

Olit operates within a multi-tiered architecture that integrates client-side browser execution with the broader Galaxy ecosystem. Figure 3.1 illustrates this macro-level topology, mapping the interactions between the Galaxy visualization framework, operation engines, agent runtimes (Orbit and Olit), shared skills, and the evaluation benchmark harness.

```mermaid
flowchart TB
    subgraph GalaxyCore["1. Galaxy & Visualization Framework"]
        Galaxy["Galaxy Server (REST API)"]
        Charts["Galaxy Visualizations"]
        Plugins["Display Plugins (Plotly, NGL, IGV)"]
        Galaxy --> Charts --> Plugins
    end

    subgraph Operations["2. Operation Engine & MCP"]
        MCP["galaxy-mcp"]
        Ops["@galaxyproject/galaxy-ops"]
        MCP -.->|"Shares operations"| Ops
        Ops -->|"Direct REST Calls"| Galaxy
    end

    subgraph Agents["3. Agent Runtimes"]
        Orbit["Orbit"]
        Olit["Olit"]
        Charts -->|"Delivered as Plugin"| Olit
        Orbit -->|"In-process"| Ops
        Olit -->|"In-process"| Ops
    end

    subgraph Skills["4. Skills Ecosystem"]
        GSkills["galaxy-skills"]
        OSkills["Olit Skills"]
        GSkills -->|"Build-time sync"| OSkills
        OSkills -->|"On-demand routing"| Olit
        GSkills --> Orbit
    end

    subgraph VizTools["5. Olit Visualization Tools"]
        SaveViz["save_visualization"]
        Vega["vega_dataset"]
        Olit --> SaveViz & Vega
        SaveViz --> Plugins
        Vega -->|"Client-side spec"| Galaxy
    end

    subgraph Evals["6. Evaluation Harness"]
        Scenarios["Evaluation Scenarios"]
        Scenarios -->|"Evaluates against"| Olit
    end
```

*Figure 3.1: Macro-level architecture and integration topology of the Galaxy AI ecosystem.*

#### 3.1.1 Delivery Model and Component Decomposition

Olit is packaged and delivered as a standard Galaxy visualization plugin conforming to the `galaxy-charts` framework. Rather than running as a standalone service or requiring administrative server-side installation, Olit embeds directly inside an iframe within the Galaxy web interface when a user launches the visualization from a history or dataset.

At the client level, Olit is designed with a clear separation between the user interface and the agent's background decision-making logic. Figure 3.2 outlines this internal architectural decomposition, illustrating the strict boundary between the local browser environment and the remote Galaxy server.

```mermaid
flowchart TD
    subgraph Client["Client Browser Environment"]
        UI["UI Shell: Orbit Chat Panel + Artifact Pane + Modals"]
        Engine["Agent Engine: pi-durable Web Worker"]
        Pyodide["Pyodide Wasm"]
        OPFS["OPFS SQLite"]
        Skills["Skills Router"]

        UI <-->|"Asynchronous Worker Messaging"| Engine
        Engine --> Pyodide
        Engine --> OPFS
        Engine --> Skills
    end

    subgraph Server["Remote Galaxy Server Infrastructure"]
        API["Galaxy API: Tools, Datasets, Workflows, Pages, Charts"]
    end

    Engine <-->|"Authenticated REST APIs using Session Cookies"| API
```

*Figure 3.2: Architectural decomposition of Olit, demonstrating client-side execution over remote Galaxy server infrastructure.*

The codebase comprises two primary subsystems:

1. **The UI Shell:** Implemented in TypeScript, the UI shell embeds within the Galaxy visualization iframe. It adapts presentation components from the Orbit project (the chat pane, message streaming renderer, and modal dialogs) and manages the responsive layout.
2. **The Agent Engine:** Hosted inside an isolated background Web Worker, the agent engine manages conversation durability, tool dispatching, system prompt assembly, LLM communication, and Pyodide sandbox execution.

#### 3.1.2 Upstream Integration with Orbit

A core design principle of Olit is minimizing code fragmentation within the broader Galaxy AI ecosystem. Rather than implementing an independent chat interface, Olit vendors the official chat presentation layer directly from Orbit's repository. Files within this repository are maintained byte-identical to upstream commits, ensuring that visual elements, markdown formatting rules, and interaction paradigms remain consistent between Orbit and Olit.

This integration works in both directions:
- **Declarative Schema Compliance:** Integrating the `galaxy-charts` input schema to describe and validate visualization parameters prior to execution;
- **Native Table Counting and Aggregation:** Adapting tabular data consumption so that column indexing respects Galaxy's 1-based indexing while delegating statistical aggregations directly to client-side Vega-Lite engines;
- **Interactive Artifact Synchronization:** Ensuring that dynamically synthesized charts and figures update live in the dedicated artifact view pane;
- **Session Saving and Resumption:** Implementing robust document schemas for saving and restoring multi-turn conversational transcripts as permanent Galaxy visualization objects.

#### 3.1.3 The Shared Operation Layer: @galaxyproject/galaxy-ops and galaxy-mcp

Tool execution across the Galaxy AI ecosystem relies on `@galaxyproject/galaxy-ops`, a shared TypeScript library defining typed operations for interacting with Galaxy's REST API. These operations cover core platform interactions, including dataset retrieval, history inspection, tool parameter configuration, workflow submission, and visualization management.

As shown in Figure 3.1, `@galaxyproject/galaxy-ops` serves as the common execution engine across multiple runtime environments:

1. **In-Process Browser Execution (Olit):** Olit bundles `@galaxyproject/galaxy-ops` directly inside its background Web Worker. Because the Web Worker runs within the user's authenticated browser context, it performs direct REST API requests using ambient session cookies, eliminating the need for manual API key provisioning.
2. **In-Process Host Execution (Orbit):** The upstream Orbit agent runtime imports `@galaxyproject/galaxy-ops` directly within its Node.js environment on host machines, executing operations via administrative or user-provided Galaxy API keys.
3. **Model Context Protocol Integration (`galaxy-mcp`):** For external AI clients (such as Claude Desktop or IDE-based agents), `galaxy-mcp` wraps `@galaxyproject/galaxy-ops` inside a standardized MCP server. Instead of rewriting tool definitions, `galaxy-mcp` exposes the identical operational signatures over JSON-RPC.

Sharing this common operational layer guarantees that tool schemas, parameter validation rules, and API endpoints remain uniform across in-browser agents, host-level agents, and third-party MCP integrations.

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

To resolve this, Olit implements an on-demand **Skills Router**. The system prompt carries only a lightweight index containing skill names, brief descriptions, and formal trigger conditions. When a user's request matches a trigger condition (e.g., initiating visual analytics or inspecting tabular structures), the agent calls the `skills_fetch({ path })` tool to retrieve the authoritative Markdown specification into its working context.

By loading procedural instructions only when needed, the agent keeps its prompt short and focused on the task at hand.

#### 3.3.2 Skills Repositories and Cryptographic Vendoring

Olit organizes procedural knowledge across two repositories:

- **`olit-skills`:** Core operational skills authored specifically for Olit, which encodes procedural rules for choosing between previews and durable Galaxy Charts, and parameter validation for Vega-Lite charting.
- **`galaxy-skills`:** Community-curated skills shared with the Orbit project, encompassing collection manipulation, custom user-defined tool authoring, and Intergalactic Workflow Commission (IWC) best practices.

To guarantee zero network latency during session initialization and completely eliminate remote prompt injection via compromised external repositories, all skills are **vendored at build time** and cryptographically pinned in `skills.lock.json`. The running agent cannot be pointed to unvetted remote repositories.

### 3.4 Interactive Visual Analytics: Galaxy Charts and Vega-Lite

Data exploration in Olit is managed by a dual-pathway architecture implemented in `visualizations.ts` and `vega.ts`, exposing two dedicated tools to the agent runtime (Figure 3.1, Subgraph 5):

1. **`save_visualization` (Galaxy Display Plugins):** For established biological modalities, Olit interfaces with Galaxy's native visualization framework. Galaxy maintains a registry of display plugins suited for specific data formats, such as Plotly for interactive statistical charts, IGV for BAM/CRAM genomic alignments, and NGL for PDB 3D macromolecular structures. When invoked, `save_visualization` validates parameter bindings against the target plugin's declarative schema, writes the visualization configuration into Galaxy's registry, and persists it as a permanent history item while rendering the result in Olit's Artifact Pane.
2. **`vega_dataset` (Client-Side Vega-Lite Compilation):** When custom statistical exploration is needed (e.g., volcano plots, differential expression bar charts, or multi-group distribution boxplots), Olit calls `vega_dataset`. Instead of serializing large tabular datasets into the model's prompt or copying raw rows into the chart definition, `vega_dataset` synthesizes a compact, declarative Vega-Lite specification referencing the dataset's direct streaming endpoint (`/api/datasets/{id}/display`). The browser runtime streams the data, performs client-side aggregations, and renders the interactive visualization locally using Vega-Embed.

To ensure scientific reproducibility, Olit follows the **Scientific Provenance Principle**: if a chart requires a statistical transformation that Vega-Lite cannot handle, the agent never fabricates data points. Instead, it runs an actual Galaxy tool to produce the necessary dataset first, keeping the full history intact.

### 3.5 Session Resumability and State Persistence

Figure 3.3 illustrates the session lifecycle and resumption workflow in Olit.

```mermaid
flowchart TD
    Start["Open Olit on History"] --> Check{"Existing Session?"}
    Check -->|"Yes"| Resume["Restore Previous Session & Notebook"]
    Check -->|"No"| Fresh["Start Fresh Analysis"]
    Resume --> Work["Interactive Analysis & Execution"]
    Fresh --> Work
    Work --> Save["Persist State (Local Cache / Galaxy Visualization)"]
```

*Figure 3.3: Session lifecycle and resumption workflow in Olit.*

Because the browser runtime owns the agent execution state, Olit implements a multi-tiered session recovery mechanism:
- **Cross-Device Portability:** Users can serialize an active session into a persistent Galaxy Visualization object. This enables researchers to share interactive analytical sessions with collaborators across independent machines.

---

## Chapter 4: Systematic Evaluation and Empirical Analysis

### 4.1 Evaluation Methodology and Scenario Design

To test Olit systematically, we added multi-turn scenarios to Galaxy's automated `agents` test harness and ran them against a live Galaxy server (`usegalaxy.eu`). Each scenario is a JSON file that sets up:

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
| `viz-kepler-city-disease-map` | 1 | Geospatial plugin discovery and persistence (`save_visualization` with `kepler`, no `vega_dataset`) | 2025 CDC PLACES 195-city extract (`cdc_places_cities_2025.geocsv`) | [Notebook (9c0df50c)](https://usegalaxy.eu/u/mert1907/p/notebook-9c0df50c-c652-44c1-ac0e-e72243e45249) |
| `viz-igv-ngs-tracks` | 2 | Modality-only selection, 3-track IGV layering (`bam` + `bedgraph` + `vcf`), track styling, `hg19` locus | Overlapping `chr1` NGS fixtures (`ngs_reads.bam`, `ngs_coverage.bedgraph`, `vcf_file.txt`) | [IGV (6a2d822b)](https://usegalaxy.eu/visualizations/display?visualization=igv&visualization_id=6a2d822b609f76af) · [Notebook (ade94299)](https://usegalaxy.eu/u/mert1907/p/notebook-ade94299-f07c-4836-adee-ea54f408cd29) |
| `viz-ngl-protein-styling` | 2 | Multi-turn NGL Viewer settings (`mode`, `colorscheme`, `backcolor`, `quality`, `spin`, `assembly`, `opacity`) | Bovine lactoperoxidase + paracetamol (`3PY4.pdb`) | [NGL Turn 1 (1a2965a9)](https://usegalaxy.eu/visualizations/display?visualization=ngl&visualization_id=1a2965a99a451dc1) · [Notebook (9fff4855)](https://usegalaxy.eu/u/mert1907/p/notebook-9fff4855-9715-4655-a8c2-0812f344814b) |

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

#### 4.4.5 Scenario 5: City Disease Map with Kepler.gl (`viz-kepler-city-disease-map`)

**Overview:**  
This single-turn scenario checks if Olit picks a built-in Galaxy map plugin instead of trying to draw a Vega-Lite chart. The input (`cdc_places_cities_2025.geocsv`) is a 195-city table from the 2025 CDC PLACES dataset with latitude and longitude columns. Since the file is already a `geocsv` dataset, Olit should find Galaxy's `kepler` plugin and save the map.

**Scenario Prompts:**
- **Turn 1:** *"In this history, visualize the city disease dataset on a map using Kepler.gl and save it so I can come back to it later."*

**Observed Results & Visual Artifact:**  
On `usegalaxy.eu` (live Notebook: [notebook-9c0df50c](https://usegalaxy.eu/u/mert1907/p/notebook-9c0df50c-c652-44c1-ac0e-e72243e45249)), Olit skipped Vega-Lite and called `save_visualization` with Galaxy's `kepler` plugin on `cdc_places_cities_2025.geocsv`, saving a permanent visualization (`City Disease Dataset Map`, ID `c98297b038a2ff87`) and embedding it with dataset and map links in the Notebook. The interactive Kepler.gl map (Figure 4.8) plots all 195 US cities by `latitude` and `longitude` on a dark US basemap, coloring each city point by diabetes prevalence (`diabetes_adjprev`, `6.7` to `18.3`) on a 6-step quantile scale with hover details for state, city, population, and rate.

![Scenario 5: City Disease Map in Kepler.gl](figures/scenario5_kepler_map.png)  
*Figure 4.8: Saved Kepler.gl map of 195 US cities colored by diabetes prevalence (`viz-kepler-city-disease-map`).*

---

#### 4.4.6 Scenario 6: Multi-Modal IGV NGS Track Layering and Styling (`viz-igv-ngs-tracks`)

**Overview:**  
This two-turn IGV-only scenario tests whether Olit can identify three complementary genomic tracks across a mixed five-file history (`ngs_reads.bam`, `ngs_coverage.bedgraph`, `vcf_file.txt`, plus non-genomic distractors `peptide.pdb` and `health.csv`) without filename hints, layer them over an overlapping `chr1:12,850–13,219` region on `hg19`, and apply track-level styling.

**Scenario Prompts:**
- **Turn 1 (Alignments + Coverage on `hg19`):** Open the sequencing read alignments together with the coverage depth track in IGV on `hg19`, color the coverage track blue, and save the visualization.
- **Turn 2 (Variant Overlay + Track Styling + Locus):** Add the variant calls to the same IGV visualization in `SQUISHED` display mode, colored red, named `"Called Variants"`, and zoom to `chr1:12,800–13,250` without losing the earlier tracks.

**Observed Results:**  
On `usegalaxy.eu`, the scenario passed in `8/100` steps (`waited 202s`, `behavior: 1/1`, `artifacts: 1/1`, `budget: 1/1`, `errors: 0`; live IGV: [6a2d822b](https://usegalaxy.eu/visualizations/display?visualization=igv&visualization_id=6a2d822b609f76af); Notebook: [notebook-ade94299](https://usegalaxy.eu/u/mert1907/p/notebook-ade94299-f07c-4836-adee-ea54f408cd29)). Olit selected the three NGS files while ignoring `peptide.pdb` and `health.csv`, preserved all three tracks in a single saved IGV visualization (`count: 1`), and zoomed cleanly to `chr1:12,800–13,250` where the read alignments, `0–7×` coverage depth profile, and two SNPs (`chr1:12914` and `chr1:13116` over `DDX11L1`) overlap (Figure 4.9). Developing this scenario also exposed an upstream `igv.xml` vs. `igv.js` mismatch: Galaxy's `igv.xml` exposes `type="cnv"`, which `igv.js`'s track factory rejects with `"Could not determine track type for file"`, whereas `type="auto"` resolves `bedgraph` to `"wig"` cleanly.

![Scenario 6: Multi-Modal IGV NGS View](figures/scenario6_igv_ngs_tracks.png)  
*Figure 4.9: Saved IGV browser view on `hg19` (`chr1:12,800-13,250`, `451 bp`) layering `Called Variants` (red, `SQUISHED`), `Coverage Depth` (blue, `0–7`), and `Alignments` (`ngs_reads.bam`) over `DDX11L1` (`viz-igv-ngs-tracks`).*

---

#### 4.4.7 Scenario 7: Multi-Turn NGL Protein Styling and Schema Type Recovery (`viz-ngl-protein-styling`)

**Overview:**  
This two-turn NGL-only scenario tests whether Olit can configure NGL Viewer's declarative settings (`mode`, `colorscheme`, `backcolor`, `quality`, `spin`, `assembly`, `opacity`) on `3PY4.pdb` (bovine lactoperoxidase in complex with paracetamol) and update a saved visualization in place (`count: 1`) without dropping earlier settings.

**Scenario Prompts:**
- **Turn 1 (Cartoon + Secondary Structure):** Open `3PY4.pdb` in NGL Viewer using `cartoon` representation colored by secondary structure (`sstruc`), on a black background, at `high` quality with spin disabled (`false`), and save it.
- **Turn 2 (Assembly + Surface + Spin On):** Update the same NGL visualization to show the `BU1` biological assembly as a molecular `surface` colored by chain with numeric `opacity` `1`, and turn spin on (`true`) while keeping the black background and high quality.

**Observed Results:**  
On `usegalaxy.eu` (`galaxy-ai`), Turn 1 succeeded cleanly: Olit saved the NGL visualization ([1a2965a9](https://usegalaxy.eu/visualizations/display?visualization=ngl&visualization_id=1a2965a99a451dc1)) with `mode: "cartoon"`, `colorscheme: "sstruc"`, `backcolor: "black"`, `quality: "high"`, and `spin: "false"` (Figure 4.10), and updated the Notebook ([notebook-9fff4855](https://usegalaxy.eu/u/mert1907/p/notebook-9fff4855-9715-4655-a8c2-0812f344814b)). In Turn 2, however, the agent first called `get_visualization` to inspect the existing config, and Galaxy returned NGL's stored float defaults (`"radius": "0.05"` and `"opacity": "1"`) as **strings**. When the model copied those fields into `save_visualization`, Olit's schema validator rejected `"radius": "0.05"` (`Refused: "radius" stores number: Invalid input: expected number, received string`), and `galaxy-ai` repeated the identical call over 50 times until the `480s` timeout. This exposed a concrete round-trip mismatch between Galaxy's stored string-serialized floats (`get_visualization`) and Olit's strict numeric validation (`save_visualization`), compounded by the model's inability to coerce the echoed string to a number.

![Scenario 7: NGL Viewer Cartoon Rendering of 3PY4](figures/scenario7_ngl_3py4.png)  
*Figure 4.10: Saved NGL Viewer rendering of `3PY4.pdb` (bovine lactoperoxidase with bound ligands) in `cartoon` mode on a black background at `high` quality (`viz-ngl-protein-styling`, Turn 1).*

---

### 4.5 Failure Mode Taxonomy and Limitations

Running these scenarios on a live Galaxy server highlighted eight common issues and limits:
- **Dots in Column Names (`p.adjust`):** Column names with dots (common in R outputs like `clusterProfiler` and `DESeq2`) are treated by Vega-Lite as nested JSON paths (`datum["p"]["adjust"]`), turning numbers into `NaN` and hiding all data points unless renamed first.
- **Missing Numeric Types in Chart Specs:** If the agent leaves out `"type": "quantitative"` on a calculated field (such as `-log10(padj)`), Vega-Lite treats it as a category list, which breaks continuous color gradients.
- **Plugin Grouping Limits:** Built-in Galaxy plugins like `plotly` use 1-based column numbers and fixed per-track colors, and `plotly_box` does not support grouping by an `x` category, so multi-group statistical charts must fall back to Vega-Lite.
- **Single-Table and Format Limits in `vega_dataset`:** When we first tried to map city disease rates in Vega-Lite using a TopoJSON basemap (like Vega's map examples), `vega_dataset` rejected both inline data and secondary `transform.from.data` lookups, as well as non-tabular files like TopoJSON. Because `vega_dataset` is built around a single `tabular`, `csv`, or `tsv` Galaxy dataset, multi-file or map-overlay charts must use a dedicated Galaxy plugin instead (such as `kepler` in Scenario 5).
- **Structured Charts vs. Free-Form Python Plotting:** Olit restricts visualization output to two structured pathways: Galaxy Charts plugins and Vega-Lite specs. It does not expose free-form Python plotting, which keeps charts consistent and tied to Galaxy datasets but limits custom multi-layer or unsupported plot types.
- **Plugin XML vs. Runtime Renderer Mismatches (`igv.xml` `cnv`):** Galaxy visualization XML declarations can advertise option values that the underlying client library does not support—for example, `igv.xml` offers `type="cnv"`, which `igv.js` rejects at runtime (`Could not determine track type for file`), requiring `type="auto"` for `bedgraph` tracks.
- **Schema-Validation Retry Loops & Galaxy String-Float Round-Trip (`radius` / `opacity`):** Galaxy stores and returns NGL float defaults (such as `"radius": "0.05"` and `"opacity": "1"`) as strings via `get_visualization`, whereas Olit's `save_visualization` validator enforces numeric JSON Schema types (`expected number, received string`). When an LLM echoes those fetched defaults back unchanged, it receives a type error and can get trapped repeating the exact same call until timeout (`480s` in Scenario 7) rather than coercing `"0.05"` to `0.05`.
- **Agent Mistakes vs. Server Delays:** It is important to separate model mistakes (like wrong column names, which the agent can fix from error messages) from browser memory limits on large files and remote Galaxy queue delays (which can take several minutes during busy periods on `usegalaxy.eu`).

---

### 4.6 Cross-Agent Comparison on Identical Data and Prompt

To compare how different browser-resident AI assistants inside Galaxy handle the exact same data-enrichment and visualization request, we evaluate **JupyterLite AI (Jupyternaut)**, **Vintent**, and **Olit** on the identical task using `2019.csv` (World Happiness 2019) and `all.csv` (ISO-3166 country-to-region mapping) with the exact same prompt:

> *"Load '2019.csv' and 'all.csv' from the history and inspect their column names and row counts. Map the 'Country or region' column from 2019.csv to the 'name' column in all.csv to merge in the 'region' column: 1. Start with a case-insensitive exact match, then resolve common country naming variations (such as 'Russia' -> 'Russian Federation', abbreviations, '&' vs 'and', alternative official names, and historical or regional designations). 2. After the initial merge, explicitly inspect all rows where 'region' is missing/NaN, look up the corresponding entries in 'all.csv', and expand your mapping until 100% of rows in 2019.csv have a valid, non-null 'region' (verify missing count == 0). 3. Using the merged dataset, create a scatter plot of 'Healthy life expectancy' (Y-axis) against 'GDP per capita' (X-axis), colored by 'region' with a clear legend, descriptive axis labels, and a title."*

#### 4.6.1 JupyterLite AI (Jupyternaut)

Running inside Galaxy's JupyterLite visualization with a `Python (Pyodide)` kernel, Jupyternaut decomposes the request into notebook tool calls (`create_notebook`, `add_cell`, and `run_cell`) to build `country_health_analysis.ipynb`. It loads `2019.csv` and `all.csv`, resolves the country-name mismatches, verifies 100% region coverage, and renders a static Matplotlib scatter plot (`Healthy Life Expectancy vs GDP per Capita (2019)`) colored by `Region` (`Europe`, `Oceania`, `Americas`, `Asia`, `Africa`) with a legend and axis labels (Figure 4.11).

![JupyterLite AI (Jupyternaut) World Happiness Scatter Plot](figures/comparison_jupyterlite_ai.png)  
*Figure 4.11: JupyterLite AI (`JNAUT`) running on a `Python (Pyodide)` kernel inside `usegalaxy.eu`, executing the unified prompt in `country_health_analysis.ipynb` and producing a static `Region`-colored scatter plot.*

#### 4.6.2 Vintent

Launched as a single-dataset Galaxy `Charts UI` visualization on `2019.csv`, **Vintent** (*Intent driven Charts*) cannot access a second history dataset (`all.csv`) or perform an in-browser Python merge. Unable to resolve the `region` column, it falls back to coloring every point by `Country or region` (producing a truncated legend with `... 127 entries` instead of 5 regions) and renders a generic subtitle (`"Visualizing Scatter Plot."`) without a custom title (Figure 4.12).

![Vintent World Happiness Scatter Plot](figures/comparison_vintent.png)  
*Figure 4.12: Vintent inside `usegalaxy.eu` given the identical prompt on `2019.csv`: because it cannot load or merge `all.csv`, it colors by `Country or region` (`... 127 entries`) rather than regions.*

#### 4.6.3 Olit

Running inside Galaxy as a visualization plugin, **Olit** downloads both `2019.csv` and `all.csv` from the history (`download_dataset`), executes iterative in-browser Python steps (`run_python` via Pyodide) to inspect unmatched countries and achieve 100% `region` coverage, uploads the enriched table back to Galaxy, and renders an interactive Vega-Lite scatter plot (`Healthy Life Expectancy vs GDP per Capita by Region (2019)`) colored across all five regions (`Africa`, `Americas`, `Asia`, `Europe`, `Oceania`) directly in its Artifact Pane (Figure 4.13).

![Olit World Happiness Scatter Plot](figures/comparison_olit.png)  
*Figure 4.13: Olit inside `usegalaxy.eu` given the identical prompt, downloading both history datasets, resolving all region mismatches in Pyodide, and rendering an interactive Vega-Lite scatter plot across all five regions.*

**Summary of Comparison:** While **Vintent** is restricted to single-dataset charting without cross-file Python merging, both **JupyterLite AI** and **Olit** successfully complete the multi-file enrichment and 5-region visualization; **JupyterLite AI** produces a static notebook figure inside a code-cell workflow, whereas **Olit** keeps the workflow inside Galaxy's history model and outputs an interactive, dataset-backed Vega-Lite chart.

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
