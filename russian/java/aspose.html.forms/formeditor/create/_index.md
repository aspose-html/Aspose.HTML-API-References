---
title: "FormEditor.Create"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод FormEditor. Создаёт новый FormEditor на основе HTMLFormElement."
type: docs

url: /ru/java/com.aspose.html.forms/formeditor/create/
---
## Create(HTMLFormElement) {#create_2}

Создаёт новый [`FormEditor`](../) на основе [`HTMLFormElement`](../../../com.aspose.html/htmlformelement/).

```java
public static FormEditor Create(HTMLFormElement form)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| форма | HTMLFormElement | HTML-элемент формы |

### Возвращаемое значение

Возвращает новый экземпляр класса [`FormEditor`](../).

### См. также

* class [HTMLFormElement](../../../com.aspose.html/htmlformelement/)
* class [FormEditor](../)
* package [com.aspose.html.forms](../../../com.aspose.html.forms/)
* package [Aspose.HTML](../../../)

---

## Create(HTMLDocument, int) {#create}

Создаёт новый [`FormEditor`](../) на основе [`HTMLFormElement`](../../../com.aspose.html/htmlformelement/), выбранного из коллекции [`Forms`](../../../com.aspose.html/htmldocument/forms/) по индексу.

```java
public static FormEditor Create(HTMLDocument document, int index)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| документ | HTMLDocument | Документ. |
| index | Int32 | Индекс внутри коллекции форм. |

### Возвращаемое значение

Возвращает новый экземпляр класса [`FormEditor`](../).

### Исключения

| исключение | условие |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | Исключение возникает, если индекс выходит за пределы диапазона. |

### См. также

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [FormEditor](../)
* package [com.aspose.html.forms](../../../com.aspose.html.forms/)
* package [Aspose.HTML](../../../)

---

## Create(HTMLDocument, String) {#create_1}

Создаёт новый [`FormEditor`](../) на основе [`HTMLFormElement`](../../../com.aspose.html/htmlformelement/), выбранного из документа по id.

```java
public static FormEditor Create(HTMLDocument document, String id)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| документ | HTMLDocument | Документ. |
| id | String | Идентификатор. |

### Возвращаемое значение

Возвращает новый экземпляр класса [`FormEditor`](../).

### Исключения

| исключение | условие |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | Исключение возникает, если нет элемента с указанным Id или элемент не является типом формы. |

### См. также

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [FormEditor](../)
* package [com.aspose.html.forms](../../../com.aspose.html.forms/)
* package [Aspose.HTML](../../../)
