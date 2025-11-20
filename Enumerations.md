# Enumerations

Enumerations in `uml2semantics` follow a **class plus individuals** pattern:

- `Enumerations.tsv` defines the **enumeration class**.  
- `EnumerationNamedValues.tsv` defines the **individual values** belonging to that class.

This aligns well with ISO-style code lists such as ISO 4217 currency codes.

---

## TSV Example – ISO 4217 CurrencyCode

**Enumerations.tsv**

```text
Curie	Name	Definition
iso:CurrencyCode	CurrencyCode	ISO 4217 currency code list
```

**EnumerationNamedValues.tsv**

```text
Enumeration	Curie	Name	Definition
CurrencyCode	iso:GBP	GBP	Pound Sterling
CurrencyCode	iso:EUR	EUR	Euro
CurrencyCode	iso:USD	USD	US Dollar
CurrencyCode	iso:JPY	JPY	Japanese Yen
CurrencyCode	iso:CHF	CHF	Swiss Franc
```

---

## Generated OWL (Conceptual)

```turtle
iso:CurrencyCode a owl:Class ;
  rdfs:label "CurrencyCode" ;
  rdfs:comment "ISO 4217 currency code list"@en .

iso:GBP a iso:CurrencyCode ;
  rdfs:label "GBP" ;
  rdfs:comment "Pound Sterling"@en .

iso:EUR a iso:CurrencyCode ;
  rdfs:label "EUR" ;
  rdfs:comment "Euro"@en .
```

You can now use `CurrencyCode` as a range in `Attributes.tsv` to model ISO-style code lists as object-valued properties.

---

## Mermaid View

```mermaid
graph TD
  CC[CurrencyCode]:::enumclass --> GBP[iso:GBP]
  CC --> EUR[iso:EUR]
  CC --> USD[iso:USD]
  CC --> JPY[iso:JPY]
  CC --> CHF[iso:CHF]

  classDef enumclass fill=#f5f5ff,stroke=#333,stroke-width=1px;
```

---

## Linking Enumerations from Attributes

`Attributes.tsv` example:

```text
Class	Name	ClassEnumOrPrimitiveType	MinMultiplicity	MaxMultiplicity	Definition
PartyIdentification	AccountCurrencyCode	CurrencyCode	1	1	Account currency expressed as an ISO 4217 enumeration value
```

This produces an `owl:ObjectProperty` whose range is `iso:CurrencyCode`, together with multiplicity restrictions.
