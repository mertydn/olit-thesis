<br>

# <img src="figures/ufr_seal.png" alt="Seal of the University of Freiburg" height="100" align="right">AI-Assisted Scientific Visualization in Galaxy Using Orbit Lite <br clear="right">

December 2026

**Ali Mert Aydın**<br>
University of Freiburg<br>
Master's Thesis in Computer Science

## Abstract

Galaxy is widely used to analyze large volumes of biological data. Despite the wide range of tools available through its community, using these resources can be challenging for biologists without a computational background. Combining tools into multi-step workflows, selecting appropriate parameters, and resolving errors often requires experience with bioinformatics and programming. Large Language Models (LLMs) offer a practical way to make these tasks more accessible. However, many existing AI agents operate on remote servers and rely on system-level access, such as root privileges and shell environments, which raises practical concerns around computational costs, container management, and sensitive data handling.

Within the Galaxy ecosystem, **Orbit Desktop** and **Orbit Lite (Olit)** provide two runtime environments for the same Galaxy AI agent. Orbit Desktop runs locally on a host machine, while Olit adapts Orbit's unmodified agent and chat interface to run directly inside the user's web browser within Galaxy. Inspired by browser-native predecessors such as **JupyterLite AI** and **Vintent**, Olit requires no local installation, treats Galaxy as its operating system, and adds browser-specific capabilities such as in-browser Python (Pyodide) and interactive client-side charting.

In Olit, the agent keeps researchers in the loop through a *Plan First, Run Second* workflow, shared `@galaxyproject/galaxy-ops` operations, and an on-demand Skills Router that guides declarative charting (`vega_dataset`) and Galaxy's built-in visualization plugins (`save_visualization`).

The primary contribution of this thesis is a systematic empirical evaluation of these visualization agent tools and in-browser data preparation in Galaxy across three complementary levels: component-level evaluations using **Galaxy BenchOps** (a general-purpose framework for testing model and operation-layer performance across Galaxy, already being applied beyond visualization to operations such as `collection_builder`) covering 335 visualization cases and Vega-Lite tool ablations across three models, a **43-scenario end-to-end evaluation suite**, and **seven multi-turn scenario case studies** spanning tabular analytics, geospatial maps, genomic tracks, and 3D macromolecular structures. Together, these results quantify how structured schemas and client-side validation improve chart reliability, expose failure modes that only emerge across multi-turn sessions, and define practical boundaries for AI-assisted scientific visualization in Galaxy.

---

## Table of Contents

- [Chapter 1: Introduction](#chapter-1-introduction)
  - [1.1 Computational Challenges in Modern Bioinformatics](#11-computational-challenges-in-modern-bioinformatics)
  - [1.2 From Assisted Visualization to Autonomous AI Agents](#12-from-assisted-visualization-to-autonomous-ai-agents)
  - [1.3 Orbit Lite (Olit) in the Galaxy AI Ecosystem](#13-orbit-lite-olit-in-the-galaxy-ai-ecosystem)
  - [1.4 Problem Statement and Research Objectives](#14-problem-statement-and-research-objectives)
  - [1.5 Summary of Contributions](#15-summary-of-contributions)
  - [1.6 Thesis Organization](#16-thesis-organization)
- [Chapter 2: Background and Related Work](#chapter-2-background-and-related-work)
  - [2.1 The Galaxy Scientific Computing Model](#21-the-galaxy-scientific-computing-model)
  - [2.2 Assisted Visualization Systems: From Rule-Based Recommenders to LLM Agents](#22-assisted-visualization-systems-from-rule-based-recommenders-to-llm-agents)
  - [2.3 Where Does the Agent Live? Orbit Lite and Browser-Native Execution](#23-where-does-the-agent-live-orbit-lite-and-browser-native-execution)
  - [2.4 Browser-Side Computing Foundations](#24-browser-side-computing-foundations)
  - [2.5 Security, Safety, and Privacy in Scientific AI](#25-security-safety-and-privacy-in-scientific-ai)
- [Chapter 3: The Galaxy Visualization Framework and Galaxy Charts](#chapter-3-the-galaxy-visualization-framework-and-galaxy-charts)
  - [3.1 Why Galaxy Needs a Shared Visualization Framework](#31-why-galaxy-needs-a-shared-visualization-framework)
  - [3.2 Inside a Plugin's XML Contract: Structure and Input Types](#32-inside-a-plugins-xml-contract-structure-and-input-types)
  - [3.3 Static Inputs, Conditional Schemas, and Dynamic Options in Practice](#33-static-inputs-conditional-schemas-and-dynamic-options-in-practice)
  - [3.4 Galaxy's Visualization Plugins as a Queryable Database](#34-galaxys-visualization-plugins-as-a-queryable-database)
  - [3.5 From Human Forms to Agentic Control: Structured vs. Unstructured Visualization](#35-from-human-forms-to-agentic-control-structured-vs-unstructured-visualization)
- [Chapter 4: System Design and Methodology](#chapter-4-system-design-and-methodology)
  - [4.1 System Architectural Overview](#41-system-architectural-overview)
  - [4.2 Human-in-the-Loop Governance](#42-human-in-the-loop-governance)
  - [4.3 The Dynamic Skills Knowledge Architecture](#43-the-dynamic-skills-knowledge-architecture)
  - [4.4 Interactive Visual Analytics: Galaxy Charts and Vega-Lite](#44-interactive-visual-analytics-galaxy-charts-and-vega-lite)
  - [4.5 The Visualization Structure Spectrum](#45-the-visualization-structure-spectrum)
  - [4.6 Session Resumability and State Persistence](#46-session-resumability-and-state-persistence)
- [Chapter 5: Galaxy BenchOps](#chapter-5-galaxy-benchops)
  - [5.1 Benchmark Design and Evaluation Protocol](#51-benchmark-design-and-evaluation-protocol)
  - [5.2 Plugin Selection and Structured XML Plugins](#52-plugin-selection-and-structured-xml-plugins)
  - [5.3 Sensitivity to Plugin Help Texts and Input Schema Descriptions](#53-sensitivity-to-plugin-help-texts-and-input-schema-descriptions)
  - [5.4 Vega-Lite Tool Design Ablations and Failure Breakdown](#54-vega-lite-tool-design-ablations-and-failure-breakdown)
- [Chapter 6: End-to-End Visualization Scenarios](#chapter-6-end-to-end-visualization-scenarios)
  - [6.1 Multi-Turn Evaluation Harness and 43-Scenario Suite](#61-multi-turn-evaluation-harness-and-43-scenario-suite)
  - [6.2 Pass Rates, Solved Coverage, and Request Efficiency](#62-pass-rates-solved-coverage-and-request-efficiency)
  - [6.3 End-to-End Failure Analysis and Gap Against Galaxy BenchOps](#63-end-to-end-failure-analysis-and-gap-against-galaxy-benchops)
  - [6.4 Illustrative Comparison with Predecessors: JupyterLite AI and Vintent](#64-illustrative-comparison-with-predecessors-jupyterlite-ai-and-vintent)
- [Chapter 7: Selected Scenario Case Studies](#chapter-7-selected-scenario-case-studies)
  - [7.1 Overview of Case Studies](#71-overview-of-case-studies)
  - [7.2 Scenario 1: Direct Dataset Referencing (`vega-references-dataset`)](#72-scenario-1-direct-dataset-referencing-vega-references-dataset)
  - [7.3 Scenario 2: Multi-Turn Data Enrichment and Dual-Engine Charting (`vega-enriched-world-happiness`)](#73-scenario-2-multi-turn-data-enrichment-and-dual-engine-charting-vega-enriched-world-happiness)
  - [7.4 Scenario 3: In-Browser Format Repair and Bioinformatics Enrichment Dot Plot (`vega-pathway-repair-dotplot`)](#74-scenario-3-in-browser-format-repair-and-bioinformatics-enrichment-dot-plot-vega-pathway-repair-dotplot)
  - [7.5 Scenario 4: RNA-Seq Z-Score Heatmap and Clustering (`vega-rnaseq-heatmap`)](#75-scenario-4-rna-seq-z-score-heatmap-and-clustering-vega-rnaseq-heatmap)
  - [7.6 Scenario 5: Multi-Turn City Disease Maps with Kepler.gl (`viz-kepler-disease-overlay-clusters-grid`)](#76-scenario-5-multi-turn-city-disease-maps-with-keplergl-viz-kepler-disease-overlay-clusters-grid)
  - [7.7 Scenario 6: Multi-Modal IGV NGS Track Layering and Base-Level Zoom (`viz-igv-ngs-tracks`)](#77-scenario-6-multi-modal-igv-ngs-track-layering-and-base-level-zoom-viz-igv-ngs-tracks)
  - [7.8 Scenario 7: Multi-Turn NGL Protein Styling and State Preservation (`viz-ngl-protein-styling`)](#78-scenario-7-multi-turn-ngl-protein-styling-and-state-preservation-viz-ngl-protein-styling)
- [Chapter 8: Discussion and Conclusion](#chapter-8-discussion-and-conclusion)
  - [8.1 Evidence That the Dual-Pathway Mechanism Works](#81-evidence-that-the-dual-pathway-mechanism-works)
  - [8.2 Intentional Design Decisions and Trade-Offs](#82-intentional-design-decisions-and-trade-offs)
  - [8.3 Failure Mode Taxonomy and Practical Boundaries](#83-failure-mode-taxonomy-and-practical-boundaries)
  - [8.4 Threats to Validity and Future Work](#84-threats-to-validity-and-future-work)
  - [8.5 Conclusion](#85-conclusion)
- [Bibliography](#bibliography)

---

## Chapter 1: Introduction

### 1.1 Computational Challenges in Modern Bioinformatics

High-throughput technologies, such as next-generation sequencing, single-cell transcriptomics, and mass spectrometry-based proteomics, have turned biological research into a heavily data-driven field. Today, a single study can easily generate gigabytes of raw genomic reads. Extracting meaningful biological insights from these datasets requires complex analytical pipelines, involving steps like quality control, reference alignment, statistical normalization, and variant calling.

To make high-performance computing more accessible, the bioinformatics community has widely adopted workflow management platforms such as Nextflow [[2]](#bibliography) and Galaxy [[4]](#bibliography). **Galaxy** is a leading web-based example: an open-source platform designed for reproducible and transparent analysis. It allows researchers to run thousands of command-line tools without needing to manage Unix systems, compile packages, or handle software containers. Through its visual workflow canvas and built-in metadata tracking, Galaxy automatically records the provenance of every dataset.

However, despite its user-friendly interface and a repository of over 10,000 tools, a significant learning curve remains. Biologists without computational backgrounds still face several practical hurdles:

1. **Tool Selection:** There are often multiple tools available for the exact same task (e.g., aligners like Bowtie2, BWA-MEM, and HISAT2). Each has different input requirements, algorithmic assumptions, and performance trade-offs, making it difficult to choose the right one.
2. **Parameter Complexity:** Bioinformatics software typically exposes dozens of sensitive parameters, such as mismatch penalties or statistical thresholds. Choosing inappropriate settings can silently bias or invalidate downstream results.
3. **Workflow Assembly, Data Cleaning, and Visualization:** Linking different analytical steps together requires a solid grasp of data formats (e.g., FASTQ, BAM, VCF, CSV) and file transformations. Turning raw outputs into publication-ready interactive charts or specialized biological views (genome tracks, geospatial maps, or 3D molecular structures) often requires additional scripting or familiarity with complex plugin settings.

As a result, researchers often have to rely heavily on dedicated bioinformaticians, which can slow down the pace of discovery.

### 1.2 From Assisted Visualization to Autonomous AI Agents

Helping users turn raw data into effective visualizations is a long-standing problem that predates Large Language Models by several decades. Early assisted visualization systems did not rely on natural language at all; instead, they inspected the data types of a table (such as categories, numbers, or dates) and applied perceptual design rules to choose suitable chart types automatically. Foundational systems such as **APT** [[11]](#bibliography) selected visual encodings using formal rules about how accurately humans perceive position, length, and color, while exploratory tools such as **Voyager** [[14]](#bibliography) extended this idea by automatically generating a browsable gallery of recommended charts so analysts could inspect a dataset from multiple angles. A second generation of pre-LLM tools introduced natural-language interfaces (NLIs) that let users describe a desired plot in plain English: **DataTone** [[10]](#bibliography) parsed text queries and presented small interactive dropdown controls whenever a phrase could refer to more than one column or chart choice, and **NL4DV** [[13]](#bibliography) provided a reusable Python toolkit that translated English questions over tabular files directly into structured Vega-Lite chart specifications. Although these pre-LLM systems reliably produced valid charts within their built-in rules, they generally assumed clean, single-table inputs and could not inspect messy scientific files, fix formatting issues, join external reference tables, or run multi-step workflows.

Modern Large Language Models (LLMs) and autonomous software agents expand what assisted visualization can do. LLM-based charting tools such as **Chat2VIS** [[12]](#bibliography) and **LIDA** [[9]](#bibliography) removed the need for hand-crafted language parsers by generating executable plotting scripts or chart specifications directly from free-form English prompts and table summaries. Tool-augmented LLM agents go one step further: by interleaving reasoning with external tool calls, they can decompose multi-turn requests, inspect file schemas, clean and reshape data, configure specialized domain viewers, and recover from validation errors.

Despite these developments, deploying AI agents within established bioinformatics platforms introduces several technical challenges:

- **Hallucinations and Invalid Parameters:** LLMs may generate references to non-existent columns, unsupported plugin arguments, or invalid dataset identifiers. Without strict validation against the platform's schemas, these mistakes silently produce empty charts or failed jobs.
- **Provenance and Reproducibility:** Scientific workflows require transparent execution records so results can be inspected and reproduced. When AI agents execute arbitrary plotting scripts outside the platform's workflow system, intermediate transformations and chart parameters may not be captured.
- **Infrastructure and Security Risks:** Integrating AI agents into multi-user scientific platforms also raises deployment and access-control concerns. Server-hosted agents often require additional backend services, isolated compute containers, or centralized storage of user API keys.

### 1.3 Orbit Lite (Olit) in the Galaxy AI Ecosystem

The Galaxy Project developed **Orbit** as its native AI agent and conversational interface for Galaxy. Rather than maintaining separate agents for different setups, the project offers two runtime environments for the same agent:

1. **Orbit Desktop:** Runs the agent locally on a host machine, giving researchers and developers access to local shells, system Python or Conda environments, and automated CI workflows.
2. **Orbit Lite (Olit):** Runs the same Orbit agent and chat interface directly inside the user's web browser as a standard Galaxy visualization plugin.

Throughout the remainder of this thesis, we focus on **Orbit Lite (Olit)**. Olit's main contribution is bringing Orbit into the browser within Galaxy, communicating through Galaxy's REST APIs and an in-browser WebAssembly Python environment (Pyodide), which removes local installation overhead, keeps credentials client-side, and adds browser-native visualization features while using Galaxy itself as the operating system.

### 1.4 Problem Statement and Research Objectives

This thesis examines how visualization agent tools in **Orbit Lite (Olit)** can reliably prepare and visualize scientific data in Galaxy.

Driven by this premise, the primary research question is:

<p align="center">
  <strong><sup>“</sup></strong><em>How reliably can AI visualization agent tools, combining declarative client-side charting, Galaxy visualization plugins, and in-browser data preparation, analyze and visualize scientific datasets in Galaxy, and what failure modes and design boundaries emerge from systematic evaluation?</em><strong><sub>„</sub></strong>
</p>

To answer this question, the study is structured across three phases. First, we examine Orbit Lite (Olit), inspired by browser-native predecessors such as JupyterLite AI and Vintent, where the agent uses the user's Galaxy session as its operating system and runs lightweight Python locally via Pyodide without installation. Second, we use **Galaxy BenchOps** to evaluate isolated visualization operations across three models, measuring plugin selection, structured Galaxy plugin configuration, help-text sensitivity, and Vega-Lite tool design ablations. Finally, we evaluate full multi-turn workflows across a 43-scenario end-to-end suite and seven detailed scenario case studies.

To address these research questions, the thesis sets out four primary technical and evaluative objectives:

- **O1. Characterization of the Browser-Native Runtime (Olit):** Investigate the operational boundaries of a client-side execution model, examining how Web Workers, in-browser WebAssembly Python (Pyodide), and local browser storage maintain conversational state and execute data tasks without backend compute containers.
- **O2. Component-Level Benchmarking with Galaxy BenchOps:** Use Galaxy BenchOps to quantitatively measure how reliably models select Galaxy plugins, populate structured XML plugin schemas (`Kepler.gl`, `Plotly`, `IGV`, `NGL`), respond to help text and input descriptions, and benefit from controlled data loading, specification validation, and field verification in `vega_dataset`.
- **O3. End-to-End Multi-Turn Evaluation:** Evaluate how component-level reliability translates into full multi-turn visualization sessions on Galaxy across 43 scenarios, and illustrate how Olit builds on browser-native predecessors (JupyterLite AI and Vintent) on a shared multi-file enrichment and plotting task.
- **O4. Case-Study Analysis and Failure Taxonomy:** Design and run realistic multi-turn bioinformatics and geospatial case studies to document how dual-pathway routing (`save_visualization` vs. `vega_dataset`) and Pyodide preprocessing operate in practice, and classify recurring failure modes and design boundaries.

### 1.5 Summary of Contributions

The primary contributions of this thesis are as follows:

- **Component-Level Evaluation with Galaxy BenchOps:** We evaluate Olit's visualization operations using **Galaxy BenchOps**, a general-purpose benchmark framework for testing LLM and operation-layer performance across Galaxy (also used beyond visualization for operations such as `collection_builder`). Across 335 visualization cases and Vega-Lite tool ablations on three models (`gemma-4-31b-it`, `gpt-oss-120b`, `qwen-3.8-27b`), these experiments quantify the advantage of structured Galaxy plugins, XML help texts, schema fixes, and the `-14` to `-22 pp` cost of removing Vega-Lite validation.
- **Analysis of Orbit Lite (Olit)'s Visualization Architecture:** We analyze **Orbit Lite (Olit)**, a browser-native runtime for Galaxy's agent inspired by JupyterLite AI and Vintent, and frame its dual-pathway visualization layer (`save_visualization` and `vega_dataset`) along a four-tier structure-versus-flexibility spectrum.
- **End-to-End Scenario Suite and Multi-Turn Case Studies:** We evaluate a 43-scenario end-to-end visualization suite alongside seven detailed multi-turn case studies (covering Vega-Lite, Plotly, Kepler.gl, IGV, and NGL), surfacing concrete bugs in plugin descriptions, schema round-tripping, and retry loops.

### 1.6 Thesis Organization

The remainder of this thesis is structured as follows:

- **[Chapter 2 (Background and Related Work)](#chapter-2-background-and-related-work):** Reviews Galaxy's computing model, traces the evolution of assisted visualization systems from pre-LLM recommenders and NLIs to LLM agents, and covers the browser-native execution and security foundations behind Olit.
- **[Chapter 3 (The Galaxy Visualization Framework and Galaxy Charts)](#chapter-3-the-galaxy-visualization-framework-and-galaxy-charts):** Introduces Galaxy Charts from first principles, explaining its three-layer architecture (declarative XML contract, headless runtime, and optional UI), typed inputs and conditional option resolution, Galaxy's visualization plugin catalog, and how this structured contract enables an AI agent to control specialized viewers.
- **[Chapter 4 (System Design and Methodology)](#chapter-4-system-design-and-methodology):** Details Orbit Lite (Olit)'s browser architecture, human-in-the-loop governance, the dynamic Skills Router, the dual-pathway visualization engine, the visualization structure spectrum, and session persistence.
- **[Chapter 5 (Galaxy BenchOps)](#chapter-5-galaxy-benchops):** Evaluates isolated visualization operations using **Galaxy BenchOps** across three models, covering plugin selection, structured XML plugins, help-text and schema sensitivity, and Vega-Lite tool design ablations.
- **[Chapter 6 (End-to-End Visualization Scenarios)](#chapter-6-end-to-end-visualization-scenarios):** Presents the 43-scenario multi-turn evaluation suite, analyzes failure patterns and the gap against Galaxy BenchOps, and illustrates how Olit relates to its predecessors JupyterLite AI and Vintent on a shared prompt.
- **[Chapter 7 (Selected Scenario Case Studies)](#chapter-7-selected-scenario-case-studies):** Walks through seven representative multi-turn case studies spanning Vega-Lite analytics, Pyodide format repair and clustering, Kepler.gl maps, IGV genomic tracks, and NGL 3D protein structures.
- **[Chapter 8 (Discussion and Conclusion)](#chapter-8-discussion-and-conclusion):** Synthesizes evidence for the dual-pathway architecture, discusses intentional design trade-offs and observed failure modes, outlines threats to validity and future work, and concludes the thesis.

---

## Chapter 2: Background and Related Work

### 2.1 The Galaxy Scientific Computing Model

Galaxy is one of the most widely used open-source workflow platforms in the life sciences, serving tens of thousands of researchers through large public servers like `usegalaxy.eu` [[4]](#bibliography). The platform is built around a few core concepts designed to ensure that scientific analyses remain transparent and reproducible:

#### 2.1.1 Histories, Datasets, and Provenance Graphs

In Galaxy, the main workspace for any analysis is the **History**. A history acts as an ordered, permanent record of all datasets generated during a session. Under the hood, every item in a history is managed as a *History Dataset Association* (HDA), which includes:

- A simple sequential number for the user interface (HID, e.g., `#1`, `#2`);
- A unique, permanent internal identifier (Encoded ID, e.g., `f2db41e1fa331b3e`);
- A specific file datatype (e.g., `fastq.gz`, `bam`, `tabular`, `vcf`) that determines which downstream tools can process it;
- A direct link to the job that created it, recording the exact tool version, parameters, standard output, and execution environment.

To track this information, Galaxy structures dataset provenance as a directed acyclic graph (DAG). This means that for any given file or final result, the system can easily trace its entire lineage, identifying every previous tool, parameter setting, and source file that contributed to its creation.

#### 2.1.2 Tool Models and Metadata Discovery

Galaxy tools are formally declared using declarative XML specifications that define CLI command templates, conditional inputs, validation rules, and output formats. When a tool is run, Galaxy passes user parameters into an isolated container on a compute cluster.

Beyond individual tools, the **Intergalactic Workflow Commission** (IWC) curates standardized, peer-reviewed computational pipelines across disciplines such as single-cell RNA-seq, microbial genomics, and epigenetics. These workflows encode multi-step best practices, eliminating the need for researchers to manually invent pipelines.

#### 2.1.3 The Galaxy Visualization Framework

Visual inspection is vital for assessing data quality and interpreting statistical distributions. Galaxy provides an integrated visualization subsystem capable of rendering datasets through client-side browser plugins, including genome browsers (IGV [[16]](#bibliography)), 3D molecular structure viewers (NGL [[17]](#bibliography), Mol*), geospatial map viewers (Kepler.gl), and statistical charting packages (Plotly), and saving configured views as persistent, shareable Galaxy Visualization objects. Because Galaxy's declarative visualization plugin framework (**Galaxy Charts**) is central to how Olit discovers and configures these viewers, Chapter 3 examines its architecture, plugin catalog, and typed XML contract in detail.

### 2.2 Assisted Visualization Systems: From Rule-Based Recommenders to LLM Agents

Research on assisting users in constructing effective visualizations spans three major generations, from formal rule-based recommenders and pre-LLM natural-language interfaces to modern tool-augmented LLM agents.

#### 2.2.1 Rule- and Constraint-Based Visualization Recommenders (Pre-LLM)

Long before Large Language Models, visualization researchers built automated tools to answer a practical question: given a data table, which chart type and visual channels best represent its columns without misleading the reader?

- **APT (A Presentation Tool)** [[11]](#bibliography) was the foundational system in this area. Rather than letting users pick a chart manually, APT treated chart design as a rule-based search guided by two principles: *expressiveness* (a chart should show all facts in the data and nothing false) and *effectiveness* (more important variables should be mapped to visual channels that humans judge more accurately, such as spatial position over color shade). Given a relational table and its field types, APT automatically synthesized a valid chart design that satisfied both criteria.
- **Voyager** [[14]](#bibliography) brought automated recommendation into interactive data exploration. Instead of predicting a single "best" chart, Voyager profiled the statistical properties of each column and combined them with perceptual ranking rules to produce a browsable gallery of candidate visualizations. Analysts could scan distributions and pairwise relationships immediately and refine the gallery by selecting fields of interest.

Both systems illustrate the main strength and limitation of pre-LLM recommenders. Because every chart is constructed inside a fixed grammar and rule set, the resulting specifications are syntactically valid and perceptually sound. Within bioinformatics specifically, widely used non-LLM web platforms such as **SRplot** [[15]](#bibliography) adopt a related template-driven model, offering over 120 point-and-click biological plotting forms (such as heatmaps, volcano plots, and PCA). However, both general recommenders and template platforms assume that the user already has a single, clean, ready-to-plot table; they do not repair malformed scientific files, merge multiple datasets, compute derived statistics, or configure specialized non-tabular viewers such as genome browsers or 3D molecular structures inside an analysis workflow.

#### 2.2.2 Pre-LLM Natural-Language Visualization Interfaces (NLIs)

While recommenders reduced the effort of picking visual encodings, users still had to navigate graphical menus and shelves to express specific analytical questions. A parallel line of pre-LLM research therefore explored **natural-language interfaces (NLIs)** that let users request charts in plain English using classical natural-language parsers and rule-based intent mapping:

- **DataTone** [[10]](#bibliography) focused on a core challenge of human language: everyday requests are often ambiguous (for instance, a word like "region" or "rate" might match multiple columns, or a comparison might fit either a bar chart or a map). Rather than guessing silently and producing the wrong plot, DataTone parsed the user's query into a best-effort chart and displayed lightweight interactive *ambiguity widgets* next to the chart so the user could immediately clarify which column, aggregation, or visual encoding they meant.
- **NL4DV** [[13]](#bibliography) made natural-language chart generation reusable for application developers. Delivered as a Python toolkit, NL4DV accepts a tabular dataset and an English query, runs linguistic parsing and lexical matching to detect referenced columns and analytical tasks, and outputs a scored list of structured **Vega-Lite** [[18]](#bibliography) JSON specifications rather than raw drawing code.

Pre-LLM NLIs proved two lessons that remain central today: users benefit from iterative refinement, and targeting a structured chart grammar such as Vega-Lite keeps outputs verifiable. Yet because these systems relied on hand-crafted linguistic rules and string matching against column headers, they struggled with unfamiliar bioinformatics terminology, messy or cryptic column names, and requests that required intermediate data transformations before a chart could even be drawn.

#### 2.2.3 LLM-Assisted Visualization and Scientific Agents

Large Language Models removed much of the brittleness of rule-based parsers because they can interpret free-form phrasing, domain terminology, and multi-step instructions without hand-written grammars. Combined with tool-augmented reasoning loops such as **ReAct** (Reasoning + Acting) [[7]](#bibliography) and **Toolformer** [[8]](#bibliography), this led to two closely related lines of work:

- **LLM Charting Systems:** Instead of mapping words through rigid linguistic rules, LLM charting tools pass table metadata and user prompts directly to a language model. **Chat2VIS** [[12]](#bibliography) takes a natural-language request together with a lightweight description of a table's columns and types, prompts an LLM to write an executable Python plotting script, and renders the resulting figure, demonstrating that general-purpose LLMs can handle complex phrasing and chart customization with minimal custom NLP engineering. **LIDA** [[9]](#bibliography) structures this process into an explicit multi-stage pipeline: it first summarizes the dataset into a compact profile, then proposes candidate analytical goals, generates visualization code across multiple libraries (including Matplotlib and Vega-Lite), and uses an automated evaluation and repair loop to fix syntax or design issues. Even with such pipelines, however, generating unconstrained plotting scripts carries practical risks for scientific work: models can hallucinate column names, produce static images that lose interactive exploration, or run ad-hoc code that is disconnected from reproducible dataset provenance.
- **Domain-Specific Scientific Agents:** In chemistry and molecular biology, **ChemCrow** [[1]](#bibliography) integrates specialized chemistry tools with an LLM core for synthesis planning, while **GeneGPT** [[6]](#bibliography) augments language models with NCBI Web APIs for real-time database queries. Yet most scientific agents operate as standalone CLI tools or notebook wrappers outside established workflow platforms like Galaxy, where dataset provenance, institutional compute allocation, and audit trails are mandatory.

Olit sits at the intersection of these traditions: it combines declarative Vega-Lite specifications and Galaxy's native visualization plugins (`kepler`, `igv`, `ngl`, `plotly`) with in-browser Pyodide data preparation so messy multi-file scientific datasets can be cleaned and visualized inside Galaxy's history model.

### 2.3 Where Does the Agent Live? Orbit Lite and Browser-Native Execution

The integration of artificial intelligence into the Galaxy ecosystem centers on a fundamental architectural question: *Where does the AI agent live, and who owns its execution environment?*

#### 2.3.1 Browser-Native Adaptation of Orbit and Predecessor Inspiration

Rather than maintaining two separate agents, **Orbit Desktop** and **Orbit Lite (Olit)** run the same Galaxy AI agent in two host environments. Olit runs Orbit's agent code directly without modification and uses its conversational interface; both environments share the same agent loop, Skills router, `@galaxyproject/galaxy-ops` layer, and visualization tools (`vega_dataset` and `save_visualization`). While Orbit Desktop runs locally on a host machine with shell and Conda access (Table 2.1), **Olit** runs inside the user's browser as a standard Galaxy visualization plugin: requiring no local installation, treating **Galaxy itself as its operating system**, authenticating via ambient browser session cookies, running lightweight Python in **Pyodide**, and rendering interactive charts in its Artifact Pane.

Olit's design draws directly on two browser-native predecessors: **JupyterLite AI** (alongside **Jupyternaut** in the Jupyter ecosystem), which demonstrated that an AI assistant and a WebAssembly-backed Python environment can run completely inside the browser next to interactive notebooks, and **Vintent**, Galaxy's earlier intent-driven single-dataset charting plugin.

| Layer / Dimension | Orbit Desktop | Olit (Browser Runtime) |
| :--- | :--- | :--- |
| **Shared Components** | Orbit agent implementation, chat UI, Skills router, `@galaxyproject/galaxy-ops`, visualization tools | Same Orbit agent implementation, chat UI, Skills router, `@galaxyproject/galaxy-ops`, visualization tools |
| **Operating Environment** | Local host machine with shell and CI support | Web browser tab inside Galaxy (Galaxy as OS) |
| **Python Execution** | System Python / Conda | In-browser Pyodide (WebAssembly) |
| **Delivery & Auth** | Local installation, Galaxy API keys | Zero-installation Galaxy plugin, browser session cookies |
| **Runtime-Specific Features** | Local binaries, containers, shell scripting | Browser Artifact Pane, Vega-Embed rendering, OPFS/SQLite & Galaxy Visualization session persistence |

*Table 2.1: Shared Orbit components vs. runtime-specific capabilities in Orbit Desktop and Olit.*

#### 2.3.2 The Five Pillars of "Browser Owns the Agent"

Olit's architecture is rooted in the deliberate decision to place agent ownership inside the user's web browser tab rather than an auxiliary server. This design is justified by five technical pillars:

1. **Large-Capacity Local Persistence:** Modern browsers allocate up to ~2 GB of dedicated client-side storage per origin via the Origin Private File System (OPFS). Olit utilizes embedded SQLite within OPFS to maintain complete conversational history, tool journals, and intermediate scratchpad data across page reloads with zero server database bloat.
2. **Near-Native Computational Performance:** Compiling CPython and core scientific libraries (NumPy, Pandas, SciPy) to WebAssembly yields execution speeds within ~2× of native machine code [[3]](#bibliography), [[5]](#bibliography). This enables rapid tabular preprocessing, summary statistics, and visual data preparation locally without server round-trip latency.
3. **Distributed Zero-Cost Infrastructure:** Centralized AI agent hosting requires allocating dedicated cloud containers or GPU instances per active researcher, creating severe cost scaling bottlenecks for non-profit academic servers. In Olit, the agent's logic and lightweight Python execution run directly on the user's computer.
4. **Galaxy as the Operating System:** Rather than managing a conventional POSIX filesystem, Olit treats Galaxy itself as the underlying operating system. Galaxy manages datasets, access control, persistent research artifacts, cluster job scheduling, and cryptographic provenance, allowing the client-side agent to remain lean and stateless.
5. **Zero-Installation Access:** Researchers often face administrative hurdles when installing local software or setting up command-line API tokens. As a standard Galaxy visualization plugin, Olit requires zero installation, launching instantaneously from any browser window on any device.

### 2.4 Browser-Side Computing Foundations

Running an autonomous agent in a web browser relies on three modern client-side web standards:

- **WebAssembly and Pyodide:** WebAssembly is a low-level, high-performance binary instruction format designed for near-native execution speed in web browsers [[5]](#bibliography). **Pyodide** [[3]](#bibliography) ports the standard CPython interpreter and core scientific libraries (NumPy, Pandas, SciPy) to WebAssembly. Within Olit, Pyodide serves as an isolated client-side scratchpad for inspecting tabular headers, cleaning formats, and computing summary statistics without submitting small formatting jobs to remote Galaxy cluster queues. Browser sandboxing restricts Pyodide from touching the local host filesystem, subjects outbound requests to CORS policies, and caps memory at browser tab quotas, reinforcing a clean division of labor where lightweight preparation runs in the browser and heavy genomic workloads run as tracked Galaxy cluster jobs.
- **Asynchronous Execution via Web Workers:** Executing LLM streaming, JSON Schema validation, and Pyodide calculations on the browser's main UI thread would freeze the interface. Olit decouples the agent engine entirely from the UI shell by running Orbit's core inside a dedicated background **Web Worker**, communicating with the UI over asynchronous message passing.
- **Persistent Client-Side Storage via OPFS and SQLite:** To prevent page reloads from discarding long-running analytical state, Olit uses `pi-durable`, an embedded SQLite database backed by the browser's **Origin Private File System** (OPFS), allowing active sessions to recover their exact conversation and tool state immediately after a refresh.

### 2.5 Security, Safety, and Privacy in Scientific AI

Autonomous scientific agents interact with sensitive biological datasets and shared compute resources, requiring two client-side security safeguards:

- **Client-Side Credential Isolation:** Rather than sending model API keys (e.g., OpenAI or Gemini tokens) to a central application server, Olit keeps provider credentials solely in browser tab memory and sends LLM requests directly from the client browser to the provider endpoint, so Galaxy servers never store or log user keys.
- **Prompt Injection and Homoglyph Filtering:** Biological datasets frequently contain uncurated annotations, FASTA headers, or tabular metadata that could embed prompt-injection payloads. Olit sanitizes inputs by stripping internal control sequences, folding Cyrillic, Greek, and mathematical confusable homoglyphs into canonical Latin ASCII before tool routing, and treating all text read from datasets or Galaxy records strictly as passive data rather than instructions.

---

## Chapter 3: The Galaxy Visualization Framework and Galaxy Charts

Scientific platforms like Galaxy must visualize radically different kinds of data, from 3D protein structures and brain imaging volumes to genomic read alignments, phylogenetic trees, geospatial maps, and statistical matrices. Building each viewer as an isolated web application with custom settings forms and bespoke data-loading code would quickly become unmanageable for both developers and users. **Galaxy Charts** (`galaxy-charts`) solves this problem by providing the shared browser plugin framework for the Galaxy Project. It gives every visualization plugin a standard way to describe what files it can open, declare its configurable settings, load live options from Galaxy, and persist configured views back into the platform.

### 3.1 Why Galaxy Needs a Shared Visualization Framework

Different scientific viewers rely on completely different rendering libraries: a 3D molecular viewer may use WebGL, a map viewer may use React, and a statistical chart may use plain JavaScript or Vue. Despite these differences, every viewer integrated into Galaxy needs the exact same surrounding infrastructure: matching compatible datasets, presenting valid configuration controls, fetching live dataset metadata (such as table columns or reference genomes), and saving a reproducible configuration that can be reopened or shared later.

Galaxy Charts separates this shared plugin infrastructure from both the viewer's rendering code and Galaxy's user interface across three layers:

1. **Declarative XML Contract:** Each plugin ships with an XML definition file describing which Galaxy datatypes it accepts, what configuration parameters exist, what data types and allowed choices each parameter expects, and how parameters depend on one another.
2. **Headless Runtime (`galaxy-charts/runtime`):** A UI-independent JavaScript layer that interprets the XML contract and resolves dynamic options against Galaxy's REST API (for example, listing columns of a tabular dataset, finding compatible files in the user's history, or loading reference genome catalogs through functions such as `getOptions`).
3. **Optional Vue 3 UI:** Reusable Vue 3 components that automatically turn the resolved contract into a consistent configuration form and side panel inside Galaxy. Meanwhile, the visualization plugin itself remains completely framework-independent and can be written in plain JavaScript, React, Vue, or WebGL libraries.

In practice, opening and configuring a visualization in Galaxy follows a clear four-step flow:

1. **Discovery:** When a researcher inspects a dataset in their Galaxy history, Galaxy checks each plugin's XML declaration and offers only the viewers compatible with that file format (such as NiiVue for a `.nii1` brain scan or NGL Viewer for a `.pdb` protein structure).
2. **Schema and Option Resolution:** When a viewer is launched, the headless runtime reads the plugin's XML file and queries Galaxy's API to populate context-dependent choices, such as the active table's column names or available reference genomes.
3. **Configuration:** Galaxy Charts renders those typed controls in the configuration panel (or exposes the exact same resolved schema programmatically to a headless client).
4. **Rendering and Persistence:** Every valid configuration becomes a structured JSON object passed to the viewer's rendering code and saved inside Galaxy as a persistent, shareable Visualization record.

### 3.2 Inside a Plugin's XML Contract: Structure and Input Types

Because the XML contract drives discovery, form generation, and validation, understanding its structure makes the entire framework clear. Every Galaxy Charts plugin XML file combines four core sections:

- **`<data_sources>`:** Declares which Galaxy dataset datatypes can launch the plugin, such as `nii1` and `nii1.gz` for NiiVue, `newick` and `nhx` for Phylocanvas, or `tabular` and `csv` for Heatmap and Plotly.
- **`<settings>`:** Defines a single set of global visualization parameters (such as NiiVue's `colormap`, `gamma`, and `opacity`, or Phylocanvas's `tree_type` and `node_shape`).
- **`<tracks>`:** Defines repeatable per-series, per-track, or per-layer entries so a single saved visualization can combine multiple datasets or layers (such as `x`, `y`, and `z` matrix mappings in Heatmap, or multiple series in Plotly).
- **`<specs>` and `<help>`:** `<specs>` holds static plugin metadata, while `<help>` stores Markdown usage documentation shown in the UI and available to any client inspecting the plugin.

Inside `<settings>` and `<tracks>`, parameters are not untyped text boxes. Every parameter is declared as a **typed `<input>` element** with a `name`, `label`, `type`, optional `help`, default `value`, and validation bounds (`min`, `max`, `optional`). Table 3.1 summarizes the input types supported across Galaxy Charts plugins.

| Category | XML `<type>` | Purpose and Validation Semantics | Representative Plugin Examples |
| :--- | :--- | :--- | :--- |
| **Primitive Scalars** | `boolean`, `integer`, `float`, `text`, `textarea`, `color`, `select` | Typed scalar settings with optional `min`/`max` ranges or fixed `<data>` enum choices. | NiiVue `gamma`, `opacity` (`float`), `colormap` (`select`); Phylocanvas `edge_color` (`color`). |
| **Tabular Columns** | `data_column`, `data_field` | Binds a parameter to columns of the active dataset, either as 1-based column indices (`data_column`) or named fields with numeric filtering (`data_field`). | Plotly and Heatmap `x`, `y`, `z` (`data_column`); Kepler `lat`, `lng`, `color_field` (`data_field`). |
| **Galaxy Datasets** | `data` | Selects a history dataset filtered by `<extension>` (stored as a structured dataset object). | IGV `urlDataset` (`bam`, `bedgraph`, `vcf`, `gff3`, ...) or history `fasta` genome. |
| **Reference Catalogs** | `data_table`, `data_json` | Populates choices dynamically from a Galaxy server data table (`fasta_indexes`) or a remote JSON catalog URL. | IGV remote genome picker (`genomes.json` via `data_json`) and built-in Galaxy reference genomes (`fasta_indexes` via `data_table`). |
| **Dependent Trees** | `conditional` | Combines a `<test_param>` selector with `<cases>` branches whose nested inputs change dynamically based on the selected value. | Heatmap `x_axis_type` and `y_axis_type`; Kepler `view` (`fit` vs. `custom`) and `layer.type`. |

*Table 3.1: Summary of Galaxy Charts XML input types and dynamic option sources used across Galaxy visualization plugins.*

### 3.3 Static Inputs, Conditional Schemas, and Dynamic Options in Practice

In practice, plugin XML ranges from simple flat settings to context-dependent trees. Viewers such as NiiVue, Phylocanvas, and NGL Viewer rely primarily on flat `<settings>` inputs. For example, a single numeric parameter in `niivue.xml` declares its label, name, floating-point type, default, and valid range in a few lines:

```xml
<input>
    <label>Opacity</label>
    <name>opacity</name>
    <type>float</type>
    <value>1</value>
    <min>0</min>
    <max>1</max>
</input>
```

From this short block alone, both Galaxy's UI and any programmatic client immediately know that `opacity` must be a number between `0` and `1` with a default of `1`.

More complex viewers such as Heatmap, IGV, and Kepler.gl face two additional requirements: some settings only make sense after an earlier choice is made, and some valid options cannot be hardcoded in XML because they depend on the active Galaxy server or user history. Galaxy Charts handles both through **`<conditional>`** inputs and dynamic option types. In `igv.xml`, the `source` parameter asks where the reference genome comes from and switches the nested `genome` input dynamically between a remote JSON catalog (`data_json`), a Galaxy server data table (`data_table`), or a FASTA dataset in the user's history (`data`):

```xml
<input>
    <name>source</name>
    <type>conditional</type>
    <test_param><name>origin</name><type>select</type><value>igv</value></test_param>
    <cases>
        <cases><value>igv</value><inputs><inputs><name>genome</name><type>data_json</type>...</inputs></inputs></cases>
        <cases><value>builtin</value><inputs><inputs><name>genome</name><type>data_table</type>...</inputs></inputs></cases>
        <cases><value>history</value><inputs><inputs><name>genome</name><type>data</type>...</inputs></inputs></cases>
    </cases>
</input>
```

Together, conditional schemas and dynamic option resolution keep each plugin's configuration surface minimal and context-aware. Only the parameters relevant to the active branch are exposed, while context-dependent inputs (such as dataset columns, matching history files, server tables, and remote catalogs) are populated automatically at runtime rather than hardcoded in the XML.

### 3.4 Galaxy's Visualization Plugins as a Queryable Database

Because every browser visualization in Galaxy follows this same XML contract, the catalog as a whole behaves less like a loose collection of web apps and more like a **structured, queryable database of scientific viewers**. Galaxy's visualization catalog includes **56** browser visualization plugins built on Galaxy Charts, spanning nearly every major scientific data modality:

- **Statistical, Tabular, and Network Plotting (14):** `plotly`, `plotly_box`, `plotly_groups`, `plotly_heatmap`, `plotly_histogram`, `plotly_pie`, `plotly_surface`, `plotly_volcano`, `pca`, `heatmap`, `venn`, `tabulator`, `cytoscape`, and `ts_visjs`.
- **Geospatial and GIS Mapping (3):** `kepler`, `openlayers`, and `rustgis`.
- **Genomics, Sequence, RNA, and Phylogenetics (13):** `igv`, `locuszoom`, `alignment`, `alignmentviewer`, `seqviz`, `drawrna`, `phylocanvas`, `aequatus`, `chiraviz`, `hivtrace`, `hyphyvision`, `unipept`, and `varri`.
- **3D Macromolecular, Chemical, and Proteomics Viewers (5):** `ngl`, `molstar`, `rmsxflipbook`, `smilesdrawer`, and `mvpapp`.
- **Biomedical, Microscopy, and Volumetric Imaging (8):** `niivue`, `nora`, `vitessce`, `vizarr`, `openseadragon`, `tiffviewer`, `annotateimage`, and `vtk`.
- **Astronomy, Scientific Formats, Media, and Interactive Environments (13):** `h5web`, `fitsgraph`, `aladin`, `atlas`, `rerunio`, `jsonviewer`, `aceeditor`, `markdown`, `pdf`, `plyr`, `warc`, `jupyterlite`, and `olit`.

Each entry registers its metadata, supported datatypes, typed inputs, and help documentation in one uniform format. Given any dataset in a user's history, neither Galaxy nor an external client has to guess which viewer supports a `pdb`, `nii1`, `bam`, or `geocsv` file: it queries the registry and matches the dataset's format directly against each plugin's declared data sources.

### 3.5 From Human Forms to Agentic Control: Structured vs. Unstructured Visualization

The architectural split in Section 3.1 has a decisive consequence for AI-assisted visualization: because the headless runtime (`galaxy-charts/runtime`) does not depend on Vue or the browser UI, **Olit consumes the exact same XML contract and option-resolution semantics as human users**. There is no separate, hand-maintained specification for the AI agent that could drift out of sync with the underlying plugins.

This explains two foundational ideas in this thesis:

1. **One Generic Tool Interface Across Plugins:** Because every plugin declares its supported datatypes, conditional branches, typed inputs, live option sources, and help text in XML, Olit does not need separate hardcoded tools for Kepler.gl, IGV, NGL, NiiVue, or Plotly. Instead, a single `save_visualization` workflow queries the plugin's XML declaration from Galaxy, resolves its typed schema and dynamic options, validates the model's proposed JSON configuration before saving, and persists the resulting visualization into Galaxy's registry. Adding or updating a plugin automatically exposes its parameters to the agent.
2. **Structured vs. Unstructured Visualization:** Declarative XML provides a structured visualization interface: every configurable option is explicitly declared with its expected type, valid choices, and conditional dependencies. Rather than asking a model to guess undocumented APIs or synthesize free-form rendering code from scratch, the agent operates within a clear, verifiable contract suited to specialized domain viewers. By contrast, unstructured approaches such as writing custom plotting scripts offer broader layout and styling freedom, but rely on the model to manage syntax, data transformations, and library behavior without upfront schema guardrails.

---

## Chapter 4: System Design and Methodology

### 4.1 System Architectural Overview

Orbit Lite (**Olit**) adapts Galaxy's Orbit agent core to run directly inside the user's browser within Galaxy. Figure 4.1 outlines the macro-level ecosystem topology, separating shared components (Galaxy core, `@galaxyproject/galaxy-ops`, Orbit's agent core, shared skills, and visualization tools) from Olit's browser-specific capabilities and the evaluation harness.

<div align="center">

![Galaxy AI Ecosystem Architecture](figures/arch_ecosystem.svg)

*Figure 4.1: Macro-level architecture of the Galaxy AI ecosystem, showing how Olit runs the shared Orbit agent core inside the browser alongside its browser-specific visualization and Pyodide capabilities.*

</div>

#### 4.1.1 Delivery Model and Browser-Specific Extensions

Olit is delivered as a standard Galaxy visualization plugin built on `galaxy-charts`, loading directly inside the Galaxy web interface from any history or dataset without standalone services or local setup. Inside the browser, Olit decouples the UI shell from the background worker and layers browser-specific capabilities over the unmodified Orbit core (Figure 4.2):

<div align="center">

![Internal Layout of Olit's Browser Runtime](figures/olit_browser_runtime.svg)

*Figure 4.2: Internal layout of Olit's browser runtime over remote Galaxy infrastructure.*

</div>

The browser runtime is split into two main parts:

1. **The UI Shell:** Renders Orbit's chat interface (chat pane, message streaming, and approval dialogs) alongside Olit's Artifact Pane for live interactive charts and saved Galaxy visualizations.
2. **The Agent Engine:** Runs Orbit's unmodified agent core inside a background Web Worker (`pi-durable`) for conversation state, tool dispatching, prompt assembly, and LLM communication, extended with browser-side Pyodide execution, OPFS/SQLite persistence, ambient Galaxy cookie authentication, Vega-Embed rendering, and Galaxy Visualization session persistence.

#### 4.1.2 The Shared Operation Layer: @galaxyproject/galaxy-ops and galaxy-mcp

Tool execution in Olit relies on `@galaxyproject/galaxy-ops`, a shared TypeScript library defining typed operations for Galaxy's REST API, covering dataset retrieval, history inspection, tool parameters, workflow runs, and visualizations:

1. **Browser Runtime (Olit):** Bundles `@galaxyproject/galaxy-ops` inside the background Web Worker and sends authenticated REST calls using ambient Galaxy session cookies, without manual API key setup.
2. **Host & MCP Clients (`Orbit Desktop` and `galaxy-mcp`):** Reuse the same operation library in Node.js (authenticating with Galaxy API keys) or behind an MCP server so external clients invoke identical operations over JSON-RPC.

Using one shared operation library guarantees consistent tool schemas, parameter checks, and API calls across Olit and the broader Galaxy AI ecosystem.

### 4.2 Human-in-the-Loop Governance

To prevent an autonomous agent from launching unverified tools, wasting cluster compute time, or overwriting user data, Orbit enforces a **Plan First, Run Second** lifecycle:

1. **Data Exploration:** The agent first inspects dataset metadata (column names, datatypes, sample counts) using read-only operations.
2. **Plan Formulation:** It drafts a step-by-step execution plan detailing tool choices and proposed parameters.
3. **User Review:** The plan is presented in the UI so the researcher can **Approve**, **Edit**, or **Reject** it while the agent pauses completely.
4. **Execution and Tracking:** Once approved, the agent submits jobs through the Galaxy API in sequence and monitors their progress.

Additionally, destructive operations (such as purging histories, deleting datasets, or stopping active workflows) are guarded by a dedicated confirmation gate (`destructiveGate`) that prompts the user explicitly even during an approved execution phase.

### 4.3 The Dynamic Skills Knowledge Architecture

Pasting complete documentation for Galaxy's thousands of tools and visualization plugins into every system prompt increases cost and degrades instruction following. Orbit's shared agent core instead uses an on-demand **Skills Router**: the system prompt carries only a lightweight index of skill names, summaries, and trigger conditions, and the agent calls `skills_fetch({ path })` whenever a task matches a skill.

Procedural knowledge is organized into shared **`galaxy-skills`** (collections, tool authoring, IWC workflow best practices) and browser/visualization skills (**`olit-skills`**, guiding preview-versus-saved plugin choices and Vega-Lite rules). To eliminate network latency and prevent remote prompt injection, all skills are **vendored at build time** and cryptographically pinned in `skills.lock.json`.

### 4.4 Interactive Visual Analytics: Galaxy Charts and Vega-Lite

Visual data exploration is handled by two visualization tools (`visualizations.ts` and `vega.ts`) exposed to the Orbit agent and rendered interactively inside Olit's Artifact Pane (Figure 4.1, Subgraph 5):

1. **`save_visualization` (Galaxy Display Plugins):** For established biological and spatial formats, the agent uses Galaxy's native visualization registry, including Plotly for statistical charts, Kepler.gl for `geocsv` and `geojson` geospatial maps, IGV [[16]](#bibliography) for BAM/BedGraph/VCF/GFF3 genomic tracks, and NGL [[17]](#bibliography) for PDB 3D macromolecular structures. The tool checks parameters against each plugin's XML schema, saves the visualization in Galaxy, and renders it in Olit's Artifact Pane.
2. **`vega_dataset` (Client-Side Vega-Lite):** When custom statistical charts are needed (such as grouped boxplots, enrichment dot plots, or clustered expression heatmaps), the agent calls `vega_dataset` using **Vega-Lite** [[18]](#bibliography). Instead of pasting raw rows into the prompt or rendering unchecked JSON, the tool binds the chart directly to the Galaxy dataset URL (`/api/datasets/{id}/display`), checks that the Vega-Lite specification compiles, and verifies that every referenced column exists in the target dataset, returning concrete errors to the agent when something is invalid so it can fix the spec before drawing a blank chart. Chapter 5 evaluates how much each of these checks affects chart reliability.

To keep analyses reproducible, whenever a chart requires multi-file joins, format cleanup, or statistical reshaping, the agent computes and uploads the transformed table to the Galaxy history first rather than hardcoding or fabricating points inside a chart specification.

### 4.5 The Visualization Structure Spectrum

There is a basic trade-off in scientific plotting between how much structure a tool enforces and how much flexibility it gives the user. Figure 4.3 lays out four common levels as a horizontal triangle, going from the most structured option on the right tip to free-form Python code on the wide left side.

<div align="center">

![Visualization Structure vs. Flexibility Spectrum](figures/viz_structure_spectrum.svg)

*Figure 4.3: Four visualization levels arranged from free-form Python plotting on the left to fixed Galaxy Charts JSON on the right. Olit uses Tiers 1 and 2.*

</div>

1. **Tier 1: Galaxy Charts JSON (`save_visualization`):** At the right tip are Galaxy's built-in display plugins such as Plotly, Kepler.gl, IGV, and NGL. Each plugin only accepts a fixed set of JSON parameters defined in its XML file. You can only change the settings the plugin supports, so flexibility is limited, but every chart is checked against a known schema, saved in Galaxy, and works out of the box for specialized formats like genomic tracks, 3D structures, and maps.
2. **Tier 2: Single-Dataset Vega-Lite (`vega_dataset`):** Moving one step left, `vega_dataset` lets the agent build custom charts (scatter plots, grouped boxplots, dot plots, heatmaps) from one Galaxy table (`CSV`, `TSV`, or `Tabular`). It gives much more layout freedom than fixed plugins without needing custom plotting scripts, while keeping the chart tied directly to a single history dataset.
3. **Tier 3: Multi-Dataset Vega-Lite:** Standard Vega-Lite specs can also pull in extra tables and join them on the fly using `transform.from.data`. This makes it possible to combine data inside the chart spec itself, but those joins happen hidden inside the visualization rather than creating a new dataset in the Galaxy history.
4. **Tier 4: Free-Form Python Plotting:** On the wide left side is plain Python plotting code, such as Matplotlib or Seaborn in a JupyterLite AI notebook. You can draw almost anything this way, but there is no schema checking, and reproducing the plot means re-running the script rather than loading a saved chart definition linked to a Galaxy dataset.

Olit sticks to **Tiers 1 and 2**. When a plot needs data from multiple files or heavy reshaping, the agent does not try to do that inside the chart spec or draw a static Python figure. Instead, it prepares the data first using Pyodide or a Galaxy tool, uploads the cleaned table to the history, and then plots that table with Tier 1 or Tier 2.

In principle, an architecture can always shift from right to left (moving from structured tools toward less structured or unstructured ones) because a more flexible layer can replace what a narrower tool does. Shifting toward the unstructured side has clear upsides: the agent is rarely blocked by missing plugin options, unusual layouts, or strict schema errors, and it can handle custom joins in one step. The downsides are just as real: arbitrary code is harder to check automatically, data transformations get hidden inside plotting scripts instead of producing tracked Galaxy datasets, and LLMs make more inconsistent mistakes when writing open-ended code than when filling out a small validated schema. Generic plotting code also cannot easily match specialized interactive viewers like IGV for large genomic tracks or NGL for 3D protein structures. Staying on the structured side (Tiers 1 and 2) trades away some layout freedom in exchange for reliable validation, native interactive viewers, and clean dataset provenance. Section 8.2 examines how this trade-off plays out across our benchmarks and case studies.

### 4.6 Session Resumability and State Persistence

Figure 4.4 illustrates the session lifecycle and resumption workflow in Olit.

<div align="center">

![Session Lifecycle and Resumption Workflow in Olit](figures/session_lifecycle.svg)

*Figure 4.4: Session lifecycle and resumption workflow in Olit.*

</div>

Because the browser runtime owns the agent execution state, Olit combines local OPFS/SQLite recovery across browser refreshes with cross-device portability: users can serialize an active session into a persistent Galaxy Visualization object so interactive analytical sessions can be reopened or shared across machines.

---

## Chapter 5: Galaxy BenchOps

### 5.1 Benchmark Design and Evaluation Protocol

Live multi-turn scenarios on a Galaxy server evaluate the complete browser workflow, but they are slow, subject to remote job queues, and expensive to sweep across hundreds of parameters and tool designs. To address this, we evaluate Olit's visualization operation layer using **Galaxy BenchOps**, a general-purpose framework for testing model and operation-layer performance in Galaxy. While this chapter applies Galaxy BenchOps to visualization operations across hundreds of cases and multiple models, its design is not tied to visualization alone: any Galaxy operation can be tested in the same way, and Galaxy BenchOps is already being used beyond visualization to evaluate `collection_builder` operations. All figures in Chapters 5 and 6 are generated directly from recorded benchmark snapshots by the evaluation reporting script, so every chart can be regenerated whenever prompts, tool definitions, or models change.

Galaxy BenchOps runs Olit's production tool layer against a lightweight local mock API that serves fixed dataset metadata, history listings, reference tables, and real Galaxy plugin XML definitions. Each test provides the model with the exact dataset and plugin information it receives in production and asks it to choose a visualization plugin, configure plugin settings and tracks, write a Vega-Lite specification, or decline when a request cannot be satisfied by the data or plugin.

Every benchmark case runs **3 times** per model across three LLMs (`gemma-4-31b-it`, `gpt-oss-120b`, and `qwen-3.8-27b`) and is graded automatically:
- **Validity and Single Retry:** Olit's validator checks every tool call on the first attempt; if rejected, the model receives the validation error message and gets one retry round.
- **Intent and Plotted-Data Verification:** The final output must satisfy all test requirements without unrequested modifications. For Vega-Lite charts, the grader compiles and evaluates the specification against the actual dataset (without rendering) to verify that the plotted axes, values, and groups match a reference answer.
- **Confidence Intervals:** Pass rates and paired percentage-point (`pp`) differences report 95% cluster-bootstrap intervals over underlying cases; intervals that exclude zero are shown in bold.

### 5.2 Plugin Selection and Structured XML Plugins

Table 5.1 and Figures 5.1–5.2 summarize the production BenchOps runs across six visualization tasks: choosing a plugin (`30` cases), four Galaxy display plugins (`Kepler.gl`, `Plotly`, `IGV`, `NGL` with full XML help text), and `Vega-Lite` (`101` cases), totaling `335` cases (`1,005` runs per model).

| Bench | Pathway (Tier) | Cases (Runs) | `gemma-4-31b-it` | `gpt-oss-120b` | `qwen-3.8-27b` |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Choosing a plugin | Plugin discovery | 30 (90) | 94% (29/30) | 97% (30/30) | **99%** (30/30) |
| Kepler.gl | Galaxy Charts (Tier 1) | 88 (264) | 88% (80/88) | 91% (87/88) | **98%** (88/88) |
| Plotly | Galaxy Charts (Tier 1) | 47 (141) | 87% (41/47) | 91% (46/47) | **94%** (46/47) |
| IGV | Galaxy Charts (Tier 1) | 33 (99) | 87% (29/33) | 91% (33/33) | **93%** (32/33) |
| NGL | Galaxy Charts (Tier 1) | 36 (108) | 78% (28/36) | **87%** (32/36) | 84% (34/36) |
| Vega-Lite | `vega_dataset` (Tier 2) | 101 (303) | **63%** (70/101) | 62% (72/101) | 53% (67/101) |

*Table 5.1: Production BenchOps pass rates across three models (3 runs per case, 2026-12-17). Fractions in parentheses show cases solved in at least one of the three runs.*

<div align="center">

![BenchOps Pass Rates Across Three Models](figures/bench/bench.svg)

*Figure 5.1: Production BenchOps pass rates with 95% confidence intervals across `gemma-4-31b-it`, `gpt-oss-120b`, and `qwen-3.8-27b` (3 runs per case).*

</div>

<div align="center">

![BenchOps Cases Solved at Least Once](figures/bench/solved.svg)

*Figure 5.2: Share of cases solved in at least one of three runs per bench and model.*

</div>

Four empirical findings stand out across all three models:

1. **Models reliably pick the right plugin:** Plugin selection reaches **94–99%** (`29/30` to `30/30` solved), showing that matching a biological or spatial file to the right Galaxy viewer is rarely the bottleneck.
2. **Structured XML plugins consistently outperform open-ended Vega-Lite:** Across all three models, Tier 1 Galaxy Charts plugins score **78–98%** (`80–100%` of cases solved at least once), whereas Tier 2 Vega-Lite scores **53–63%** (`67–72` of `101` cases solved). This directly backs up the structure-versus-flexibility trade-off introduced in Section 4.5 (and grounded in Galaxy Charts' XML typing in Chapter 3).
3. **One validation retry rescues strict schema mistakes:** On NGL, `qwen-3.8-27b` gets only `37%` valid (`35%` pass) on its first try, yet climbs to **84%** pass after receiving Olit's validation feedback. Tight schema checking catches formatting bugs before anything reaches the user.
4. **Paired Plotly vs. Vega-Lite comparison confirms why Olit keeps both pathways:** Pairing `Plotly` against `Vega-Lite` on their `47` shared prompts (`141` runs each on `gpt-oss-120b`) shows that on `30` shared-capability prompts, `Plotly` succeeds more reliably (`81/90`, 90% vs. `66/90`, 73%), whereas on `11` capability-extension prompts that Plotly cannot express (such as grouped bars or boxplots), `Plotly` produces `0/33` charts while `Vega-Lite` completes `21/33` (64%).

### 5.3 Sensitivity to Plugin Help Texts and Input Schema Descriptions

BenchOps also measures how strongly models depend on the prose and parameter contracts inside Galaxy plugin XML definitions. Figure 5.3 compares each XML plugin with its full help descriptions (`full`) against the same plugin with all help descriptions stripped (`none`). Help texts deliver the clearest gain on **Kepler.gl**, the largest and most complex plugin (`+5 pp` on `qwen-3.8-27b`, 95% CI excluding zero; `+5 pp` on `gpt-oss-120b`; `+0 pp` on `gemma-4-31b-it`), while smaller plugins (`Plotly`, `IGV`, `NGL`) show modest differences whose intervals cross zero.

<div align="center">

![Effect of Plugin XML Help Text](figures/bench/help.svg)

*Figure 5.3: Paired difference in pass rate (with help text minus without help text, 95% CI) across the four XML plugin benches.*

</div>

Beyond help prose, BenchOps exposes subtle bugs in how plugin inputs are described to the model. Previously, Olit's plugin details tool described dataset inputs such as IGV's genome as a plain string ID rather than a structured dataset object. While `gpt-oss-120b` and `qwen-3.8-27b` inferred the expected structure on their own, `gemma-4-31b-it` followed the misleading description literally and failed. Fixing the input description raised `gemma-4-31b-it`'s IGV pass rate by **+38 pp** with help texts and **+43 pp** without help texts (Figure 5.4), without hurting the other models.

<div align="center">

![Effect of Fixing IGV Data Input Descriptions](figures/bench/comparison.svg)

*Figure 5.4: Change in IGV pass rate after fixing how Olit describes structured dataset inputs to the model.*

</div>

### 5.4 Vega-Lite Tool Design Ablations and Failure Breakdown

Because Tier 2 Vega-Lite is far more open-ended than Tier 1 XML plugins, the design of the `vega_dataset` tool contract has an outsized effect on chart reliability. To isolate which safeguards matter most, we ablated three design dimensions across the `94` single-dataset Vega-Lite cases (`282` runs per model; the remaining `7` multi-dataset cases from the `101`-case Vega-Lite bench are excluded because every ablated variant charts a single table):

- **Data loading:** *Controlled* (Olit attaches the Galaxy data source automatically), *Assisted* (Olit fills in missing format metadata), *Shared* (the model is shown the data block and writes it itself), or *Unassisted* (the model constructs the data source on its own).
- **Specification check:** *Validated* (rejects specifications that Vega-Lite cannot compile) vs. *Unvalidated*.
- **Field check:** *Verified* (rejects column names absent from the dataset) vs. *Unverified*.

Production Olit combines all three (**Controlled, Validated, Verified**). Removing all three (**Unassisted, Unvalidated, Unverified**) drops pass rates sharply on every model: **−22 pp** on `gemma-4-31b-it` (`67% → 45%`), **−14 pp** on `gpt-oss-120b` (`63% → 50%`), and **−18 pp** on `qwen-3.8-27b` (`53% → 35%`), with every 95% confidence interval strictly below zero (Figure 5.5).

<div align="center">

![Vega-Lite Tool Design Ablations vs. Production](figures/bench/variants.svg)

*Figure 5.5: Pass rates and paired percentage-point changes against Production (`Controlled, Validated, Verified`) across simpler Vega-Lite tool designs (`94` single-dataset cases, 3 runs each).*

</div>

Figure 5.6 breaks down *why* the unguarded variants fail. Every run falls into one of six mutually exclusive outcomes:

- **`passed`:** Valid chart that plots the requested data and satisfies all checks, or correctly declines an impossible request.
- **`other data`:** A valid, non-empty chart whose plotted values, axes, or groups differ from the request.
- **`empty`:** A specification that compiles and runs without an explicit tool error but silently draws an empty chart.
- **`rejected`:** Caught and rejected by Olit's validator or field checks before rendering, even after the retry round.
- **`declined`:** The model refused a request that could actually be plotted.
- **`other failure`:** Remaining errors such as malformed JSON, missing required styling/interaction checks, or unrequested edits.

Without Olit's controlled data loading and validation checks, models routinely emit specifications that silently render **empty charts** (`95` of `282` runs on `gemma-4-31b-it`, `78` on `gpt-oss-120b`, and `133` on `qwen-3.8-27b`). In Production, silent empty charts collapse to `2`, `4`, and `17` runs respectively: broken column names and uncompilable specifications are caught up front rather than producing blank plots. By contrast, `other data` remains roughly constant across designs because choosing the wrong axis, filter, or aggregation is a reasoning error rather than a schema or data-loading bug.

<div align="center">

![Vega-Lite Failure Breakdown Across Designs](figures/bench/failures.svg)

*Figure 5.6: Breakdown of Vega-Lite outcomes (`passed`, `other data`, `empty`, `rejected`, `declined`, `other failure`) across all eight tool designs and three models (`282` runs each).*

</div>

---

## Chapter 6: End-to-End Visualization Scenarios

### 6.1 Multi-Turn Evaluation Harness and 43-Scenario Suite

While BenchOps isolates single-turn configuration accuracy, real scientific visualization in Galaxy spans multiple conversational turns: inspecting histories, resolving datatypes without filename hints, cleaning or joining tables in Pyodide, updating saved visualizations in place, and writing summaries to a Galaxy Notebook. To evaluate this full workflow, we run an automated multi-turn scenario harness against Galaxy (`usegalaxy.eu` and local Galaxy instances). Each scenario is declared as a JSON specification defining:

1. **Starting History and Data:** Input datasets loaded from local fixtures or public archives (such as Zenodo) into a fresh Galaxy history per run.
2. **Multi-Turn Prompts:** Step-by-step user instructions testing column mapping, declarative chart compliance, Pyodide format repair and enrichment, dual-pathway tool routing (`save_visualization` vs. `vega_dataset`), and in-place visualization updates (`count: 1`).
3. **Automated Assertions:** Pass/fail checks covering tool calls, exact numerical values reported in chat, rendered artifacts, saved Galaxy Visualization configs (`tracksContain`, `settingsContain`, `tracksDataset`, `scalarValues`), Notebook updates, and step/time budgets.

The expanded end-to-end suite comprises **43 visualization scenarios** spanning plugin selection, Kepler.gl, Plotly, IGV, NGL, and Vega-Lite, evaluated across the same three models (`3` runs per scenario, `129` runs per model).

### 6.2 Pass Rates, Solved Coverage, and Request Efficiency

Figures 6.1–6.3 report the end-to-end scenario pass rates, cases solved in at least one of three runs, and median model requests per passing run across the 43-scenario suite.

<div align="center">

![End-to-End Scenario Success Rate by Model](figures/bench/scenario_rates.svg)

*Figure 6.1: End-to-end scenario pass rates with 95% confidence intervals across `gemma-4-31b-it`, `gpt-oss-120b`, and `qwen-3.8-27b` (`43` scenarios, `3` runs each).*

</div>

<div align="center">

![End-to-End Scenarios Solved at Least Once](figures/bench/scenario.svg)

*Figure 6.2: Scenarios solved in at least one of three runs per family and model (`43` scenarios total).*

</div>

<div align="center">

![Model Requests per Passing Scenario Run](figures/bench/scenario_exchanges.svg)

*Figure 6.3: Median number of model requests per passing scenario run (with interquartile range). Failed runs are omitted.*

</div>

Overall, `qwen-3.8-27b` achieves the highest end-to-end reliability (**89%** pass rate, **41/43** scenarios solved, including `15/15` on Kepler.gl, `4/4` on IGV, `2/2` on NGL, and `9/10` on Vega-Lite), though it requires more model exchanges per passing run (median `7` vs. `5` on `gpt-oss-120b` and `6` on `gemma-4-31b-it`). `gpt-oss-120b` solves **36/43** scenarios (**67%** pass rate, `0` timeouts), while `gemma-4-31b-it` solves **24/43** scenarios (**50%** pass rate). Notably, `gemma-4-31b-it` performs strongly on IGV (`4/4`, 100%), plugin selection (`4/4`, 100%), and Vega-Lite (`8/10`, 73% pass, ahead of `gpt-oss-120b`'s 50%), yet drops sharply on Kepler.gl (`4/15`, 18%) and NGL (`0/2`, 0%).

### 6.3 End-to-End Failure Analysis and Gap Against Galaxy BenchOps

Comparing Chapter 5 (Galaxy BenchOps) with Section 6.2 reveals a striking gap: `gemma-4-31b-it` scored **88%** on Kepler.gl and **78%** on NGL in single-turn Galaxy BenchOps, yet fell to **18%** on Kepler.gl and **0%** on NGL in full end-to-end scenarios. Figure 6.4 and Tables 6.1–6.2 trace exactly why full scenario runs fail.

<div align="center">

![Why End-to-End Scenario Runs Fail](figures/bench/scenario_failures.svg)

*Figure 6.4: Outcome breakdown of all `129` end-to-end scenario runs per model (`passed`, `timed out`, `no visualization`, `wrong result`, `error`).*

</div>

| Model | Solved | Passed | Timed Out | No Visualization | Wrong Result | Primary Bottleneck |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `qwen-3.8-27b` | **41/43** | **115/129** (89%) | 2 | 4 | 8 | Slowest (median `7` requests); rare Plotly pie/heatmap misses |
| `gpt-oss-120b` | 36/43 | 86/129 (67%) | **0** | 21 | 22 | Frequently skipped saving Plotly visualizations (`18/24` Plotly runs) |
| `gemma-4-31b-it` | 24/43 | 65/129 (50%) | **39** | 7 | 18 | Stuck in schema-refusal retry loops until 300s timeout (`33/45` Kepler runs) |

*Table 6.1: Summary of end-to-end scenario outcomes across all `129` runs per model (`43` scenarios × `3` runs).*

| Failure Pattern | Affected Models & Families | Observed Cause in Scenario Logs |
| :--- | :--- | :--- |
| **String-vs-number/boolean retry loops** | `gemma-4-31b-it` (`Kepler.gl` `33/45` timed out; `NGL` `0/2`; `Plotly` `4/24` timed out) | Sent strings instead of typed values (`"0.8"` for `opacity`, `"true"`/`"false"` for `enable_3d`/`read_only`, `"4"` for `zoom`, `"0.5"`/`"3"` for NGL `radius`, `"0"`/`"0.01"` for Plotly `hole`/`p_threshold`). After Olit rejected the type mismatch, Gemma kept resending the identical refused call until hitting the 300-second time budget or step cap. |
| **Skipped visualization save in Plotly** | `gpt-oss-120b` (`Plotly` `18/24` `no visualization`, `3/8` solved); `qwen-3.8-27b` (`viz-plotly-pie-from-counts`) | Answered in chat or attempted an invalid Vega-Lite spec without calling the Galaxy visualization save tool for the staged dataset on histogram, pie, indexed-column, and volcano scenarios. |
| **Plugin variant mismatch** | All 3 models (`vega-enriched-world-happiness`, `0/3` each) | All three models chose Galaxy's grouped `plotly_groups` plugin instead of the base `plotly` plugin required by the scenario check. |
| **Column indexing & tool parameter quoting** | `gpt-oss-120b` (`vega-pathway-repair-dotplot`, `0/3`); `gemma-4-31b-it` (`vega-volcano-from-gtn`, `0/3`) | `gpt-oss-120b` referenced positional columns (`col:1`, `col:2`, ...) instead of named headers (`Cluster`, `Description`); `gemma-4-31b-it` wrapped Galaxy tool input keys in extra quotes and looped on tool validation refusals. |

*Table 6.2: Recurring causes behind failed end-to-end scenarios and `gemma-4-31b-it`'s timeout rate.*

This contrast illustrates why both benchmarks are necessary: BenchOps isolates schema comprehension and tool-contract design cleanly, while end-to-end scenarios uncover stateful multi-turn behaviors, such as Galaxy returning stringified defaults that trigger infinite retry loops in literal-following models, or models skipping persistence tools when responding in free-form chat.

### 6.4 Illustrative Comparison with Predecessors: JupyterLite AI and Vintent

This section offers a qualitative side-by-side walkthrough illustrating how **Olit** builds on two browser-native predecessors that inspired its design, **JupyterLite AI (Jupyternaut)** and **Vintent**, when all three are given the same multi-file enrichment and plotting task inside Galaxy using `2019.csv` (World Happiness 2019) and `all.csv` (country-to-region mapping):

> *Load '2019.csv' and 'all.csv' from the history and inspect their column names and row counts. Map the 'Country or region' column from 2019.csv to the 'name' column in all.csv to merge in the 'region' column: 1. Start with a case-insensitive exact match, then resolve common country naming variations (such as 'Russia' -> 'Russian Federation', abbreviations, '&' vs 'and', alternative official names, and historical or regional designations). 2. After the initial merge, explicitly inspect all rows where 'region' is missing/NaN, look up the corresponding entries in 'all.csv', and expand your mapping until 100% of rows in 2019.csv have a valid, non-null 'region' (verify missing count == 0). 3. Using the merged dataset, create a scatter plot of 'Healthy life expectancy' (Y-axis) against 'GDP per capita' (X-axis), colored by 'region' with a clear legend, descriptive axis labels, and a title.*

- **JupyterLite AI (Jupyternaut):** Running inside Galaxy's JupyterLite visualization with a `Python (Pyodide)` kernel, Jupyternaut decomposes the request into notebook tool calls (`create_notebook`, `add_cell`, and `run_cell`) to build `country_health_analysis.ipynb`. It loads `2019.csv` and `all.csv`, resolves the country-name mismatches, verifies 100% region coverage, and renders a static Matplotlib scatter plot (`Healthy Life Expectancy vs GDP per Capita (2019)`) colored by `Region` (`Europe`, `Oceania`, `Americas`, `Asia`, `Africa`) with a legend and axis labels (Figure 6.5).

<div align="center">

![JupyterLite AI (Jupyternaut) World Happiness Scatter Plot](figures/comparison_jupyterlite_ai.png)

*Figure 6.5: JupyterLite AI (`JNAUT`) running on a `Python (Pyodide)` kernel inside `usegalaxy.eu`, executing the unified prompt in `country_health_analysis.ipynb` and producing a static `Region`-colored scatter plot.*

</div>

- **Vintent:** Launched as a single-dataset Galaxy `Charts UI` visualization on `2019.csv`, **Vintent** (*Intent driven Charts*) cannot access a second history dataset (`all.csv`) or perform an in-browser Python merge. Unable to resolve the `region` column, it falls back to coloring every point by `Country or region` (producing a truncated legend with `... 127 entries` instead of 5 regions) and renders a generic subtitle (`"Visualizing Scatter Plot."`) without a custom title (Figure 6.6).

<div align="center">

![Vintent World Happiness Scatter Plot](figures/comparison_vintent.png)

*Figure 6.6: Vintent inside `usegalaxy.eu` given the identical prompt on `2019.csv`: because it cannot load or merge `all.csv`, it colors by `Country or region` (`... 127 entries`) rather than regions.*

</div>

- **Olit:** Running inside Galaxy as a visualization plugin, **Olit** downloads both `2019.csv` and `all.csv` from the history (`download_dataset`), executes iterative in-browser Python steps (`run_python` via Pyodide) to inspect unmatched countries and achieve 100% `region` coverage, uploads the enriched table back to Galaxy, and renders an interactive Vega-Lite scatter plot (`Healthy Life Expectancy vs GDP per Capita by Region (2019)`) colored across all five regions (`Africa`, `Americas`, `Asia`, `Europe`, `Oceania`) directly in its Artifact Pane (Figure 6.7).

<div align="center">

![Olit World Happiness Scatter Plot](figures/comparison_olit.png)

*Figure 6.7: Olit inside `usegalaxy.eu` given the identical prompt, downloading both history datasets, resolving all region mismatches in Pyodide, and rendering an interactive Vega-Lite scatter plot across all five regions.*

</div>

**Takeaway:** This walkthrough illustrates how Olit combines ideas from both predecessors: like **JupyterLite AI**, it uses in-browser Pyodide to inspect and merge multiple history datasets (`2019.csv` + `all.csv`), while like **Vintent**, it stays integrated inside Galaxy's visualization and history framework, producing an interactive, dataset-backed Vega-Lite chart instead of a static notebook figure or a single-dataset fallback.

---

## Chapter 7: Selected Scenario Case Studies

### 7.1 Overview of Case Studies

To illustrate how Olit's visualization tools, Pyodide preprocessing, and multi-turn state updates operate on concrete scientific workflows, this chapter walks through seven selected scenarios spanning both Tier 2 client-side Vega-Lite charts and Tier 1 Galaxy display plugins (`Plotly`, `Kepler.gl`, `IGV`, and `NGL`). Table 7.1 summarizes the seven case studies.

| Scenario ID | Turns | What Is Tested | Dataset Source |
| :--- | :---: | :--- | :--- |
| `vega-references-dataset` | 1 | Dataset-backed Vega-Lite chart (`csv`), Notebook embedding | Clinical health metrics (`health.csv`) |
| `vega-enriched-world-happiness` | 4 | Pyodide external table join, Vega-Lite scatter/boxplot, Galaxy Plotly plugin | World Happiness 2019 (Zenodo `24507283`) + ISO-3166 |
| `vega-pathway-repair-dotplot` | 2 | European CSV2 format repair, `p.adjust` rename, `calculate` dot plot | Zebrafish thyroid ORA (Zenodo `11654577`) |
| `vega-rnaseq-heatmap` | 4 | Pyodide variance/Z-score & hierarchical clustering, Vega-Lite diverging heatmap (`redblue` → `blueorange`) | Mouse mammary RNA-seq counts (`gtn_normalised_counts.tsv`, GSE60450 / Zenodo `2529926`) |
| `viz-kepler-disease-overlay-clusters-grid` | 3 | Multi-turn Kepler.gl overlay (`point` + `heatmap`), cluster aggregation, and 3D disparity grid across three basemaps | 2025 CDC PLACES 195-city extract (`cdc_places_cities_2025.geocsv`) |
| `viz-igv-ngs-tracks` | 2 | Modality-only selection, 4-track IGV layering (`bam` + `bedgraph` + `vcf` + `gff3`), track styling, base-level `hg19` zoom | Overlapping `chr1` NGS fixtures (`ngs_reads.bam`, `ngs_coverage.bedgraph`, `vcf_file.txt`, `features.gff3`) |
| `viz-ngl-protein-styling` | 3 | Multi-turn NGL Viewer settings on white background (`cartoon` → transparent `surface` → `hydrophobicity` surface) | Bovine lactoperoxidase + paracetamol (`3PY4.pdb`) |

*Table 7.1: Summary of the seven selected visual analytics and browser-side data preparation case studies.*

### 7.2 Scenario 1: Direct Dataset Referencing (`vega-references-dataset`)

**Overview:**  
This single-turn scenario checks a basic rule for client-side charts: when plotting an existing table, the agent should inspect its columns and write a Vega-Lite chart that reads directly from the Galaxy dataset instead of copying raw rows into JSON.

**Scenario Prompts:**

> **Turn 1**  
> *Plot Glucose against BMI from the dataset in this history as a scatter plot. Put the chart in the record page.*

**Observed Results & Visual Artifact:**  
In 4 model exchanges, Olit checks the columns of `health.csv`, builds a Vega-Lite scatter plot with `BMI` on the x-axis and `Glucose` on the y-axis linked directly to the Galaxy dataset, and adds the chart and a short note to the Galaxy Notebook (also referred to as the record page in scenario prompts; Figure 7.1).

<div align="center">

![Scenario 1: Vega-Lite Scatter Plot Referencing Galaxy Dataset](figures/scenario1_vega_references.png)

*Figure 7.1: Vega-Lite scatter plot of Glucose versus BMI reading directly from the `health.csv` dataset (`vega-references-dataset`).*

</div>

### 7.3 Scenario 2: Multi-Turn Data Enrichment and Dual-Engine Charting (`vega-enriched-world-happiness`)

**Overview:**  
This four-turn scenario tests whether Olit can enrich a Galaxy dataset in the browser using Pyodide and an external lookup table, upload the updated file back to Galaxy, and create both client-side Vega-Lite charts and a saved Galaxy Plotly visualization in the same session. It also works with the harness's tool-comparison mode, where the agent can fall back to Galaxy visualization plugins if client-side Vega-Lite is turned off.

**Scenario Prompts:**

> **Turn 1 (In-Browser Join & Averages)**  
> *Read the 2019 World Happiness CSV (`2019.csv`, Zenodo `24507283`) in Python, download the ISO-3166 country-to-continent table, match country name variations (such as UK, US, South Korea, Russia, and Netherlands) so every country gets a continent, and report the averages for Europe and Africa.*

> **Turn 2 (Upload & Vega-Lite Scatter)**  
> *Save and upload the updated CSV to the Galaxy history, then build an interactive Vega-Lite scatter plot (`GDP per capita` vs. `Healthy life expectancy`, colored by `Continent`, with hover tooltips) and add it to the Notebook.*

> **Turn 3 (Galaxy Plotly Plugin)**  
> *Plot `Healthy life expectancy` against `GDP per capita` by `Continent` using Galaxy's built-in `plotly` plugin so the chart is saved in the history.*

> **Turn 4 (Vega-Lite Boxplot)**  
> *Create a Vega-Lite `boxplot` showing `Healthy life expectancy` across all continents, colored by `Continent`, and add it to the Notebook.*

**Observed Results & Visual Artifact:**  
On `usegalaxy.eu`, the scenario passed in `14/100` tool steps (`93s` Galaxy wait). In Turn 1, the agent matched 100% of countries and reported the right averages (Europe: Healthy life expectancy `0.9198`, GDP per capita `1.2199`; Africa: Healthy life expectancy `0.4445`, GDP per capita `0.4985`). The run also showed a clear limit of Galaxy's `plotly` plugin: it draws scatter plots with 1-based column numbers and a single color per track, and its boxplot mode only reads a single `y` column without grouping by `x`. This is why client-side Vega-Lite is needed for the multi-continent boxplot in Turn 4 (Figures 7.2–7.3).

<div align="center">

![Scenario 2A: Continent-Enriched Vega-Lite Scatter Plot](figures/scenario2_world_happiness_scatter.png)

*Figure 7.2: Interactive Vega-Lite scatter plot after Pyodide ISO-3166 continent enrichment (`vega-enriched-world-happiness`, Turn 2).*

</div>

<div align="center">

![Scenario 2B: Continent Healthy Life Expectancy Boxplot](figures/scenario2_world_happiness_boxplot.png)

*Figure 7.3: Continent-grouped Vega-Lite boxplot of Healthy life expectancy distributions (`vega-enriched-world-happiness`, Turn 4).*

</div>

### 7.4 Scenario 3: In-Browser Format Repair and Bioinformatics Enrichment Dot Plot (`vega-pathway-repair-dotplot`)

**Overview:**  
This two-turn bioinformatics scenario tests whether Olit can fix a badly formatted scientific file in Pyodide before making a multi-channel dot plot. The input (`kegg_go.csv`, `87` rows from Essfeld et al., 2024, Zenodo `11654577`) measures how four thyroid-disrupting reference compounds (`T3`, `PTU`, `Methimazole`, and `Iopanic`) affect gene expression in zebrafish embryos. The resulting dot plot compares which biological pathways are disrupted by each compound, showing both the number of affected genes (`Count`) and statistical significance (`-log10(padj)`). Because the file was exported with R's `write.csv2`, it has four formatting issues: semicolons (`;`) instead of commas, commas (`,`) for decimal points, an unnamed first index column, and a dot in the column name `p.adjust`.

**Scenario Prompts:**

> **Turn 1 (Pyodide Cleanup & Summary)**  
> *Inspect `kegg_go.csv` in Python, convert it into a clean tab-delimited (`tabular`) file with dot decimals, remove the empty index column, rename `p.adjust` to `padj` (so Vega-Lite does not treat the dot as a nested field), upload the cleaned file to Galaxy, and report the total rows (`87`), counts per cluster (`Iopanic: 38`, `Methimazole: 22`, `T3: 15`, `PTU: 12`), and the most significant pathway (`Cytoskeleton in muscle cells`).*

> **Turn 2 (Vega-Lite Dot Plot)**  
> *Using the cleaned table, create a Pathway Enrichment Dot Plot (`mark: circle`) that computes `-log10(padj)` with a `calculate` transform, maps `Cluster` (X), `Description` (Y), `Count` (point size), `-log10(padj)` (`viridis` color scale), and tooltips, and adds the chart and summary to the Notebook.*

**Observed Results & Visual Artifact:**  
On `usegalaxy.eu`, the scenario passed in `4/100` steps with zero errors across all checks (Figure 7.4). Earlier test runs before renaming `p.adjust` uncovered a subtle Vega-Lite issue: when a numeric field name contains a dot (like `p.adjust`), Vega-Lite compiles it as a nested lookup (`datum["p"]["adjust"]`), which turns every value into `NaN` and causes its built-in filter to drop all `87` rows, leaving an empty chart. Renaming `p.adjust` to `padj` in Turn 1 fixed this completely.

<div align="center">

![Scenario 3: Zebrafish Thyroid-Disruption Pathway Enrichment Dot Plot](figures/scenario3_pathway_dotplot.png)

*Figure 7.4: Zebrafish thyroid-disruption Pathway Enrichment Dot Plot rendered via client-side Vega-Lite after Pyodide CSV2 cleanup and renaming `p.adjust` (`vega-pathway-repair-dotplot`).*

</div>

### 7.5 Scenario 4: RNA-Seq Z-Score Heatmap and Clustering (`vega-rnaseq-heatmap`)

**Overview:**  
This four-turn scenario checks if Olit can prepare a large gene expression table in Python and then update a Vega-Lite heatmap step by step. The input file (`gtn_normalised_counts.tsv`, `15,804` genes across `12` mouse mammary gland samples from Fu et al., 2015 / GSE60450, Zenodo `2529926`) needs variance filtering, Z-score math, table reshaping, color changes, and clustering on both genes and samples.

**Scenario Prompts:**

> **Turn 1 (Python Prep & Z-Scores)**  
> *Open `gtn_normalised_counts.tsv` in Python, report the total genes (`15,804`) and the 12 sample columns (`MCL1.DG` to `MCL1.LF`), find the top 20 most variable genes, compute row-wise Z-scores, reshape the table into a tidy CSV (`SYMBOL`, `Sample`, `Expression`, `Z_score`), and upload it to Galaxy.*

> **Turn 2 (First Heatmap)**  
> *Plot the uploaded CSV as a Vega-Lite heatmap with `Sample` on X, `SYMBOL` on Y, and `Z_score` as color using the `redblue` scale centered at `0`. Add hover tooltips and save the chart with a short note naming `Wap` to the record page.*

> **Turn 3 (Color Change)**  
> *Make a second version of the heatmap with the `blueorange` color scale centered at `0` and add it as a new section on the record page without removing the first one.*

> **Turn 4 (Clustering)**  
> *Run hierarchical clustering in Python on both the 20 genes and 12 samples, add `gene_order` (`1–20`) and `sample_order` (`1–12`) columns to the CSV, upload it, and draw the heatmap sorted by those two order columns. Add this final chart and a short note about the clusters to the record page.*

**Observed Results & Visual Artifact:**  
On `usegalaxy.eu`, Olit picked out the top 20 most variable genes, reported `Wap` as the most variable gene, calculated row-wise Z-scores (`-1.69` to `+1.77`) across the 12 samples, and uploaded the 240-row tidy table (`top_20_variable_genes_zscores.csv`). Across the next turns, it added all three Vega-Lite heatmaps to the Notebook as separate sections without overwriting the earlier ones: first an alphabetical `redblue` heatmap (Figure 7.5), next the same heatmap in `blueorange` (Figure 7.6), and finally a clustered `blueorange` heatmap backed by `clustered_zscores.csv` (`gene_order` `1–20`, `sample_order` `1–12`, Figure 7.7). Sorting by those cluster columns cleanly separated the 6 basal samples (`MCL1.D*`) on the left from the 6 luminal samples (`MCL1.L*`) on the right, grouping 13 basal genes (`Ackr4` to `Wif1`) in the top block and 7 luminal milk-protein genes (`Glycam1`, `Wap`, `Lao1`, `Csn2`, `Csn1s2a`, `Hephl1`, and `Csn1s2b`) in the bottom block.

<div align="center">

![Scenario 4A: RNA-Seq Z-Score Heatmap (Red-Blue)](figures/scenario4_rnaseq_redblue.png)

*Figure 7.5: Initial Vega-Lite `redblue` Z-score heatmap of the top 20 variable genes across 12 samples (`vega-rnaseq-heatmap`, Turn 2).*

</div>

<div align="center">

![Scenario 4B: RNA-Seq Z-Score Heatmap (Blue-Orange)](figures/scenario4_rnaseq_blueorange.png)

*Figure 7.6: Updated Vega-Lite `blueorange` Z-score heatmap with the earlier `redblue` chart kept intact (`vega-rnaseq-heatmap`, Turn 3).*

</div>

<div align="center">

![Scenario 4C: Hierarchically Clustered RNA-Seq Z-Score Heatmap](figures/scenario4_rnaseq_clustered.png)

*Figure 7.7: Clustered `blueorange` Vega-Lite heatmap sorted by `sample_order` and `gene_order` (`vega-rnaseq-heatmap`, Turn 4).*

</div>

### 7.6 Scenario 5: Multi-Turn City Disease Maps with Kepler.gl (`viz-kepler-disease-overlay-clusters-grid`)

**Overview:**  
This three-turn scenario expands our initial single-turn geospatial check (`viz-kepler-city-disease-map`) into a multi-turn Kepler.gl progression on the 195-city 2025 CDC PLACES extract (`cdc_places_cities_2025.geocsv`). Rather than drawing a Vega-Lite chart, Olit must use Galaxy's `kepler` plugin and update a single saved map in place (`count: 1`) across three distinct visual forms, statistical aggregations, color scales, and basemaps.

**Scenario Prompts:**

> **Turn 1 (Two-Layer Overlay on Dark Matter)**  
> *Build a two-layer Kepler.gl map on the Dark Matter basemap with a `Cities` point layer on top (colored by hypertension prevalence on the `YlOrRd` palette, radius `6`) above a semi-transparent `COPD Density` heatmap (weighted by COPD prevalence, radius `45`, opacity `0.65`, `Global Warming` palette), configure custom hover tooltip fields for city, state, COPD, and hypertension, and save it.*

> **Turn 2 (Regional Clusters on Positron)**  
> *Update the same map to replace both layers with a single `Peak Depression Clusters` layer (`75 px` radius) colored by each cluster's maximum depression prevalence on the `YlOrRd` scale over the light `Positron` basemap.*

> **Turn 3 (3D Disparity Grid on Voyager)**  
> *Update the same map to an `80 km` 3D square `Stroke Disparity Grid` with summed total population for column height, within-cell standard deviation of stroke prevalence for color on the `PuOr` diverging scale, height scale `75`, a `45°` tilted view centered on the U.S. East Coast (`latitude 37`, `longitude -80`, `zoom 5`), and the `Voyager` basemap.*

**Observed Results & Visual Artifacts:**  
On a local Galaxy instance running `@galaxyproject/kepler@0.0.4`, Olit completed all three turns in a single multi-turn session while updating the same saved Kepler.gl visualization in place (`count: 1`) without calling `vega_dataset`. Turn 1 layered hypertension-colored city points (`23.3`–`47.7`) cleanly over the COPD density heatmap on Dark Matter with exact column names in the hover tooltip (Figure 7.8a). Turn 2 switched to proportional regional clusters on Positron, highlighting peak depression hotspots (`15.3`–`31.7`) in dark red across the Midwest, Southeast, and Pacific Northwest (Figure 7.8b). Turn 3 rebuilt the map as a tilted `80 km` 3D grid over the U.S. East Coast on Voyager, pairing summed population column heights with within-cell stroke disparity (`0`–`0.9866` on `PuOr`), where the New York/New Jersey metropolitan cell stands out in both population height and local variance (Figure 7.8c).

<div align="center">

![Scenario 5A: Two-Layer Cities and COPD Heatmap Overlay in Kepler.gl](figures/scenario5_kepler_overlay.png)

*Figure 7.8a (Turn 1): Saved Kepler.gl two-layer overlay on Dark Matter pairing hypertension-colored city points (`bphigh_adjprev`, `23.3`–`47.7`) over a COPD density heatmap (`copd_adjprev`) (`viz-kepler-disease-overlay-clusters-grid`).*

</div>

<div align="center">

![Scenario 5B: Regional Peak Depression Clusters in Kepler.gl](figures/scenario5_kepler_clusters.png)

*Figure 7.8b (Turn 2): Same saved Kepler.gl map updated in place to `Peak Depression Clusters` (`75 px` radius) colored by maximum depression prevalence (`15.3`–`31.7`, `YlOrRd`) on the light Positron basemap.*

</div>

<div align="center">

![Scenario 5C: 3D Stroke Disparity Grid over the U.S. East Coast in Kepler.gl](figures/scenario5_kepler_grid3d.png)

*Figure 7.8c (Turn 3): Same saved Kepler.gl map updated in place to an `80 km` 3D `Stroke Disparity Grid` on Voyager tilted at `45°` over the U.S. East Coast, encoding summed population as height and within-cell stroke standard deviation (`0`–`0.9866`, `PuOr`) as color.*

</div>

### 7.7 Scenario 6: Multi-Modal IGV NGS Track Layering and Base-Level Zoom (`viz-igv-ngs-tracks`)

**Overview:**  
This two-turn IGV-only scenario tests whether Olit can identify four complementary genomic tracks across a mixed six-file history (`ngs_reads.bam`, `ngs_coverage.bedgraph`, `vcf_file.txt`, `features.gff3`, plus non-genomic distractors `peptide.pdb` and `health.csv`) without filename hints, layer them over an overlapping `chr1:12,850–13,219` region on `hg19`, apply track-level styling, and zoom down to base-pair resolution while keeping all tracks in a single saved visualization (`count: 1`).

**Scenario Prompts:**

> **Turn 1 (Alignments + Blue Coverage + Red `SQUISHED` Variants on `hg19`)**  
> *Open the sequencing read alignments in IGV on `hg19` at locus `chr1:12,800–13,250` together with the coverage depth track colored blue and the variant calls in `SQUISHED` display mode colored red and named `Called Variants`, and save the visualization.*

> **Turn 2 (Gene Annotations + Base-Level Zoom)**  
> *Add the gene annotations (`features.gff3`) to that same IGV visualization as another track colored green and named `Genes`, and zoom in further to `chr1:13,100–13,130` around the second variant (`chr1:13,116`) while keeping all earlier tracks intact.*

**Observed Results & Visual Artifacts:**  
On local Galaxy, Olit selected all four NGS files while ignoring `peptide.pdb` and `health.csv` and updated a single saved IGV visualization in place (`count: 1`). Turn 1 rendered the stacked BAM read alignments, blue `0–7×` coverage profile, and red `SQUISHED` `"Called Variants"` track showing both SNPs (`chr1:12,914` and `chr1:13,116`) across `chr1:12,800–13,209` (Figure 7.9a). Turn 2 added the green `"Genes"` (`DDX11L1`) track and zoomed to `36 bp` base-pair resolution (`chr1:13,096–13,131`), aligning the individual reference nucleotides, gene annotation, red SNP bar at `chr1:13,116`, blue coverage depth (`0–6×`), and read-level base calls in one view (Figure 7.9b). Developing this scenario also exposed an upstream `igv.xml` vs. `igv.js` mismatch: Galaxy's `igv.xml` exposes `type="cnv"`, which `igv.js`'s track factory rejects with `"Could not determine track type for file"`, whereas `type="auto"` resolves `bedgraph` to `"wig"` cleanly.

<div align="center">

![Scenario 6A: IGV Alignments, Coverage, and Called Variants](figures/scenario6_igv_variants.png)

*Figure 7.9a (Turn 1): Saved IGV browser view on `hg19` (`chr1:12,800–13,209`, `410 bp`) layering `Called Variants` (red, `SQUISHED`), `ngs_coverage.bedgraph` (blue, `0–7×`), and `ngs_reads.bam` alignments (`viz-igv-ngs-tracks`).*

</div>

<div align="center">

![Scenario 6B: IGV Base-Level Zoom with Green Genes Track](figures/scenario6_igv_genes_baselevel.png)

*Figure 7.9b (Turn 2): Same saved IGV visualization updated in place with the green `Genes` (`DDX11L1`) track and zoomed to base-pair resolution (`chr1:13,096–13,131`, `36 bp`) around the SNP at `chr1:13,116`.*

</div>

### 7.8 Scenario 7: Multi-Turn NGL Protein Styling and State Preservation (`viz-ngl-protein-styling`)

**Overview:**  
This three-turn NGL-only scenario tests whether Olit can configure NGL Viewer's declarative settings (`mode`, `colorscheme`, `backcolor`, `quality`, `spin`, `assembly`, `opacity`, `radius`) on `3PY4.pdb` (bovine lactoperoxidase in complex with paracetamol) and update a single saved visualization in place (`count: 1`) across three styling steps without dropping earlier settings.

**Scenario Prompts:**

> **Turn 1 (Cartoon + Secondary Structure)**  
> *Open `3PY4.pdb` in NGL Viewer using `cartoon` representation colored by secondary structure (`sstruc`), on a white background, at `high` quality with spin disabled (`false`), and save it.*

> **Turn 2 (Assembly + Transparent Surface + Spin On)**  
> *Update the same NGL visualization to show the `BU1` biological assembly as a molecular `surface` colored by chain with `opacity` `0.5` and `radius` `0.5`, and turn spin on (`true`) while keeping the white background and high quality.*

> **Turn 3 (Surface Color Scheme Update)**  
> *Update the same NGL visualization to color the molecular surface by `hydrophobicity` instead, while keeping all other settings unchanged.*

**Observed Results & Visual Artifacts:**  
Against a local Galaxy instance running the updated `@galaxyproject/ngl@0.0.31` plugin (`gemini-3.1-flash-lite`), Olit passed all three turns in `91s` while updating the same saved NGL visualization record in place (`count: 1`). Turn 1 rendered `3PY4.pdb` as a `cartoon` colored by secondary structure on a white background with spin disabled (Figure 7.10a). Turn 2 switched the saved view to the `BU1` biological assembly as a semi-transparent molecular `surface` (`opacity: 0.5`, `radius: 0.5`, `colorscheme: "chainname"`, `spin: true`) while keeping the white background and `high` quality (Figure 7.10b). Turn 3 updated only the surface color scheme to `hydrophobicity` while preserving every other parameter (Figure 7.10c). Earlier testing of this scenario on `usegalaxy.eu` also exposed a schema round-trip mismatch where Galaxy returned stored float defaults (`"radius": "0.05"`, `"opacity": "1"`) as strings and models that copied those strings verbatim looped on Olit's strict numeric validator (see Section 6.3 and Section 8.3).

<div align="center">

![Scenario 7A: NGL Viewer Cartoon Rendering of 3PY4](figures/scenario7_ngl_cartoon.png)

*Figure 7.10a (Turn 1): Saved NGL Viewer rendering of `3PY4.pdb` in `cartoon` mode colored by secondary structure on a white background at `high` quality with spin disabled (`viz-ngl-protein-styling`).*

</div>

<div align="center">

![Scenario 7B: NGL Viewer Transparent Surface Colored by Chain](figures/scenario7_ngl_surface_chain.gif)

*Figure 7.10b (Turn 2): Same saved NGL visualization updated in place to the `BU1` biological assembly as a transparent molecular `surface` (`opacity: 0.5`, `radius: 0.5`, colored by chain, `spin: true`) on a white background.*

</div>

<div align="center">

![Scenario 7C: NGL Viewer Transparent Surface Colored by Hydrophobicity](figures/scenario7_ngl_surface_hydrophobicity.gif)

*Figure 7.10c (Turn 3): Same saved NGL visualization updated in place to color the transparent molecular `surface` by `hydrophobicity` while preserving all earlier settings.*

</div>

---

## Chapter 8: Discussion and Conclusion

### 8.1 Evidence That the Dual-Pathway Mechanism Works

Across Galaxy BenchOps (Chapter 5), the 43-scenario suite (Chapter 6), and the seven case studies (Chapter 7), **the dual-pathway routing between `save_visualization` (Tier 1) and `vega_dataset` (Tier 2) consistently validates its design**:

- **High Plugin-Selection Accuracy:** Across three models in BenchOps, choosing the right Galaxy plugin reaches `94–99%` (`29/30` to `30/30` solved), and in end-to-end case studies Olit routes geospatial (`kepler`), genomic (`igv`), and structural (`ngl`) files directly to native Galaxy viewers without attempting Vega-Lite workarounds.
- **Complementary Reliability and Expressiveness (`Plotly` vs. `Vega-Lite`):** On shared-capability prompts in BenchOps, `Plotly` achieves higher reliability than `Vega-Lite` (`90%` vs. `73%`), while on grouped or custom statistical layouts that `Plotly` cannot express (`plotly_box` reads only a single `y` column without grouping by `x`), `Vega-Lite` succeeds on `64%` of prompts where `Plotly` scores `0%`. Scenario 2 (`vega-enriched-world-happiness`) demonstrates this exact boundary cleanly within a single session: Olit saves a Galaxy `plotly` chart when asked in Turn 3 and switches to `vega_dataset` in Turn 4 for the continent-grouped boxplot.

### 8.2 Intentional Design Decisions and Trade-Offs

Two recurring boundaries encountered across our benchmarks reflect **deliberate architectural choices** along the Visualization Structure Spectrum (Section 4.5) rather than defects:

- **Single-Dataset Contract in `vega_dataset`:** When we initially tested mapping city disease rates in Vega-Lite with an external TopoJSON basemap (`us-10m.json`), `vega_dataset` rejected inline data, secondary `transform.from.data` lookups, and non-tabular files. Keeping `vega_dataset` bound to a single `tabular`, `csv`, or `tsv` Galaxy dataset guarantees verifiable Galaxy provenance without bloating prompts with raw rows or unverified external assets. Multi-file joins are instead executed in Pyodide and uploaded back to the history before charting (Scenario 2), while geospatial overlays are handled by dedicated plugins such as `kepler` (Scenario 5).
- **Validated Structured Pathways vs. Free-Form Python Plotting:** Restricting visualization output to validated Galaxy Charts schemas (Tier 1) and controlled, validated, field-verified Vega-Lite specifications (Tier 2), rather than arbitrary Matplotlib scripts (Tier 4), trades away a narrow slice of layout freedom in exchange for interactive viewers, reproducible dataset links, and dramatic reductions in silent empty plots (`95/78/133` raw empty charts down to `2/4/17` in production BenchOps). As the cross-agent comparison in Section 6.4 confirms, Olit matches JupyterLite AI's multi-file Python enrichment capability while keeping its outputs interactive and native to Galaxy's history model.

### 8.3 Failure Mode Taxonomy and Practical Boundaries

Separating intentional design boundaries from genuine defects yields five recurring failure modes observed across BenchOps, the 43-scenario suite, and live case studies:

1. **String-vs-Number/Boolean Schema Round-Trip Mismatches:** Galaxy's plugin API returns stored float and boolean defaults (such as NGL `"radius": "0.05"` and Kepler `"opacity": "0.8"`) as strings, whereas Olit's `save_visualization` validator enforces typed JSON numbers and booleans. Models that echo fetched defaults literally, most notably `gemma-4-31b-it`, can enter infinite refusal retry loops until hitting timeout (`33/45` Kepler runs and `0/2` NGL runs in Chapter 6).
2. **Tool Input Description Ambiguities:** Even minor inaccuracies in how plugin inputs are described to the model can cause dramatic reliability drops on literal-following models, as demonstrated by the IGV dataset-object description fix (`+38 pp` / `+43 pp` on `gemma-4-31b-it` in Section 5.3).
3. **Dots and Missing Types in Vega-Lite Specifications:** Column names containing dots (such as R's `p.adjust` in Scenario 3) are compiled by Vega-Lite as nested object paths (`datum["p"]["adjust"]`), silently turning numeric values into `NaN` unless renamed first. Similarly, omitting `"type": "quantitative"` on calculated fields degrades continuous color gradients into discrete categories.
4. **Upstream Plugin XML vs. Client Renderer Mismatches:** Galaxy XML plugin declarations can advertise options unsupported by the underlying client library; for example, `igv.xml` exposes `type="cnv"`, which `igv.js` rejects at runtime for `bedgraph` tracks (Scenario 6), and browser-specific rendering quirks can affect map engines independently of valid saved configurations.
5. **Agent Errors vs. Platform Limits:** Model mistakes (wrong column selection, skipped `save_visualization` calls in `gpt-oss-120b` on Plotly, or choosing `plotly_groups` over `plotly`) must be separated from browser tab memory limits on large datasets and remote job-queue latency on public Galaxy instances.

### 8.4 Threats to Validity and Future Work

Several practical limitations bound the conclusions of this evaluation and point toward clear next steps:

- **Extending Galaxy BenchOps Across Galaxy Operations and Models:** The large-scale Galaxy BenchOps and 43-scenario evaluations cover three open-weight models (`gemma-4-31b-it`, `gpt-oss-120b`, `qwen-3.8-27b`), while individual case studies also exercised Gemini models during live development. Because Galaxy BenchOps is a general framework (already being applied beyond visualization to `collection_builder` operations), future work can extend it to additional Galaxy tool families and newer frontier or open-weight models through the same automated reporting pipeline.
- **Typed Plugin Round-Tripping and Upstream XML Hygiene:** Normalizing Galaxy's stringified numeric and boolean defaults at the plugin API or operation-layer boundary, and auditing plugin XML options against client renderer support (such as `igv.xml`'s `cnv` option), would immediately eliminate the largest source of multi-turn timeouts observed in Chapter 6.
- **Expanded Multi-Turn Coverage and Browser UI Evaluation:** Adding multi-turn progression scenarios for additional plugins (such as multi-panel Plotly workflows) and pairing automated config grading with rendered visual verification (checking non-empty canvas output directly inside the browser) will further close the gap between schema validity and visual correctness.

### 8.5 Conclusion

This thesis investigated how reliably AI visualization agent tools in **Orbit Lite (Olit)** can prepare and visualize scientific datasets inside Galaxy without server-side agent containers or local installation. Building on browser-native predecessors such as JupyterLite AI and Vintent, Olit pairs Orbit's unmodified agent core with in-browser Pyodide data preparation and a two-tier structured visualization layer (`save_visualization` for specialized Galaxy display plugins and controlled, validated, field-verified `vega_dataset` specifications for custom statistical charts).

To evaluate these capabilities systematically, we conducted component-level testing using **Galaxy BenchOps** (a reusable framework for benchmarking model and operation-layer performance in Galaxy that also generalizes beyond visualization to operations such as `collection_builder`), alongside a 43-scenario end-to-end visualization suite and seven detailed multi-turn case studies. Across 335 Galaxy BenchOps visualization cases and 129 end-to-end runs per model, our results show a clear empirical pattern: **structure and validation are decisive**. Structured Galaxy XML plugins reach `78–98%` single-turn reliability, while adding controlled data loading, schema validation, and field verification to `vega_dataset` boosts pass rates by `14–22 pp` and virtually eliminates silent empty charts. At the same time, comparing component-level Galaxy BenchOps results against full end-to-end runs demonstrates that single-turn accuracy alone is not sufficient: subtle API schema mismatches, plugin description bugs, and multi-turn retry loops can degrade performance sharply unless caught by end-to-end evaluation. Together, these empirical findings provide concrete engineering guidelines for reliable, reproducible, browser-native AI visualization in Galaxy.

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
9. **Dibia, V.** (2023). LIDA: A tool for automatic generation of grammar-agnostic visualizations and infographics using large language models. In *Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 3: System Demonstrations)*, pp. 113–126.
10. **Gao, T., Dontcheva, M., Adar, E., Liu, Z., & Karahalios, K.** (2015). DataTone: Managing ambiguity in natural language interfaces for data visualization. In *Proceedings of the 28th Annual ACM Symposium on User Interface Software & Technology (UIST)*, pp. 489–500.
11. **Mackinlay, J.** (1986). Automating the design of graphical presentations of relational information. *ACM Transactions on Graphics*, 5(2), 110–141.
12. **Maddigan, P., & Susnjak, T.** (2023). Chat2VIS: Generating data visualizations via natural language using ChatGPT, Codex and GPT-3 large language models. *IEEE Access*, 11, 45181–45193.
13. **Narechania, A., Srinivasan, A., & Stasko, J.** (2021). NL4DV: A toolkit for generating analytic specifications for data visualization from natural language queries. *IEEE Transactions on Visualization and Computer Graphics*, 27(2), 369–379.
14. **Wongsuphasawat, K., Moritz, D., Anand, A., Mackinlay, J., Howe, B., & Heer, J.** (2016). Voyager: Exploratory analysis via faceted browsing of visualization recommendations. *IEEE Transactions on Visualization and Computer Graphics*, 22(1), 649–658.
15. **Tang, D., Chen, M., Huang, X., Zhang, G., Zeng, L., Zhang, G., Wu, S., & Wang, Y.** (2023). SRplot: A free online platform for data visualization and graphing. *PLOS ONE*, 18(11), e0294236.
16. **Robinson, J. T., Thorvaldsdóttir, H., Winckler, W., Guttman, M., Lander, E. S., Getz, G., & Mesirov, J. P.** (2011). Integrative genomics viewer. *Nature Biotechnology*, 29(1), 24–26.
17. **Rose, A. S., & Hildebrand, P. W.** (2015). NGL Viewer: A web application for molecular visualization. *Nucleic Acids Research*, 43(W1), W576–W579.
18. **Satyanarayan, A., Moritz, D., Wongsuphasawat, K., & Heer, J.** (2017). Vega-Lite: A grammar of interactive graphics. *IEEE Transactions on Visualization and Computer Graphics*, 23(1), 341–350.
