# Choice Patterns

Many ISO 20022 models use **choice** classes to express XOR constraints between alternative sub-structures.  
`uml2semantics` supports this via `ChoiceOf` and `ChoiceSemantics` in `Classes.tsv`.

---

## TSV Example

`Classes.tsv`:

```text
Curie	Name	ParentNames	Definition	ChoiceOf	ChoiceSemantics
iso:PtyIdChoice	PartyIdChoice		Exclusive choice of LEI or BIC	PartyIdentificationLEI|PartyIdentificationBIC	exclusive
iso:PtyIdLEI	PartyIdentificationLEI		Party identification via LEI only		
iso:PtyIdBIC	PartyIdentificationBIC		Party identification via BIC only		
```

Semantics:

- `PartyIdChoice` is a **choice class**.  
- It has two member classes: `PartyIdentificationLEI` and `PartyIdentificationBIC`.  
- `ChoiceSemantics = exclusive` indicates XOR behaviour.

---

## Generated OWL Pattern (Informal)

In Turtle:

```turtle
iso:PartyIdChoice a owl:Class ;
  rdfs:label "PartyIdChoice" ;
  owl:equivalentClass [
      owl:unionOf (
          iso:PartyIdentificationLEI
          iso:PartyIdentificationBIC
      )
  ] ;
  owl:disjointWith iso:PartyIdentificationLEI ,
                   iso:PartyIdentificationBIC .
```

This corresponds to the ISO-style choice pattern:

- An instance of `PartyIdChoice` is in the union of the member classes.  
- The member classes themselves are disjoint from the choice container.

---

## Mermaid View

```mermaid
graph TD
  C[PartyIdChoice] --> L[PartyIdentificationLEI]
  C[PartyIdChoice] --> B[PartyIdentificationBIC]

  L -.disjointWith.-> C
  B -.disjointWith.-> C
```

---

## Using Choice from Attributes

An attribute can reference a choice class as type, for example in `Attributes.tsv`:

```text
Class	Name	ClassEnumOrPrimitiveType	MinMultiplicity	MaxMultiplicity	Definition
TradePartyIdentification	PartyIdChoiceRef	PartyIdChoice	1	1	Choice between identifiers for the trade party
```

This will generate a property whose range is `PartyIdChoice`, with exact cardinality 1.

---

## Extending with More Choices

To create additional patterns (for example `Quantity6Choice`), simply:

1. Declare the choice class in `Classes.tsv`, including `ChoiceOf` and `ChoiceSemantics`.  
2. Declare the member classes (for example `FinancialInstrumentQuantity1Choice`, `OriginalAndCurrentQuantities1`).  
3. Use the choice class in `Attributes.tsv` where appropriate.

The same union plus disjoint pattern will be applied.
