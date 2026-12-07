# Connecting COMOS hierarchy to MRO

## What MRO means here

In this guide, **MRO** means **Maintenance, Repair and Operations**. The term
can also be used differently by organizations, so confirm the intended scope
when aligning teams or systems.

MRO / EAM / CMMS software typically supports operational records such as asset
registers, maintenance plans, inspections, notifications, work orders, and
completion history. COMOS is used here as the engineering information source
in the example. Whether a particular COMOS installation supplies or consumes
any given data depends on its licensed modules, configuration, interfaces, and
the connected operational system.

## Relationship between the systems

```mermaid
flowchart LR
    subgraph Engineering["Engineering information (example: COMOS)"]
        H[Plant / system hierarchy]
        A[Equipment identity and technical attributes]
        D[Drawings and engineering documents]
        H --> A
        A --> D
    end
    subgraph Operations["MRO / EAM / CMMS"]
        L[Asset or functional-location record]
        P[Maintenance plan]
        O[Work order]
        C[Completion and condition history]
        L --> P --> O --> C
    end
    A <-->|agreed identifiers and selected attributes| L
    D -. reference or controlled link .-> O
```

The intended pattern is not automatically “copy the whole engineering
database.” Define which system owns each field and which values are exchanged.

## Example ownership and exchange matrix

Adapt this matrix with the COMOS and MRO administrators before configuring an
interface.

| Information | Possible authoritative owner | Typical MRO use |
| --- | --- | --- |
| Stable asset key | Agreed master-data authority | Match records across systems |
| Display tag and description | Engineering or master-data process | Identify the asset to planners and technicians |
| Parent hierarchy / functional location | Agreed hierarchy owner | Roll up costs, work, and reporting |
| Technical attributes | Engineering source, with an agreed update process | Job planning, spares selection, and work instructions |
| Maintenance strategy and task lists | MRO / maintenance process | Plan recurring work |
| Work orders and completion history | MRO system | Execute and retain operational history |
| Drawings and specifications | Controlled document source | Provide approved references to work execution |

“Possible” is deliberate: ownership varies by organization and interface
design. Avoid having both systems independently edit the same field without a
defined reconciliation rule.

## Example end-to-end lifecycle

1. **Engineer:** Create or update an equipment object, its hierarchy context,
   technical data, and relevant document links.
2. **Identify:** Assign a stable key and agreed tag. Check that the key does
   not collide within the agreed scope.
3. **Hand over:** Exchange only approved attributes and relationships with the
   MRO system. Record the mapping and the source of each field.
4. **Prepare maintenance:** Use the MRO system to associate plans, task lists,
   materials, and intervals with the correct asset or functional location.
5. **Execute:** Create and perform work orders in the operational process;
   record findings, repair, and completion there.
6. **Review changes:** Route engineering-impacting changes, such as a
   replacement or changed technical attribute, through the agreed change
   process. Do not assume a completed work order automatically updates the
   engineering model.

## Integration checklist

- Select a stable cross-system key; do not rely on tag text alone unless the
  organization guarantees its uniqueness and permanence.
- Define whether the MRO record represents a functional location, a physical
  equipment item, or both.
- Specify parent-child and replacement rules, including effective dates.
- Map fields, units, enumerations, and null/unknown values explicitly.
- Decide which system owns each field and how conflicts are resolved.
- Define create, update, retire, and delete behavior; avoid deleting history
  when an asset is decommissioned.
- Include document identifiers or controlled links, not uncontrolled copies,
  where document governance requires it.
- Test duplicate identifiers, renamed tags, replaced equipment, missing
  parents, and failed synchronization.
- Have engineering, maintenance, master data, and IT agree on responsibilities.

## Common pitfalls

- Treating every hierarchy level as an equipment item.
- Confusing a place/function that persists with a replaceable physical asset.
- Assuming names and object types are identical across COMOS versions or
  project templates.
- Sending every engineering property to MRO without agreeing on ownership and
  operational use.
- Allowing tag changes to break cross-system references.
- Assuming a diagram, document link, or data exchange exists simply because a
  relationship is shown conceptually here.
