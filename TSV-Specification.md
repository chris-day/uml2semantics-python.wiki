# TSV Specification

All behaviour in `uml2semantics` is controlled by TSV inputs.

## Files
- **Classes.tsv** — OWL classes, inheritance, ISO‑style choice patterns  
- **Attributes.tsv** — datatype properties, object properties, multiplicities, facets  
- **Datatypes.tsv** — named datatypes with XSD restrictions  
- **Enumerations.tsv** — enumeration classes  
- **EnumerationNamedValues.tsv** — enumeration individuals  
- **AnnotationProperties.tsv** — annotation property definitions  
- **Annotations.tsv** — annotation assertions  

## Detailed Descriptions

### Classes.tsv
Contains class definitions and optional XOR choice patterns.

Columns:
- Curie  
- Name  
- ParentNames  
- Definition  
- ChoiceOf  
- ChoiceSemantics  

### Attributes.tsv
Defines properties and multiplicity rules.

Columns:
- Class  
- Curie (optional)  
- Name  
- ClassEnumOrPrimitiveType  
- MinMultiplicity  
- MaxMultiplicity  
- Definition  
- Facet columns (Pattern, MinLength, MaxLength, etc.)

### Datatypes.tsv
Allows declarative creation of named restricted datatypes.

Columns:
- Curie  
- Name  
- BaseDatatype  
- Definition  
- Facet columns  

### Enumerations.tsv + EnumerationNamedValues.tsv
Define enumeration classes and individuals.

### AnnotationProperties.tsv + Annotations.tsv
Define annotation vocabulary and targeted metadata.
