_Architecture_ · [Edit source](https://github.com/EmergentSoftware/emergent-wiki-docs-demo/edit/main/docs/Architecture/Medallion-Layers.md)

The three layers, what each one guarantees, and who owns it.

| Layer | Guarantees | Owner |
|---|---|---|
| [Bronze](Bronze) | Complete, append-only copy of each source | Data engineering |
| [Silver](Silver) | Typed, deduplicated, conformed keys | Data engineering |
| [Gold](Gold) | Business definitions, tested | Analytics |
