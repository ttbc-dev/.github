![A brush-painted mountain valley with three shaggy creatures: a warm ivory and reddish-brown creature standing on stone steps at left, a golden bird perched on a branch beside a rope swing in the centre, and a silver-white and slate-blue creature with a large bushy tail crossing a stone bridge at right, surrounded by autumn trees, misty mountains, a natural stone arch, waterfalls, and a pond with a log raft.](https://raw.githubusercontent.com/ttbc-dev/.github/main/assets/hero.png)

# Tokyo Tiny Builders Club

A small club building tools for building software.

Our current focus is autonomous software development and the infrastructure around coding agents, for individual developers and small teams.

We build modular, independently useful tools that can work together as infrastructure for software factories, helping small teams keep their codebases understandable and maintainable as coding agents take on more development work.

## Projects

### [taisan](https://github.com/ttbc-dev/taisan)

**Orchestration**

A self-hosted orchestration loop for coding agents. You choose the work and define its intent and constraints; taisan coordinates implementation, pull requests, review, and bounded fix cycles, while keeping progress inspectable and making the need for human intervention explicit.

Workers and work-selection strategies connect through replaceable adapters, so the orchestration can evolve independently of any particular coding agent.

[Repository](https://github.com/ttbc-dev/taisan) · [Latest release](https://github.com/ttbc-dev/taisan/releases/latest) · [Documentation](https://github.com/ttbc-dev/taisan/blob/main/docs/README.md)

### [dan](https://github.com/ttbc-dev/dan)

**Work Selection**

A deterministic, read-only work selection engine for software backlogs. dan evaluates readiness, dependencies, and explicit selection rules to determine eligible work without relying on an LLM or modifying the backlog. Selections are explainable and can be replayed from retained records.

dan is built in Ruby and can be compiled into native executables with Spinel. It can be used independently as a CLI or integrated with taisan through its selector interface.

[Repository](https://github.com/ttbc-dev/dan) · [Latest release](https://github.com/ttbc-dev/dan/releases/latest) · [Documentation](https://github.com/ttbc-dev/dan/blob/main/docs/usage-v0.1.md)

### [rui](https://github.com/ttbc-dev/rui)

**Experience & Knowledge**

An experience graph for software factories. rui turns execution history — findings, the repair attempts that answered them, and the verification results that checked each attempt — into reusable, evidence-backed knowledge.

It ingests execution evidence read-only from producers like taisan into an embedded graph, connecting requirements, findings, repair attempts, and verification results without interfering with the factory itself. Every answer can be traced back to its recorded evidence.

[Repository](https://github.com/ttbc-dev/rui) · [Latest release](https://github.com/ttbc-dev/rui/releases/latest) · [Documentation](https://github.com/ttbc-dev/rui/blob/main/docs/usage.md)

### [ruby-mcp](https://github.com/ttbc-dev/ruby-mcp)

**Protocol Infrastructure**

An MCP library for Ruby, designed with simplicity, explicit behavior, and native compilation compatibility in mind. It provides an explicit foundation for building MCP applications in Ruby, with a small public API, static tool registration, bounded schema validation, and a stdio MCP 2025-11-25 tools surface.

The same Ruby source runs on CRuby and compiles to a native executable with a pinned Spinel compiler where verified, currently macOS arm64 and Linux x86-64. It does not claim compatibility with every MCP feature, every Ruby runtime, or every Spinel version.

[Repository](https://github.com/ttbc-dev/ruby-mcp) · [Latest release](https://github.com/ttbc-dev/ruby-mcp/releases/latest) · [Documentation](https://github.com/ttbc-dev/ruby-mcp/blob/main/docs/api-reference.md)

## About the club

Tokyo Tiny Builders Club was started by [@shimpeiws](https://github.com/shimpeiws).

Contributions, ideas, and fellow builders are always welcome.
