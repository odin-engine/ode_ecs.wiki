# How to read source code

To check the main **ODE\_ECSD** procedures, you can go to [ecs.odin](https://github.com/odin-engine/ode_ecs/blob/main/ecs.odin) and scroll down to the **aliases** section. Those are the main or most commonly used procedures, though not all of them.

If you want to find all procedures related to a specific object—for example, **Table** (or [View](https://github.com/odin-engine/ode_ecs/blob/main/view.odin), [Iterator](https://github.com/odin-engine/ode_ecs/blob/main/iterator.odin), [Tiny\_Table](https://github.com/odin-engine/ode_ecs/blob/main/tiny_table.odin), [Compact\_Table](https://github.com/odin-engine/ode_ecs/blob/main/compact_table.odin), etc.)—you can go to its respective file. For **Table**, that would be [table.odin](https://github.com/odin-engine/ode_ecs/blob/main/table.odin).

Scroll down to the **Table** section (ignore the **Table\_Base** and **Table\_Raw** objects/sections), and there you’ll find all of the public **Table** procedures along with their implementations.

# Memeroy usage optimization: Tiny\_Table and Compact\_Table

ODE\_ECS provides two additional variations of `Table`: `Tiny_Table` and `Compact_Table`.

> **NOTE:** In most cases, start by using `Table`. If memory optimization becomes necessary at later stages, consider switching to `Tiny_Table` or `Compact_Table` in some places. As Donald Knuth famously stated: *“Premature optimization is the root of all evil.”*

**Tiny\_Table** is created entirely on the stack and performs no memory allocations. You cannot pass an allocator to its `tiny_table__init()` procedure because it doesn’t use one. However, a `Tiny_Table` can hold only up to eight components (defined by `TINY_TABLE__ROW_CAP`).