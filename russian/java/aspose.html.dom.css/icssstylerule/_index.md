---
title: "ICSSStyleRule Интерфейс"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "интерфейс com.aspose.html.dom.css.ICSSStyleRule. Интерфейс CSSStyleRule представляет отдельное CSS‑правило стиля. При получении атрибут selectorText должен возвращать результат сериализации связанной группы селекторов"
type: docs

url: /ru/java/com.aspose.html.dom.css/icssstylerule/
---
## ICSSStyleRule interface

Интерфейс CSSStyleRule представляет отдельное правило CSS‑стиля. Атрибут selectorText при чтении должен возвращать результат сериализации связанной группы селекторов.

```java
public interface ICSSStyleRule : ICSSRule
```

## Свойства

| Имя | Описание |
| --- | --- |
| [getSelectorText](../../com.aspose.html.dom.css/icssstylerule/selectortext/) Текстовое представление селектора для набора правил. Реализация могла удалить незначительные пробелы при разборе селектора. |
| [getStyle](../../com.aspose.html.dom.css/icssstylerule/style/) Свойство style только для чтения представляет собой интерфейс [`CSSStyleDeclaration`](../icssstyledeclaration/) для блока объявлений `CSSStyleRule`. |

### См. также

* interface [ICSSRule](../icssrule/)
* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
