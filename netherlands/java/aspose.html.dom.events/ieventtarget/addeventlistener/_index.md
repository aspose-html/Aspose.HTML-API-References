---
title: "IEventTarget.AddEventListener"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "IEventTarget-methode. De EventTarget-methode addEventListener stelt een functie in die wordt aangeroepen telkens wanneer het opgegeven event naar het doel wordt geleverd."
type: docs

url: /nl/java/com.aspose.html.dom.events/ieventtarget/addeventlistener/
---
## AddEventListener(String, IEventListener) {#addeventlistener}

De EventTarget‑methode addEventListener() stelt een functie in die wordt aangeroepen telkens wanneer het opgegeven evenement naar het doel wordt afgeleverd.

Veelvoorkomende doelen zijn Element, Document en Window, maar het doel kan elk object zijn dat events ondersteunt (zoals XMLHttpRequest).

```java
public void AddEventListener(String type, IEventListener listener)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| type | String | Een hoofdlettergevoelige String die het type event aangeeft waarvoor geluisterd moet worden. |
| listener | IEventListener | Neemt een interface die door de gebruiker is geïmplementeerd en die de methoden bevat die moeten worden aangeroepen wanneer het event plaatsvindt. |

## Opmerkingen

Als een wordt toegevoegd aan een terwijl het een event verwerkt, wordt het niet geactiveerd door de huidige acties maar kan het later in de eventstroom, bijvoorbeeld tijdens de bubbling‑fase, worden geactiveerd. Als meerdere identieke Event Listeners op dezelfde met dezelfde parameters worden geregistreerd, worden de dubbele exemplaren weggegooid. Ze veroorzaken niet dat de wordt twee keer aangeroepen en aangezien ze worden weggegooid, hoeven ze niet met de methode te worden verwijderd.

### Zie ook

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener, bool) {#addeventlistener_1}

De EventTarget‑methode addEventListener() stelt een functie in die wordt aangeroepen telkens wanneer het opgegeven evenement naar het doel wordt afgeleverd.

Veelvoorkomende doelen zijn Element, Document en Window, maar het doel kan elk object zijn dat events ondersteunt (zoals XMLHttpRequest).

```java
public void AddEventListener(String type, IEventListener listener, bool useCapture)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| type | String | Een hoofdlettergevoelige String die het type event aangeeft waarvoor geluisterd moet worden. |
| listener | IEventListener | Neemt een interface die door de gebruiker is geïmplementeerd en die de methoden bevat die moeten worden aangeroepen wanneer het event plaatsvindt. |
| useCapture | Boolean | Als true, geeft useCapture aan dat de gebruiker capture wil initiëren. Na het initiëren van capture worden alle events van het opgegeven type verzonden naar de geregistreerde voordat ze worden verzonden naar enige Event Targets onder hen in de boom. Events die omhoog bubbelen door de boom zullen geen aangewezen triggeren om capture te gebruiken. |

## Opmerkingen

Als een wordt toegevoegd aan een terwijl het een event verwerkt, wordt het niet geactiveerd door de huidige acties maar kan het later in de eventstroom, bijvoorbeeld tijdens de bubbling‑fase, worden geactiveerd. Als meerdere identieke Event Listeners op dezelfde met dezelfde parameters worden geregistreerd, worden de dubbele exemplaren weggegooid. Ze veroorzaken niet dat de wordt twee keer aangeroepen en aangezien ze worden weggegooid, hoeven ze niet met de methode te worden verwijderd.

### Zie ook

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
