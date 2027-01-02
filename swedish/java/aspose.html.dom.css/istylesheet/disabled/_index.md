---
title: "IStyleSheet.Disabled"
second_title: "Aspose.HTML för Java API-referens"
description: "IStyleSheet property. Den inaktiverade egenskapen för StyleSheet-gränssnittet bestämmer om stilmallen hindras från att tillämpas på dokumentet."
type: docs

url: /sv/java/com.aspose.html.dom.css/istylesheet/disabled/
---
## IStyleSheet.Disabled property

Den inaktiverade egenskapen för [`StyleSheet`](../)-gränssnittet bestämmer om stilmallen hindras från att tillämpas på dokumentet.

En stilmall kan inaktiveras genom att manuellt sätta denna egenskap till true eller om den är en inaktiv alternativ stilmall. Observera att disabled == false inte garanterar att stilmallen tillämpas (den kan till exempel ha tagits bort från dokumentet).

Att ändra detta attribut kan orsaka en ny stilupplösning för dokumentet. En stilmall tillämpas endast om både en lämplig mediumdefinition finns och disabled-attributet är false. Så, om media inte gäller för den aktuella användaragenten, ignoreras disabled-attributet.

```java
public bool Disabled { get; set; }
```

### Returvärde

disabled-attributet ska, vid läsning, returnera true om disabled-flaggan är satt, annars false. Vid skrivning ska disabled-attributet sätta disabled-flaggan om det nya värdet är true, annars ta bort disabled-flaggan.

### Property Value

disabled-attributet ska, vid läsning, returnera true om disabled-flaggan är satt, annars false. Vid skrivning ska disabled-attributet sätta disabled-flaggan om det nya värdet är true, annars ta bort disabled-flaggan.

## Anmärkningar

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

Referens

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-stylesheet-disabled](https://drafts.csswg.org/cssom/#dom-stylesheet-disabled) – The CSSOM definition.

### Se även

* interface [IStyleSheet](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
