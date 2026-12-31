---
title: "EventTarget.DispatchEvent"
second_title: "Aspose.HTML für Java API-Referenz"
description: "EventTarget-Methode. Sendet ein Ereignis an das angegebene EventTarget synchron und ruft die betroffenen EventListener in der richtigen Reihenfolge auf. Die normalen Ereignisverarbeitungsregeln, einschließlich der Erfassungs- und optionalen Bubbling-Phase, gelten auch für Ereignisse, die manuell mit dispatchEvent gesendet werden"
type: docs

url: /de/java/com.aspose.html.dom/eventtarget/dispatchevent/
---
## EventTarget.DispatchEvent method

Sendet ein Ereignis an das angegebene [`EventTarget`](../../../com.aspose.html.dom.events/ieventtarget/), (synchron) und ruft die betroffenen EventListener in der richtigen Reihenfolge auf. Die normalen Ereignisverarbeitungsregeln (einschließlich der Erfassungs- und optionalen Bubbling-Phase) gelten auch für Ereignisse, die manuell mit [`dispatchEvent()`](../../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) gesendet werden.

```java
public bool DispatchEvent(Event @event)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Ereignis | Ereignis | Gibt den Ereignistyp, das Verhalten und die Kontextinformationen an, die bei der Verarbeitung des Ereignisses verwendet werden sollen. |

### Rückgabewert

Der Rückgabewert von gibt an, ob einer der Listener, die das Ereignis verarbeitet haben, aufgerufen wurde. Wenn er aufgerufen wurde, ist der Wert false, andernfalls ist er true.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| [dOMException](../../domexception/) |  |

## Hinweise

Auf diese Weise gesendete Events haben dasselbe Capturing- und Bubbling-Verhalten wie von der Implementierung direkt gesendete Events. Das Ziel des Events ist das on, auf dem es aufgerufen wird.

### Siehe auch

* class [Event](../../../com.aspose.html.dom.events/event/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
