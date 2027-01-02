---
title: "ICSS2Properties.VerticalAlign"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "ICSS2Properties-eigenschap. Deze eigenschap beïnvloedt de verticale positionering binnen een line-box van de boxen die worden gegenereerd door een inline-level element. De volgende waarden hebben alleen betekenis ten opzichte van een bovenliggend inline-level element of ten opzichte van een bovenliggend block-level element als dat element anonieme inline-boxen genereert; ze hebben geen effect als zo'n bovenliggend element niet bestaat."
type: docs

url: /nl/java/com.aspose.html.dom.css/icss2properties/verticalalign/
---
## ICSS2Properties.VerticalAlign property

Deze eigenschap beïnvloedt de verticale positionering binnen een line-box van de boxen die worden gegenereerd door een inline-level element. De volgende waarden hebben alleen betekenis ten opzichte van een bovenliggend inline-level element, of ten opzichte van een bovenliggend block-level element, als dat element [anonieme inline-boxen](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#anonymous) genereert; ze hebben geen effect als zo'n bovenliggend element niet bestaat.

Opmerking. De waarden van deze eigenschap hebben iets andere betekenissen in de context van tabellen. Raadpleeg de sectie over [tabelhoogte-algoritmen](https://www.w3.org/TR/1998/REC-CSS2-19980512/tables.html#height-layout) voor details. baseline - Lijnt de basislijn van de box uit met de basislijn van de bovenliggende box. Als de box geen basislijn heeft, lijn dan de onderkant van de box uit met de basislijn van de bovenliggende box. middle - Lijnt het verticale midden van de box uit met de basislijn van de bovenliggende box plus de helft van de x-hoogte van de bovenliggende. sub - Verplaatst de basislijn van de box naar de juiste positie voor subscript van de bovenliggende box. (Deze waarde heeft geen invloed op de lettergrootte van de tekst van het element.) super - Verplaatst de basislijn van de box naar de juiste positie voor superscript van de bovenliggende box. (Deze waarde heeft geen invloed op de lettergrootte van de tekst van het element.) text-top - Lijnt de bovenkant van de box uit met de bovenkant van het lettertype van het bovenliggende element. text-bottom - Lijnt de onderkant van de box uit met de onderkant van het lettertype van het bovenliggende element. '[percentage](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-percentage)' - Verhoog (positieve waarde) of verlaag (negatieve waarde) de box met deze afstand (een percentage van de ['line-height'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visudet.html#propdef-line-height) waarde). De waarde '0%' betekent hetzelfde als 'baseline'. '[length](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-length)' - Verhoog (positieve waarde) of verlaag (negatieve waarde) de box met deze afstand. De waarde '0cm' betekent hetzelfde als 'baseline'. top - Lijnt de bovenkant van de box uit met de bovenkant van de line box. bottom - Lijnt de onderkant van de box uit met de onderkant van de line box.

```java
public String VerticalAlign { get; set; }
```

### Retourwaarde

vertical-align-eigenschap

### Zie ook

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
