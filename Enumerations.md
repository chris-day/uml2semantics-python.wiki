# Enumerations

Enumerations follow the OWL pattern of a class with individuals.

## Enumeration Class Example
```
Curie    Name
CurrencyCode    CurrencyCode
```

## Individual Values
```
Enumeration    Curie   Name   Definition
CurrencyCode   GBP     GBP    Pound Sterling
CurrencyCode   EUR     EUR    Euro
```

## Diagram
```mermaid
graph TD
  CC[CurrencyCode] --> GBP[GBP]
  CC --> EUR[EUR]
  CC --> USD[USD]
  CC --> JPY[JPY]
  CC --> CHF[CHF]
```
