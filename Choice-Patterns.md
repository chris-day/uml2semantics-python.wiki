# Choice Patterns

ISO‑style “choice” constructs are supported through `ChoiceOf` and `ChoiceSemantics`.

## TSV Example
```
Curie    Name     ChoiceOf                                     ChoiceSemantics
PtyIdChoice    PartyIdChoice   PartyIdentificationLEI|PartyIdentificationBIC    exclusive
```

## Semantics
- The choice class is equivalent to a union of its members.
- The choice class is declared disjoint with each member.
- Members are treated as mutually exclusive alternatives.

## Diagram
```mermaid
graph TD
  C[PartyIdChoice] --> L[PartyIdentificationLEI]
  C[PartyIdChoice] --> B[PartyIdentificationBIC]
  L -. disjointWith .-> C
  B -. disjointWith .-> C
```

## Use in Attributes
Choice classes can be used as the range of attributes, enabling selection among alternatives.
