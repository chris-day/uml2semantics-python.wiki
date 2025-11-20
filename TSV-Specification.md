# TSV Specification

`uml2semantics` is driven entirely from TSV files. The core tables are:

- `Classes.tsv`  
- `Attributes.tsv`  
- `Datatypes.tsv`  
- `Enumerations.tsv`  
- `EnumerationNamedValues.tsv`  
- `AnnotationProperties.tsv`  
- `Annotations.tsv`  

---

## Classes.tsv

Defines OWL classes and (optionally) ISO-style choice patterns.

| Column         | Description                                                                 |
|----------------|-----------------------------------------------------------------------------|
| `Curie`        | CURIE or compact identifier for the class (for example `iso:PartyIdentification`). |
| `Name`         | Human-readable label (used as fallback if `Curie` is not given).           |
| `ParentNames`  | Pipe-separated list of parent class names or CURIEs.                        |
| `Definition`   | Natural-language definition (`rdfs:comment`).                               |
| `ChoiceOf`     | Pipe-separated list of member classes for a choice pattern.                 |
| `ChoiceSemantics` | Optional. `exclusive` to indicate XOR; blank for future semantics.      |

If `ChoiceOf` is populated and `ChoiceSemantics` is `exclusive`, the tool emits:

- an `owl:unionOf` over the member classes, and  
- `owl:disjointWith` axioms between the choice class and the members (ISO-style XOR pattern).

---

## Attributes.tsv

Defines UML attributes and associations, mapped to OWL datatype or object properties.

| Column                   | Description                                                                                         |
|--------------------------|-----------------------------------------------------------------------------------------------------|
| `Class`                  | Domain class (name or CURIE).                                                                      |
| `Curie`                  | Optional explicit CURIE for the property.                                                          |
| `Name`                   | Property name (used as label and for IRI minting if `Curie` is absent).                            |
| `ClassEnumOrPrimitiveType` | Range: class name, enumeration name, or XSD datatype (`xsd:string`, `xsd:gYearMonth`, etc.).   |
| `MinMultiplicity`        | Minimum cardinality (`0`, `1`, `2`, and so on).                                                    |
| `MaxMultiplicity`        | Maximum cardinality (`1`, `*`, `2`, and so on).                                                    |
| `Definition`             | Natural-language definition.                                                                       |
| Facet columns            | `MinInclusive`, `MaxInclusive`, `MinExclusive`, `MaxExclusive`, `Pattern`, `MinLength`, `MaxLength`, `TotalDigits`, `FractionDigits`. |

The multiplicity is mapped as follows:

- `n..n` → `owl:cardinality n`  
- `min > 0` → `owl:someValuesFrom` restriction  
- finite `max` → `owl:maxCardinality max`  

If `ClassEnumOrPrimitiveType` is:

- a known named datatype from `Datatypes.tsv` → property is an `owl:DatatypeProperty` with that range.  
- an enumeration from `Enumerations.tsv` → property is an `owl:ObjectProperty` with that enumeration class as range.  
- an XSD datatype (`xsd:*`) → property is an `owl:DatatypeProperty`; facets in the same row are converted into an `owl:DatatypeRestriction`.  
- a class name → property is an `owl:ObjectProperty` with that class as range.

---

## Datatypes.tsv

Defines **named datatypes** on top of XSD with optional facets.

| Column         | Description                                                     |
|----------------|-----------------------------------------------------------------|
| `Curie`        | CURIE for the named datatype (for example `iso:LEI20Datatype`).       |
| `Name`         | Short label (for example `LEI20`).                                     |
| `BaseDatatype` | Base XSD type (`xsd:string`, `xsd:decimal`, `xsd:gYearMonth`).  |
| `Definition`   | Natural-language definition.                                    |
| Facet columns  | Same as for `Attributes.tsv` (pattern, lengths, numeric bounds). |

If any facet is present, `uml2semantics` emits:

- an `rdfs:Datatype` for the named type, and  
- an `owl:equivalentClass` pointing to an `owl:DatatypeRestriction` over the base XSD type.

---

## Enumerations.tsv and EnumerationNamedValues.tsv

Two-level model:

- `Enumerations.tsv` defines **enumeration classes**.  
- `EnumerationNamedValues.tsv` defines the **individual values** belonging to those classes.

See [[Enumerations]] for details and examples.

---

## AnnotationProperties.tsv and Annotations.tsv

Support for ontology, class, datatype, property and individual annotations from TSV.

See [[Annotations]] for details.
