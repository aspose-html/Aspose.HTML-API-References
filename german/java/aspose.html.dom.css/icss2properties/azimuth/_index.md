---
title: "ICSS2Properties.Azimuth"
second_title: "Aspose.HTML für Java API-Referenz"
description: "ICSS2Properties Eigenschaft. Räumlicher Klang ist eine wichtige stilistische Eigenschaft für die akustische Darstellung. Er ermöglicht eine natürliche Unterscheidung mehrerer Stimmen, da Menschen im wirklichen Leben selten alle am selben Platz im Raum stehen."
type: docs

url: /de/java/com.aspose.html.dom.css/icss2properties/azimuth/
---
## ICSS2Properties.Azimuth property

Räumlicher Klang ist eine wichtige stilistische Eigenschaft für die akustische Darstellung. Er bietet eine natürliche Möglichkeit, mehrere Stimmen zu unterscheiden, wie im echten Leben (Menschen stehen selten alle am selben Ort in einem Raum).

```java
public String Azimuth { get; set; }
```

### Rückgabewert

Die azimuth-Eigenschaft

### Property Value

Werte haben die folgende Bedeutung:

Winkel - Die Position wird in Form eines Winkels im Bereich von '-360deg' bis '360deg' beschrieben. Der Wert '0deg' bedeutet direkt vorne in der Mitte der Klangbühne. '90deg' liegt rechts, '180deg' hinten und '270deg' (oder äquivalent und praktischer '-90deg') links.

left-side - Gleich wie '270deg'. Mit 'behind', '270deg'.

far-left - Gleich wie '300deg'. Mit 'behind', '240deg'.

left - Gleich wie '320deg'. Mit 'behind', '220deg'.

center-left - Gleich wie '340deg'. Mit 'behind', '200deg'.

center - Gleich wie '0deg'. Mit 'behind', '180deg'.

center-right - Gleich wie '20deg'. Mit 'behind', '160deg'.

right - Gleich wie '40deg'. Mit 'behind', '140deg'.

far-right - Gleich wie '60deg'. Mit 'behind', '120deg'.

right-side - Gleich wie '90deg'. Mit 'behind', '90deg'.

leftwards - Verschiebt den Klang nach links, relativ zum aktuellen Winkel. Genauer gesagt werden 20 Grad subtrahiert. Die Arithmetik wird modulo 360 Grad durchgeführt. Hinweis: 'leftwards' wird genauer als "gegen den Uhrzeigersinn gedreht" beschrieben, da stets 20 Grad subtrahiert werden, selbst wenn das vererbte Azimut bereits hinter dem Hörer liegt (in diesem Fall scheint der Klang tatsächlich nach rechts zu bewegen).

rightwards - Verschiebt den Klang nach rechts, relativ zum aktuellen Winkel. Genauer gesagt werden 20 Grad addiert. Siehe 'leftwards' für die Arithmetik.

### Siehe auch

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
