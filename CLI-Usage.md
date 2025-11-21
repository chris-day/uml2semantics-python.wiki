# CLI Usage – Full Expanded Documentation

This section documents **every CLI parameter**, usage patterns, validation modes, error scenarios and complete examples.

## 1. Required Parameters

### -c, --classes
Path to Classes.tsv.  
Defines classes, inheritance, definitions and Choice patterns.

### -a, --attributes
Path to Attributes.tsv.  
Defines datatype and object properties, multiplicities and facets.

### -o, --output
Output ontology file. Format inferred from extension.

### -i, --ontology-iri
Base IRI of the ontology.

---

## 2. Optional Model Parameters

### --datatypes
Path to Datatypes.tsv for named datatype definitions.

### -e, --enumerations
Path to Enumerations.tsv defining enumeration classes.

### -n, --enum-values
Path to EnumerationNamedValues.tsv defining enumeration individuals.

---

## 3. Annotation Parameters

### --annotation-properties
Path to AnnotationProperties.tsv.

### --annotations
Path to Annotations.tsv.

---

## 4. Namespace and Prefix Parameters

### -p, --prefix
Declare one or more prefixes using comma-separated syntax:
```
iso:http://example/ns#,rdfs:http://www.w3.org/2000/01/rdf-schema#
```

---

## 5. Diagnostic and Behaviour Flags

### --strict
Enable strict validation (missing entities, malformed datatypes, unresolved ChoiceOf).

### --ignore-missing
Continue even if referenced entities do not exist.

### --debug-tsv
Print TSV parsing debug messages.

### --debug-iri
Print all minted IRIs.

### --validate
Validate ontology structure without running full conversion.

---

## 6. Full Worked Examples

### Example: Minimal
```
uml2semantics -c Classes.tsv -a Attributes.tsv -o out.ttl -i http://example.org/ns
```

### Example: Complete ISO-style model
```
uml2semantics   -c tsv/Classes.tsv   -a tsv/Attributes.tsv   --datatypes tsv/Datatypes.tsv   -e tsv/Enumerations.tsv   -n tsv/EnumerationNamedValues.tsv   --annotation-properties tsv/AnnotationProperties.tsv   --annotations tsv/Annotations.tsv   -o build/iso-model.ttl   -p "iso:http://iso20022.example/ontology#,rdfs:http://www.w3.org/2000/01/rdf-schema#"   -i http://iso20022.example/ontology
```

### Example: Debugging
```
uml2semantics -c C.tsv -a A.tsv --datatypes D.tsv --debug-tsv --debug-iri -o debug.ttl -i http://debug/ns
```

### Example: Validation Only
```
uml2semantics -c C.tsv -a A.tsv --datatypes D.tsv --validate -o val.ttl -i http://validation/ns
```

### Example: Ignore missing references
```
uml2semantics -c DraftClasses.tsv -a DraftAttributes.tsv --ignore-missing -o draft.ttl -i http://draft/ns
```

---

## 7. Summary Table

| Option | Description |
|--------|-------------|
| -c | Classes.tsv |
| -a | Attributes.tsv |
| --datatypes | Datatypes.tsv |
| -e | Enumerations.tsv |
| -n | EnumerationNamedValues.tsv |
| --annotation-properties | AnnotationProperties.tsv |
| --annotations | Annotations.tsv |
| -o | Output ontology file |
| -i | Base ontology IRI |
| -p | Prefixes |
| --strict | Strict validation |
| --ignore-missing | Allow absent references |
| --debug-tsv | TSV debug logging |
| --debug-iri | IRI debug logging |
| --validate | Validate only |

