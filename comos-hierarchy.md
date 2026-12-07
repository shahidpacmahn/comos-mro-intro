# Understanding a COMOS hierarchy

## 1. Start with the plant breakdown

A plant breakdown structure (PBS) is a convenient way to describe the physical
context of an asset, from a project or plant down to a unit, system, and
equipment item. A typical conceptual path is:

```text
Project / plant
└── Area / plant section
    └── Unit / process area
        └── System / subsystem
            └── Functional location
                └── Equipment / tag
                    └── Maintainable component
```

Organizations often use different labels or combine levels. For example, a
small site may not need separate area and unit levels, while a large site may
add many intermediate levels. The important part is to define the meaning,
identifier, and ownership of each level consistently.

| Conceptual level | Question it answers | Example |
| --- | --- | --- |
| Project / plant | Which managed facility is this? | North Plant |
| Area / unit | Which part of the facility? | Utilities / Boiler House |
| System | Which process or utility system? | Boiler feedwater |
| Functional location | Where does a function need to be maintained? | Feedwater pump station |
| Equipment / tag | Which identified engineering asset? | Pump `P-101` |
| Maintainable component | Which part is independently inspected or repaired? | Pump motor |

These are illustrative labels and examples, not mandatory COMOS object types.

## 2. Do not confuse the PBS with every COMOS structure

An engineering environment needs more than a physical tree. Depending on the
project configuration, information may also be organized or linked by:

- **Function:** the role an object performs in a process or control scheme.
- **Location:** the physical or installation context of the object.
- **Documents:** drawings, specifications, datasheets, and other deliverables.
- **Classification and properties:** technical characteristics used for
  selection, reporting, and exchange.

These are useful ways to navigate and relate engineering information. They do
not necessarily mean that each object is duplicated in separate trees. The
exact structures and relationship behavior are configuration-dependent.

## 3. Equipment identity and tags

An equipment tag is a human-readable identifier. For example, `P-101` might
identify a pump in a site's tag convention. A robust data model should also
consider a stable object key, because displayed tags can change or may not be
globally unique.

For each maintained object, agree on:

- The authoritative identifier and its uniqueness scope.
- The parent or functional location used for roll-up and reporting.
- The distinction between a functional location and a replaceable equipment
  item.
- Which system owns the tag, description, technical attributes, and status.
- How aliases, renames, replacements, and decommissioning are handled.

## 4. A practical reading pattern

When opening an asset record, ask these questions in order:

1. **Context:** Which plant, area, unit, and system contain it?
2. **Function:** What role does it perform?
3. **Identity:** What is its stable key and displayed tag?
4. **Technical definition:** Which properties and classifications describe it?
5. **Evidence:** Which current documents or engineering records are linked?
6. **Operations:** Which MRO record refers to the same asset?

## 5. Example hierarchy

```text
North Plant
└── Utilities
    └── Boiler House
        └── Boiler Feedwater System
            └── Feedwater Pump Station (functional location)
                ├── P-101 (pump equipment)
                │   ├── M-101 (motor component)
                │   └── Seal assembly (maintainable component)
                └── P-102 (standby pump equipment)
```

This example shows a possible maintenance-oriented breakdown. A specific
COMOS project may model the equipment, function, location, and related
documents through configured object types and relationships that differ from
this display.
