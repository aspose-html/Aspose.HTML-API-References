---
title: "EventTarget.DispatchEvent"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "EventTarget-methode. Verzendt een gebeurtenis naar de opgegeven EventTarget en roept synchronisch de getroffen EventListeners in de juiste volgorde aan. De normale regels voor gebeurtenisverwerking, inclusief de capture- en optionele bubbling-fase, zijn ook van toepassing op handmatig met dispatchEvent verzonden gebeurtenissen."
type: docs

url: /nl/java/com.aspose.html.dom/eventtarget/dispatchevent/
---
## EventTarget.DispatchEvent method

Verzendt een gebeurtenis naar de opgegeven [`EventTarget`](../../../com.aspose.html.dom.events/ieventtarget/), (synchronisch) en roept de getroffen EventListeners in de juiste volgorde aan. De normale regels voor gebeurtenisverwerking (inclusief de capture- en optionele bubbling-fase) zijn ook van toepassing op handmatig met [`dispatchEvent()`](../../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) verzonden gebeurtenissen.

```java
public bool DispatchEvent(Event @event)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| gebeurtenis | Event | Specificeert het type event, het gedrag en de contextuele informatie die gebruikt moet worden bij de verwerking van het event. |

### Retourwaarde

De retourwaarde van geeft aan of een van de listeners die het event hebben afgehandeld, is aangeroepen. Als is aangeroepen, is de waarde false, anders is de waarde true.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| [dOMException](../../domexception/) |  |

## Opmerkingen

Evenementen die op deze manier worden verzonden, hebben hetzelfde capture‑ en bubbling‑gedrag als evenementen die rechtstreeks door de implementatie worden verzonden. Het doel van het evenement is de op die wordt aangeroepen.

### Zie ook

* class [Event](../../../com.aspose.html.dom.events/event/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
