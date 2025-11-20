# Datatypes and Facets

`uml2semantics` allows you to declare **named datatypes** and apply **XSD facets** both in `Datatypes.tsv` and on individual attributes in `Attributes.tsv`.

Supported facets:

- `MinInclusive`, `MaxInclusive`  
- `MinExclusive`, `MaxExclusive`  
- `MinLength`, `MaxLength`  
- `TotalDigits`, `FractionDigits`  
- `Pattern`

These are mapped to `owl:DatatypeRestriction` over a base XSD datatype.

---

## Named Datatypes via Datatypes.tsv

Example row:

```text
Curie	Name	BaseDatatype	Definition	Pattern	MinLength	MaxLength
iso:LEI20Datatype	LEI20	xsd:string	Legal Entity Identifier (20 characters, ISO 17442)	^[A-Z0-9]{20}$	20	20
```

Conceptually generates:

```turtle
iso:LEI20 a rdfs:Datatype ;
  rdfs:label "LEI20" ;
  rdfs:comment "Legal Entity Identifier (20 characters, ISO 17442)"@en ;
  owl:equivalentClass [
    a owl:DatatypeRestriction ;
    owl:onDatatype xsd:string ;
    owl:withRestrictions (
      [ xsd:pattern "^[A-Z0-9]{20}$" ]
      [ xsd:minLength "20"^^xsd:integer ]
      [ xsd:maxLength "20"^^xsd:integer ]
    )
  ] .
```

---

## Inline Facets on Attributes

The same facet columns may be specified on `Attributes.tsv` rows when the `ClassEnumOrPrimitiveType` is an XSD datatype (`xsd:*`).  
In that case, `uml2semantics` automatically constructs an `owl:DatatypeRestriction` and uses it as the property range.

This allows you to express, for example, an `AccountOwnerTransactionIdentification` with:

- fixed length 16  
- specific pattern constraint  
- or both, using the facet columns.

---

## Mermaid Overview

```mermaid
graph LR
  D[Datatypes.tsv] --> R[owl:DatatypeRestriction]
  R --> N[Named Datatype]
  A[Attributes.tsv] --> R2[Inline DatatypeRestriction]
```

This pattern keeps constraints visible in TSV while remaining OWL 2 DL compliant.
