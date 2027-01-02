---
title: "EpubRenderer.Render"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "EpubRenderer-methode. Definieert een methode voor het renderen van meerdere EPub-streams naar een specifiek IDevice. Het renderen wordt uitgevoerd zodra er geen netwerkbewerkingen meer zijn voor het laden van bronnen, actieve timers, animatietaken of wanneer de opgegeven timeout is verstreken."
type: docs

url: /nl/java/com.aspose.html.rendering/epubrenderer/render/
---
## Render(IDevice, TimeSpan, params Stream[]) {#render_10}

Definieert een methode voor het renderen van meerdere EPub-streams naar een specifiek [`IDevice`](../../idevice/). Het renderen wordt uitgevoerd zodra er geen netwerkbewerkingen meer zijn voor het laden van bronnen, actieve timers, animatietaken of wanneer de opgegeven timeout is verstreken.

```java
public void Render(IDevice device, TimeSpan timeout, params Stream[] sources)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| device | IDevice | Het uitvoerapparaat. |
| timeout | TimeSpan | Een TimeSpan die het aantal milliseconden aangeeft om te wachten, of een TimeSpan die -1 milliseconde aangeeft om onbeperkt te wachten. |
| documenten | Stream[] | De documenten om te renderen. |

### Zie ook

* interface [IDevice](../../idevice/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, CancellationToken, params Stream[]) {#render_9}

Definieert een methode voor het renderen van meerdere EPub-documenten naar een specifiek [`IDevice`](../../idevice/), met behulp van een annulerings-token om annulering van de bewerking aan te vragen.

```java
public void Render(IDevice device, CancellationToken cancellationToken, 
    params Stream[] sources)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| device | IDevice | Het uitvoerapparaat. |
| cancellationToken | CancellationToken | Een CancellationToken om te observeren terwijl men wacht tot de taak is voltooid. |
| sources | Stream[] | De EPub-documenten om te renderen. |

### Zie ook

* interface [IDevice](../../idevice/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, Stream, Configuration) {#render_4}

Rendert EPub-document naar het opgegeven [`IDevice`](../../idevice/).

```java
public void Render(IDevice device, Stream source, Configuration configuration)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| device | IDevice | Het apparaat. |
| document | Stream | Het document. |
| configuratie | Configuratie | De configuratie. |

### Zie ook

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, Stream, Configuration, TimeSpan) {#render_5}

Rendert EPub-document naar het opgegeven [`IDevice`](../../idevice/). Het renderen wordt uitgevoerd zodra er geen netwerkbewerkingen meer zijn voor het laden van bronnen, actieve timers, animatietaken of de opgegeven timeout is verstreken.

```java
public void Render(IDevice device, Stream source, Configuration configuration, TimeSpan timeout)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| device | IDevice | Het apparaat. |
| document | Stream | Het document. |
| configuratie | Configuratie | De configuratie. |
| timeout | TimeSpan | Een TimeSpan die het aantal milliseconden aangeeft om te wachten, of een TimeSpan die -1 milliseconde aangeeft om onbeperkt te wachten. |

### Zie ook

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, IList&lt;Stream&gt;, Configuration) {#render_1}

Rendert meerdere EPub-documenten naar het opgegeven [`IDevice`](../../idevice/).

```java
public void Render(IDevice device, IList<Stream> sources, Configuration configuration)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| device | IDevice | Het apparaat. |
| documenten | IList`1 | De IList van documenten om te renderen. |
| configuratie | Configuratie | De configuratie. |

### Zie ook

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, IList&lt;Stream&gt;, Configuration, TimeSpan) {#render_2}

Rendert meerdere EPub-documenten naar het opgegeven [`IDevice`](../../idevice/). Het renderen wordt uitgevoerd zodra er geen netwerkbewerkingen meer zijn voor het laden van bronnen, actieve timers, animatietaken of de opgegeven timeout is verstreken.

```java
public void Render(IDevice device, IList<Stream> sources, Configuration configuration, 
    TimeSpan timeout)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| device | IDevice | Het apparaat. |
| documenten | IList`1 | De IList van documenten om te renderen. |
| configuratie | Configuratie | De configuratie. |
| timeout | TimeSpan | Een TimeSpan die het aantal milliseconden aangeeft om te wachten, of een TimeSpan die -1 milliseconde aangeeft om onbeperkt te wachten. |

### Zie ook

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)
