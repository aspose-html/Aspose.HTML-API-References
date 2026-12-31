---
title: "IDocumentEvent.CreateEvent"
second_title: "Aspose.HTML für Java API-Referenz"
description: "IDocumentEvent‑Methode. Die createEvent‑Methode wird verwendet, um Events zu erstellen, wenn es für den Benutzer entweder unpraktisch oder unnötig ist, ein Event selbst zu erzeugen."
type: docs

url: /de/java/com.aspose.html.dom.events/idocumentevent/createevent/
---
## IDocumentEvent.CreateEvent method

Die createEvent‑Methode wird verwendet, um Events zu erstellen, wenn es für den Benutzer unpraktisch oder unnötig ist, ein Event selbst zu erzeugen.

```java
public Event CreateEvent(String eventType)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| eventType | Zeichenkette | Der eventType‑Parameter gibt den Typ der zu erstellenden Schnittstelle an. Wenn die angegebene Schnittstelle von der Implementierung unterstützt wird, gibt diese Methode ein neues Objekt des angeforderten Schnittstellentyps zurück. Wenn das über die Methode zu dispatchende ... die entsprechende Methode nach der Erstellung aufgerufen werden muss, um die Werte zu initialisieren. Die Methode wird verwendet, um s zu erstellen, wenn es für den Benutzer entweder unpraktisch oder unnötig ist, sie selbst zu erzeugen. In Fällen, in denen die bereitgestellte Implementierung unzureichend ist, können Benutzer ihre eigenen Implementierungen für die Verwendung mit der Methode bereitstellen. |

### Rückgabewert

Gibt das neu erstellte Ereignis des angegebenen Ereignistyps zurück.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: Wird ausgelöst, wenn die Implementierung den angeforderten Schnittstellentyp nicht unterstützt. |

### Siehe auch

* class [Event](../../event/)
* interface [IDocumentEvent](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
