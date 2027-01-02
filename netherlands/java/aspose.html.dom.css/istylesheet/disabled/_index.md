---
title: "IStyleSheet.Disabled"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "IStyleSheet property. De disabled property van de StyleSheet interface bepaalt of het stijlblad wordt verhinderd toe te passen op het document."
type: docs

url: /nl/java/com.aspose.html.dom.css/istylesheet/disabled/
---
## IStyleSheet.Disabled property

De disabled property van de [`StyleSheet`](../) interface bepaalt of het stijlblad wordt verhinderd toe te passen op het document.

Een stijlblad kan worden uitgeschakeld door handmatig deze property op true te zetten of als het een inactief alternatief stijlblad is. Merk op dat disabled == false niet garandeert dat het stijlblad wordt toegepast (het kan bijvoorbeeld uit het document worden verwijderd).

Het wijzigen van dit attribuut kan een nieuwe stijlresolutie voor het document veroorzaken. Een stylesheet wordt alleen toegepast als zowel een geschikte mediumdefinitie aanwezig is als het disabled‑attribuut false is. Dus, als het medium niet van toepassing is op de huidige user agent, wordt het disabled‑attribuut genegeerd.

```java
public bool Disabled { get; set; }
```

### Retourwaarde

De disabled attribute moet bij ophalen true retourneren als de disabled‑vlag is ingesteld, anders false. Bij instellen moet de disabled attribute de disabled‑vlag zetten als de nieuwe waarde true is, of de disabled‑vlag wissen anders.

### Property Value

De disabled attribute moet bij ophalen true retourneren als de disabled‑vlag is ingesteld, anders false. Bij instellen moet de disabled attribute de disabled‑vlag zetten als de nieuwe waarde true is, of de disabled‑vlag wissen anders.

## Opmerkingen

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

Referentie

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-stylesheet-disabled](https://drafts.csswg.org/cssom/#dom-stylesheet-disabled) – The CSSOM definition.

### Zie ook

* interface [IStyleSheet](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
