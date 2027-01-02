---
title: "TimeEvent‑klasse"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "com.aspose.html.dom.svg.events.TimeEvent class. De TimeEvent‑interface biedt specifieke contextuele informatie die verband houdt met Time‑events. De verschillende soorten events die kunnen optreden zijn beginEvent, endEvent en repeatEvent."
type: docs

url: /nl/java/com.aspose.html.dom.svg.events/timeevent/
---
## TimeEvent class

De TimeEvent‑interface biedt specifieke contextuele informatie die verband houdt met tijdgebeurtenissen. De verschillende typen gebeurtenissen die kunnen optreden zijn: beginEvent, endEvent en repeatEvent.

```java
public class TimeEvent : Event
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) Wordt gebruikt om aan te geven of een gebeurtenis een bubbelende gebeurtenis is. Als de gebeurtenis kan bubbelen, is de waarde true, anders is de waarde false. |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) Wordt gebruikt om aan te geven of een gebeurtenis kan worden verhinderd om zijn standaardactie uit te voeren. Als de standaardactie kan worden voorkomen, is de waarde true, anders is de waarde false. |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) Gebruikt om het [`IEventTarget`](../../com.aspose.html.dom.events/ieventtarget/) aan te geven waarvan de [`IEventListener`](../../com.aspose.html.dom.events/ieventlistener/)s momenteel worden verwerkt. Dit is vooral nuttig tijdens het capturen en bubbelen. |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) Retourneert true als preventDefault() werd aangeroepen terwijl de cancelable-attribuutwaarde true is, en false in andere gevallen. |
| [getDetail](../../com.aspose.html.dom.svg.events/timeevent/detail/) Specificeert enige detailinformatie over het Event, afhankelijk van het type van het event. Voor dit type event geeft het het herhalingsnummer voor de animatie aan. |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) Wordt gebruikt om aan te geven welke fase van de gebeurtenisstroom momenteel wordt geëvalueerd. |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) Het isTrusted-attribuut moet de waarde retourneren waarmee het is geïnitialiseerd. Wanneer een gebeurtenis wordt aangemaakt, moet het attribuut op false worden geïnitialiseerd. |
| [getTarget](../../com.aspose.html.dom.events/event/target/) Gebruikt om het [`IEventTarget`](../../com.aspose.html.dom.events/ieventtarget/) aan te geven naar welk doel het evenement oorspronkelijk werd verzonden. |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) Wordt gebruikt om de tijd (in milliseconden ten opzichte van de epoch) op te geven waarop het evenement is gecreëerd. Omdat sommige systemen deze informatie mogelijk niet leveren, kan de waarde van timeStamp voor sommige evenementen niet beschikbaar zijn. Indien niet beschikbaar, wordt een waarde van 0 geretourneerd. Voorbeelden van epoch‑tijd zijn de tijd van het systeemstart of 0:0:0 UTC 1 januari 1970. |
| [getType](../../com.aspose.html.dom.events/event/type/) De naam van het evenement (niet hoofdlettergevoelig). De naam moet een XML‑naam zijn. |
| [getView](../../com.aspose.html.dom.svg.events/timeevent/view/) Het view‑attribuut identificeert de AbstractView [DOM2VIEWS] waaruit het event is gegenereerd. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Deze methode wordt gebruikt om het ECMAScript-object op te halen. |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | De [`InitEvent`](../../com.aspose.html.dom.events/event/initevent/)‑methode wordt gebruikt om de waarde van een [`Event`](../../com.aspose.html.dom.events/event/) te initialiseren die via de[`IDocumentEvent`](../../com.aspose.html.dom.events/idocumentevent/)‑interface is aangemaakt. |
| [initTimeEvent](../../com.aspose.html.dom.svg.events/timeevent/inittimeevent/)(String, IAbstractView, long) | De initTimeEvent‑methode wordt gebruikt om de waarde van een TimeEvent te initialiseren die via de DocumentEvent‑interface is aangemaakt. Deze methode mag alleen worden aangeroepen voordat de TimeEvent via de dispatchEvent‑methode is verzonden, hoewel hij indien nodig meerdere keren tijdens die fase kan worden aangeroepen. Als hij meerdere keren wordt aangeroepen, heeft de laatste aanroep voorrang. |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | Als een evenement annuleerbaar is, wordt de [`PreventDefault`](../../com.aspose.html.dom.events/event/preventdefault/)‑methode gebruikt om aan te geven dat het evenement moet worden geannuleerd, wat betekent dat elke standaardactie die normaal door de implementatie zou worden uitgevoerd als gevolg van het evenement niet zal plaatsvinden. |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | Het aanroepen van deze methode voorkomt dat het evenement eventuele event‑listeners bereikt die na de huidige zijn geregistreerd en, wanneer het in een boom wordt verzonden, voorkomt het ook dat het evenement andere objecten bereikt. |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | De [`StopPropagation`](../../com.aspose.html.dom.events/event/stoppropagation/)‑methode wordt gebruikt om verdere verspreiding van een evenement tijdens de gebeurtenisstroom te voorkomen. |

### Zie ook

* class [Event](../../com.aspose.html.dom.events/event/)
* package [com.aspose.html.dom.svg.events](../../com.aspose.html.dom.svg.events/)
* package [Aspose.HTML](../../)
