# Annotations

Annotations provide documentation, governance metadata and ISO‑style lifecycle markers.

## AnnotationProperties.tsv
Defines properties used for annotation.

## Annotations.tsv
Defines the target entity and annotation value.

## Diagram
```mermaid
graph LR
  AP[AnnotationProperties TSV] --> P[AnnotationProperty]
  AN[Annotations TSV] --> AX[Annotation Assertions]
  AX --> T[Targets]
```
