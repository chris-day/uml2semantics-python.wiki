# Annotations

Detailed documentation of annotation property creation and assertion rules.

## AnnotationProperties.tsv
Defines annotation IRI vocabulary.

## Annotations.tsv
Applies annotations to ontology elements.

```mermaid
graph LR
  AP[AnnotationProperties] --> P[Property]
  AN[Annotations] --> AX[Assertions]
```