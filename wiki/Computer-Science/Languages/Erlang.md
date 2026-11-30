---
tags:
  - lang
  - erlang
  - functional-programming
  - learning
fork_remote: txt
fork_repo: https://github.com/jaysen/txt
fork_path: wiki/Computer-Science/Languages/Erlang.md
fork_branch: master
fork_commit: 57010186aa2eadbb4b5c6b29af6f2218ac013018
fork_blob: 97c04053d4d870e4e528916f6f0d17581943bed6
fork_date: 2026-11-30T19:58:51+02:00
---
- [Open Telecom Platform](Open%20Telecom%20Platform)
- [Erlang gen_server](Erlang%20gen_server)
- see also
	- [Functional Programming](Functional%20Programming)
	- [Elixir](Elixir.md)
	- [Elixir vs Erlang](Elixir%20vs%20Erlang.md)


## setup on Fedora
1. **Install** with `sudo dnf install erlang rebar3`. Fedora's packages are fairly current. If you want a specific newer version later, use **mise** or **asdf** instead.
2. **Check** that it works: run `erl` to open the Erlang shell, and quit with `q().`
3. **Create a project** with `rebar3 new app follower`. That gives you an OTP application skeleton with a supervisor already in place.
4. **Run it** with `rebar3 shell` inside the project folder. It compiles everything and drops you into a shell with your app loaded.
5. **Editor:** in VS Code, install the **Erlang LS** extension for completion, go-to-definition and inline errors.

