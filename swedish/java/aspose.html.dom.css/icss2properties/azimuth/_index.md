---
title: "ICSS2Properties.Azimuth"
second_title: "Aspose.HTML för Java API-referens"
description: "ICSS2Properties-egenskap. Spatial audio är en viktig stilistisk egenskap för auditiv presentation. Den ger ett naturligt sätt att särskilja flera röster, eftersom människor i verkligheten sällan alla står på samma plats i ett rum."
type: docs

url: /sv/java/com.aspose.html.dom.css/icss2properties/azimuth/
---
## ICSS2Properties.Azimuth property

Spatial audio är en viktig stilistisk egenskap för auditiv presentation. Den ger ett naturligt sätt att särskilja flera röster, som i verkligheten (människor sällan alla står på samma plats i ett rum).

```java
public String Azimuth { get; set; }
```

### Returvärde

Azimuth-egenskapen

### Property Value

Värdena har följande betydelser:

angle - Positionen beskrivs i termer av en vinkel inom intervallet '-360deg' till '360deg'. Värdet '0deg' betyder rakt fram i mitten av ljudscenen. '90deg' är till höger, '180deg' bakom, och '270deg' (eller, likvärdigt och mer praktiskt, '-90deg') till vänster.

left-side - Samma som '270deg'. Med 'behind', '270deg'.

far-left - Samma som '300deg'. Med 'behind', '240deg'.

left - Samma som '320deg'. Med 'behind', '220deg'.

center-left - Samma som '340deg'. Med 'behind', '200deg'.

center - Samma som '0deg'. Med 'behind', '180deg'.

center-right - Samma som '20deg'. Med 'behind', '160deg'.

right - Samma som '40deg'. Med 'behind', '140deg'.

far-right - Samma som '60deg'. Med 'behind', '120deg'.

right-side - Samma som '90deg'. Med 'behind', '90deg'.

leftwards - Flyttar ljudet åt vänster, relativt till den aktuella vinkeln. Mer exakt, subtraherar 20 grader. Aritmetiken utförs modulo 360 grader. Observera att 'leftwards' mer exakt beskrivs som "turned counter-clockwise," eftersom den alltid subtraherar 20 grader, även om den ärvda azimuten redan är bakom lyssnaren (i vilket fall ljudet faktiskt verkar röra sig åt höger).

rightwards - Flyttar ljudet åt höger, relativt till den aktuella vinkeln. Mer exakt, adderar 20 grader. Se 'leftwards' för aritmetik.

### Se även

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
