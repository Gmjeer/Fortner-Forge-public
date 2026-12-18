# Fortner Forge

**Build. Understand. Learn. Evolve.**

Fortner Forge is an experimental, local-first software development environment. Its long-term goal is to help developers understand software relationships, investigate problems, construct changes, and verify results before applying them.

**Status:** Alpha research and development. This is a public information repository, **not** a source-code release or a download of the working Forge application.

## What we're building

- **Relational code intelligence (FRCE):** Analyze how functions, definitions, modules, scene objects, and dependencies connect. Static findings are hypotheses, not proofs of runtime behavior.
- **Godot-first development:** Prioritize Godot and other open-source tools for scene exploration, GDScript analysis, isolated previews, and eventually reviewed changes.
- **Local-first AI:** Support locally run models without requiring paid cloud services.
- **Verification before application:** Preserve explicit developer approval, regression tests, independent acceptance checks, and recovery paths.
- **Practical development:** Evaluate Forge using real project tasks rather than demonstrations alone.

## Current development status

Forge has experimental Python analysis and supervised candidate workflows. The Godot integration has been tested on **disposable Godot 4.8 projects** for read-only scene observations, GDScript symbols, saved scene-to-script relationships, and isolated preview generation.

These findings do **not** establish full gameplay correctness, general automated programming reliability, or a production-ready release. Live editing, broader Godot validation, and public release packaging remain in development.

## Open-source philosophy

We prioritize open-source engines, local tools, and proven reusable components when they fit the task. Godot is the **primary game-engine target**. We respect the original licenses of all third-party components.

The public availability of this website and its Markdown/HTML does not mean that the private Fortner Forge source code, FRCE algorithms, or other related projects have been open-sourced.

## Project information

- [Project website (once GitHub Pages is enabled)](https://gmjeer.github.io/Fortner-Forge-public/)
- [Development roadmap](ROADMAP.md)
- [Project rights and licensing](LEGAL.md)

## Get involved

Watch this repository for verified milestones, documentation, and future testing opportunities. The software source and development releases are not available through this repository yet.

**Can't Stop the Signal.**

## Owner-approved distribution policy

Fortner Forge is intended to be proprietary freeware: free for personal, educational and commercial use, without mandatory subscriptions or royalties on original user-created products. Users may sell their own creations and develop compatible external modules. Resale, unauthorized redistribution, rebranding and modification of proprietary Forge components are prohibited under the planned end-user license, subject to applicable law and third-party license rights. Original source and unpublished research remain private. No public binary release is authorized by this policy alone.

Release gates: compile proprietary components; inspect packages for source, secrets and private data; audit exact dependency licenses and redistribution obligations; review patent-sensitive disclosures before publication; test clean Ubuntu x86-64 and Nobara installations; verify rollback and update integrity; sign releases and publish checksums; obtain owner approval and legal review of the final EULA. No mandatory online activation or intrusive DRM is planned. Compilation does not eliminate reverse engineering.
