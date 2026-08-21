---
name: er-diagram-designer
description: Create ER/data model diagrams as SVG by analyzing ORM models.
---

# ER Diagram Designer
Use this skill to create ER/data model diagrams.

## Inputs
Look for SQLAlchemy models.

## Goal
Generate a polished ER diagram that follows the visual style of the example SVG in `.codex/skills/er-diagram-designer/assets/example-er-style.svg`.

Match:
- background color
- table/card colors
- border radius
- line weight
- relationship arrow style
- font sizing hierarchy
- spacing rhythm


## Diagram must include
- Entity/table name
- Primary key
- Foreign keys
- Cardinality
- Core business fields
- Field type 
- Relationship labels where useful


## Layout
- Put core entities in the center.
- Put lookup/reference tables around the edges.
- Put join tables between related entities.
- Avoid line crossings where possible.


## Required output
docs/reverse-engineering/data-model.svg
