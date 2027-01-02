---
title: "ICSS2Properties.ListStyleType"
second_title: "Aspose.HTML för Java API-referens"
description: "ICSS2Properties property. Denna egenskap specificerar hur listobjektets markör ser ut om list-style-image har värdet none eller om bilden som URI:n pekar på inte kan visas. Värdet none betyder ingen markör, annars finns det tre typer av markörer: glyfer, numreringssystem och alfabetiska system. Obs. Numrerade listor förbättrar dokumentets tillgänglighet genom att göra listor lättare att navigera"
type: docs

url: /sv/java/com.aspose.html.dom.css/icss2properties/liststyletype/
---
## ICSS2Properties.ListStyleType property

Denna egenskap specificerar hur listobjektets markör ser ut om ['list-style-image'](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#propdef-list-style-image) har värdet 'none' eller om bilden som URI:n pekar på inte kan visas. Värdet 'none' betyder ingen markör, annars finns det tre typer av markörer: glyfer, numreringssystem och alfabetiska system. Obs. Numrerade listor förbättrar dokumentets tillgänglighet genom att göra listor lättare att navigera.

Glyfer specificeras med disc, circle och square. Deras exakta rendering beror på användaragenten.

Numreringssystem specificeras med:

decimal - Decimala tal, med början från 1. decimal-leading-zero - Decimala tal med inledande nollor (t.ex. 01, 02, 03, ..., 98, 99). lower-roman - Gemena romerska siffror (i, ii, iii, iv, v, osv.). upper-roman - Stora romerska siffror (I, II, III, IV, V, osv.). hebrew - Traditionell hebreisk numrering. georgian - Traditionell georgisk numrering (an, ban, gan, ..., he, tan, in, in-an, ...). armenian - Traditionell armenisk numrering. cjk-ideographic - Vanliga ideografiska siffror. hiragana - a, i, u, e, o, ka, ki, ... katakana - A, I, U, E, O, KA, KI, ... hiragana-iroha - i, ro, ha, ni, ho, he, to, ... katakana-iroha - I, RO, HA, NI, HO, HE, TO, ...

```java
public String ListStyleType { get; set; }
```

### Returvärde

list-style-type egenskap

### Se även

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
