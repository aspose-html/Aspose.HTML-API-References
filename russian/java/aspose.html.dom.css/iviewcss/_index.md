---
title: "Интерфейс IViewCSS"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Интерфейс com.aspose.html.dom.css.IViewCSS. Интерфейс IViewCSS представляет расширение объекта Window, предоставляющее доступ к значениям всех CSS‑свойств элемента."
type: docs

url: /ru/java/com.aspose.html.dom.css/iviewcss/
---
## IViewCSS interface

Интерфейс IViewCSS представляет расширение объекта Window, которое предоставляет доступ к значениям всех CSS‑свойств элемента.

CSS‑стиль заданного элемента можно получить с помощью метода IViewCSS.GetComputedStyle().

```java
public interface IViewCSS : IAbstractView
```

## Методы

| Имя | Описание |
| --- | --- |
| [getComputedStyle](../../com.aspose.html.dom.css/iviewcss/getcomputedstyle/#getcomputedstyle)(Element) | Метод IViewCSS.getComputedStyle() возвращает объект, содержащий значения всех CSS‑свойств элемента после применения активных таблиц стилей и разрешения любой базовой вычисляемости этих значений. |
| [getComputedStyle](../../com.aspose.html.dom.css/iviewcss/getcomputedstyle/#getcomputedstyle_1)(Element, String) | Метод IViewCSS.getComputedStyle() возвращает объект, содержащий значения всех CSS‑свойств элемента после применения активных таблиц стилей и разрешения любой базовой вычисляемости этих значений. |

## Примечания

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

Ссылка

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

### См. также

* interface [IAbstractView](../../com.aspose.html.dom.views/iabstractview/)
* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
