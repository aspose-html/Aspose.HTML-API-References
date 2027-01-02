---
title: "IWindow.Opener"
second_title: "Aspose.HTML för Java API-referens"
description: "IWindow-egenskap. Opener‑IDL‑attributet på Window‑objektet vid läsning måste returnera WindowProxy‑objektet för den surfkontext från vilken den aktuella surfkontexten skapades (dess opener‑surfkontext) om det finns en, om den fortfarande är tillgänglig och om den aktuella surfkontexten inte har avstått sitt opener; annars måste det returnera null. Vid skrivning, om det nya värdet är null, måste den aktuella surfkontexten avstå sitt opener; om det nya värdet är något annat måste användaragenten anropa den interna metoden DefineOwnProperty på Window‑objektet och skicka egenskapsnamnet opener som egenskapsnyckel samt Property Descriptor  Value value Writable true Enumerable true Configurable true  som egenskapsbeskrivning där value är det nya värdet."
type: docs

url: /sv/java/com.aspose.html.window/iwindow/opener/
---
## IWindow.Opener property

Opener‑IDL‑attributet på Window‑objektet ska vid läsning returnera WindowProxy‑objektet för den surfkontext som den aktuella surfkontexten skapades från (dess opener‑surfkontext), om en sådan finns, om den fortfarande är tillgänglig och om den aktuella surfkontexten inte har avstått sin opener; annars ska den returnera null. Vid skrivning, om det nya värdet är null ska den aktuella surfkontexten avstå sin opener; om det nya värdet är något annat ska användaragenten anropa den interna metoden [[DefineOwnProperty]] på Window‑objektet, skicka egenskapsnamnet "opener" som egenskapsnyckel och Property Descriptor { [[Value]]: value, [[Writable]]: true, [[Enumerable]]: true, [[Configurable]]: true } som egenskapsbeskrivning, där value är det nya värdet.

```java
public IWindow Opener { get; }
```

### Property Value

Openern.

### Se även

* interface [IWindow](../)
* package [com.aspose.html.window](../../../com.aspose.html.window/)
* package [Aspose.HTML](../../../)
