# Examples

The repository ships with a curated set of examples under `examples/` that demonstrate:

- ISO 4217 currency enumeration (`CurrencyCode` and values).  
- LEI and BIC named datatypes with regex and length facets.  
- Party identification classes and a `PartyIdChoice` XOR pattern.  
- Ontology-level and element-level annotations.

---

## Files

- `Classes.tsv` – party identification and choice classes.  
- `Attributes.tsv` – attributes for currency code, LEI, BIC, and choice references.  
- `Datatypes.tsv` – named datatypes: `ISO4217CurrencyCode`, `LEI20`, `BIC11`.  
- `Enumerations.tsv` – `CurrencyCode` enumeration class.  
- `EnumerationNamedValues.tsv` – sample ISO 4217 currency codes.  
- `AnnotationProperties.tsv` / `Annotations.tsv` – release markers, comments, statuses.  
- `example-ontology.ttl` – generated ontology in Turtle.  
- `example-ontology.manchester.owl` – Manchester OWL rendering.  
- `golden-out.ttl` – golden reference for tests.

---

## Workflow

1. Inspect the TSVs in `examples/`.  
2. Run the CLI as in [[Getting-Started]].  
3. Diff the resulting ontology against `golden-out.ttl`.  
4. Load the ontology into Protege for visual inspection and reasoning.

These examples are intended as an executable specification of the TSV → OWL mapping.
