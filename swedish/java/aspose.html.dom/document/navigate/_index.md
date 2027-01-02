---
title: "Document.Navigate"
second_title: "Aspose.HTML för Java API-referens"
description: "Document-metod. Laddar dokumentet från den angivna Uniform Resource Locator‑URL:en i den aktuella instansen och ersätter det tidigare innehållet."
type: docs

url: /sv/java/com.aspose.html.dom/document/navigate/
---
## Navigate(String) {#navigate_4}

Laddar dokumentet från den angivna Uniform Resource Locator (URL) till den aktuella instansen och ersätter det tidigare innehållet.

```java
public void Navigate(String address)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| adress | String | Dokumentadressen. Den kommer att kombineras med den aktuella katalogsökvägen för att bilda en absolut URL. |

### Se även

* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## Navigate(Url) {#navigate_1}

Laddar dokumentet från den angivna Uniform Resource Locator (URL) till den aktuella instansen och ersätter det tidigare innehållet.

```java
public void Navigate(Url url)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| url | Url | Dokumentets URL. |

### Se även

* class [Url](../../../com.aspose.html/url/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## Navigate(String, String) {#navigate_6}

Laddar dokumentet från angivet innehåll och använder baseUri för att lösa relativa resurser, vilket ersätter det tidigare innehållet.

```java
public void Navigate(String content, String baseUri)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| innehåll | String | Dokumentinnehållet. |
| baseUri | String | Bas-URI:n för att lösa relativa resurser. Den kommer att kombineras med den aktuella katalogsökvägen för att bilda en absolut URL. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | `baseUri` är `null`. |

### Se även

* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## Navigate(String, Url) {#navigate_5}

Laddar dokumentet från angivet innehåll och använder baseUri för att lösa relativa resurser, vilket ersätter det tidigare innehållet.

```java
public void Navigate(String content, Url baseUri)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| innehåll | String | Dokumentinnehållet. |
| baseUri | Url | Bas-URI:n för att lösa relativa resurser. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | `baseUri` är `null`. |

### Se även

* class [Url](../../../com.aspose.html/url/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## Navigate(Stream, String) {#navigate_3}

Laddar dokumentet från angivet innehåll och använder baseUri för att lösa relativa resurser, vilket ersätter det tidigare innehållet. Dokumentladdning startar från den aktuella positionen i strömmen.

```java
public void Navigate(Stream content, String baseUri)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| innehåll | Stream | Dokumentinnehållet. |
| baseUri | String | Bas-URI:n för att lösa relativa resurser. Den kommer att kombineras med den aktuella katalogsökvägen för att bilda en absolut URL. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | `baseUri` är `null`. |

### Se även

* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## Navigate(Stream, Url) {#navigate_2}

Laddar dokumentet från angivet innehåll och använder baseUri för att lösa relativa resurser, vilket ersätter det tidigare innehållet. Dokumentladdning startar från den aktuella positionen i strömmen.

```java
public void Navigate(Stream content, Url baseUri)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| innehåll | Stream | Dokumentinnehållet. |
| baseUri | Url | Bas-URI:n för att lösa relativa resurser. |

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | `baseUri` är `null`. |

### Se även

* class [Url](../../../com.aspose.html/url/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## Navigate(RequestMessage) {#navigate}

Laddar dokumentet baserat på det angivna begärande objektet och ersätter det tidigare innehållet.

```java
public void Navigate(RequestMessage request)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| begäran | RequestMessage | Begärandeobjektet som används för att ladda dokumentinnehåll. |

### Se även

* class [RequestMessage](../../../com.aspose.html.net/requestmessage/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
