---
bookmark: https://elixir-lang.org/
tags:
  - erlang
  - elixir
  - functional-programming
  - lang
web-links:
  - https://en.wikipedia.org/wiki/Elixir_\(programming_language
fork_remote: txt
fork_repo: https://github.com/jaysen/txt
fork_path: wiki/Computer-Science/Languages/Elixir.md
fork_branch: master
fork_commit: 57010186aa2eadbb4b5c6b29af6f2218ac013018
fork_blob: d403d4277e2166186aaa7048b9b75fb085bfadf5
fork_date: 2026-11-30T19:58:51+02:00
---
**Elixir** is a dynamic, functional, concurrent programming language created in 2012 that runs on the **[Erlang](Erlang.md) virtual machine (BEAM)**. It combines Ruby-inspired syntax with Erlang's battle-tested infrastructure for building scalable, fault-tolerant, and distributed applications.

see see [Functional Programming](Functional%20Programming)

## Core Features & Architecture

- **Massive Concurrency (BEAM VM):** Instead of heavy OS threads, Elixir uses millions of lightweight, isolated processes that communicate via message passing—ideal for real-time systems, chat apps, and high-traffic APIs. 
- **Fault Tolerance ("Let It Crash"):** Processes are organized into supervision trees. If a process fails, its supervisor automatically restarts it in a clean state without taking down the rest of the system. [1](https://elixir-lang.org/)
- **Functional & Immutable:** Data cannot be mutated in place. Code relies on pure functions, pattern matching, and the pipe operator (`|>`) to build readable data transformation pipelines. 
- **Gradual Set-Theoretic Typing:** With the release of [Elixir v1.20](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released/), the language introduced built-in gradual type inference to catch verified bugs and dead code at compile time without requiring manual type annotations. (Automated builds for [Elixir v1.21-latest](https://devtalk.com/t/elixir-v1-21-latest-released/252124) are also actively progressing toward the next milestone.) 
- **First-Class Tooling:** Ships out of the box with **Mix** (build tool, task runner, and dependency manager via Hex), **IEx** (interactive shell), and **ExUnit** (built-in testing framework).

## Quick Syntax Example

Elixir's pipe operator (`|>`) passes the result of each expression as the first argument to the next function:

```erlang
defmodule TextStats do
  def word_counts(text) do
    text
    |> String.downcase()
    |> String.replace(~r/[^\w\s]/, "")
    |> String.split()
    |> Enum.frequencies()
  end
end

TextStats.word_counts("Elixir is fun, Elixir is fast!")
# => %{"elixir" => 2, "fast" => 1, "fun" => 1, "is" => 2}
```

## Popular Ecosystem & Use Cases

- **Web Development:** The [Phoenix Framework](https://www.phoenixframework.org/) and Phoenix LiveView enable developers to build rich, real-time, interactive web apps over WebSockets with server-rendered HTML—often replacing heavy client-side JavaScript frameworks (as explored in [Phoenix LiveView case studies](https://medium.com/elixir-learnings/learnings-using-phoenix-liveview-for-internal-web-applications-38711193ca13)).
- **Embedded Systems & IoT:** **Nerves** lets you build and deploy bulletproof firmware for embedded hardware like Raspberry Pi.
- **Data Pipelines & ML:** **Broadway** handles concurrent multi-stage data ingestion, while **Nx** (Numerical Elixir) and **Livebook** bring tensor math and interactive notebooks to the BEAM.
- **Production Adopters:** Used heavily in messaging, fintech, gaming, and streaming by companies like Discord, WhatsApp (via [Erlang](Erlang.md)/BEAM), PepsiCo, Toyota Connected, and Fly.io



# Reference / Learn
- https://elixir-lang.org/learning.html#courses
- https://elixirschool.com/en
- https://howistart.org/posts/elixir/
- http://elixir-lang.org/getting-started/introduction.html

# Books
- https://joyofelixir.com/toc.html
	- https://elixir-lang.org/learning.html#book