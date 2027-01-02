---
title: "IEventTarget.DispatchEvent"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "IEventTarget-methode. Verstuurd een Event naar de opgegeven EventTarget en roept synchronisch de betrokken EventListeners aan in de juiste volgorde. De normale regels voor eventverwerking, inclusief de capture‑ en optionele bubbling‑fase, zijn ook van toepassing op events die handmatig met dispatchEvent worden verzonden."
type: docs

url: /nl/java/com.aspose.html.dom.events/ieventtarget/dispatchevent/
---
## IEventTarget.DispatchEvent method

Verstuurt een Event naar de opgegeven EventTarget (synchroon) en roept de betrokken EventListeners in de juiste volgorde aan. De normale regels voor gebeurtenisverwerking (inclusief de capture‑ en optionele bubbling‑fase) zijn ook van toepassing op handmatig met dispatchEvent() verzonden events.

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
| [dOMException](../../../com.aspose.html.dom/domexception/) | Uitzonderingen die door eventhandlers worden gegooid, worden gerapporteerd als niet-afgevangen uitzonderingen. De eventhandlers draaien op een geneste callstack; ze blokkeren de aanroeper totdat ze voltooid zijn, maar uitzonderingen worden niet doorgegeven aan de aanroeper. |

## Opmerkingen

Evenementen die op deze manier worden verzonden, hebben hetzelfde capture‑ en bubbling‑gedrag als evenementen die rechtstreeks door de implementatie worden verzonden. Het doel van het evenement is de op die wordt aangeroepen.

### Zie ook

* class [Event](../../event/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
