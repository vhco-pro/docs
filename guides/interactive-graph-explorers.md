---
title: "Interactive graph explorers"
type: guide
description: "Design a readable graph canvas with scoped navigation, focused relationships and evidence inspection."
status: active
---

# Interactive graph explorers

Use this guide for knowledge graphs, dependency explorers and topology maps where a person needs to discover how things relate, identify what is affected by a change or inspect a relationship's evidence. Apply the project's [frontend design procedure](use-frontend-design-skills.md) and visual identity.

## Reference screens

Databricks Ontology Manager illustrates a navigation sequence from the whole domain landscape into a specific item, its source and related entities. The six stills below are taken from the [public product walkthrough](https://www.databricks.com/sites/default/files/blog_images/introducing-unity-ontology-the-open-governed-context-blog-img-1.gif) in the [16 December 2026 announcement](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai). They are Databricks product screenshots, retained as attributed visual references at 0.00, 2.24, 4.52, 9.84, 15.12 and 19.96 seconds, in order. Apply the interaction principles using the consuming product's own design system, data and components.

### Overview

Start with recognizable groups, compact counts and room to read the labels. Keep the primary context at the side and a minimap available when the overview extends off screen.

![Graph overview showing circular domain groups, with a minimap and an overview panel](assets/interactive-graph/01-domain-overview.png)

### Drill into a domain

The chosen scope becomes the centre of exploration. A breadcrumb shows how to return to the higher-level graph, and its details appear beside the canvas.

![A selected domain surrounded by its child domains, with a breadcrumb and domain inspector](assets/interactive-graph/02-domain-drilldown.png)

### Expand a category

Aggregate related entities by type and show each count before expanding it. The user can choose the class of information they need without displaying every individual node at once.

![A domain with its asset categories expanded into labelled counts beside the central domain graph](assets/interactive-graph/03-category-expansion.png)

### Inspect the items

Provide a readable list of items and their details beside the canvas. Selection can reveal supporting sources without requiring a separate page or losing the current scope.

![A selected category and a list of its knowledge items in the right-hand panel](assets/interactive-graph/04-item-review-list.png)

### Focus on an individual relationship neighbourhood

Place the focused item and its direct connections at the centre of the task. Dim the surrounding context, label the meaningful links and make type filters and an exit-from-focus control visible. Keep the inspector open for evidence and actions.

![Focused relationship neighbourhood with a central table, labelled links, muted surrounding nodes, type filters and a source inspector](assets/interactive-graph/05-focused-neighbourhood.png)

### Return to the wider relationship graph

Leaving focus restores the broader network. Separate connected clusters enough to read their names and relationships while retaining the scope and navigation controls.

![Expanded graph of several clusters of related entities with relationship labels, filters and a detail panel](assets/interactive-graph/06-expanded-relationship-graph.png)

## Design the exploration journey

- Start at a useful scope with groups and evidence-based counts. Show how to move between group overview, relationship graph and a focused neighbourhood. Display the current scope in the navigation. Put a search field and filters near the graph.
- Keep focus and selection separate. Selecting an item opens its inspector and preserves the viewport. Focusing changes the visible neighbourhood and saves enough state to restore the previous scope, selection and viewport when closed.
- Give every node a meaningful label and type icon. Reserve colour for focus, status and meaningful relationship state. Pair it with text, icon or line style as described in the [colour guideline](../conventions/interface-colour.md). Provide a legend with the actual meanings.
- Give each edge a precise type, direction when meaningful, and a way to inspect its evidence. Distinguish grouping lines from actual dependencies. Show parallel relationships through a readable bundle with a count and a complete list in the inspector. Preserve missing or stale evidence as its own state.
- Keep an inspector next to the graph on large screens and make it a drawer or dedicated detail view on narrow screens. Show the selected node or relationship, status, relevant connected items and source links. Make the same information reachable from a list or table and usable with the keyboard.
- Put pan, zoom, current zoom and fit in one obvious toolbar. Place controls and minimap outside the usable graph bounds. Preserve the user's zoom and pan while inspecting or refreshing data. Fit a new scope when explicitly opened and offer a way to return to the whole scope.
- Authorize every returned node, edge, label, count and source reference on the server. Derive displayed groups and counts from that permitted graph. Search, focus and expansion use the same permission boundary as the overview.

## Build the graph

Separate the graph model, layout and renderer. The model describes stable node and relationship identities, typed edges, source references and status. An explicit scope and filter determine which nodes and edges may appear. A layout function takes that view model and produces positions, node and label bounds, and edge paths. Keep viewport, focus and selected entity in separate UI state so a detail query or a new status can update independently of geometry.

For React applications, [React Flow](https://reactflow.dev/learn/concepts/building-a-flow) (`@xyflow/react`) is a candidate for the canvas renderer. Its custom nodes and edges, viewport controls and optional minimap provide the interaction primitives. Choose the layout to match the question the graph answers. [React Flow layout options](https://reactflow.dev/learn/layouting/layouting) describe compatible approaches.

| Layout | When to use it | Design considerations |
| --- | --- | --- |
| Deterministic radial or ring layout | A focused node, its neighbours and a domain overview with known group boundaries. | Allocate space using the circle and its complete label bounds. Grow rings as the number of neighbours increases, order nodes consistently and keep the focused node centred. |
| [D3 force](https://d3js.org/d3-force) | A network with many interconnected groups and no natural rank. | Combine repulsion, link distance and collision forces with radial or centre constraints. Solve a bounded simulation and preserve its positions between ordinary updates. |
| [Dagre or ELK](https://reactflow.dev/learn/layouting/layouting) | Directed dependency chains where path order, layering or edge crossings determine readability. | Choose direction, spacing and edge routing to show the relationship semantics. Measure the actual labels and node sizes. |

The open-source Unity Catalog implementation has examples of separating a graph's model and geometry from its UI. Its [domain graph code](https://github.com/unitycatalog/unitycatalog/blob/b71d00c6a4ce56a24d05c8c3d056de25d1f749cf/ui-new/web/src/lib/domainGraph.ts) uses `d3-force`, typed relationships and label collision handling. Its [graph page](https://github.com/unitycatalog/unitycatalog/blob/b71d00c6a4ce56a24d05c8c3d056de25d1f749cf/ui-new/web/src/pages/DomainGraph.tsx) implements the corresponding view controls. The [ontology guide](https://github.com/unitycatalog/unitycatalog/blob/b71d00c6a4ce56a24d05c8c3d056de25d1f749cf/docs/usage/ontology.md) explains the data model. That code is the public prototype. The technology behind the managed product screens above has not been established.

For a ring layout, group by scope and type, then place the most useful nodes first. Provide a count and expansion action for hidden members. Only group nodes when the grouping preserves their individual relationships and source evidence. Keep real directed edge identities through bundling and expansion. Reserve space for captions, badges and labels as part of the node's geometry. For dense views, prioritize labels for the selected neighbourhood and reveal other edge labels as the user zooms. Ensure the inspector exposes all represented relationships regardless of zoom.

## Verify the result

Follow the [frontend testing standard](../conventions/frontend-testing.md). Build a representative synthetic graph with multiple scopes, high-degree nodes, long labels, parallel or cyclic edges, an empty scope and an item with missing evidence. Review the rendered result in the supported themes, screen sizes and browsers.

- Navigate to a group, filter it, select a node, follow a relationship to its evidence and return from focus. Check that the selected item, filters and viewport restore correctly. Repeat after a status-only refresh.
- Measure label and node bounds in the open viewport, including the inspector and minimap, to catch overlap and truncation in the dense fixture. Check that collapsed group counts and expanded membership agree, and that only actual relationships are drawn.
- Verify pan, zoom and fit, selection and relationship inspection with keyboard and touch. Provide accessible names for graph controls and test the equivalent list journey. See [React Flow accessibility](https://reactflow.dev/learn/advanced-use/accessibility) when using that renderer.
- Inspect the mobile detail view and the initial desktop view without zooming in manually. Test server-side filtering with restricted scopes. The user must be able to read an authorized relationship and reach its source without discovering hidden records.

Record the browser journey and representative screenshots with the change. Measure the initial layout, selection and viewport interactions on a fixture whose size and structure reflect the intended application.
