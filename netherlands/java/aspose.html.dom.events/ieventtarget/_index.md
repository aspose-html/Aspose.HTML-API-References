---
title: "IEventTarget‑interface"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "com.aspose.html.dom.events.IEventTarget interface. De EventTarget‑interface wordt geïmplementeerd door alle Nodes in een implementatie die het DOM‑evenementmodel ondersteunt. Daarom kan deze interface worden verkregen door bindingspecifieke cast‑methoden te gebruiken op een instantie van de Node‑interface. De interface maakt registratie en verwijdering van Event Listeners mogelijk en de dispatch van gebeurtenissen naar die."
type: docs

url: /nl/java/com.aspose.html.dom.events/ieventtarget/
---
## IEventTarget interface

De EventTarget‑interface wordt geïmplementeerd door alle knooppunten in een implementatie die het DOM‑gebeurtenismodel ondersteunt. Daarom kan deze interface worden verkregen door binding‑specifieke cast‑methoden te gebruiken op een instantie van de Node‑interface. De interface maakt registratie en verwijdering van Event Listeners op een knooppunt mogelijk en de dispatch van gebeurtenissen naar dat knooppunt.

```java
public interface IEventTarget
```

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom.events/ieventtarget/addeventlistener/#addeventlistener)(String, IEventListener) | De EventTarget‑methode addEventListener() stelt een functie in die wordt aangeroepen telkens wanneer het opgegeven evenement naar het doel wordt afgeleverd. |
| [addEventListener](../../com.aspose.html.dom.events/ieventtarget/addeventlistener/#addeventlistener_1)(String, IEventListener, bool) | De EventTarget‑methode addEventListener() stelt een functie in die wordt aangeroepen telkens wanneer het opgegeven evenement naar het doel wordt afgeleverd. |
| [dispatchEvent](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/)(Event) | Verstuurt een Event naar de opgegeven EventTarget (synchroon) en roept de betrokken EventListeners in de juiste volgorde aan. De normale regels voor gebeurtenisverwerking (inclusief de capture‑ en optionele bubbling‑fase) zijn ook van toepassing op handmatig met dispatchEvent() verzonden events. |
| [removeEventListener](../../com.aspose.html.dom.events/ieventtarget/removeeventlistener/#removeeventlistener)(String, IEventListener) | Deze methode maakt het verwijderen van event listeners van het event‑target mogelijk. Als een listener wordt verwijderd terwijl deze een event verwerkt, zal deze niet worden geactiveerd door de huidige acties. Event listeners kunnen nooit meer worden aangeroepen nadat ze zijn verwijderd. |
| [removeEventListener](../../com.aspose.html.dom.events/ieventtarget/removeeventlistener/#removeeventlistener_1)(String, IEventListener, bool) | Deze methode maakt het verwijderen van event listeners van het event‑target mogelijk. Als een listener wordt verwijderd terwijl deze een event verwerkt, zal deze niet worden geactiveerd door de huidige acties. Event listeners kunnen nooit meer worden aangeroepen nadat ze zijn verwijderd. |

### Zie ook

* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
