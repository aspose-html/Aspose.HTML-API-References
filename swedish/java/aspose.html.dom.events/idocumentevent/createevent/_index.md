---
title: "IDocumentEvent.CreateEvent"
second_title: "Aspose.HTML för Java API-referens"
description: "IDocumentEvent‑metod. Metoden createEvent används för att skapa händelser när det är antingen besvärligt eller onödigt för användaren att skapa en händelse själv."
type: docs

url: /sv/java/com.aspose.html.dom.events/idocumentevent/createevent/
---
## IDocumentEvent.CreateEvent method

Metoden createEvent används för att skapa Events när det antingen är opraktiskt eller onödigt för användaren att skapa ett Event själv.

```java
public Event CreateEvent(String eventType)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| eventType | String | eventType‑parametern specificerar vilken typ av gränssnitt som ska skapas. Om det angivna gränssnittet stöds av implementationen kommer denna metod att returnera ett nytt objekt av den begärda gränssnittstypen. Om det ska skickas via metoden måste den lämpliga metoden anropas efter skapandet för att initiera värdena. Metoden används för att skapa s när det är antingen besvärligt eller onödigt för användaren att skapa dem själva. I fall där den tillhandahållna implementationen är otillräcklig kan användare tillhandahålla sina egna implementationer för användning med metoden. |

### Returvärde

Returnerar den nyss skapade händelsen av den angivna händelsetypen.

### Undantag

| undantag | villkor |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: Uppstår om implementationen inte stöder den begärda gränssnittstypen |

### Se även

* class [Event](../../event/)
* interface [IDocumentEvent](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
