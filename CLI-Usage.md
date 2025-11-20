# CLI Usage

Complete command‑line documentation for `uml2semantics`.

## Basic Form
```bash
uml2semantics --classes Classes.tsv --attributes Attributes.tsv --output out.ttl --ontology-iri IRI
```

## Common Full Example
```bash
uml2semantics   -c Classes.tsv   -a Attributes.tsv   --datatypes Datatypes.tsv   -e Enumerations.tsv   -n EnumerationNamedValues.tsv   --annotation-properties AnnotationProperties.tsv   --annotations Annotations.tsv   -o out.ttl   -p "iso:http://example/ns#,rdfs:http://www.w3.org/2000/01/rdf-schema#"   -i http://example/ns
```

## Processing Order
1. Prefixes  
2. Annotation properties  
3. Datatypes  
4. Classes  
5. Enumerations  
6. Enumeration values  
7. Attributes  
8. Annotation assertions  
9. Serialisation  

## Error Conditions
- Missing TSV  
- Invalid prefix format  
- Invalid datatype or facet  
- ChoiceOf referencing unknown classes  
