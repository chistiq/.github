<div align="center">

# Chistiq

## Intelligence infrastructure company behind RapidKit and Workspai

We build developer tools for software architecture, AI coding agents, multi-project
workspaces, and Python application engineering. Our products help developers,
engineering teams, CI systems, IDEs, and AI agents work from clear, inspectable
software context.

[Chistiq](https://chistiq.com) · [RapidKit](https://www.getrapidkit.com) · [Workspai](https://www.workspai.com) · [Workspace Intelligence guides](https://www.workspai.dev)

[![Workspai on npm](https://img.shields.io/npm/v/workspai?style=flat-square&label=Workspai%20CLI&color=cb3837)](https://www.npmjs.com/package/workspai)
[![Workspai for VS Code](https://img.shields.io/visual-studio-marketplace/v/rapidkit.rapidkit-vscode?style=flat-square&label=VS%20Code&color=007acc)](https://marketplace.visualstudio.com/items?itemName=rapidkit.rapidkit-vscode)
[![RapidKit Core on PyPI](https://img.shields.io/pypi/v/rapidkit-core?style=flat-square&label=RapidKit%20Core&color=3776ab)](https://pypi.org/project/rapidkit-core/)

</div>

---

## What We Build

Chistiq builds open-source software and infrastructure for developers. Its
current products include:

- **Workspai** provides Workspace Intelligence: a shared, evidence-aware view
  of software projects, their relationships, changes, and engineering checks.
- **RapidKit Core** provides Python project generators and reusable application
  modules for supported kits.
- **Workspai for VS Code** brings workspace reports, diagnostics, and supported
  workflows into the editor.

Our focus is practical developer tooling: codebase understanding, software
architecture context, change impact, project health, and reliable handoffs
between people and AI coding tools.

## Workspace Intelligence for Software Teams

A software workspace can contain several repositories, different languages
and runtimes, shared dependencies, policies, documentation, and release checks.
Workspai connects observed information into a canonical Workspace Model and
builds a revision-bound Knowledge Graph from that model. Task routes, reports,
agent instructions, and checks are scoped outputs derived from available
evidence.

The model is the source of truth; the graph is a useful, derived view. Missing
evidence is reported as missing or unproven rather than treated as proof that
something does not exist.

## Workspai Products

| Product | What it does |
| --- | --- |
| [Workspai CLI](https://github.com/chistiq/workspai) | Adopt or create projects, inspect workspace structure, prepare task context, explore graph evidence, and run scoped diagnostics |
| [Workspai for VS Code](https://marketplace.visualstudio.com/items?itemName=rapidkit.rapidkit-vscode) | Explore workspace status, reports, diagnostics, and supported AI workflows in VS Code |
| [Workspai documentation](https://www.workspai.dev) | Learn the architecture, commands, agent entry paths, and workspace workflows |
| [RapidKit Core](https://github.com/chistiq/rapidkit-core) | Generate supported Python applications and add reusable modules |

## Try Workspai on an Existing Project

Workspai can connect to an existing project without moving or copying its source.
From the project directory:

    npx workspai adopt .

To prepare a task route for a coding agent, provide the request through a file
or the host's structured input channel:

    printf '%s\n' 'Describe the task here.' > request.txt
    npx workspai agent context --project . --for-agent generic --task-stdin --view route < request.txt

To refresh workspace intelligence and inspect the machine-readable result:

    npx workspai workspace intelligence run --for-agent generic --strict --json

A workspace may contain multiple projects. Resolve the intended project before
requesting project-scoped context, and use workspace-level commands only when
the task spans workspace members.

## Accurate Agent Integrations

Workspai generates inspectable project and workspace guidance for supported
agent hosts. The host must discover and load its instructions. Optional native
hooks can gate entry into supported host tools when installed and activated;
they do not prove that a model read or followed the route, and they are not an
operating-system security boundary. Workspai reports host activation as
unobserved unless the host provides evidence.

## Open Source

We build in the open around a few principles:

- One canonical model, with derived views tied to their evidence and revision.
- Explicit project and workspace scope.
- Useful context without hiding evidence gaps.
- Host-specific integrations with clear limits.
- Software that people and AI tools can inspect together.

[Explore Chistiq on GitHub](https://github.com/chistiq)
