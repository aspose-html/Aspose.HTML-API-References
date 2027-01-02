---
title: "Event.InitEvent"
second_title: "Aspose.HTML för Java API-referens"
description: "Event-metod. InitEvent-metoden används för att initiera värdet av ett Event som skapats via gränssnittet theIDocumentEvent."
type: docs

url: /sv/java/com.aspose.html.dom.events/event/initevent/
---
## Event.InitEvent method

Metoden `InitEvent` används för att initiera värdet av ett [`Event`](../) som skapats via gränssnittet [`IDocumentEvent`](../../idocumentevent/).

```java
public void InitEvent(String type, bool bubbles, bool cancelable)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| type | String | Händelsetypen. |
| bubbles | Boolean | om satt till `true` [bubbles]. |
| cancelable | Boolean | om satt till `true` [cancelable]. |

## Anmärkningar

Denna metod får endast anropas innan Eventet har skickats via metoden [`DispatchEvent`](../../ieventtarget/dispatchevent/), men den kan anropas flera gånger under den fasen om det behövs. Om den anropas flera gånger har det sista anropet företräde. Om den anropas från en subklass av Event‑gränssnittet modifieras endast de värden som specificerats i initEvent‑metoden, alla andra attribut lämnas oförändrade.

### Se även

* class [Event](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
