---
title: "FormEditor.Create"
second_title: "Aspose.HTML för Java API-referens"
description: "FormEditor metod. Skapar en ny FormEditor baserad på HTMLFormElement"
type: docs

url: /sv/java/com.aspose.html.forms/formeditor/create/
---
## Create(HTMLFormElement) {#create_2}

Skapar en ny [`FormEditor`](../) baserad på [`HTMLFormElement`](../../../com.aspose.html/htmlformelement/).

```java
public static FormEditor Create(HTMLFormElement form)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| formulär | HTMLFormElement | HTML‑formulärelementet |

### Returvärde

Returnera en ny instans av klassen [`FormEditor`](../)

### Se även

* class [HTMLFormElement](../../../com.aspose.html/htmlformelement/)
* class [FormEditor](../)
* package [com.aspose.html.forms](../../../com.aspose.html.forms/)
* package [Aspose.HTML](../../../)

---

## Create(HTMLDocument, int) {#create}

Skapar en ny [`FormEditor`](../) baserad på [`HTMLFormElement`](../../../com.aspose.html/htmlformelement/) som valts från samlingen [`Forms`](../../../com.aspose.html/htmldocument/forms/) efter index.

```java
public static FormEditor Create(HTMLDocument document, int index)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| dokument | HTMLDocument | Dokumentet. |
| index | Int32 | Indexet i formulärsamlingen. |

### Returvärde

Returnera en ny instans av klassen [`FormEditor`](../)

### Undantag

| undantag | villkor |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | Undantaget uppstår om indexet är utanför intervallet. |

### Se även

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [FormEditor](../)
* package [com.aspose.html.forms](../../../com.aspose.html.forms/)
* package [Aspose.HTML](../../../)

---

## Create(HTMLDocument, String) {#create_1}

Skapar en ny [`FormEditor`](../) baserad på [`HTMLFormElement`](../../../com.aspose.html/htmlformelement/) som valts från dokumentet efter id.

```java
public static FormEditor Create(HTMLDocument document, String id)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| dokument | HTMLDocument | Dokumentet. |
| id | String | Identifieraren. |

### Returvärde

Returnera en ny instans av klassen [`FormEditor`](../)

### Undantag

| undantag | villkor |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | Undantaget uppstår om det inte finns något element med angivet Id eller om elementet inte är av formulärtyp. |

### Se även

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [FormEditor](../)
* package [com.aspose.html.forms](../../../com.aspose.html.forms/)
* package [Aspose.HTML](../../../)
