# Examples

The `examples/` directory illustrates:

- Named datatypes  
- ISO 4217 enumeration  
- Choice structures  
- Multiplicity and facets  
- Annotation properties and assertions  

## Regenerating the Example Ontology
```bash
uml2semantics -c examples/Classes.tsv -a examples/Attributes.tsv --datatypes examples/Datatypes.tsv -e examples/Enumerations.tsv -n examples/EnumerationNamedValues.tsv --annotation-properties examples/AnnotationProperties.tsv --annotations examples/Annotations.tsv -o out.ttl -i http://example/ns
```
