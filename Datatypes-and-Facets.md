# Datatypes and Facets

`uml2semantics` supports named datatypes and inline facet restrictions.

## Supported Facets
- Pattern  
- MinLength / MaxLength  
- MinInclusive / MaxInclusive  
- MinExclusive / MaxExclusive  
- TotalDigits / FractionDigits  

## Named Datatype Example
```
Curie   Name    BaseDatatype    Pattern          MinLength   MaxLength
LEI20   LEI20   xsd:string      ^[A-Z0-9]{20}$   20          20
```

## Inline Facets Example
Attributes referencing XSD types may include facet columns to generate an `owl:DatatypeRestriction`.

## Diagram
```mermaid
graph LR
  D[Datatypes TSV] --> R[Datatype Restrictions]
  R --> N[Named Datatypes]
  A[Attributes TSV] --> R2[Inline Restrictions]
```
