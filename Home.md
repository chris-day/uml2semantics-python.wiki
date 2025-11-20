# Home

Comprehensive overview of uml2semantics, its goals, architecture, workflows, and modelling philosophy.

## Purpose
This project transforms UML-style TSV inputs into OWL 2 ontologies with deterministic structure.

## Contents
- Getting Started
- TSV Specification
- Choice Patterns
- Datatypes and Facets
- Enumerations
- Annotations
- CLI Usage
- Architecture
- Examples
- Golden Tests

```mermaid
graph TD
  A[TSV Inputs] --> B[uml2semantics CLI]
  B --> C[OWL Ontology]
  B --> D[Reasoner Tools]
```