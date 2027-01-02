---
title: "ICSS2Properties.Width"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "ICSS2Properties eigenschap. Deze eigenschap specificeert de inhoudsbreedte van boxen die worden gegenereerd door blokniveau- en vervangen elementen."
type: docs

url: /nl/java/com.aspose.html.dom.css/icss2properties/width/
---
## ICSS2Properties.Width property

Deze eigenschap specificeert de [inhoudsbreedte](https://www.w3.org/TR/1998/REC-CSS2-19980512/box.html#content-width) van boxen die worden gegenereerd door blokniveau- en [vervangen](https://www.w3.org/TR/1998/REC-CSS2-19980512/conform.html#replaced-element) elementen.

Deze eigenschap is niet van toepassing op niet-vervangen [inline-level](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#inline-level) elementen. De breedte van de boxen van een niet-vervangen inline-element is die van de gerenderde inhoud erin (voor eventuele relatieve offset van kinderen). Bedenk dat inline-boxen vloeien in [line boxes](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#line-box). De breedte van line boxes wordt bepaald door hun [containing block](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#containing-block), maar kan verkort worden door de aanwezigheid van [floats](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#floats).

De breedte van de box van een vervangen element is [intrinsiek](https://www.w3.org/TR/1998/REC-CSS2-19980512/conform.html#intrinsic) en kan worden geschaald door de user agent als de waarde van deze eigenschap anders is dan 'auto'.

ICSS2Properties eigenschap. De waarden van deze eigenschap hebben de volgende betekenissen

'[length](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-length)' - Geeft een vaste breedte op.'[percentage](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-percentage)' - Geeft een breedte in percentage op. Het percentage wordt berekend ten opzichte van de breedte van het gegenereerde vak's [containing block](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#containing-block).auto - De breedte hangt af van de waarden van andere eigenschappen. Zie de onderstaande secties.Opmerking: Negatieve waarden voor ['width'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visudet.html#propdef-width) zijn ongeldig.

```java
public String Width { get; set; }
```

### Retourwaarde

breedte-eigenschap

### Zie ook

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
