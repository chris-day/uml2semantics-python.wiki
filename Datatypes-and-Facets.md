# Datatypes and Facets

Detailed description of datatype construction, restrictions, and facet mapping.

## Supported Facets
Pattern, lengths, numeric constraints, digits.

## Named Datatypes
Produced via Datatypes.tsv.

## Inline Facets
Allowed in Attributes.tsv.

```mermaid
graph LR
  DT[Datatype TSV] --> R[Restrictions]
  R --> ND[Named Datatype]
```