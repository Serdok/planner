# Zig ORM platform

A catalog-driven business application platform written in Zig. A native server owns the database; all application logic runs as sandboxed WebAssembly modules, written in Zig against an Ecto-style typed ORM.

## Architecture

```mermaid
flowchart LR
    browser[Browser] <-->|WebSocket| server

    subgraph server[Server]
        engine[Engine] <--> modules[WASM modules]
    end

    engine --> db[(Database)]
    engine --> dict[Runtime dictionary]
    dev[Developer] -->|deploy| server
```

## Concepts

- **Dictionary.** Tables, domains, labels, pages and routes are defined in Zig (`dictionary.zig`, like `build.zig`) or at runtime by admins and extensions. Activation compiles them into a backend-neutral runtime dictionary: one content-addressed file per object.
- **Modules.** Application logic is compiled to `.wasm`, signed, and compiled to machine code on the server at deploy. Every `pub fn` of an exported namespace is callable from other modules with a plain `@import`, like a library; a body can change without rebuilding callers.
- **Hooks.** Field hooks (`makeValid`, `isValid`, `update`, `isDerived`, `isReadonly`, `isRequired`) and table hooks (`defaults`, `operationIsAllowed`, `beforeSave`, `afterSave`, `beforeDestroy`, `afterDestroy`, `afterCommit`) run in one fixed pipeline for every write, whatever its source.
- **Sessions.** Each opened page is a sandboxed session. A crash or schema drift ends that session, never the server.
- **Pages.** A generic browser renderer draws pages from the dictionary. Every list column is sortable and filterable; computed fields are SQL expressions or batch module functions.

## Requirements

- Zig 0.17+
- SQLite (the only backend for now)
