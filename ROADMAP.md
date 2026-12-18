# Public development roadmap

This is a high-level public roadmap. Completion of a prototype or an isolated test is **not** a production-release claim.

| Area | Demonstrated development | Still needed |
|---|---|---|
| Python code intelligence | Experimental relationship and dependency indexing | General correctness, robust transfer to diverse projects |
| Supervised programming | Candidate generation and test/approval pathways | More live real-project acceptance and reliable rollback |
| Godot integration | Isolated Godot 4.8 scene and GDScript observation; standalone preview generation | Validated owner installation, broader engine coverage |
| Godot scene-to-code mapping | Saved scene node/script links and bounded resource tracing | Inheritance, complete call graphs, runtime behavior |
| Live development | Planning and prototype foundations | Supervised edits, engine-side tests, approval, rollback |
| Accessibility and usability | Desktop command-center prototypes | Real-machine installation and workflow validation |
| Distribution | Public project information | Security/license review, independent packaging and a supported public release |

Our immediate direction is **Godot first, open source first, local operation first**, followed by expanded testing on realistic projects.

No launch date or open-source release of the proprietary core has been announced.

## Owner-approved distribution policy

Fortner Forge is intended to be proprietary freeware: free for personal, educational and commercial use, without mandatory subscriptions or royalties on original user-created products. Users may sell their own creations and develop compatible external modules. Resale, unauthorized redistribution, rebranding and modification of proprietary Forge components are prohibited under the planned end-user license, subject to applicable law and third-party license rights. Original source and unpublished research remain private. No public binary release is authorized by this policy alone.

Release gates: compile proprietary components; inspect packages for source, secrets and private data; audit exact dependency licenses and redistribution obligations; review patent-sensitive disclosures before publication; test clean Ubuntu x86-64 and Nobara installations; verify rollback and update integrity; sign releases and publish checksums; obtain owner approval and legal review of the final EULA. No mandatory online activation or intrusive DRM is planned. Compilation does not eliminate reverse engineering.
