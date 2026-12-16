# Mermaid Diagram Sources

This folder stores the editable Mermaid (`.mmd`) source files for the thesis architecture and workflow figures. When a diagram changes, update the `.mmd` file here and regenerate the corresponding styled `.svg` in `figures/` following [`figures/styles/STYLE_GUIDE.md`](../styles/STYLE_GUIDE.md) and [`figures/styles/diagram-theme.css`](../styles/diagram-theme.css).

## Figure 3.1 — Galaxy AI Ecosystem Architecture (`arch_ecosystem.mmd`)

```mermaid
flowchart TB
    subgraph GalaxyCore["1. Galaxy & Visualization Framework"]
        Galaxy["Galaxy Server (REST API)"]
        Charts["Galaxy Visualizations"]
        Plugins["Display Plugins (Plotly, Kepler, IGV, NGL)"]
        Galaxy --> Charts --> Plugins
    end

    subgraph Operations["2. Shared Operation Engine & MCP"]
        MCP["galaxy-mcp"]
        Ops["@galaxyproject/galaxy-ops"]
        MCP -.->|"Wraps operations"| Ops
        Ops -->|"Direct REST Calls"| Galaxy
    end

    subgraph Agents["3. Shared Orbit Agent & Runtime Environments"]
        OrbitCore["Orbit Agent Core & Chat UI (Shared)"]
        OrbitHost["Orbit Runtime (Linux)"]
        OlitBrowser["Olit Runtime (Browser Plugin + Pyodide / Artifact Pane)"]
        OrbitCore -->|"Runs in"| OrbitHost & OlitBrowser
        Charts -->|"Delivered as Plugin"| OlitBrowser
        OrbitCore & OlitBrowser -->|"In-process"| Ops
    end

    subgraph Skills["4. Skills Ecosystem"]
        GSkills["galaxy-skills (Shared)"]
        OSkills["Browser / Visualization Skills"]
        GSkills -->|"On-demand routing"| OrbitCore
        OSkills -->|"On-demand routing"| OlitBrowser
    end

    subgraph VizTools["5. Visualization Agent Tools"]
        SaveViz["save_visualization"]
        Vega["vega_dataset"]
        OlitBrowser --> SaveViz & Vega
        SaveViz --> Plugins
        Vega -->|"Reads dataset"| Galaxy
    end

    subgraph Evals["6. Evaluation Harness"]
        Scenarios["Evaluation Scenarios"]
        Scenarios -->|"Evaluates via Olit runtime"| OlitBrowser
    end
```

## Figure 3.2 — Internal Layout of Olit's Browser Runtime (`olit_browser_runtime.mmd`)

```mermaid
flowchart TD
    subgraph Client["Olit Browser Runtime"]
        UI["UI Shell: Orbit Chat UI + Olit Artifact Pane & Modals"]
        Engine["Agent Engine: Orbit Core in pi-durable Web Worker"]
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

## Figure 3.4 — Session Lifecycle and Resumption Workflow (`session_lifecycle.mmd`)

```mermaid
flowchart TD
    Start["Open Olit on History"] --> Check{"Existing Session?"}
    Check -->|"Yes"| Resume["Restore Previous Session & Notebook"]
    Check -->|"No"| Fresh["Start Fresh Analysis"]
    Resume --> Work["Interactive Analysis & Execution"]
    Fresh --> Work
    Work --> Save["Persist State (Local Cache / Galaxy Visualization)"]
```
