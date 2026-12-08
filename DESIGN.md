# Design & implementation plan

## Overview

A catalog-driven business platform in Zig 0.17: a native server owns the database and runs all application logic as sandboxed WASM modules, written in Zig against an Ecto-style typed ORM.

**Goals**

- A compiled runtime dictionary is the single source of truth for every table, domain, page, route and module; it is produced by activating the application dictionary, where code and the runtime both write definitions.
- Application tables change at runtime; the server never restarts for a schema change.
- Developers get comptime typing against the last pulled snapshot of the catalog.
- One write pipeline with hooks at field, record, persistence and commit level, used by every path: UI, API, services.
- Every page runs in its own session; a crash or schema drift ends that session, never the server.

**Non-goals for now**

- A second database backend (the dictionary is backend-neutral; only SQLite is implemented).
- Offline clients, databases other than SQLite.
- Interactive debugging of WASM inside the server.

## Architecture

```mermaid
flowchart TB
    browser["<b>Browser</b><br/>Generic renderer: draws pages from the runtime dictionary,<br/>one WebSocket per session"]

    subgraph server["Server (native Zig)"]
        direction TB
        session["<b>Session manager</b><br/>pins a dictionary root<br/>checks drift"]
        host["<b>WASM host</b><br/>checks each import<br/>traps fail closed"]
        engine["<b>Dynamic engine</b><br/>SQL via the backend<br/>runs the pipeline"]
        compiler["<b>Dict compiler</b><br/>activation, plans<br/>schema check"]
        instances["<b>Per-session WASM instances</b><br/>application modules and extensions<br/>typed against the catalog package"]

        session --> host
        host --> engine
        compiler --> engine
        host --> instances
    end

    modstore["<b>Module store</b><br/>sha256-named .wasm files"]
    db["<b>app.sqlite</b><br/>application dictionary, data"]
    rtdict["<b>Runtime dictionary</b><br/>one file per object, n and n-1"]
    dev["<b>Developer machine</b><br/>dictionary.zig and modules build a package;<br/>deploy stores it in the application dictionary and activates"]

    browser <-->|WebSocket| server
    modstore -->|loaded by hash| instances
    engine -->|SQL, DDL| db
    rtdict -->|reads| engine
    compiler -->|writes| rtdict
    dev -->|deploy| modstore
    dev -->|deploy| db
    rtdict -->|pull| dev

    style instances stroke-width:2px
```

The native server knows only the system tables. Each page session runs its WASM modules, which reach data only through host calls checked per phase; the compiler alone activates dictionary changes, and the engine reaches the database only through the backend.

## Key design decisions

| Area | Decision | Reason |
| --- | --- | --- |
| ORM style | Ecto-style: plain structs, explicit repo, changesets | No hidden state or lazy loading; fits Zig's explicit control flow |
| Definitions | Application dictionary (editable, drafts allowed) compiled into a runtime dictionary on activation | Edits never affect the running system until they are checked and activated together |
| Source of truth | The active runtime dictionary; the engine, sessions and `pull` read only it | Always consistent; nothing running sees a draft |
| Code-defined objects | `dictionary.zig` with `pub fn define(c: *dict.Builder)`, like `build.zig`; tables are typed Zig structs, pages and routes are builder functions | Compile-time checks across tables, pages, routes and module calls |
| Runtime-defined objects | Same `dict.Builder` API, called by the admin UI or an extension's exported `define` | One definition model for code and runtime |
| Ownership | Every object owned by a code package or by the runtime; runtime may only extend code-owned tables, with nullable or defaulted, prefixed columns | Deploys and admin edits never overwrite each other |
| Extra fields | Runtime columns reach code through `row.extras` (runtime-checked), typed views from `pull`, and page extension slots | Added fields work without a rebuild |
| Runtime dictionary format | One content-addressed file per object (domain, table with columns and relations, page, route, module expectations, labels per language), indexed by a root file | Activation rewrites only changed objects; parts shared between versions |
| Incremental compile | Interface hash per object; dependents revalidated only when it changes | Cost proportional to the change |
| Retention | Active root (n) and previous (n-1) only; sessions on older roots expire | Bounded storage; rollback to n-1 when non-destructive |
| Backend | Dictionary is logical; the backend (SQLite, chosen at build time) owns DDL, SQL dialect, introspection and error mapping | Backend-agnostic runtime dictionary |
| Schema verification | Backend introspects the database, normalizes it, compares with the dictionary's logical schema hash; precise errors on mismatch | Out-of-band DDL is detected at startup, after activation and while running |
| Application logic | WASM modules only; native code knows only system tables | Sandbox isolates failures |
| Sessions | One per opened page; crash or drift ends the session | Failures stay local; the server keeps running |
| Module interface | Every `pub fn` in an exported namespace, any signature | Called like a library function |
| Cross-module calls | DLL-style: `@import("support")` resolves to a generated interface; bodies run in the deployed module; signature hashes checked at session open | Changing a body rebuilds and redeploys only the provider |
| Platform functions | `@import("system")`: time, user, db, sequences, settings, i18n, log, outbox, arena; phase rules checked at runtime | A std-like library over host imports |
| Table writes | Always run the hooks of the owning module, then extension hooks | One version of a table's rules, whoever writes |
| Labels | Default language next to each definition; one translation file per language; identifiers are never translated | Translations change without touching schema or code |
| Module storage | Content-addressed `.wasm` files; the database holds the active pointers | No executable bytes in the database; atomic switch through one transaction |
| Old vs new row | `old()` = database row read once at pipeline start; `row()` = the user's version | Transitions work in every phase, including `after_save` |
| Frontend | Generic server-driven renderer over one WebSocket per session | Pages are data; no per-page frontend code |
| Debugging | Deterministic modules: native test backend, record and replay | Everything a module observes goes through the host |
| Enums | Each value has a numeric constant chosen by the developer (5, 10, 15), a keyword and a translatable label; queries, sorting and ranges use the constant | Order is explicit and identical in every language; gaps leave room for new values |
| Indexes | Modeled per table; the first index is the primary index (unique, non-null); secondary indexes optional, unique or not | Keys, paging tie-breaker and fast sorting come from one definition; verified like columns |
| Lists | Every column sortable and filterable from the browser, computed by the server for paged lists and in the browser for fully loaded ones; the page defines a default order, default filters and a fixed scope | Modern list UX without results that are only correct for the loaded page |
| Collation and nulls | One comparison and matching algorithm, implemented in the backend and in the browser; NULL is the smallest value (first ascending, last descending) | Same order and same filter results wherever they are computed |
| Row access | Who may read which rows is a table-level rule applied by the engine to every read; page scopes only shape presentation | APIs, other pages and modules reach the same tables without the page's scope |
| Hooks | Field hooks (make\_valid, is\_valid, update, is\_derived, is\_readonly, is\_required) take a mode and declared dependencies; table hooks are defaults, is\_allowed, before/after\_save, before/after\_destroy, after\_commit; open\_module once per instance | Fine-grained interaction points with a fixed order; cross-field checks re-run when their dependencies change |
| Hook data access | Every hook reads the database; only save and destroy hooks write, to other tables through their DALs; editing-time hooks run on a read-only connection | Rules can use any data without risking writes outside a save |
| Errors | ctx.addError builds a list of field or row errors with codes, translatable messages and the host-recorded call chain | The UI shows each error where it belongs and can explain why |
| Page vs table | Visibility and computed (non-stored) fields are page data; validity, read-only, required and allowed operations are table hooks | Rules that must hold for every path live with the table; presentation lives with the page |
| Computed fields | Expressions (translated to SQL) or batch module functions; functions sort and filter on paged lists only after computing, up to a cap | Correct results on paged lists; frequent filters on function values become stored fields |
| Business data | Incomplete records, numbering and totals are designed per table and page: an incomplete record is an ordinary row with a status of its own; numbers and totals are columns, computed fields or hooks where a table needs them | They vary from table to table, so the engine has no rule for them |
| Module signing | Every module and extension is signed (Ed25519 over its sha256) when packaged; the host refuses to load one not signed by a trusted key. One constant platform key for now; customer keys later | Customers will write modules; only approved code runs, whatever reaches the module store |
| Module queries | Typed sys.db API, plus declared queries built with the same expression builder as computed fields (joins through relations, aggregates), compiled at build time; no raw SQL | The engine builds every query, so it stays backend-neutral and always applies row access rules |
| Page visibility | A declarative condition (main.when) or, when that is not enough, a typed ui.call to a module function returning bool; evaluated by the server for the current row | Simple cases stay data; complex ones use the same call mechanism as scopes and actions |
| Module compilation | Compiled on the server right after deploy, during activation and before the root switch; packages carry only signed .wasm, never compiled code | Compile and link errors refuse the deploy; no delay on first use; compiled code always matches the server's runtime and CPU |

## Data model

There are two dictionaries. The **application dictionary** is a set of system tables that every source writes to: deploys, the admin UI, extensions. **Activation** compiles it into the **runtime dictionary**, a set of immutable files the engine reads. The installer creates the system tables.

**Application dictionary** (system tables, editable, drafts allowed)

| System table | Holds |
| --- | --- |
| `sys_meta` | installer version, catalog version, active root hash, previous root hash |
| `sys_def_object` | every object: stable id (never reused), kind, qualified name, owner (a code package or `runtime`), definition, interface hash at last activation |
| `sys_def_label` | object id, language, text |
| `sys_def_dep` | object to the objects it refers to, for incremental compile |
| `sys_def_module` | name, version, sha256 of its `.wasm`, manifest |

**Runtime dictionary** (files under `dict/`, one per object, named by content hash)

| File | Holds |
| --- | --- |
| root | sorted `(id, kind, hash)` entries; format version, catalog version, application dictionary version, logical schema hash, collation version |
| domain | name, storage class, enum values (numeric constant, keyword, label id) |
| table | name, owner, columns (name, domain, slot, nullability, default), indexes (the first is the primary index), relations (target, column pairs, constant conditions), interface hash |
| page | resolved views, fields, extension slots, actions bound to exports |
| route | method, path, target export and argument binding |
| module | `.wasm` hash, exports with signature hashes, imports with expected hashes, column ids used |
| labels | one file per object and language: the object's label and its children's (columns, enum values, actions) |

Files refer to each other by stable id, never by position, so a file changes only when its own object changes. Identifiers are part of their object; only labels are translated. The logical schema hash combines the interface hashes of domains and tables, so label and page changes never touch schema verification.

**Zig type to storage class** (guest SDK, `storageOf`)

| Zig type | Storage | Notes |
| --- | --- | --- |
| `bool`, `int`, `enum` | integer | widths above i64 rejected at comptime |
| `float` | real | NaN rejected at bind (SQLite stores it as NULL) |
| `[]const u8`, `[N]u8` | text | `[N]u8` = fixed length, stored inline |
| type with `pub const storage` | as declared | `Blob` = blob; an enum may declare text |
| `?T` | as `T`, nullable | nested optionals rejected |
| `Repeat(n, T, .{ .format, .base })` | n columns of `T` | plain non-`u8` arrays rejected; must be a top-level field |

Non-`STRICT` tables accept any value in any column, so decoding checks the storage class of every value even after the session's drift check passed.

## Activation and schema verification

Activation turns the application dictionary into a new runtime dictionary root in one transaction; if any step fails, nothing changes.

1. **Merge** code-owned definitions, runtime extensions of code-owned tables, runtime-owned objects and admin overlays.
2. **Find changed objects**: definitions that differ from what the active root was compiled from.
3. **Compile** each changed object into its file and its interface hash (what dependents rely on: column ids, storage, nullability, keys, relation targets, export signatures; never labels or docs).
4. **Revalidate dependents** through `sys_def_dep`, only for objects whose interface hash changed. Every reference must resolve; ownership, naming prefix and declared-rename rules must hold.
5. **Check deployed modules** against the new dictionary: columns used, imports and signature hashes. Breaking a code-owned module refuses activation; breaking an extension warns or refuses by policy. Modules this server has not compiled yet are then verified (hash, signature), compiled to cached machine code and linked against the host's imports, in parallel and before the transaction; a failure refuses the activation.
6. **Plan** the physical changes through the backend. A dry-run stops here and shows the plan, with destructive steps, rows to copy and index builds marked. Changing an enum value's numeric constant needs a declared remap; removing an enum value is refused while rows use it; changing the collation version rebuilds every index on text columns.
7. **Apply**: write new object files and the root (temp file, fsync, rename), run the DDL, set `sys_meta.active_root`, increment the catalog version, commit.
8. **Verify** the database against the new logical schema; a mismatch rolls the activation back.

Activations are serialized; one started from an outdated application dictionary version is refused. Old objects are garbage-collected when neither the active nor the previous root uses them; sessions pinned to an older root expire.

**Backend**: the runtime dictionary is logical. The backend, chosen at build time (`-Dbackend=sqlite`), owns column types, DDL planning (SQLite rebuilds a table to change a type or nullability), the SQL dialect, introspection and error mapping. Requirements every backend must meet: snapshot reads per transaction, and a single serialized activation.

**Schema verification**: the backend introspects the database and normalizes it into the logical form; equal logical schema hash means done. Otherwise it reports precise errors, such as `support_ticket.closed_at: expected nullable integer, found NOT NULL integer`.

| When | On mismatch |
| --- | --- |
| Server start | Refuse to start, listing every difference |
| After activation | Roll the activation back |
| While running (SQLite `schema_version` change, or a periodic check) | Mark affected tables unavailable; sessions using them are refused, others continue |

Missing or extra tables, columns and indexes, storage class, nullability and index columns are errors. Triggers and views the dictionary does not model are ignored; defaults are compared as normalized values.

Every backend must also guarantee NULL as the smallest value in sorts and indexes (first ascending, last descending); one whose default differs emits explicit `NULLS FIRST` / `NULLS LAST` and matching index order.

## Hooks and the write pipeline

Hooks are declared per table in the owning module's DAL. Field hooks take a `mode` (`.insert` or `.update`) and may declare `.deps`; table hooks run around saves and deletes; `open_module` runs once per instance. Every hook may read the database; only the save and destroy hooks write, and only to other tables through their DALs.

**Field hooks**

| Hook | Returns | Purpose |
| --- | --- | --- |
| `make_valid` | the normalized value | Clean a value before it is checked (trim, round) |
| `is_valid` | `!void`, reasons via `addError` | Reject a value |
| `update` | the field's new value | Compute the field from others; comptime rejects cycles |
| `is_derived` | `bool` | Read-only in the UI; code can still write |
| `is_readonly` | `bool` | Read-only in the UI and for code; a write fails |
| `is_required` | `bool` | Required depending on the row; shown in the UI, enforced at save |

A field hook re-runs when its own field or a field listed in its `.deps` changes, which is how cross-field checks stay current while the user edits. A field may have both `update` and `is_readonly`: if `is_readonly` is true for the current mode and `update` changed the value, the save fails with an error naming both hooks.

**Table and module hooks**

| Hook | Mode or operation | Purpose |
| --- | --- | --- |
| `defaults` | — | Initial values when the UI creates a record, and at insert for fields still unset; `ctx.default` never overwrites a set value |
| `is_allowed` | insert, update, delete | Whether the operation is allowed on this row; enables UI buttons, enforced before `before_save` and `before_destroy` |
| `before_save` | insert, update | Cross-field and data rules; an error rejects the row |
| `after_save` | insert, update | Dependent writes to other tables, through their DALs |
| `before_destroy`, `after_destroy` | — | Around the `DELETE` |
| `after_commit` | insert, update, delete | Side effects that must not roll back; failures are retried from the outbox |
| `open_module` | — | Once per instance (once per session per module), before any other hook; loads module parameters; a failure refuses the session |

Field visibility and values that are not stored are page data, not hooks (see Lists).

**Order of execution**

- **Creating a record in the UI**: `defaults`, then the field predicates, then `is_allowed(.insert)` for the Save button.
- **Each field the user changes**: `is_readonly` (rejects the write), `make_valid`, `update` on dependents in dependency order, `is_valid` on the field and on fields that depend on it, then `is_derived`, `is_readonly`, `is_required` and `is_allowed` again.
- **Save**, in one transaction: read the stored row and check the lock version (update); `defaults` for unset fields (insert); the field steps for changed fields and their dependents, against fresh data; the required and read-only checks; `is_allowed(mode)`; `before_save(mode)`; the SQL; `after_save(mode)`; commit; `after_commit(mode)`.
- **Delete**: `is_allowed(.delete)`, `before_destroy`, `DELETE`, `after_destroy`, commit, `after_commit(.delete)`.

**Errors**

`ctx.addError(field or null, code, args)` adds to an error list; the hook then returns `error.Invalid` (or `false` from `is_allowed`). Each entry holds the field, the code, a translatable message with typed arguments, and context the host records: hook, module, table and call chain. The UI shows field errors next to their inputs, row errors at the top, and the chain on demand. Messages are declared per code in the catalog and translated like labels.

**Data access**

- Every hook reads through `sys.db`. Writes belong only in `before_save`, `after_save`, `before_destroy` and `after_destroy`, to other tables through their DALs; elsewhere they are left out by convention.
- Hooks that run while the user edits (field hooks, `defaults`, `is_allowed`) use one read transaction per request on a read-only connection, so a stray write fails instead of committing.
- Database data is not a declared dependency. At save, field hooks run again inside the transaction, so that result is authoritative.
- A per-request cache runs an identical query once. Field predicates run in single-record views only, never per list row.

| `system` function | Field hooks, `defaults`, `is_allowed`, `open_module` | Save and destroy hooks | `after_commit` |
| --- | --- | --- | --- |
| `sys.time`, `sys.user`, `sys.settings`, `sys.i18n`, `sys.log`, `sys.mem` | yes | yes | yes |
| `sys.db` reads | yes | yes | yes |
| `sys.db` writes | no | yes, other tables through their DALs | no |
| `sys.seq.next` | no | `before_save` | no |
| `sys.outbox.enqueue` | no | `after_save`, `after_destroy` | yes |

**Row semantics**

- `row()` = what the user manipulated: the loaded row plus their edits.
- `old()` = the database row before this save; `null` on insert. During editing (no transaction) it is a fresh read per request, so a concurrent change can be shown early.
- `changed(.f)` compares values, not what the user touched. `transition(.f)` returns `{ from, to }`.

**Chains and loops**

- Hook depth is limited (8), and the same table and key may not appear twice in a chain.
- Calling into a WASM instance that is already on the call stack traps.
- A failing callee fails the whole operation and rolls back; the page session survives.
- Bulk SQL bypasses hooks and is a separate, explicitly named API.

## Lists: sorting, filtering, scope and computed fields

Every list column is sortable and filterable from the browser. The browser handles the interaction; the server computes the result for paged lists, and the browser computes it only for fully loaded lists (such as an order's lines). Both use the same algorithms, so results never depend on where they were computed.

```zig
const list = p.list(s.SupportTicket);
list.columns(&.{ .title, .status, .priority, .opened_at });
list.defaultOrder(&.{ .{ .status, .asc }, .{ .opened_at, .desc } });
list.defaultFilter(.status, .in, .{ .open, .waiting });       // the user can change or clear it
list.scope(.assigned_team, .eq, ui.context(.user_team));     // the user can't see or remove it
// list.column(.description, .{ .sortable = false, .filters = &.{.contains} });
```

**Sorting**

- A sort change sends column ids and directions; the server re-queries from the first page. Shift-click adds columns.
- The server always appends the primary index columns as a final tie-breaker, so cursor paging never repeats or skips rows.
- Text uses the platform's single collation, implemented in the backend (a registered SQLite collation) and in the browser; the algorithm is still to be chosen. NULL is the smallest value. Enums sort by their numeric constant.
- Any column can be sorted; an index starting with the sort columns makes it fast. Development builds warn when a large table is sorted by a column no index covers.

**Filtering**

| Domain storage | Operators |
| --- | --- |
| Text | contains, starts with, ends with, equals, not equals, is empty |
| Integer, real, timestamp | =, ≠, <, ≤, >, ≥, between (inclusive) |
| Enum | in / not in (picked by label), between (on the numeric constant) |
| Bool | is true, is false |
| Any nullable column | is null, is not null |

- The browser sends column id, operator and typed values; the server checks the operator against the domain, decodes values by domain and binds them as parameters. Filters on different columns are ANDed.
- Timestamps are entered in the user's time zone; presets such as "last 7 days" are computed on the server with `sys.time.now()`.
- Text matching uses engine-registered functions built on the collation's rules, never SQLite's `LIKE`, and the browser uses the same functions.
- Ranges, equals and `in` use indexes; starts with can when the collation maps a prefix to a range; contains and ends with scan. Totals (COUNT) are shown only when cheap or on request.

**Scope**

A scope is a condition the page definition attaches to a list. The server adds it to every query the list makes (`scope AND user filters`); the browser never sees it. Values are literals or typed session values from `ui.context(...)` (current user, team, today), resolved on every request and type-checked against the column at compile time. Several scopes are ANDed; a condition that is not "column, operator, value" calls an exported module function that returns a typed condition. A record opened from a scoped list is checked against the scope too.

A scope shapes one page; it is not security. Which rows a user may read is a table-level rule the engine applies to every read, whatever the path: page, API route or module call.

**Computed fields**

Values that are not stored are page data. They come in two kinds, and the kind decides whether a paged list can sort and filter on them.

```zig
// Expression: translated to SQL by the backend
list.computed("age_days", ui.expr.daysBetween(.opened_at, ui.context(.now)), .{ .label = "Age (days)" });

// Function: an exported module function called once per batch of rows
list.computed("sla", ui.call(support.display, "slaState", .{}), .{
    .label = "SLA",
    .sort_filter = .{ .after_compute = .{ .cap = 10_000 } },
});
```

| Kind | Defined with | Sort and filter on paged lists |
| --- | --- | --- |
| Expression | `ui.expr`: columns, relations (`rel`, becomes a join), aggregates over child rows (`sum`, `count`, become subqueries); type derived at comptime | Like a stored column: in `ORDER BY` and `WHERE`, same collation, nulls and paging. Without an index it scans |
| Function | `ui.call` to a module function taking a batch of rows and filling a batch of values; may read the database once per batch | Display-only by default. With `.after_compute`, the server computes it for every row left after scope and SQL filters (up to `.cap`), sorts and filters in memory, and pages through the sorted ids it keeps for the session |

Fully loaded lists receive computed values from the server and sort or filter them in the browser; the browser never evaluates expressions or functions. A function value that users filter on often on a large table should become a stored field kept by an `update` hook and marked `is_derived`: then it is indexed like any column. A computed field used by several pages is defined once as a `pub const` and referenced from each.

## How-tos

The example repository (support tickets, an escalation job and a loyalty extension) puts each kind of definition in its own folder, documented in the code. Excerpts below; API names are proposals.

```
dictionary.zig            entry point: pub fn define(c: *dict.Builder)
catalog/      root.zig, support.zig     typed domains and tables
pages/        support_ticket.zig        page layouts (builder)
routes/       support.zig               HTTP routes (builder)
labels/       fr.zon                    translations, one file per language
modules/      support/, escalation/     table hooks and exported functions
extensions/   loyalty/                  installed at runtime, owned by the runtime
generated/    extensions.zig            pulled: runtime-owned columns
build.zig, build.zig.zon
```

### 1. Define domains and a table

The Zig struct gives columns and types; options give indexes, domains, labels and docs. Modules use the type directly, with no generated snapshot.

```zig
// catalog/support.zig (excerpt)
pub const TicketStatus = enum(i64) { open = 5, waiting = 10, closed = 15 };

pub const ticket_status = dict.domain(TicketStatus, .{
    .name = "ticket_status",
    .label = "Status",
    .values = .{
        .open = .{ .label = "Open" },
        .waiting = .{ .label = "Waiting for customer" },
        .closed = .{ .label = "Closed" },
    },
});

pub const SupportTicket = dict.Table("support_ticket", struct {
    id: i64,
    title: []const u8,
    status: TicketStatus,
    assigned_team: i64,
    opened_at: i64,
    closed_at: ?i64,
    lock_version: i64,
}, .{
    .label = "Support ticket",
    .indexes = .{
        .{ .columns = .{.id} }, // the first index is the primary index
        .{ .columns = .{ .status, .opened_at } }, // serves the list's default order
    },
    .columns = .{
        .title = .{ .domain = short_text, .label = "Title" },
        .status = .{ .domain = ticket_status, .label = "Status" },
        .closed_at = .{ .domain = timestamp, .label = "Closed" },
    },
    .extension_prefix = "x_", // runtime-owned columns must use it
});
```

### 2. Register the definitions

```zig
// dictionary.zig
pub fn define(c: *dict.Builder) void {
    c.addAll(catalog.support);
    c.addPage("support_ticket", @import("pages/support_ticket.zig").layout);
    c.addRoutes(@import("routes/support.zig").routes);
    c.addTranslations(.fr, @embedFile("labels/fr.zon"));
}
```

A runner calls `define` at build time and writes the recorded definitions into the package. Objects are named (`support_ticket.title`); the application dictionary assigns stable ids on first deploy, and renames are declared with `.renamed_from`.

### 3. Write a module

```zig
// modules/support/ticket.zig (excerpt)
pub const dal = orm.Dal(T, struct {
    pub const fields = .{
        .title = .{ .make_valid = trimTitle, .is_valid = titleValid, .is_readonly = frozenWhenClosed },
        .closed_at = .{ .update = .{ .f = closedAt, .deps = .{.status} }, .is_derived = always },
    };

    /// A ticket stored as closed is frozen. Reads old(), so it needs no .deps.
    fn frozenWhenClosed(ctx: *orm.Ctx(T), mode: orm.Mode) bool {
        return mode == .update and ctx.old().?.status == .closed;
    }

    fn closedAt(ctx: *orm.Ctx(T), mode: orm.Mode) ?i64 {
        _ = mode;
        const t = ctx.transition(.status) orelse return ctx.row().closed_at;
        return if (t.to == .closed) sys.time.now() else null;
    }

    pub fn defaults(ctx: *orm.Ctx(T)) void {
        ctx.default(.status, .open);
        ctx.default(.opened_at, sys.time.now());
    }

    pub fn is_allowed(ctx: *orm.Ctx(T), op: orm.Op) bool {
        if (op == .delete and ctx.old().?.status != .open) {
            ctx.addError(null, .delete_only_open, .{});
            return false;
        }
        return true;
    }

    pub fn before_save(ctx: *orm.Ctx(T), mode: orm.Mode) !void {
        // On insert: query sys.db for an open ticket with the same title and team;
        // if found, ctx.addError(.title, .duplicate_open_ticket, ...) and return error.Invalid.
    }
});

/// Close a ticket. Allowed from open or waiting.
pub fn close(id: i64) !void {
    var cs = try sys.db.change(T, id);
    cs.put(.status, .closed);
    try sys.db.update(&cs);
}
```

`root.zig` exports the namespaces and registers `open_module`: `orm.exportModule("support", .{ .open_module = params.load, .dals = .{ticket.dal}, .exports = .{ .ticket = ticket, .display = display } })`. `params.load` reads the SLA hours from settings once per instance; it lives in a file that is not exported, since every `pub fn` of an exported namespace is part of the interface.

### 4. Call another module

```zig
// modules/escalation/root.zig (excerpt)
const support = @import("support");
for (stale) |row| try support.ticket.close(row.id);
```

In the wasm build the import is support's generated interface; the body runs in the deployed `support.wasm`. A cross-module call can also fail with `error.ServiceUnavailable` or `error.ServiceFailed`.

### 5. Define a page and routes

```zig
// pages/support_ticket.zig (excerpt)
pub fn layout(p: *ui.Page) void {
    p.use(support);

    const list = p.list(s.SupportTicket);
    list.columns(&.{ .title, .status, .priority, .opened_at });
    list.computed("age_days", ui.expr.daysBetween(.opened_at, ui.context(.now)), .{ .label = "Age (days)" });
    list.computed("sla", ui.call(support.display, "slaState", .{}), .{
        .label = "SLA",
        .sort_filter = .{ .after_compute = .{ .cap = 10_000 } },
    });
    list.defaultOrder(&.{ .{ .status, .asc }, .{ .opened_at, .desc } });
    list.defaultFilter(.status, .in, .{ .open, .waiting });
    list.scope(.assigned_team, .eq, ui.context(.user_team));

    const main = p.view("main", s.SupportTicket, .{ .save = .on_switch });
    main.field(.title, .{});
    main.field(.status, .{ .readonly = true }); // a page can only be stricter than the table
    main.field(.closed_at, .{ .visible = main.when(.status, .eq, .closed) });
    main.extras(.{ .label = "Custom fields" });
    p.action("close", .{
        .label = "Close ticket",
        .call = ui.call(support.ticket, "close", .{main.value(.id)}),
        .enabled_when = main.when(.status, .in, .{ .open, .waiting }),
    });
}

// routes/support.zig (excerpt)
r.post("/tickets/{id}/close", .{ .call = ui.call(support.ticket, "close", .{r.param(i64, "id")}) });
```

Field names and call arguments are checked at compile time. Arguments bind by position, because `@typeInfo` gives parameter types but not names.

### 6. Translate

```zig
// labels/fr.zon (excerpt)
.{
    .support_ticket = "Ticket de support",
    .@"support_ticket.title" = "Titre",
    .@"ticket_status.waiting" = "En attente du client",
    .@"page.support_ticket.action.close" = "Clôturer le ticket",
}
```

Missing labels fall back to the default language. A corrected translation recompiles only that object's French label file.

### 7. Extend at runtime

An extension uses the same builder, but is installed on a running server and owned by the runtime.

```zig
// extensions/loyalty/root.zig (excerpt)
const columns = .{
    .{ .name = "x_loyalty_rate", .storage = .real, .nullable = true, .label = "Loyalty discount" },
};

pub fn define(c: *dict.Builder) void {
    c.extend(s.SupportTicket, columns);
}

pub const hooks = orm.Extension(s.SupportTicket, columns, struct {
    pub const fields = .{ .x_loyalty_rate = .{ .is_valid = rateInRange } };

    fn rateInRange(ctx: *orm.ExtCtx(s.SupportTicket, columns), mode: orm.Mode) !void { ... }

    pub fn defaults(ctx: *orm.ExtCtx(s.SupportTicket, columns)) void {
        ctx.default(.x_loyalty_rate, 0);
    }
});
```

Code reads the new column without a rebuild through `row.extras.get(f64, "x_loyalty_rate")`, or typed after `zig build pull` through `generated.extensions.support_ticket`. The page's `extras` slot shows it on the next session.

### 8. Build, deploy and activate

1. `zig build test` runs every module's tests natively, against an in-memory database.
2. `zig build package` runs the dictionary runner and collects the definitions and the modules' `.wasm` files.
3. `app deploy zig-out/package --dry-run` stores the definitions in the application dictionary and shows the activation plan.
4. `app deploy zig-out/package` does the same and activates: new object files, DDL, root switch, schema verification.
5. `app extension install zig-out/bin/loyalty.wasm` runs the extension's `define` and activates.
6. `zig build pull` refreshes `generated/` with runtime-owned objects, when code wants them typed.

## Implementation plan

Nine phases, each usable on its own before the next starts. The first end-to-end milestone is the sales order scenario at the end of phase 7.

### Phase 0: foundations

- [ ] Confirm the Zig 0.17 type-info layout (`field_names` / `field_types`), `@FieldType`, and comptime slices that contain a `type` field
- [ ] SQLite binding through the build system: open, prepare, step, bind, column, finalize
- [ ] Define `SQLITE_TRANSIENT` by hand; map constraint result codes to typed errors
- [ ] `Storage` enum and the 16-byte `Slot` layout shared by host and guest

### Phase 1: application dictionary

- [ ] `installer.sql`: `sys_meta`, `sys_def_object`, `sys_def_label`, `sys_def_dep`, `sys_def_module`
- [ ] `sys.zig`: hand-written row types; refuse to open a database with another installer version
- [ ] Native `dict.Builder` over the application dictionary, shared by deploy, the admin UI and extensions
- [ ] Stable ids assigned by qualified name; declared renames; ownership rules (code package or runtime, extension prefix)

### Phase 2: dictionary compiler and backend

- [ ] Object file format: root and one file per object, headers, string tables, id indexes; `dict dump` to ZON
- [ ] Content-addressed object store: temp write, fsync, rename; lazy loading cached by hash; small files read, large ones mapped
- [ ] Incremental compile: changed objects, interface hashes, reverse dependencies, early cutoff
- [ ] Validation: references, ownership, prefixes, renames, primary index unique and non-null, enum constant remaps and removals, deployed module expectations
- [ ] Backend interface; SQLite backend: types, DDL plan including table rebuild and index builds, dialect, error mapping
- [ ] Platform collation: one comparison and matching algorithm, registered in SQLite; collation version in the root; rebuild of text indexes when it changes
- [ ] Activation transaction: objects, DDL, root switch, catalog version; dry-run plan marking destructive steps, rows to copy and index builds
- [ ] Schema verification including indexes: introspect, normalize, hash, precise diff; at start, after activation, on `schema_version` change
- [ ] Retention of roots n and n-1, garbage collection, expiry of sessions on older roots, rollback to n-1 when non-destructive

### Phase 3: dynamic engine

- [ ] Load runtime dictionary roots; table descriptors from table objects, cached by hash
- [ ] SQL through the backend; bind and decode with storage checks
- [ ] `extras`: runtime-owned columns carried on rows and preserved on every save
- [ ] List queries: scope AND user filters, sort with primary-index tie-breaker, cursor paging; operators checked per domain; matching functions built on the collation
- [ ] Computed fields: `ui.expr` translated to SQL (joins, subqueries); function fields called per batch; `after_compute` with cap and per-session sorted id snapshots
- [ ] Row access rules on tables, applied to every read
- [ ] Prepared statement cache per root; per-request query cache for hooks
- [ ] Write pipeline in the fixed order: stored row and stale check, defaults, field steps, required and read-only checks, `is_allowed`, save hooks, commit, `after_commit`; delete pipeline
- [ ] Read-only connection and one read transaction per request for editing-time hooks
- [ ] Declared expression queries for modules: joins through relations, grouping and aggregates, compiled at build time; row access rules applied

### Phase 4: guest SDK (`orm_guest`)

- [ ] `dict` package: `Table`, `domain` (enum values with constants and labels), `Repeat`, `Blob`, indexes, column plan, `storageOf`, extension prefix, `messages`; manifest JSON
- [ ] `decode` / `encode` between `Slot` arrays and typed rows, with `extras`
- [ ] `Ctx(T)`: `row()`, `old()`, `changed()`, `transition()`, `put()`, `default()`, `addError()`; changesets with a changed mask
- [ ] `Dal(Table, Logic)`: field hooks (`make_valid`, `is_valid`, `update`, `is_derived`, `is_readonly`, `is_required`) with `mode` and `.deps`; table hooks (`defaults`, `is_allowed`, `before_save`, `after_save`, `before_destroy`, `after_destroy`, `after_commit`); dependency graph and `update` cycle check at comptime
- [ ] Error list: field or row, code, message arguments, host-recorded context and call chain
- [ ] `Extension` and `ExtCtx`: comptime-declared columns, hooks that write only those columns; `exportExtension` with `define`
- [ ] `exportModule`: `open_module` (once per instance), DALs, every `pub fn` of the listed namespaces with any signature; marshal values, slices, structs and optionals; reject generic and pointer parameters with a clear compile error
- [ ] Signature hash per export, written to the manifest
- [ ] `system` package: `time`, `user`, `db`, `seq`, `settings`, `i18n`, `log`, `outbox`, `mem` over host imports
- [ ] Panic handler and `std.log` routed to `system`
- [ ] Native backend for `system` (in-process host on in-memory SQLite) and `sys.testing.Env`

### Phase 5: dictionary runner, interfaces and pull

- [ ] Dictionary runner: compile `dictionary.zig` natively, call `define`, write the definitions into the package
- [ ] `ui` builders: `Page` (views, fields, extras slot, actions) and `Routes`; `ui.call` checks the function and its argument types
- [ ] Translations from `labels/<lang>.zon`; missing-label report per language
- [ ] Interface generator: from a module's source (`std.zig.Ast`), emit `pub fn` signatures, the types they use and doc comments, with host-call bodies; output depends only on signatures so callers stay cached
- [ ] Same generator from deployed manifests, for modules in other repositories
- [ ] `pull`: `generated/` for runtime-owned tables and extension columns (`dict.Extend`)
- [ ] Deterministic output; DDL dump through the backend for tests

### Phase 6: WASM host

- [ ] Embed wasmtime through its C API behind a small runtime interface
- [ ] Content-addressed module store: temp write, fsync, rename; hash check on load
- [ ] Compile cache keyed by sha256, runtime version and CPU features
- [ ] Load step: ABI check, manifest parse, column map, pre-instantiation
- [ ] Host imports checked per phase; handles with generation counters
- [ ] Limits: memory cap, fuel or epoch budget per call
- [ ] Trap handling, fault counter, fail-closed disable of a module
- [ ] Signature check on load: Ed25519 signature of the module's sha256 against the trusted keys (one constant key for now); unsigned or unknown-key modules refused
- [ ] Compile at activation: modules of the new root compiled and pre-linked on the activating server before the transaction; other servers warm up when they see a new root; compiling on first use stays as the fallback (deleted cache, new server, runtime upgrade)
- [ ] After a wasmtime upgrade, recompile the active and previous roots' modules before accepting sessions

### Phase 7: sessions and services

- [ ] Session manager: open, pin catalog version, drift check (exact, remapped, refused), idle timeout, expiry on relevant catalog change
- [ ] Resolve module imports by name and signature hash at session open; instantiate providers on first call; re-entrancy guard; `ServiceUnavailable` and `ServiceFailed` errors
- [ ] Route every table write to the owning module's hooks
- [ ] One write transaction per request (`BEGIN IMMEDIATE`); after-commit queue backed by an outbox table
- [ ] Context-switch saves for main view and satellites; a failed save blocks the switch
- [ ] Milestone: sales order list, new order with defaults, three lines, approve with inventory and customer updates

### Phase 8: frontend

- [ ] WebSocket protocol: open, change, focus, action, page (with order and filters), expired
- [ ] Generic renderer: views from the runtime dictionary, widgets by domain, repeat rows, extras slots, page visibility conditions, computed columns
- [ ] Field states from hooks: read-only (`is_derived`, `is_readonly`), required, re-evaluated after each change; buttons enabled from `is_allowed` with its reason
- [ ] Error list rendering: field errors at their inputs, row errors at the top, call chain on demand
- [ ] Sortable and filterable columns: controls per domain, server-side for paged lists, in the browser for fully loaded ones
- [ ] The platform collation and matching functions implemented in JavaScript, identical to the backend's; NULL as the smallest value
- [ ] Domain checks in the browser; focus waits for the server's saved or blocked answer
- [ ] Keep unsent edits of the current context; offer replay after expiry
- [ ] Page visibility: declarative `when` conditions and `ui.call` functions returning `bool`, evaluated by the server per row and sent with field states

### Phase 9: deployment and diagnostics

- [ ] Package (definitions and modules); `app deploy` stores definitions in the application dictionary and activates, with `--dry-run`; `app extension install`
- [ ] Garbage collection of module files no root or session references
- [ ] Split debug info by sha256; symbolicated trap reports with session, module, phase, table and key
- [ ] Per-request pipeline trace, switchable per session
- [ ] Record and replay of hook inputs; per-module metrics
- [ ] `package` and extension builds sign each `.wasm` with the platform key; the key is kept outside the repository

## Open questions and risks

**Open questions**

- [ ] Exact columns of `sys_column` and `sys_relation`: everything in `pull`, validation and the DDL plan derives from them.
- [ ] Manifest format: JSON now; a binary format only if load time matters.

**Risks**

| Risk | Effect | Mitigation |
| --- | --- | --- |
| SQLite has a single writer | Long approve chains block every other save | Per-hook time budgets; slow work in `after_commit` |
| `ALTER TABLE` cannot change types or nullability | The SQLite backend needs the full rebuild procedure | Build and test the rebuild early, in phase 2 |
| Zig 0.17 reflection and wasm APIs differ from these notes | Comptime code needs rework | Phase 0 confirms them before anything depends on them |
| Every pulled column is a dependency | Dropping an unused column refuses sessions | Optional per-table column subsets in `pull` |
| Instance state persists across requests | Service caches go stale | Clear caches per transaction or tie them to a data version |
| One round trip per committed field | Noticeable lag on slow networks | Send on blur; domain checks in the browser |
| Undeclared rename | A renamed column looks like a drop and an add, and its data is lost | Renames declared with .renamed\_from; an unannotated drop is refused without --allow-drop |
| Code and runtime name collisions | A release adds a column an admin already created | Extension prefix enforced on every runtime-owned column |
| Many small object files | Filesystem overhead and slow startup | Hash-prefix directories, lazy loading, small files read instead of mapped |
