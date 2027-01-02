---
title: "ICSS2Properties.VerticalAlign"
second_title: "Aspose.HTML för Java API-referens"
description: "ICSS2Properties-egenskap. Denna egenskap påverkar den vertikala positioneringen inom en radbox för de boxar som genereras av ett inline-nivåelement. Följande värden har endast betydelse i förhållande till ett föräldra-inline-nivåelement eller ett föräldra-blocknivåelement om det elementet genererar anonyma inline-boxar; de har ingen effekt om ingen sådan förälder finns."
type: docs

url: /sv/java/com.aspose.html.dom.css/icss2properties/verticalalign/
---
## ICSS2Properties.VerticalAlign property

Denna egenskap påverkar den vertikala positioneringen inom en radbox för de boxar som genereras av ett inline-nivåelement. Följande värden har endast betydelse i förhållande till ett föräldra-inline-nivåelement, eller ett föräldra-blocknivåelement, om det elementet genererar [anonymous inline boxes](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#anonymous); de har ingen effekt om ingen sådan förälder finns.

Obs. Värdena för den här egenskapen har något olika betydelser i tabellkontext. Konsultera avsnittet om [table height algorithms](https://www.w3.org/TR/1998/REC-CSS2-19980512/tables.html#height-layout) för detaljer. baseline - Justera boxens baslinje med baslinjen för föräldra-boxen. Om boxen inte har en baslinje, justera boxens botten med förälderns baslinje. middle - Justera boxens vertikala mittpunkt med föräldra-boxens baslinje plus halva x-höjden för föräldern. sub - Sänk boxens baslinje till rätt position för nedsänkta tecken i föräldra-boxen. (Detta värde påverkar inte teckenstorleken på elementets text.) super - Höj boxens baslinje till rätt position för upphöjda tecken i föräldra-boxen. (Detta värde påverkar inte teckenstorleken på elementets text.) text-top - Justera boxens topp med toppen av förälderelementets teckensnitt. text-bottom - Justera boxens botten med botten av förälderelementets teckensnitt.'[percentage](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-percentage)' - Höj (positivt värde) eller sänk (negativt värde) boxen med detta avstånd (en procentsats av ['line-height'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visudet.html#propdef-line-height)-värdet). Värdet '0%' betyder samma som 'baseline'.'[length](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-length)' - Höj (positivt värde) eller sänk (negativt värde) boxen med detta avstånd. Värdet '0cm' betyder samma som 'baseline'. top - Justera boxens topp med toppen av radboxen. bottom - Justera boxens botten med botten av radboxen.

```java
public String VerticalAlign { get; set; }
```

### Returvärde

vertical-align-egenskap

### Se även

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
