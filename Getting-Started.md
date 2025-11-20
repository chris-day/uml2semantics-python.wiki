# Getting Started

## Overview
`uml2semantics` converts structured TSV files into a formal **OWL 2 ontology**.  
It enforces predictable patterns, facets, enumerations, choice rules and annotations.

## Installation
```bash
pip install .
```

## Minimal CLI Example
```bash
uml2semantics -c Classes.tsv -a Attributes.tsv -o out.ttl -i http://example.org/ontology
```

## Output Formats
- Turtle (`.ttl`)
- RDF/XML (`.rdf`, `.owl`)
- JSON-LD (`.jsonld`)
- N‑Triples (`.nt`)

Continue with: [[TSV-Specification]].
