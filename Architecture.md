# Architecture

```mermaid
graph TD
  C[Classes TSV] --> CLI[uml2semantics CLI]
  A[Attributes TSV] --> CLI
  D[Datatypes TSV] --> CLI
  E[Enumerations TSV] --> CLI
  AN[Annotations TSV] --> CLI
  CLI --> OWL[OWL Ontology Output]
```
