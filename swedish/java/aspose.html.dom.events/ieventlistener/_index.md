---
title: "IEventListener‑gränssnitt"
second_title: "Aspose.HTML för Java API-referens"
description: "com.aspose.html.dom.events.IEventListener‑interface. Gränssnittet är den primära metoden för att hantera händelser. Användare implementerar gränssnittet och registrerar sin lyssnare med hjälp av metoden. Användarna bör också ta bort sin lyssnare från den efter att de har slutfört användningen av lyssnaren"
type: docs

url: /sv/java/com.aspose.html.dom.events/ieventlistener/
---
## IEventListener interface

Gränssnittet är den primära metoden för att hantera händelser. Användare implementerar gränssnittet och registrerar sin lyssnare på ett objekt med hjälp av metoden. Användarna bör också ta bort sin lyssnare när de har avslutat användningen av den.

```java
public interface IEventListener
```

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [handleEvent](../../com.aspose.html.dom.events/ieventlistener/handleevent/)(Event) | Denna metod anropas närhelst en händelse av den typ som gränssnittet registrerades för inträffar. |

## Anmärkningar

När en Node kopieras med cloneNode‑metoden är de Event Listeners som är fästa vid käll‑Node inte fästa vid den kopierade Node. Om användaren vill att samma Event Listeners ska läggas till i den nyss skapade kopian måste användaren lägga till dem manuellt.

### Se även

* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
