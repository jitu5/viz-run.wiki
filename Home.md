# Backend v2: building the Kedro-Viz graph from Kedro's inspection snapshot

---

## 1. The short version

Kedro-Viz draws a picture of a Kedro pipeline. To draw it, the backend has to work out the graph (which nodes, which datasets, how they connect) and hand it to the React app as JSON.

Today the backend works this out the hard way. It loads the user's whole Kedro project, builds the live catalog and pipeline objects, and walks those objects to reconstruct the graph. That is about 1,200 to 1,500 lines of our own code.

Since Kedro 1.4, Kedro can hand us that structure directly through a new inspection snapshot. So we replace the heavy hand-built graph code with a thin adapter that turns the snapshot into the same JSON the frontend already expects. The frontend keeps working because the response shape stays the same.

---

## 2. The problem we are solving

The old graph backend was written before Kedro had any way to describe a project. So it had to:

1. Bootstrap and import the project, then build the live `DataCatalog` and `Pipeline` objects (it does not run the pipeline, it just builds the objects).
2. Walk every node and dataset by hand to build nodes, edges, the modular pipeline tree, layers, and tags.
3. Keep all of that in memory and serve it over the API.

That is a lot of bespoke code that now duplicates what Kedro gives us for free. It is heavy to load, and it ties Viz to Kedro internals.

---

## 3. What Kedro gives us now: the snapshot

`kedro.inspection.get_project_snapshot(project_path, env)` returns a plain, read-only description of the project. No session, and it does not execute node functions. The shape:

```
ProjectSnapshot
  metadata    : project_name, package_name, kedro_version
  pipelines   : list of pipelines, each with name and a list of nodes
                node: name, namespace, tags, inputs, outputs
  datasets    : map of dataset name to (type, filepath)
  parameters  : list of parameter names only (no values)
```

What it gives us, and what it does not:

| We need for the UI | In the snapshot? |
|---|---|
| Nodes, inputs, outputs, tags, namespaces | Yes (structure) |
| Dataset name, type string, filepath | Yes (thin catalog info) |
| Parameter names | Yes |
| Parameter values | No, names only |
| Node source code | No |
| Dataset preview (sample rows) | No |
| Dataset stats (row counts) | No |
| Resolved dataset class (for the icon) | No, only the raw type string |

So the snapshot is enough to build the whole graph. It is not enough for the rich detail panel. That single fact shapes the rest of the design.

---

## 4. The new design, top level first

Start with the shape, then go into the detail.

The top level. Kedro describes the project as a snapshot, the Viz backend adapts that snapshot into the graph JSON, and the React app draws it. The dotted line is the one caveat, that for the rich detail panel we still read the live project for now.

```mermaid
flowchart TD
    subgraph Kedro["Kedro (the user's project)"]
        Proj["Project code and config"]
        Snap["Inspection snapshot"]
        Proj --> Snap
    end

    subgraph VizBackend["Kedro-Viz backend"]
        Adapter["Adapter: turn the snapshot into graph JSON"]
    end

    React["Kedro-Viz React app draws the graph"]

    Snap --> Adapter
    Adapter --> React
    Proj -. "detail panel extras only: code, preview" .-> Adapter
```

Now the detail, the same flow with the real files.

```mermaid
flowchart TD
    CLI["kedro viz run"] --> Server["server.py"]

    Server --> SnapshotSource["snapshot_source.py"]
    SnapshotSource --> Snapshot["kedro.inspection.get_project_snapshot()"]
    SnapshotSource --> Config["Kedro ConfigLoader"]

    Snapshot --> Builder["GraphBuilder"]
    Config --> Builder
    Builder --> Graph["GraphAPIResponse (the graph JSON)"]

    Graph --> Provider["InspectionAdapterProvider"]
    Provider --> Routes["FastAPI routes"]
    Routes --> Main["/api/main, /api/pipelines/{id}"]

    Server --> LiveMeta["Full mode: slim live metadata load"]
    LiveMeta --> Bridge["metadata bridge: new_id to live node"]
    Bridge --> Provider
    Provider --> NodeDetail["/api/nodes/{id}"]

    Lite["Lite mode"] --> Stubs["LiteParser import stubs"]
    Stubs --> SnapshotSource

    Hooks["Run-status hooks"] --> RunStatus["/api/run-status"]
    Hooks --> NodeIDs["shared node_ids.py"]
    Builder --> NodeIDs

    classDef snapshot fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a;
    classDef adapter fill:#dcfce7,stroke:#16a34a,color:#14532d;
    class SnapshotSource,Snapshot,Config snapshot;
    class Builder,Graph,Provider,Bridge,NodeIDs adapter;
```

The blue blocks are the snapshot and config loading side (the data coming from Kedro). The green blocks are the adapter that turns that data into the graph JSON and serves it.

How to read the detailed diagram, top to bottom:

- `server.py` starts everything when `kedro viz run` is called.
- `snapshot_source.py` reads the snapshot and, through the Kedro ConfigLoader, the catalog config and parameter values.
- `GraphBuilder` turns the snapshot into `GraphAPIResponse`, the exact JSON shape the React app already reads.
- `InspectionAdapterProvider` is the one object the API routes call. It hands back the graph for `/api/main`, node detail for `/api/nodes/{id}`, and run status for `/api/run-status`.
- In full mode we also load the live project once and keep a small bridge so the detail panel can show code and preview. In lite mode we skip that and mock missing imports.
- The run-status hooks use the same `node_ids` rules as the graph, so a run lines up with the right nodes.

---

## 5. Old way vs new way

Old way, everything came from the live objects:

```mermaid
flowchart LR
    A["kedro viz run"] --> B["load whole project (live objects)"]
    B --> C["walk live objects by hand"]
    C --> D["graph JSON"]
    C --> E["detail panel data"]
```

New way, the graph comes from the snapshot, and the live objects are only a side lookup for detail:

- Graph structure: snapshot, not live objects.
- Detail panel: live objects, found through the bridge.
- Lite mode: no live objects at all, thinner detail.

---

## 6. What the adapter actually does

The snapshot is raw Kedro data. The frontend wants a specific JSON. The adapter is the translator between the two. Concretely it:

- Gives every node and dataset an ID.
- Builds the edges. The snapshot lists each node's inputs and outputs by name, so the adapter connects "dataset is the output of task A and the input of task B" into A to dataset to B.
- Builds the modular pipeline tree (the collapse and expand groups, from namespaces).
- Works out layers from the catalog config.
- Puts parameter values onto task nodes. The snapshot had only names, so the adapter reads the values from the ConfigLoader and applies any `--params` overrides.
- Packages all of this into `GraphAPIResponse`.

So the snapshot is the input, and the adapter is the work that makes it usable by the frontend.

---

## 7. The metadata bridge

The graph is 100% from the snapshot. But the detail panel (`/api/nodes/{id}`) needs
the fields from: source code, preview, stats, resolved type. The snapshot doesn't have them.

The bridge is a dictionary: `{ new_node_id → the live GraphNode object }`. It's built by taking
every live `GraphNode` (from the side-channel load), computing its new-scheme ID, and indexing it.
Then:

```
GET /api/nodes/{id}:
   1. parameter node?  → return values straight from the config-loader params (works in both modes)
   2. full mode: bridge has the id?  → return rich metadata from the live GraphNode
                                        (code via inspect.getsource, preview via dataset.preview(),
                                         stats, resolved type)
   3. lite mode: snapshot lookup has the id?  → return a thin snapshot-only payload (type, filepath, I/O)
   4. otherwise → 404
```

So the live project's role has been reduced: it used to be the graph engine; now it's a
read-only cache of "things the snapshot can't express yet,"It uses only for the detail panel and
for two enrichment fields on the graph. In lite mode we don't load it at all, the detail panel is
intentionally degraded (no code/preview/stats).

---

## 8. The key decisions

| Decision | Why |
|---|---|
| The adapter is the only graph engine. No fallback to the old engine. | One code path, far less code, no drift between two engines. This makes it a breaking release that requires kedro 1.4 or newer. |
| New node ID scheme: a hash of name, inputs, and outputs. | The old ID hashed the node's string form, which contains the function name. The snapshot does not carry the function name for nodes whose name differs from the function, so old IDs cannot be rebuilt from the snapshot. We hash only fields the snapshot has. (Tags were never part of the ID, so re-tagging never changed it.) |
| Parameter values come from the ConfigLoader, not a full session. | The snapshot has only names. We read values from the light config loader and apply `--params` on top. No session, no hooks, no stale data. |
| Lite mode serves graph from the snapshot only, with a thinner detail panel. | Without the project's dependencies we cannot build datasets or read code. The structure still renders. |
| The run-status hook uses the same ID rules as the graph. | The UI lines up a run onto graph nodes by ID. Same rules means they match. |
| Keep a slim live load behind a bridge for now, instead of deleting that path entirely. | The detail panel still needs live objects for code and preview. This is low risk and goes away once Kedro can give us code. |
| The API response shape does not change. | The React graph is a contract. We do not rewrite the frontend. |

The two that usually draw the most discussion are the new node IDs and keeping the slim live load. Lead with those.

---

## 9. The main blocker and what we ask of Kedro

The detail panel needs four things the snapshot does not carry: node source code, dataset preview, dataset stats, and the resolved dataset class. Today all four are served through the live project load. But only one of them actually needs that load.

- Source code. This is the real blocker. To read a function's code, Python has to have imported that function, so this is the one that needs the live project. The clean fix is a Kedro change to put the function source in the snapshot. We will raise that issue.
- Dataset stats. Already read from a file (written by a hook during a run), not from the live objects. No live load needed.
- Dataset preview. Always a live action, because you have to open the dataset and read its rows. But it is a single on demand read of one dataset, built from the catalog config when the user asks for it. It does not need the whole project loaded up front.
- Resolved dataset class. Can be worked out from the catalog config, which we already read. It does not need the whole project either.

So "drop the live load" means stop loading the entire project up front just to feed the detail panel. Once source code is in the snapshot, the three remaining needs are cheap and targeted: stats from a file, preview as a one dataset on demand read, and class from config. The bridge then shrinks to almost nothing and the old data access code can be deleted. The exact wiring for preview and class is the longer term design detail to confirm.

---

## 10. Where this stands and how it ships

This is proven end to end on a working branch, but it lands through small PRs into an integration branch, not straight into main. Three states to keep separate:

| State | What it is | Runtime behavior |
|---|---|---|
| Foundation PR (in review now) | snapshot loader, node ID scheme, parity harness | additive only, no runtime change, the old backend still serves the graph |
| Full working branch | the complete adapter, proven | the adapter is the graph engine |
| Later deletion phase | removes the old graph code | only after parity checks pass |

So if someone asks "is this merged", the answer is no. We are validating the design. The Foundation PR is the first additive slice, and each later PR moves one capability across and proves parity before anything is deleted.

We also keep a parity harness: we captured the old backend's full JSON output, and we diff the adapter against it. The only intended difference is the node IDs.

---

## 11. What we want from this review

1. Agreement on the node ID change, and how to handle anything that stored old IDs (deep links in the URL, saved views, static exports).
2. Agreement that keeping a slim live load behind the bridge for now is acceptable, rather than a full rewrite to read everything from raw objects.
3. Support for the Kedro asks: function source in the snapshot, and a way to read a snapshot without importing the project (for a true no-dependency lite mode).
4. Whether a thinner detail panel in lite mode is acceptable.
5. Two open questions: should the provider become a public extension point for third parties, and where should resolved parameters be cached.

---

## 12. What is not solved yet (so we are honest)

- Node source code in the snapshot (needs the Kedro change).
- Dataset preview (stays live).
- A detail panel served with no up front whole project load, only small targeted reads when needed. Preview will always have to touch the actual data for that one dataset.
- A truly import-free snapshot for lite mode. Today the snapshot still imports the project's pipeline code, so lite mode mocks the missing imports.
- The in-memory notebook and VS Code view. That path was switched off during the rebuild and needs bringing back.
- Frontend handling of changed IDs and the thinner lite metadata.

---

## Backup: likely questions (for prep, not part of the walkthrough)

**Do the graphs match the old one?**
Structurally yes, checked by the parity harness. The one intended difference is the node IDs, which we changed on purpose.

**Why change the IDs at all?**
The old ID was a hash of the node's string form, which includes the function name. The snapshot does not expose the function name for nodes whose name differs from the function, so the old IDs cannot be rebuilt from the snapshot. The new ID uses only fields the snapshot has: name, inputs, outputs. It is not about tags. Tags were never in the ID.

**If IDs changed, what breaks for users?**
Run status still lines up, because the hook uses the same ID rules. Things that stored old IDs need attention: URL deep links, saved views, and static export files. We call these out as follow-ups.

**Why do we still load the whole project in full mode?**
Only for the detail panel: code, preview, stats. The snapshot cannot provide those. It is a side lookup now, not the graph engine. Lite mode skips it.

**Is this slower?**
Full mode still pays the live load cost, because of the detail panel. Lite mode is much lighter. The long-term goal is to drop the live load once Kedro gives us code.

**When can the old data access code be deleted?**
After Kedro exposes the function source, and after the deletion phase passes parity. Until then the slim bridge stays.

**Are we approving the whole thing today?**
No. We are validating the design. The Foundation PR is additive and changes no runtime behavior. The rest lands in sequence, each step proving parity.
