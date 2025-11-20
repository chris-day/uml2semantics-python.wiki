# Architecture

System internals, modular design, translation pipeline.

```mermaid
graph TD
  C[Classes] --> CLI[CLI]
  A[Attributes] --> CLI
  D[Datatypes] --> CLI
  E[Enumerations] --> CLI
  CLI --> O[Ontology]
```