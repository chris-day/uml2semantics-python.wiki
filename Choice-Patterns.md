# Choice Patterns

ISO-style XOR patterns.

```mermaid
graph TD
  C[PartyIdChoice] --> L[PartyIdentificationLEI]
  C[PartyIdChoice] --> B[PartyIdentificationBIC]
  L -. disjointWith .-> C
  B -. disjointWith .-> C
```
