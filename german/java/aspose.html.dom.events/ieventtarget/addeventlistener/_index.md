---
title: "IEventTarget.AddEventListener"
second_title: "Aspose.HTML für Java API-Referenz"
description: "IEventTarget-Methode. Die EventTarget-Methode addEventListener richtet eine Funktion ein, die aufgerufen wird, sobald das angegebene Ereignis an das Ziel geliefert wird."
type: docs

url: /de/java/com.aspose.html.dom.events/ieventtarget/addeventlistener/
---
## AddEventListener(String, IEventListener) {#addeventlistener}

Die EventTarget‑Methode addEventListener() richtet eine Funktion ein, die immer dann aufgerufen wird, wenn das angegebene Ereignis an das Ziel geliefert wird.

Gemeinsame Ziele sind Element, Document und Window, aber das Ziel kann jedes Objekt sein, das Events unterstützt (wie XMLHttpRequest).

```java
public void AddEventListener(String type, IEventListener listener)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| type | Zeichenkette | Ein case-sensitiver String, der den zu hörenden Ereignistyp darstellt. |
| Listener | IEventListener | Nimmt ein vom Benutzer implementiertes Interface entgegen, das die Methoden enthält, die aufgerufen werden sollen, wenn das Ereignis eintritt. |

## Hinweise

Wenn ein is zu einem while hinzugefügt wird, während es ein Ereignis verarbeitet, wird es nicht durch die aktuellen Aktionen ausgelöst, kann jedoch in einer späteren Phase des Ereignisflusses, wie der Bubbling‑Phase, ausgelöst werden. Wenn mehrere identische Event Listener mit denselben Parametern am selben registriert werden, werden die doppelten Instanzen verworfen. Sie führen nicht dazu, dass das zweimal aufgerufen wird, und da sie verworfen werden, müssen sie nicht mit der Methode entfernt werden.

### Siehe auch

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener, bool) {#addeventlistener_1}

Die EventTarget‑Methode addEventListener() richtet eine Funktion ein, die immer dann aufgerufen wird, wenn das angegebene Ereignis an das Ziel geliefert wird.

Gemeinsame Ziele sind Element, Document und Window, aber das Ziel kann jedes Objekt sein, das Events unterstützt (wie XMLHttpRequest).

```java
public void AddEventListener(String type, IEventListener listener, bool useCapture)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| type | Zeichenkette | Ein case-sensitiver String, der den zu hörenden Ereignistyp darstellt. |
| Listener | IEventListener | Nimmt ein vom Benutzer implementiertes Interface entgegen, das die Methoden enthält, die aufgerufen werden sollen, wenn das Ereignis eintritt. |
| useCapture | Boolean | Wenn true, gibt useCapture an, dass der Benutzer die Erfassung initiieren möchte. Nach dem Initiieren der Erfassung werden alle Ereignisse des angegebenen Typs an die Registrierten gesendet, bevor sie an irgendwelche Event Targets unterhalb von ihnen im Baum gesendet werden. Ereignisse, die im Baum nach oben bubbelen, lösen nicht aus, dass ein bestimmtes Element die Erfassung verwendet. |

## Hinweise

Wenn ein is zu einem while hinzugefügt wird, während es ein Ereignis verarbeitet, wird es nicht durch die aktuellen Aktionen ausgelöst, kann jedoch in einer späteren Phase des Ereignisflusses, wie der Bubbling‑Phase, ausgelöst werden. Wenn mehrere identische Event Listener mit denselben Parametern am selben registriert werden, werden die doppelten Instanzen verworfen. Sie führen nicht dazu, dass das zweimal aufgerufen wird, und da sie verworfen werden, müssen sie nicht mit der Methode entfernt werden.

### Siehe auch

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
