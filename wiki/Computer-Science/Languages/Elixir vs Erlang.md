---
aliases:
  - Erlang vs Elixir
  - Differences between Elixir and Erlang
tags:
  - lang
  - compsci
  - elixir
  - erlang
  - functional-programming
fork_remote: txt
fork_repo: https://github.com/jaysen/txt
fork_path: wiki/Computer-Science/Languages/Elixir vs Erlang.md
fork_branch: master
fork_commit: 57010186aa2eadbb4b5c6b29af6f2218ac013018
fork_blob: 9f5033354cfacb1e233ac7e014f1dcf1d97020a2
fork_date: 2026-11-30T19:58:51+02:00
---

[Elixir](Elixir.md) and [Erlang](Erlang.md) run on the exact same virtual machine (BEAM) and share identical concurrency, fault-tolerance, and performance characteristics, differing primarily in syntax, developer tooling, [metaprogramming](metaprogramming), and ecosystem focus. 

Erlang pioneered telecom-grade distributed systems in 1986

Elixir was created in 2012 to provide a modern developer experience and cleaner syntax on top of Erlang's rock-solid runtime.

## Key Differences at a Glance

|Feature|Erlang|Elixir|
|---|---|---|
|**Release Year**|1986 (Ericsson)|2012 (José Valim)|
|**Syntax Style**|Prolog-inspired (punctuation-heavy: `.`, `,`, `;`, uppercase variables)|Ruby-inspired (clean `do...end` blocks, lowercase variables, `\|>` pipe operator)|
|**Metaprogramming**|Limited (parse transforms are complex and discouraged)|First-class, hygienic **macros** using Abstract Syntax Trees (AST)|
|**Tooling**|Historically fragmented (now centered on `rebar3`)|Unified out-of-the-box (`mix`, `iex`, `ExUnit`, built-in formatter)|
|**Strings & Unicode**|Lists of integers by default (`"hi"` = `[104, 105]`); binaries require `<<"hi">>`|UTF-8 binaries by default (`"hi"`), with full built-in Unicode support|
|**Polymorphism**|Behaviours and manual pattern matching|**Protocols** (extensible polymorphism for any data type) + Behaviours|
|**Type System**|Dynamic + Dialyzer (success typing)|Dynamic + **Built-in gradual set-theoretic typing** + Dialyzer|
|**Primary Ecosystem**|Telecoms, distributed databases (RabbitMQ, CouchDB, Riak), messaging|Modern web apps (**Phoenix / LiveView**), IoT (**Nerves**), ML/data (**Nx / Livebook**)|

---

## Core Technical & Ergonomic Distinctions

- **Syntax and Readability:** Erlang ends every expression with a period (`.`), separates clauses with semicolons (`;`), and capitalizes variable names (`UserId`). Elixir uses familiar modern syntax, lowercase variables (`user_id`), and the **pipe operator (`|>`)**, which chains data transformations cleanly from top to bottom instead of nesting function calls.
- **Metaprogramming & Extensibility:** Elixir allows developers to inspect and generate code at compile time via macros. Much of Elixir itself is written in Elixir macros, enabling expressive domain-specific languages (DSLs) like Phoenix routes and Ecto database queries.
- **String Handling:** Erlang predates UTF-8, so double-quoted strings are linked lists of character codes—which uses significant memory and complicates Unicode. Elixir treats double-quoted strings as UTF-8 encoded binaries natively.
- **Variable Rebinding:** Both languages have immutable data, meaning values in memory never change. However, Elixir allows you to rebind a variable name to a new value (`x = 1`, then `x = 2`), whereas Erlang strictly forbids reassigning a bound variable (`X = 1`, `X = 2` throws a badmatch error).
- **Zero-Cost Interoperability:** You can call any Erlang module directly from Elixir with zero performance overhead (e.g., `:crypto.strong_rand_bytes(16)` or `:ets.new(...)`), and vice versa. Learning one gives you access to the libraries of both.