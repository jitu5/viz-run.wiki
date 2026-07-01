# Backend v2: building the Kedro-Viz graph from Kedro's inspection snapshot

This walks through the new Kedro-Viz backend and where it stands. It is a heads up on the architecture and the direction, not a decision to make today. We are already building it, and it lands through small reviewed PRs.

---

## 1. The problem we are solving

The old graph backend was written before Kedro had any way to describe a project. So it had to:

1. Bootstrap and import the project, then build the live `DataCatalog` and `Pipeline` objects (it does not run the pipeline, it just builds the objects).
2. Walk every node and dataset by hand to build nodes, edges, the modular pipeline tree, layers, and tags.
3. Keep all of that in memory and serve it over the API.

That is a lot of bespoke code that now duplicates what Kedro gives us for free. It is heavy to load, and it ties Viz to Kedro internals.

---

## 2. What Kedro gives us now: the snapshot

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

## 3. The new design

Kedro describes the project as a snapshot, the Viz backend adapts that snapshot into the graph JSON, and the React app draws it. The dotted line is the one caveat, that for the rich detail panel we still read the live project for now.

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

---

## 4. Old way vs new way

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

## 5. What the adapter actually does

The snapshot is raw Kedro data. The frontend wants a specific JSON. The adapter is the translator between the two. Concretely it:

- Gives every node and dataset an ID.
- Builds the edges. The snapshot lists each node's inputs and outputs by name, so the adapter connects "dataset is the output of task A and the input of task B" into A to dataset to B.
- Builds the modular pipeline tree (the collapse and expand groups, from namespaces).
- Works out layers from the catalog config.
- Puts parameter values onto task nodes. The snapshot had only names, so the adapter reads the values from the ConfigLoader and applies any `--params` overrides.
- Packages all of this into `GraphAPIResponse`.

So the snapshot is the input, and the adapter is the work that makes it usable by the frontend.

---

## 6. The metadata bridge

The graph is 100% from the snapshot. But the detail panel (`/api/nodes/{id}`) needs a few things the snapshot does not have: source code, preview, stats, and the resolved dataset class.

The bridge is a dictionary: `{ new_node_id → the live GraphNode object }`. It is built by taking every live `GraphNode` from the live project we load in full mode, computing its new-scheme ID, and indexing it. Then:

```
GET /api/nodes/{id}:
   1. parameter node?  → return values straight from the config-loader params (works in both modes)
   2. full mode: bridge has the id?  → return rich metadata from the live GraphNode
                                        (code via inspect.getsource, preview via dataset.preview(),
                                         stats, resolved type)
   3. lite mode: snapshot lookup has the id?  → return a thin snapshot-only payload (type, filepath, I/O)
   4. otherwise → 404
```

So the live project's role has been reduced. It used to be the graph engine. Now it is a read-only cache of things the snapshot cannot express yet. It is used only by the detail panel and for two enrichment fields on the graph. In lite mode we do not load it at all, and the detail panel is intentionally degraded (no code, preview, or stats).

---

## 7. The key decisions

| Decision | Why |
|---|---|
| New node ID scheme: a hash of name, inputs, and outputs. | The old ID hashed the node's string form, which contains the function name. The snapshot does not carry the function name for nodes whose name differs from the function, so old IDs cannot be rebuilt from the snapshot. We hash only fields the snapshot has. (Tags were never part of the ID, so re-tagging never changed it.) |
| Parameter values come from the ConfigLoader, not a full session. | The snapshot has only names. We read values from the light config loader and apply `--params` on top. No session, no hooks, no stale data. |
| Lite mode serves graph from the snapshot only, with a thinner detail panel. | Without the project's dependencies we cannot build datasets or read code. The structure still renders. |
| The run-status hook uses the same ID rules as the graph. | The UI lines up a run onto graph nodes by ID. Same rules means they match. |
| Keep a slim live load behind a bridge for now, instead of deleting that path entirely. | The detail panel still needs live objects for code and preview. This is low risk, and the live load could go away if Kedro inspection exposes the code. |

---

## 8. What more from Kedro would simplify this

The detail panel reads four things that are not in the snapshot: node source code, dataset preview, dataset stats, and the resolved dataset class. Today all four come through the live project load, but they do not all need it for the same reason.

- Source code. This is the one field that still needs the live project, because Python has to have imported the function to read its code. If Kedro inspection exposed the source, we would not need the live load for this. This is the main value add we would ask Kedro for.
- Dataset stats. Already read from a file, so no snapshot change is needed.
- Dataset preview. Always a live read of the actual dataset (it comes from Kedro datasets), so it is not something the snapshot can or should carry.
- Resolved dataset class. Can be worked out from the catalog config.

So this is not a blocker. The adapter works today. Getting the source code from Kedro inspection would just let us drop the live load in full mode.

---

## 9. Where this stands and how it ships

This is proven end to end on a working branch, but it lands through small PRs into an integration branch, not straight into main. Three states to keep separate:

| State | What it is | Runtime behavior |
|---|---|---|
| Foundation PR (in review now) | snapshot loader, node ID scheme, parity harness | additive only, no runtime change, the old backend still serves the graph |
| Full working branch | the complete adapter, proven | the adapter is the graph engine |
| Later deletion phase | removes the old graph code | only after parity checks pass |

So if someone asks "is this merged", the answer is no. This session is to let you know the design and where it stands. The Foundation PR is the first additive slice, and each later PR moves one capability across and proves parity before anything is deleted.

We also keep a parity harness: we captured the old backend's full JSON output, and we diff the adapter against it. The only intended difference is the node IDs.

---

## 10. What is not solved yet

- Node source code in the snapshot (needs a Kedro inspection API change).
- The in-memory notebook and VS Code view. That path was switched off during the rebuild and needs bringing back.
- Frontend handling of changed IDs and the thinner lite metadata.

---

## 11. Open points, input welcome

Not decisions for today, just places where ideas are welcome:

- We rebuild a Kedro config loader on the Viz side to read parameter values (the snapshot carries names only). If there is a cleaner way, we are open to it.
- Whether Kedro inspection should return things like parameter values or source code, rather than the Viz adapter working them out. Our current lean is that this is the adapter's responsibility, but we would take a better idea.
