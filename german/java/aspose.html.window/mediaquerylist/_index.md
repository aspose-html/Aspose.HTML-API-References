---
title: "MediaQueryList Klasse"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.window.MediaQueryList Klasse. Ein MediaQueryList‑Objekt speichert Informationen zu einer auf ein Dokument angewendeten Media‑Query und unterstützt sowohl sofortiges als auch ereignisgesteuertes Abgleichen des Dokumentzustands. Siehe CSSOM View Module Spezifikation https//www.w3.org/TR/cssom-view/the-mediaquerylist-interface"
type: docs

url: /de/java/com.aspose.html.window/mediaquerylist/
---
## MediaQueryList class

Ein MediaQueryList-Objekt speichert Informationen zu einer auf ein Dokument angewendeten Medienabfrage und unterstützt sowohl sofortige als auch ereignisgesteuerte Übereinstimmungen mit dem Zustand des Dokuments. Siehe CSSOM View Module Spezifikation: [https://www.w3.org/TR/cssom-view/#the-mediaquerylist-interface](https://www.w3.org/TR/cssom-view/#the-mediaquerylist-interface)

```java
public class MediaQueryList : EventTarget
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [getDocument](../../com.aspose.html.window/mediaquerylist/document/) Das mit dem Kontextobjekt verknüpfte Dokument. |
| [getMatches](../../com.aspose.html.window/mediaquerylist/matches/) Ein boolescher Wert, der true zurückgibt, wenn das Dokument derzeit mit der Media‑Query‑Liste übereinstimmt, andernfalls false. |
| [getMedia](../../com.aspose.html.window/mediaquerylist/media/) Ein String, der eine serialisierte Media‑Query darstellt. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | Die addEventListener()-Methode des [`EventTarget `](../../com.aspose.html.dom/eventtarget/)‑Interfaces richtet eine Funktion ein, die aufgerufen wird, sobald das angegebene Ereignis an das Ziel übermittelt wird. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | Die addEventListener()-Methode des [EventTarget ](T:com.aspose.html.dom.EventTarget)‑Interfaces richtet eine Funktion ein, die aufgerufen wird, sobald das angegebene Ereignis an das Ziel übermittelt wird. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | Die addEventListener()-Methode des [EventTarget ](T:com.aspose.html.dom.EventTarget)‑Interfaces richtet eine Funktion ein, die aufgerufen wird, sobald das angegebene Ereignis an das Ziel übermittelt wird. |
| [addListener](../../com.aspose.html.window/mediaquerylist/addlistener/)(IEventListener) | Fügt einen Ereignislistener für Zustandsänderungen der MediaQueryList‑Übereinstimmung hinzu. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Sendet ein Ereignis an das angegebene [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (synchron) und ruft die betroffenen EventListeners in der richtigen Reihenfolge auf. Die normalen Ereignisverarbeitungsregeln (einschließlich der Erfassungs- und optionalen Bubbling-Phase) gelten ebenfalls für manuell mit [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) gesendete Ereignisse. |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Führt anwendungsspezifische Aufgaben aus, die mit dem Freigeben, Freisetzen oder Zurücksetzen von nicht verwalteten Ressourcen verbunden sind. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Diese Methode wird verwendet, um das ECMAScript‑Objekt abzurufen. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Diese Methode ermöglicht das Entfernen von Event‑Listenern vom Ereignisziel. Wenn ein Listener während der Verarbeitung eines Ereignisses entfernt wird, wird er nicht durch die aktuellen Aktionen ausgelöst. Event‑Listener können nach dem Entfernen niemals mehr aufgerufen werden. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Diese Methode ermöglicht das Entfernen von Event‑Listenern vom Ereignisziel. Wenn ein Listener während der Verarbeitung eines Ereignisses entfernt wird, wird er nicht durch die aktuellen Aktionen ausgelöst. Event‑Listener können nach dem Entfernen niemals mehr aufgerufen werden. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Diese Methode ermöglicht das Entfernen von Event‑Listenern vom Ereignisziel. Wenn ein Listener während der Verarbeitung eines Ereignisses entfernt wird, wird er nicht durch die aktuellen Aktionen ausgelöst. Event‑Listener können nach dem Entfernen niemals mehr aufgerufen werden. |
| [removeListener](../../com.aspose.html.window/mediaquerylist/removelistener/)(IEventListener) | Entfernt den Ereignislistener für Zustandsänderungen der MediaQueryList‑Übereinstimmung. |

## Ereignisse

| Name | Beschreibung |
| --- | --- |
| event [OnChange](../../com.aspose.html.window/mediaquerylist/onchange/) | Ereignis, das bei der MediaQueryList ausgelöst wird, wenn sich der Übereinstimmungszustand ändert. |

### Siehe auch

* class [EventTarget](../../com.aspose.html.dom/eventtarget/)
* package [com.aspose.html.window](../../com.aspose.html.window/)
* package [Aspose.HTML](../../)
