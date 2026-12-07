# COMOS and MRO hierarchy

A compact, vendor-neutral learning guide to how a plant hierarchy can be
organized in COMOS and how that information can support MRO (Maintenance,
Repair and Operations).

> **Scope:** This is a conceptual guide, not a COMOS configuration or
> implementation manual. Actual object types, names, branches, and integrations
> depend on the COMOS version, project template, company conventions, and
> connected maintenance system. Validate the model against your site's
> configuration and Siemens documentation before using it as a build standard.

## What this guide explains

- The difference between a plant breakdown hierarchy and engineering views
  such as function, location, and documents.
- How equipment and tag identity can be carried into an MRO / EAM / CMMS
  process.
- Where engineering data ends and an operational maintenance process begins.

## Start here

1. [COMOS hierarchy and engineering views](docs/comos-hierarchy.md)
2. [Connecting the hierarchy to MRO](docs/mro-connection.md)

## At a glance

```mermaid
flowchart TD
    P[Project / plant] --> A[Area or plant section]
    A --> U[Unit or process area]
    U --> S[System / subsystem]
    S --> F[Functional location]
    F --> E[Equipment / tag]
    E --> C[Maintainable component]
    E -. engineering relationships .-> D[Documents and data]
    E -. synchronized identity and selected attributes .-> M[MRO / EAM / CMMS]
    M --> W[Maintenance plan and work order]
    W --> R[Inspection, repair, and completion record]
```

The tree is an example, not a required COMOS object path. In practice, an
engineering object may be related to function, location, document, and
classification structures at the same time. Those relationships should not be
mistaken for additional levels in one universal tree.

## Key takeaway

Treat the hierarchy as a shared way to identify **where** an asset belongs and
**what** it does. Treat the MRO system as the operational record for
maintenance planning and execution. Stable identifiers and agreed ownership
rules are essential when data is exchanged between them.
