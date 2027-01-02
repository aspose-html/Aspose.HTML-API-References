---
title: "com.aspose.html.dom.events.MouseEvent-klass. MouseEvent‑gränssnittet tillhandahåller specifik kontextinformation som är associerad med mus‑händelser."
second_title: "Aspose.HTML för Java API-referens"
description: "Initierar en ny instans av klassen `MouseEvent`."
type: docs

url: /sv/java/com.aspose.html.dom.events/mouseevent/
---
## MouseEvent class

MouseEvent‑gränssnittet tillhandahåller specifik kontextuell information som är associerad med mus‑händelser.

```java
public class MouseEvent : UIEvent
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [MouseEvent](mouseevent/#constructor)(String) | [getAltKey](../../com.aspose.html.dom.events/mouseevent/altkey/) Se altKey‑attributet. |
| [MouseEvent](mouseevent/#constructor_1)(String, IDictionary&lt;String, object&gt;) |  |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [getButton](../../com.aspose.html.dom.events/mouseevent/button/) Under mus‑händelser som orsakas av nedtryckning eller släpp av en musknapp, måste button användas för att ange vilken pekarenhet‑knapp som ändrade tillstånd. |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) Används för att ange om en händelse är en bubblande händelse eller inte. Om händelsen kan bubbla är värdet sant, annars är värdet falskt. |
| [getButtons](../../com.aspose.html.dom.events/mouseevent/buttons/) Under alla mus‑händelser måste buttons användas för att ange vilken kombination av musknappar som för närvarande är nedtryckta, uttryckt som en bitmask. |
| [getClientX](../../com.aspose.html.dom.events/mouseevent/clientx/) Den horisontella koordinaten där händelsen inträffade i förhållande till den vyport som är associerad med händelsen. |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) Används för att ange om en händelse kan ha sin standardåtgärd förhindrad eller inte. Om standardåtgärden kan förhindras är värdet sant, annars är värdet falskt. |
| [getClientY](../../com.aspose.html.dom.events/mouseevent/clienty/) Den vertikala koordinaten där händelsen inträffade i förhållande till den vyport som är associerad med händelsen. |
| [getCtrlKey](../../com.aspose.html.dom.events/mouseevent/ctrlkey/) Se ctrlKey‑attributet. |
| [getMetaKey](../../com.aspose.html.dom.events/mouseevent/metakey/) Se metaKey‑attributet. |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) Används för att ange den [`IEventTarget`](../ieventtarget/) vars [`IEventListener`](../ieventlistener/)s för närvarande bearbetas. Detta är särskilt användbart under fångst och bubbling. |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) Returnerar sant om preventDefault() anropades medan attributet cancelable är sant, annars falskt. |
| [getDetail](../../com.aspose.html.dom.events/uievent/detail/) Anger viss detaljinformation om händelsen, beroende på händelsetyp. |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) Används för att ange vilken fas av händelseflödet som för närvarande utvärderas. |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) isTrusted-attributet måste returnera det värde det initierades med. När en händelse skapas måste attributet initieras till falskt. |
| [getRelatedTarget](../../com.aspose.html.dom.events/mouseevent/relatedtarget/) Används för att identifiera ett sekundärt EventTarget relaterat till ett UI‑evenemang, beroende på evenemangstypen. |
| [getScreenX](../../com.aspose.html.dom.events/mouseevent/screenx/) Den horisontella koordinaten där händelsen inträffade i förhållande till ursprunget för skärmkoordinatsystemet. |
| [getScreenY](../../com.aspose.html.dom.events/mouseevent/screeny/) Den vertikala koordinaten där händelsen inträffade i förhållande till ursprunget för skärmkoordinatsystemet. |
| [getShiftKey](../../com.aspose.html.dom.events/mouseevent/shiftkey/) Se shiftKey‑attributet. |
| IEventTarget‑gränssnitt |
| [getTarget](../../com.aspose.html.dom.events/event/target/) Används för att ange [`IEventTarget`](../ieventtarget/) till vilket händelsen ursprungligen skickades. |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) Används för att ange tiden (i millisekunder relativt till epoken) då händelsen skapades. På grund av att vissa system kanske inte tillhandahåller denna information kan värdet för timeStamp vara otillgängligt för vissa händelser. När det inte är tillgängligt returneras värdet 0. Exempel på epoktider är systemets starttid eller 0:0:0 UTC 1 januari 1970. |
| [getType](../../com.aspose.html.dom.events/event/type/) Namnet på händelsen (skiftlägesokänsligt). Namnet måste vara ett XML‑namn. |
| [getView](../../com.aspose.html.dom.events/uievent/view/) Attributet view identifierar det fönster från vilket händelsen genererades. Det oinitierade värdet för detta attribut MÅSTE vara null. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Denna metod används för att hämta ECMAScript-objektet. |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | Metoden [`InitEvent`](../event/initevent/) används för att initiera värdet av en [`Event`](../event/) som skapats via [`IDocumentEvent`](../idocumentevent/)‑gränssnittet. |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | Om en händelse kan avbrytas används metoden [`PreventDefault`](../event/preventdefault/) för att ange att händelsen ska avbrytas, vilket innebär att någon standardåtgärd som normalt utförs av implementationen som ett resultat av händelsen inte kommer att ske. |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | Att anropa den här metoden förhindrar att händelsen når några händelselyssnare som registrerats efter den aktuella och när den skickas i ett träd förhindras även att händelsen når andra objekt. |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | Metoden [`StopPropagation`](../event/stoppropagation/) används för att förhindra vidare spridning av en händelse under händelseflödet. |

### Se även

* class [UIEvent](../uievent/)
* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
