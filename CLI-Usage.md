# CLI Usage

The `uml2semantics` command-line interface converts a family of UML-style TSV files into a complete OWL 2 ontology.  
This page explains command-line options, provides examples, and describes typical workflows and error-handling patterns.

---

## Overview

The CLI reads a set of TSV files describing:

- Classes  
- Attributes (object and data properties)  
- Datatypes (with XSD facets)  
- Enumerations  
- Enumeration values  
- Annotation properties  
- Annotations  

It then emits:

- A complete **OWL 2** ontology (Turtle, XML, JSON-LD or N-Triples).  

---

## Basic Syntax

```bash
uml2semantics   --classes CLASSES.tsv   --attributes ATTRIBUTES.tsv   --output OUT.ttl   --ontology-iri IRI   [options]
```

---

## Required Options

| Flag | Description |
|------|-------------|
| `-c, --classes` | Path to `Classes.tsv` defining OWL classes and choice patterns. |
| `-a, --attributes` | Path to `Attributes.tsv` defining properties and multiplicity. |
| `-o, --output` | Output ontology file (format inferred by extension). |
| `-i, --ontology-iri` | Base ontology IRI. |

---

## Optional Options

| Flag | Description |
|------|-------------|
| `--datatypes` | `Datatypes.tsv`. |
| `-e, --enumerations` | `Enumerations.tsv`. |
| `-n, --enum-values` | `EnumerationNamedValues.tsv`. |
| `--annotation-properties` | `AnnotationProperties.tsv`. |
| `--annotations` | `Annotations.tsv`. |
| `-p, --prefix` | Comma-separated prefix list such as `"iso:http://iso20022.example/ontology#,rdfs:http://www.w3.org/2000/01/rdf-schema#"`. |

---

## Complete Example

```bash
uml2semantics   -c examples/Classes.tsv   -a examples/Attributes.tsv   --datatypes examples/Datatypes.tsv   -e examples/Enumerations.tsv   -n examples/EnumerationNamedValues.tsv   --annotation-properties examples/AnnotationProperties.tsv   --annotations examples/Annotations.tsv   -o out.ttl   -p "iso:http://iso20022.example/ontology#,rdfs:http://www.w3.org/2000/01/rdf-schema#,skos:http://www.w3.org/2004/02/skos/core#"   -i "http://iso20022.example/ontology"
```

---

## Prefix Syntax

Correct examples:

```text
iso:http://example.org/ns#
rdfs:http://www.w3.org/2000/01/rdf-schema#
```

Multiple prefixes are joined with commas:

```text
iso:http://example.org/ns#,rdfs:http://www.w3.org/2000/01/rdf-schema#
```

---

## Processing Order

Internally, the CLI:

1. Loads prefixes.  
2. Creates ontology header.  
3. Loads annotation properties.  
4. Loads datatypes.  
5. Loads classes.  
6. Loads enumerations.  
7. Loads enumeration values.  
8. Loads attributes and multiplicity restrictions.  
9. Applies annotations.  
10. Serialises the ontology.

---

## Error Handling

Typical errors:

- Missing TSV → `FileNotFoundError`.  
- Invalid prefix syntax → `ValueError`.  
- Datatype facet mismatch → facet-related exceptions.  
- Choice pattern inconsistencies (unknown members) → resolution errors.  

Check file paths, TSV headers and prefix strings first.

---

## Programmatic Use

```python
from uml2semantics import Uml2OwlConverter
from rdflib import Namespace

conv = Uml2OwlConverter(
    base_iri="http://example.org/test",
    prefixes={"ex": Namespace("http://example.org/test#")}
)

# conv.add_datatypes(...); conv.add_classes(...); etc.
g = conv.graph
g.serialize("out.ttl", format="turtle")
```

---

## Recommended Directory Structure

```text
my-model/
  tsv/
    Classes.tsv
    Attributes.tsv
    Datatypes.tsv
    Enumerations.tsv
    EnumerationNamedValues.tsv
    AnnotationProperties.tsv
    Annotations.tsv
  out/
    ontology.ttl
```
