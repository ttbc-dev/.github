![An autumn mountain landscape with two shaggy inhabitants and their handmade objects.](https://raw.githubusercontent.com/ttbc-dev/.github/main/assets/hero.png)

# Tokyo Tiny Builders Club

A small club building tools for building software.

Our current focus is autonomous software development and the infrastructure around coding agents, for individual developers and small teams.

We build these tools to help small teams keep their codebases understandable and maintainable as coding agents take on more development work.

## Projects

### [taisan](https://github.com/ttbc-dev/taisan)

A self-hosted orchestration loop for coding agents. You choose the work and define its intent and constraints; taisan coordinates implementation, pull requests, review, and bounded fix cycles, while keeping progress inspectable and making the need for human intervention explicit.

Workers and work-selection strategies connect through replaceable adapters, so the orchestration can evolve independently of any particular coding agent.

[Repository](https://github.com/ttbc-dev/taisan) · [v0.3.0 release](https://github.com/ttbc-dev/taisan/releases/tag/v0.3.0) · [Installation guide](https://github.com/ttbc-dev/taisan/blob/main/docs/v0.3-installation.md)

### [rui](https://github.com/ttbc-dev/rui)

An experience graph for software factories. rui turns execution history — findings, the repair attempts that answered them, and the verifications that checked each attempt — into reusable, evidence-backed knowledge.

It ingests execution evidence read-only from producers like taisan into an embedded graph, connecting requirements, findings, repair attempts, and verification results without interfering with the factory itself. Every answer can be traced back to its recorded evidence.

[Repository](https://github.com/ttbc-dev/rui) · [Documentation](https://github.com/ttbc-dev/rui#readme)

## About the club

Tokyo Tiny Builders Club was started by [@shimpeiws](https://github.com/shimpeiws).

Contributions, ideas, and fellow builders are always welcome.
