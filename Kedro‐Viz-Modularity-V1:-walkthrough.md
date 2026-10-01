# Kedro-Viz Modularity V1: walkthrough

Branch: `feat/backend_v2` · Needs Kedro 1.6+

## What changed?

Before V1, Kedro-Viz loaded the whole Kedro project itself to work out what to draw. In V1, Kedro gives Viz a ready-made description of the project, called the **snapshot**, and Viz builds the graph from that.

---

## 1. Before V1

One path did everything. On startup, Viz loaded the full live project, then answered every request from what it had loaded.

```mermaid
flowchart LR
    CLI["kedro viz run"] --> Load["Load the live project<br/>session, catalog, pipelines"]
    Load --> Repos["Viz repositories<br/>(DataAccessManager)"]
    Repos --> Graph["/api/main<br/>/api/pipelines/:id"]
    Repos --> Nodes["/api/nodes/:id"]
    Repos --> Run["/api/run-status"]
    Repos --> Export["build · deploy · --save-file"]
    Graph --> UI["React frontend"]
    Nodes --> UI
    Run --> UI
```

---

## 2. What the snapshot is

A snapshot is a read-only description of a Kedro project, produced by Kedro:

```python
from kedro.inspection import get_project_snapshot

snapshot = get_project_snapshot(project_path)
```

| It contains | It does not contain |
|---|---|
| Project name and Kedro version | Layers (these live in catalog config) |
| Every pipeline and its nodes | Parameter **values** (keys only) |
| Each node's name, function name, inputs, outputs, tags, namespace | Stats and styles (`.viz/` files) |
| Where each node's code lives (file + lines) | Dataset previews |
| Each dataset's type and file path | |
| Parameter names | |

**To build it,** Kedro imports the project code and reads its config. It does **not** run any nodes or load any data.

---

## 3. V1: two paths

The graph now comes from the snapshot. Node details, export, the notebook and VS Code still use the old live path for now.

```mermaid
flowchart TB
    subgraph Kedro["Kedro"]
        Snapshot["ProjectSnapshot<br/>metadata, pipelines, nodes,<br/>datasets, parameters"]
        RunEvents["run events file<br/>recorded by hooks"]
        Session["KedroSession / Pipeline / DataCatalog"]
    end

    subgraph Inspection["Inspection path"]
        Context["VizProjectContext"]
        GraphSvc["GraphService + GraphBuilder"]
        RunSvc["RunStatusService"]
        NewAPI["/api/main<br/>/api/pipelines/&#123;id&#125;<br/>/api/run-status"]
    end

    subgraph Live["Live path"]
        Deferred["DeferredDataLoader<br/>loads on first use, in this process"]
        Manager["DataAccessManager<br/>+ Repositories"]
        DeferredConsumers["/api/nodes/&#123;id&#125;<br/>--save-file / deploy from the UI"]
        DirectConsumers["kedro viz build / deploy<br/>NotebookVisualizer, VSCode"]
    end

    UI["React UI / frontend consumers"]
    Cfg["Catalog + parameters config<br/>(layers, parameter values)"]
    Extras[".viz/ stats + styles"]

    Cfg --> GraphSvc
    Extras --> GraphSvc
    Snapshot --> Context
    Context --> GraphSvc
    Context --> RunSvc
    RunEvents --> RunSvc
    GraphSvc --> NewAPI
    RunSvc --> NewAPI
    NewAPI --> UI

    Session --> Deferred
    DeferredConsumers --> Deferred
    Deferred --> Manager
    Manager --> DeferredConsumers
    DeferredConsumers --> UI

    DirectConsumers -- "prepare repositories directly" --> Manager
```

**How to read it:**

- **Graph** (`/api/main`, `/api/pipelines/{id}`): built from the snapshot, plus layers and parameter values from config, plus stats and styles from `.viz/`. No Kedro session, no live catalog.
- **Run status** (`/api/run-status`): read from the `.viz` run events file that `kedro run` writes.
- **Node details** (`/api/nodes/{id}`) and **`--save-file`**: still use the live project, but it's loaded **only when first needed**, not at startup.
- **Notebook, VS Code, `kedro viz build` / `deploy`**: still load the live project directly, as before.
- **Frontend and API responses:** unchanged. The UI doesn't know which path answered.

---

## 4. What happens when you run `kedro viz run`

```mermaid
sequenceDiagram
    participant U as User
    participant V as Kedro-Viz server
    participant K as Kedro

    Note over V: Startup
    V->>K: get_project_snapshot()
    K-->>V: snapshot
    V->>V: read config (layers, parameter values) + .viz files
    V->>V: build VizProjectContext

    U->>V: open the page → GET /api/main
    V-->>U: graph (from snapshot)

    U->>V: first node click → GET /api/nodes/:id
    V->>K: load live project (once)
    V-->>U: node details
    U->>V: later clicks
    V-->>U: node details (instant, already loaded)
```

---

## 5. Things we kept the same on purpose

- **Same API responses.** The React frontend didn't change.
- **Same node IDs.** Viz rebuilds each node's ID from the snapshot the same way it always did (`node_ids.py`), so bookmarked URLs and run status keep working.
- **Lite mode still works.** Missing packages are mocked while the snapshot is built.
- **`--env`, `--pipeline`, `--params`** all flow into the snapshot.

**One exception:** with `--include-hooks`, Viz still loads the live catalog at startup, because hooks can change layers and only the live catalog shows that.

---

## 6. Where the code lives

```text
package/kedro_viz/integrations/kedro/
├── inspection/          ← new: the snapshot path
│   ├── datasource/      reads the snapshot, config and .viz files
│   ├── builders/        turns them into the graph (GraphBuilder, layers, modular pipelines)
│   ├── services/        GraphService, RunStatusService
│   └── context.py       VizProjectContext: one per project, passed explicitly
├── live/                ← the old path, now loaded on demand
│   ├── data_loader.py
│   └── deferred_loader.py
├── lite/                lite mode helpers
└── node_ids.py          one place that makes node IDs, shared by both paths
```

---

## 7. What's next

The live path is still there for node details, export, the notebook and VS Code. The next steps move those onto the snapshot too, then remove the old code:

| Step | Ticket |
|---|---|
| Node details from the snapshot | #2775 |
| Task source code from the snapshot | #2723 |
| `build` / `deploy` / `--save-file` through the context | #2776 |
| Notebook and VS Code from the snapshot | #2757 |
| Remove the old graph backend | #2724 |
| Remove unused old models | #2688 |

When these land, the live project is only needed for things that really need live objects, such as dataset previews.