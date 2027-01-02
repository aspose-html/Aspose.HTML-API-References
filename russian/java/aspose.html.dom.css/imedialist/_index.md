---
title: "IMediaList интерфейс"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "com.aspose.html.dom.css.IMediaList интерфейс. Интерфейс MediaList предоставляет абстракцию упорядоченной коллекции медиа без определения или ограничения способа реализации этой коллекции. Пустой список эквивалентен списку, содержащему медиум all."
type: docs

url: /ru/java/com.aspose.html.dom.css/imedialist/
---
## IMediaList interface

Интерфейс MediaList предоставляет абстракцию упорядоченной коллекции носителей, не определяя и не ограничивая способ реализации этой коллекции. Пустой список эквивалентен списку, содержащему носитель "all".

Смотрите также [CSS Object Model (CSSOM) # ](https://www.w3.org/TR/cssom-1/#the-medialist-interface)[MediaList](https://www.w3.org/TR/cssom-1/#the-medialist-interface).

```java
public interface IMediaList : IEnumerable<String>
```

## Свойства

| Имя | Описание |
| --- | --- |
| [getItem](../../com.aspose.html.dom.css/imedialist/item/) Метод item(index) должен возвращать сериализацию медиазапроса из коллекции медиазапросов, указанной индексом, или null, если индекс больше или равен количеству медиазапросов в коллекции. |
| [getLength](../../com.aspose.html.dom.css/imedialist/length/) Атрибут length должен возвращать количество медиазапросов в коллекции медиазапросов. Диапазон допустимых значений media — от 0 до length‑1 включительно. |
| [getMediaText](../../com.aspose.html.dom.css/imedialist/mediatext/) Stringifier, который возвращает DOMString, представляющий MediaList в виде текста, и также позволяет установить новый MediaList. |

## Методы

| Имя | Описание |
| --- | --- |
| [appendMedium](../../com.aspose.html.dom.css/imedialist/appendmedium/)(String) | Добавляет медиум newMedium в конец списка. Если newMedium уже используется, он сначала удаляется. |
| [deleteMedium](../../com.aspose.html.dom.css/imedialist/deletemedium/)(String) | Удаляет медиум, указанный в oldMedium, из списка. |

## Примечания

Примечание: MediaList — это живой список; обновление списка с помощью свойств или методов, перечисленных ниже, немедленно изменит поведение документа.

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

Ссылка

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # medialist](https://drafts.csswg.org/cssom/#medialist) – The CSSOM definition.

## Примеры

Следующий код выведет в консоль текстовое представление MediaList первого таблицы стилей, применённой к текущему документу.

```java
var stylesheets = document.StyleSheets;
var stylesheet = stylesheets[0];
Console.Write(stylesheet.Media.MediaText);
```

### См. также

* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
