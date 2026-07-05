# If you have any questions about ODE_ECS or encounter any issues, please open an issue ticket, and I’ll try to answer, fix, or add new functionality.

# Samples

I highly recommend going through the [samples](https://github.com/odin-engine/ode_ecs/tree/main/samples) to learn about ODE_ECS functionality. I tried to demonstrate all the main features in the samples.

* [Sample01](https://github.com/odin-engine/ode_ecs/blob/main/samples/sample01/main.odin) – A basic sample with 100,000 entities that demonstrates how to use tables and views.
* [Sample02](https://github.com/odin-engine/ode_ecs/blob/main/samples/sample02/main.odin) – Demonstrates how to optimize your ECS (Approach 1 vs. Approach 2).
* [Sample03](https://github.com/odin-engine/ode_ecs/blob/main/samples/sample03/main.odin) – Demonstrates the benefits of the View approach versus the Archetype approach in ECS.
* [Sample04](https://github.com/odin-engine/ode_ecs/blob/main/samples/sample04/main.odin) – Demonstrates:

    * How to use `Tiny_Table`
    * How to use a View on top of different table types (`Tiny_Table`, `Table`, and `Compact_Table`)
    * An example of a tags table
    * An example of a bool table

* [Sample05](https://github.com/odin-engine/ode_ecs/blob/main/samples/sample05/main.odin) – Compares `Table` vs. `Compact_Table`, and `Tiny_Table` vs. `Compact_Table` vs. `Table`.
* [Sample06](https://github.com/odin-engine/ode_ecs/blob/main/samples/sample06/main.odin) – Demonstrates how to use `Tag_Table` and View filtering.


# How to read source code

To check the main **ODE\_ECS** procedures, you can go to [ecs.odin](https://github.com/odin-engine/ode_ecs/blob/main/ecs.odin) and scroll down to the **aliases** section. Those are the main or most commonly used procedures, though not all of them.

If you want to find all procedures related to a specific object—for example, **Table** (or [View](https://github.com/odin-engine/ode_ecs/blob/main/view.odin), [Iterator](https://github.com/odin-engine/ode_ecs/blob/main/iterator.odin), [Tiny\_Table](https://github.com/odin-engine/ode_ecs/blob/main/tiny_table.odin), [Compact\_Table](https://github.com/odin-engine/ode_ecs/blob/main/compact_table.odin), etc.)—you can go to its respective file. For **Table**, that would be [table.odin](https://github.com/odin-engine/ode_ecs/blob/main/table.odin).

Scroll down to the **Table** section (ignore the **Table\_Base** and **Table\_Raw** objects/sections), and there you’ll find all of the public **Table** procedures along with their implementations.

# Memory usage optimization: Tiny\_Table and Compact\_Table

ODE\_ECS provides two additional variations of `Table`: `Tiny_Table` and `Compact_Table`. 

> **NOTE:** In most cases, start by using `Table`. If memory optimization becomes necessary at later stages, consider switching to `Tiny_Table` or `Compact_Table` in some places. As Donald Knuth famously stated: *“Premature optimization is the root of all evil.”*

**Tiny\_Table** is created entirely on the stack and performs no memory allocations. You cannot pass an allocator to its `tiny_table__init()` procedure because it doesn’t use one. However, a `Tiny_Table` can hold only up to eight components (defined by `TINY_TABLE__ROW_CAP`).

You can use `Tiny_Table` almost exactly like a regular `Table` object. The only difference is that you cannot pass an allocator or component capacity to its init procedure `tiny_table__init()`.

**Usage example:**

```odin
pos_table : ecs.Tiny_Table(Position) // Tiny_Table !!!
err = ecs.tiny_table__init(&pos_table, &db)
```

**Iteration example:**

```odin
for i := 0; i < ecs.table_len(&pos_table); i += 1 {
    component := &pos_table.rows[i]
    eid := ecs.get_entity(&pos_table, i)

    if eid == human {
        fmt.println("Human: ", eid, component)
    } else if eid == bird {
        fmt.println("Bird: ", eid, component)
    } else {
        fmt.println("Unknown entity: ", eid, component)
    }
}
```

See [this sample](https://github.com/odin-engine/ode_ecs/blob/main/samples/sample04/main.odin) for more usage examples.

> **NOTE:** Use `Tiny_Table` when you need a table with a component capacity of eight or fewer (you can change the limit via `TINY_TABLE__ROW_CAP`).

**Compact\_Table** is designed to optimize memory usage at the cost of speed. You can use it exactly as you would use a `Table`.

```odin
inventory_table : ecs.Compact_Table(Inventory) // Compact_Table !!!
err = ecs.compact_table__init(&inventory_table, &db, 5)
```

Views can be created on top of a mix of `Table`s, `Tag_Table`s, `Compact_Table`s, and `Tiny_Table`s. See the example [here](https://github.com/odin-engine/ode_ecs/blob/main/samples/sample04/main.odin#L185).

[Sample05](https://github.com/odin-engine/ode_ecs/blob/main/samples/sample05/main.odin) shows memory usage and speed comparisons between `Table`, `Compact_Table`, and `Tiny_Table`.

> **NOTE:** Use Compact_Table to save memory when its capacity is much lower than the database entity capacity. Iteration speed is about the same as Table, but per-entity lookups and add/remove are slower (hash map vs. direct array). If the capacity is close to the entity capacity, Table is faster on lookups and uses less memory.

# Advanced

### View Filter

A View filter is a `proc` that you can pass to `ecs.view_init` to filter view data:

```odin
    view: ecs.View

    My_User_Data :: struct {
        human_eid: ecs.entity_id,
        chair_eid: ecs.entity_id,
    }

    // if this proc returns true, the entity (and its components) will be added to the view
    my_filter :: proc(row: ^ecs.View_Row, user_data: rawptr = nil) -> bool {
        if user_data == nil do return false

        eid := ecs.get_entity(row)
        data := (^My_User_Data)(user_data)

        // using entities saved in user_data
        if eid == data.human_eid || eid == data.chair_eid do return true 

        return false
    }

    my_user_data := My_User_Data{
        human_eid = human,
        chair_eid = chair,
    }

    view.user_data = &my_user_data  // set user_data!

    err = ecs.view_init(&view, &db, {&is_alive_table}, my_filter)
```

The `my_filter` proc determines whether an entity (and its components) will be added to the view.

Check [Sample06](https://github.com/odin-engine/ode_ecs/blob/main/samples/sample06/main.odin) for an example of how to use a View filter.

---
# Performance tuning

ODE_ECS ships with a micro-benchmark suite in `benchmarks/` — the referee for any performance work on the library. Run it before and after a change and compare ns/op:

```
    cd benchmarks
    odin run . -o:speed -out:out/bench.exe
```

Compiler flags that matter for release builds of your game:

- `-o:speed` — enables optimizations; the single biggest factor.
- `-define:ECS_VALIDATIONS=false` — strips the library's parameter/state asserts.
- `-disable-assert` — strips all remaining asserts globally.
- `-no-bounds-check` — disables bounds checking globally. The library already annotates its provably-safe hot paths with `#no_bounds_check`, so this mostly affects your own code.
- `-microarch:native` — allows the compiler to use your CPU's full instruction set.

---
# Benchmarks

- ODE_ECS vs moecs benchmark is [here](https://github.com/zm69/ecs_bench).