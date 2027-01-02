---
title: "WheelEvent‑klasse"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "com.aspose.html.dom.events.WheelEvent class. De WheelEvent‑interface biedt specifieke contextuele informatie die verband houdt met wiel‑events. Om een instantie van de WheelEvent‑interface te maken, gebruik je de WheelEvent‑constructor met een optioneel WheelEventInit‑woordenboek."
type: docs

url: /nl/java/com.aspose.html.dom.events/wheelevent/
---
## WheelEvent class

De WheelEvent‑interface biedt specifieke contextuele informatie die verband houdt met wiel‑gebeurtenissen. Om een instantie van de WheelEvent‑interface te maken, gebruik de WheelEvent‑constructor en geef een optioneel WheelEventInit‑woordenboek door.

```java
public class WheelEvent : MouseEvent
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [WheelEvent](wheelevent/#constructor)(String) | Initialiseert een nieuwe instantie van de `WheelEvent`‑klasse. |
| [WheelEvent](wheelevent/#constructor_1)(String, IDictionary&lt;String, object&gt;) |  |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [getAltKey](../../com.aspose.html.dom.events/mouseevent/altkey/) Verwijs naar het altKey-attribuut. |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) Wordt gebruikt om aan te geven of een gebeurtenis een bubbelende gebeurtenis is. Als de gebeurtenis kan bubbelen, is de waarde true, anders is de waarde false. |
| [getButton](../../com.aspose.html.dom.events/mouseevent/button/) Tijdens muisgebeurtenissen veroorzaakt door het indrukken of loslaten van een muisknop, moet button worden gebruikt om aan te geven welke aanwijzerapparaatknop van status is veranderd. |
| [getButtons](../../com.aspose.html.dom.events/mouseevent/buttons/) Tijdens alle muisgebeurtenissen moet buttons worden gebruikt om aan te geven welke combinatie van muisknoppen momenteel wordt ingedrukt, weergegeven als een bitmasker. |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) Wordt gebruikt om aan te geven of een gebeurtenis kan worden verhinderd om zijn standaardactie uit te voeren. Als de standaardactie kan worden voorkomen, is de waarde true, anders is de waarde false. |
| [getClientX](../../com.aspose.html.dom.events/mouseevent/clientx/) De horizontale coördinaat waarop het evenement plaatsvond ten opzichte van de viewport die aan het evenement is gekoppeld. |
| [getClientY](../../com.aspose.html.dom.events/mouseevent/clienty/) De verticale coördinaat waarop het evenement plaatsvond ten opzichte van de viewport die aan het evenement is gekoppeld. |
| [getCtrlKey](../../com.aspose.html.dom.events/mouseevent/ctrlkey/) Verwijs naar het ctrlKey-attribuut. |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) Wordt gebruikt om het [`IEventTarget`](../ieventtarget/) aan te geven waarvan de [`IEventListener`](../ieventlistener/)s momenteel worden verwerkt. Dit is vooral nuttig tijdens het vastleggen en bubbelen. |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) Retourneert true als preventDefault() werd aangeroepen terwijl de cancelable-attribuutwaarde true is, en false in andere gevallen. |
| [getDeltaMode](../../com.aspose.html.dom.events/wheelevent/deltamode/) Het deltaMode‑attribuut bevat een indicatie van de meeteenheden voor de delta‑waarden. De standaardwaarde is DOM_DELTA_PIXEL (pixels). |
| [getDeltaX](../../com.aspose.html.dom.events/wheelevent/deltax/) In user agents waarin de standaardactie van het wiel‑event scrollen is, moet de waarde de meting langs de x-as zijn (in pixels, regels of pagina’s) die moet worden gescrold wanneer het event niet wordt geannuleerd. Anders is dit een implementatiespecifieke meting (in pixels, regels of pagina’s) van de beweging van een wielapparaat rond de x-as. |
| [getDeltaY](../../com.aspose.html.dom.events/wheelevent/deltay/) In user agents waarin de standaardactie van het wiel‑event scrollen is, moet de waarde de meting langs de y-as zijn (in pixels, regels of pagina’s) die moet worden gescrold wanneer het event niet wordt geannuleerd. Anders is dit een implementatiespecifieke meting (in pixels, regels of pagina’s) van de beweging van een wielapparaat rond de y-as. |
| [getDeltaZ](../../com.aspose.html.dom.events/wheelevent/deltaz/) In user agents waarin de standaardactie van het wiel‑event scrollen is, moet de waarde de meting langs de z-as zijn (in pixels, regels of pagina’s) die moet worden gescrold wanneer het event niet wordt geannuleerd. Anders is dit een implementatiespecifieke meting (in pixels, regels of pagina’s) van de beweging van een wielapparaat rond de z-as. |
| [getDetail](../../com.aspose.html.dom.events/uievent/detail/) Specificeert enige detailinformatie over het Event, afhankelijk van het type evenement. |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) Wordt gebruikt om aan te geven welke fase van de gebeurtenisstroom momenteel wordt geëvalueerd. |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) Het isTrusted-attribuut moet de waarde retourneren waarmee het is geïnitialiseerd. Wanneer een gebeurtenis wordt aangemaakt, moet het attribuut op false worden geïnitialiseerd. |
| [getMetaKey](../../com.aspose.html.dom.events/mouseevent/metakey/) Verwijs naar het metaKey-attribuut. |
| [getRelatedTarget](../../com.aspose.html.dom.events/mouseevent/relatedtarget/) Wordt gebruikt om een secundaire EventTarget te identificeren die gerelateerd is aan een UI‑evenement, afhankelijk van het type evenement. |
| [getScreenX](../../com.aspose.html.dom.events/mouseevent/screenx/) De horizontale coördinaat waarop het evenement plaatsvond ten opzichte van de oorsprong van het schermcoördinatensysteem. |
| [getScreenY](../../com.aspose.html.dom.events/mouseevent/screeny/) De verticale coördinaat waarop het evenement plaatsvond ten opzichte van de oorsprong van het schermcoördinatensysteem. |
| [getShiftKey](../../com.aspose.html.dom.events/mouseevent/shiftkey/) Verwijs naar het shiftKey-attribuut. |
| [getTarget](../../com.aspose.html.dom.events/event/target/) Wordt gebruikt om de [`IEventTarget`](../ieventtarget/) aan te geven waaraan het evenement oorspronkelijk werd verzonden. |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) Wordt gebruikt om de tijd (in milliseconden ten opzichte van de epoch) op te geven waarop het evenement is gecreëerd. Omdat sommige systemen deze informatie mogelijk niet leveren, kan de waarde van timeStamp voor sommige evenementen niet beschikbaar zijn. Indien niet beschikbaar, wordt een waarde van 0 geretourneerd. Voorbeelden van epoch‑tijd zijn de tijd van het systeemstart of 0:0:0 UTC 1 januari 1970. |
| [getType](../../com.aspose.html.dom.events/event/type/) De naam van het evenement (niet hoofdlettergevoelig). De naam moet een XML‑naam zijn. |
| [getView](../../com.aspose.html.dom.events/uievent/view/) Het view‑attribuut identificeert het venster waaruit het event is gegenereerd. De niet‑geïnitieerde waarde van dit attribuut MOET null zijn. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Deze methode wordt gebruikt om het ECMAScript-object op te halen. |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | De [`InitEvent`](../event/initevent/)‑methode wordt gebruikt om de waarde van een [`Event`](../event/) te initialiseren die via de[`IDocumentEvent`](../idocumentevent/) interface is aangemaakt. |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | Als een evenement annuleerbaar is, wordt de [`PreventDefault`](../event/preventdefault/)‑methode gebruikt om aan te geven dat het evenement moet worden geannuleerd, wat betekent dat elke standaardactie die normaal door de implementatie als gevolg van het evenement zou worden uitgevoerd, niet zal plaatsvinden. |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | Het aanroepen van deze methode voorkomt dat het evenement eventuele event‑listeners bereikt die na de huidige zijn geregistreerd en, wanneer het in een boom wordt verzonden, voorkomt het ook dat het evenement andere objecten bereikt. |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | De [`StopPropagation`](../event/stoppropagation/)‑methode wordt gebruikt om verdere propagatie van een evenement tijdens de gebeurtenisstroom te voorkomen. |

## Velden

| Naam | Beschrijving |
| --- | --- |
| const [DOM_DELTA_LINE](../../com.aspose.html.dom.events/wheelevent/dom_delta_line/) | De meeteenheden voor de delta moeten individuele tekstregels zijn. Dit is het geval voor veel formulierelementen. |
| const [DOM_DELTA_PAGE](../../com.aspose.html.dom.events/wheelevent/dom_delta_page/) | De meeteenheden voor de delta moeten pagina’s zijn, gedefinieerd als één enkel scherm of als een afgebakende pagina. |
| const [DOM_DELTA_PIXEL](../../com.aspose.html.dom.events/wheelevent/dom_delta_pixel/) | De meeteenheden voor de delta moeten pixels zijn. Dit is het meest voorkomende geval in de meeste besturingssystemen en implementatie‑configuraties. |

### Zie ook

* class [MouseEvent](../mouseevent/)
* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
