---
title: "CustomEvent.InitCustomEvent"
second_title: "Aspose.HTML för Java API-referens"
description: "CustomEvent‑metod. /// InitEvent‑metoden används för att initiera värdet på ett Event som skapats via IDocumentEvent‑gränssnittet"
type: docs

url: /sv/java/com.aspose.html.dom.events/customevent/initcustomevent/
---
## CustomEvent.InitCustomEvent method

/// Metoden [`InitEvent`](../../event/initevent/) används för att initiera värdet på ett [`Event`](../../event/) som skapats via [`IDocumentEvent`](../../idocumentevent/)-gränssnittet.

```java
public void InitCustomEvent(String type, bool bubbles, bool cancelable, object detail)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| type | String | Händelsetypen. |
| bubbles | Boolean | om satt till `true` [bubbles]. |
| cancelable | Boolean | om satt till `true` [cancelable]. |
| detail | Object | Den anpassade datan. |

## Anmärkningar

Denna metod får endast anropas innan Eventet har skickats via metoden [`DispatchEvent`](../../ieventtarget/dispatchevent/), men den kan anropas flera gånger under den fasen om det behövs. Om den anropas flera gånger har det sista anropet företräde. Om den anropas från en subklass av Event‑gränssnittet modifieras endast de värden som specificerats i initEvent‑metoden, alla andra attribut lämnas oförändrade.

### Se även

* class [CustomEvent](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
