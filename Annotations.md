# Annotations

`uml2semantics` can generate OWL annotations from TSV inputs.  
This supports documentation, governance and ISO 20022 alignment.

---

## AnnotationProperties.tsv

Defines reusable annotation properties.

| Column       | Description                                |
|--------------|--------------------------------------------|
| `Curie`      | CURIE for the annotation property.         |
| `Name`       | Friendly label.                            |
| `Definition` | Description of the annotation property.    |

Example:

```text
Curie	Name	Definition
rdfs:comment	comment	Human-readable description
iso:status	status	ISO 20022 lifecycle / registration status
iso:release	release	ISO 20022 release identifier (for example 2025-06)
```

---

## Annotations.tsv

Applies annotation properties to ontology elements.

| Column       | Description                                                                            |
|--------------|----------------------------------------------------------------------------------------|
| `TargetKind` | `Ontology`, `Class`, `Datatype`, `Enumeration`, `Property`, or `Individual`.           |
| `TargetId`   | Identifier for the target (for example class name, datatype name, CURIE, and so on).  |
| `PropertyId` | Annotation property ID (from `AnnotationProperties.tsv` or a CURIE).                   |
| `Value`      | Lexical value of the annotation.                                                       |
| `Lang`       | Optional language tag (for example `en`).                                             |
| `Datatype`   | Optional datatype for the value (for example `xsd:string`, `xsd:gYearMonth`).         |

Example rows:

```text
TargetKind	TargetId	PropertyId	Value	Lang	Datatype
Ontology		iso:release	2025-06		xsd:gYearMonth
Class	PartyIdentification	rdfs:comment	Party identification container	en	
Class	PartyIdentification	iso:status	provisionallyRegistered	en	
Datatype	ISO4217CurrencyCode	rdfs:comment	Three-letter ISO 4217 currency code	en	
Enumeration	CurrencyCode	rdfs:comment	ISO 4217 currency code list	en	
Individual	iso:GBP	rdfs:comment	Pound Sterling	en	
```

---

## Mermaid Overview

```mermaid
graph LR
  AP[AnnotationProperties.tsv] --> APDef[OWL AnnotationProperty]
  AN[Annotations.tsv] --> AX[Annotation Assertion]
  AX --> ONT[Ontology]
  AX --> CL[Class]
  AX --> DT[Datatype]
  AX --> IND[Individual]
```

This allows annotations to be managed as rows in TSV, then projected into OWL.
