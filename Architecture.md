# Architecture

This page describes how TSV inputs are mapped to OWL constructs and shows a Mermaid view of the main components.

---

## High-Level Components

- TSV readers (tsv.py).  
- Core converter (converter.py).  
- CLI front-end (cli.py, __main__.py).  
- Example TSVs and golden ontology (examples/).  
- Docs and wiki pages (docs/).  

---

## Mermaid Diagram

```mermaid
graph TD
  subgraph TSV_Inputs
    C[Classes.tsv]
    A[Attributes.tsv]
    D[Datatypes.tsv]
    E[Enumerations.tsv]
    NV[EnumerationNamedValues.tsv]
    AP[AnnotationProperties.tsv]
    AN[Annotations.tsv]
  end

  CLI[uml2semantics CLI] --> G[OWL 2 Graph]
  C --> CLI
  A --> CLI
  D --> CLI
  E --> CLI
  NV --> CLI
  AP --> CLI
  AN --> CLI

  G --> O[Ontology File (TTL/OWL/JSON-LD)]
```
