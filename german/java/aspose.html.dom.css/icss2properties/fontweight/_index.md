---
title: "ICSS2Properties.FontWeight"
second_title: "Aspose.HTML für Java API-Referenz"
description: "ICSS2Properties-Eigenschaft. Die font-weight-Eigenschaft gibt das Gewicht der Schrift an. Werte haben die folgenden Bedeutungen"
type: docs

url: /de/java/com.aspose.html.dom.css/icss2properties/fontweight/
---
## ICSS2Properties.FontWeight property

Die 'font-weight'-Eigenschaft gibt das Gewicht der Schrift an. Werte haben die folgenden Bedeutungen:

100 bis 900 – Diese Werte bilden eine geordnete Sequenz, wobei jede Zahl ein Gewicht angibt, das mindestens so dunkel ist wie sein Vorgänger. normal – Entspricht '400'. bold – Entspricht '700'. bolder – Gibt das nächste Gewicht an, das einer Schrift zugewiesen wird, die dunkler ist als die geerbte. Gibt es kein solches Gewicht, führt dies einfach zum nächsten dunkleren numerischen Wert (und die Schrift bleibt unverändert), es sei denn, der geerbte Wert war '900', dann ist das resultierende Gewicht ebenfalls '900'. lighter – Gibt das nächste Gewicht an, das einer Schrift zugewiesen wird, die heller ist als die geerbte. Gibt es kein solches Gewicht, führt dies einfach zum nächsten helleren numerischen Wert (und die Schrift bleibt unverändert), es sei denn, der geerbte Wert war '100', dann ist das resultierende Gewicht ebenfalls '100'.

```java
public String FontWeight { get; set; }
```

### Rückgabewert

font-weight-Eigenschaft

### Siehe auch

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
