---
title: "ICSS2Properties eigenschap. Dit is een verkorte eigenschap voor het instellen van de breedte, stijl en kleur van de boven-, rechter-, onder- en linkerborder van een doos."
second_title: "Aspose.HTML voor Java API‑referentie"
description: "Dit is een verkorte eigenschap voor het instellen van de breedte, stijl en kleur van de boven-, rechter-, onder- en linkerborder van een doos."
type: docs

url: /nl/java/com.aspose.html.dom.css/icss2properties/unicodebidi/
---
## ICSS2Properties.UnicodeBidi property

border-left eigenschap

normaal - Het element opent geen extra niveau van insluiting ten opzichte van het bidirectionele algoritme. Voor inline‑elementen werkt impliciete herschikking over elementgrenzen heen. embed - Als het element inline‑niveau is, opent deze waarde een extra niveau van insluiting ten opzichte van het bidirectionele algoritme. De richting van dit insluitingsniveau wordt gegeven door de ['direction'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-direction) eigenschap. Binnen het element wordt herschikking impliciet uitgevoerd. Dit komt overeen met het toevoegen van een LRE (U+202A; voor 'direction: ltr') of RLE (U+202B; voor 'direction: rtl') aan het begin van het element en een PDF (U+202C) aan het einde van het element. bidi-override - Als het element inline‑niveau is of een block‑niveau element dat alleen inline‑elementen bevat, creëert dit een override. Dit betekent dat binnen het element de herschikking strikt volgens de volgorde van de ['direction'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-direction) eigenschap plaatsvindt; het impliciete deel van het bidirectionele algoritme wordt genegeerd. Dit komt overeen met het toevoegen van een LRO (U+202D; voor 'direction: ltr') of RLO (U+202E; voor 'direction: rtl') aan het begin van het element en een PDF (U+202C) aan het einde van het element.

```java
public String UnicodeBidi { get; set; }
```

### Retourwaarde

unicode-bidi eigenschap

### Zie ook

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
