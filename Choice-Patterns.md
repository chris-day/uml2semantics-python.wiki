# Choice Patterns

ISO-style XOR modelling.

## Semantics
ChoiceOf defines union membership; exclusive choice generates disjointness.

## Example
Comprehensive explanation of patterns.

```mermaid
graph TD
  C[Choice] --> A[AltA]
  C --> B[AltB]
  A -. disjoint .-> C
  B -. disjoint .-> C
```