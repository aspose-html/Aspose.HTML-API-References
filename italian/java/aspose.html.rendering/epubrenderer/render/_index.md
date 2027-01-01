---
title: "EpubRenderer.Render"
second_title: "Riferimento API Aspose.HTML per Java"
description: "Metodo EpubRenderer. Definisce il metodo per il rendering di più EPub Stream in un IDevice specifico. Il rendering verrà eseguito una volta che non ci siano operazioni di rete per il caricamento delle risorse, timer attivi, attività di animazione o quando il timeout specificato è scaduto."
type: docs

url: /it/java/com.aspose.html.rendering/epubrenderer/render/
---
## Render(IDevice, TimeSpan, params Stream[]) {#render_10}

Definisce il metodo per il rendering di più EPub Stream in un [`IDevice`](../../idevice/) specifico. Il rendering verrà eseguito una volta che non ci siano operazioni di rete per il caricamento delle risorse, timer attivi, attività di animazione o quando il timeout specificato è scaduto.

```java
public void Render(IDevice device, TimeSpan timeout, params Stream[] sources)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| dispositivo | IDevice | Il dispositivo di output. |
| timeout | TimeSpan | Un TimeSpan che rappresenta il numero di millisecondi da attendere, oppure un TimeSpan che rappresenta -1 millisecondo per attendere indefinitamente. |
| documenti | Stream[] | I documenti da renderizzare. |

### Vedi anche

* interface [IDevice](../../idevice/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, CancellationToken, params Stream[]) {#render_9}

Definisce un metodo per il rendering di più documenti EPub in un [`IDevice`](../../idevice/) specifico, utilizzando un token di cancellazione per richiedere l'annullamento dell'operazione.

```java
public void Render(IDevice device, CancellationToken cancellationToken, 
    params Stream[] sources)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| dispositivo | IDevice | Il dispositivo di output. |
| cancellationToken | CancellationToken | Un CancellationToken da osservare mentre si attende il completamento dell'operazione. |
| sources | Stream[] | I documenti EPub da renderizzare. |

### Vedi anche

* interface [IDevice](../../idevice/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, Stream, Configuration) {#render_4}

Renderizza il documento EPub nel [`IDevice`](../../idevice/) specificato.

```java
public void Render(IDevice device, Stream source, Configuration configuration)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| dispositivo | IDevice | Il dispositivo. |
| documento | Stream | Il documento. |
| configurazione | Configurazione | La configurazione. |

### Vedi anche

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, Stream, Configuration, TimeSpan) {#render_5}

Renderizza il documento EPub nel [`IDevice`](../../idevice/) specificato. Il rendering verrà eseguito una volta che non ci siano operazioni di rete per il caricamento delle risorse, timer attivi, attività di animazione o che sia trascorso il timeout specificato.

```java
public void Render(IDevice device, Stream source, Configuration configuration, TimeSpan timeout)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| dispositivo | IDevice | Il dispositivo. |
| documento | Stream | Il documento. |
| configurazione | Configurazione | La configurazione. |
| timeout | TimeSpan | Un TimeSpan che rappresenta il numero di millisecondi da attendere, oppure un TimeSpan che rappresenta -1 millisecondo per attendere indefinitamente. |

### Vedi anche

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, IList&lt;Stream&gt;, Configuration) {#render_1}

Renderizza più documenti EPub nel [`IDevice`](../../idevice/) specificato.

```java
public void Render(IDevice device, IList<Stream> sources, Configuration configuration)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| dispositivo | IDevice | Il dispositivo. |
| documenti | IList`1 | L'IList dei documenti da renderizzare. |
| configurazione | Configurazione | La configurazione. |

### Vedi anche

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, IList&lt;Stream&gt;, Configuration, TimeSpan) {#render_2}

Renderizza più documenti EPub nel [`IDevice`](../../idevice/) specificato. Il rendering verrà eseguito una volta che non ci siano operazioni di rete per il caricamento delle risorse, timer attivi, attività di animazione o che sia trascorso il timeout specificato.

```java
public void Render(IDevice device, IList<Stream> sources, Configuration configuration, 
    TimeSpan timeout)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| dispositivo | IDevice | Il dispositivo. |
| documenti | IList`1 | L'IList dei documenti da renderizzare. |
| configurazione | Configurazione | La configurazione. |
| timeout | TimeSpan | Un TimeSpan che rappresenta il numero di millisecondi da attendere, oppure un TimeSpan che rappresenta -1 millisecondo per attendere indefinitamente. |

### Vedi anche

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)
