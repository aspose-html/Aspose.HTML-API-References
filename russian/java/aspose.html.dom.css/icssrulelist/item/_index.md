---
title: "ICSSRuleList.Item"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Свойство ICSSRuleList. Используется для получения CSS‑правила методом item http//www.w3.org/TR/DOM-Level-2-Style/css.htmlCSS-CSSRuleList. Порядок в этой коллекции соответствует порядку правил в таблице стилей CSS. Если индекс больше или равен количеству правил в списке, возвращается null"
type: docs

url: /ru/java/com.aspose.html.dom.css/icssrulelist/item/
---
## ICSSRuleList indexer

Используется для получения CSS‑правила методом item() (http://www.w3.org/TR/DOM-Level-2-Style/css.html#CSS-CSSRuleList). Порядок в этой коллекции соответствует порядку правил в таблице стилей CSS. Если индекс больше или равен количеству правил в списке, возвращается null.

```java
public ICSSRule this[int index] { get; }
```

### Возвращаемое значение

Метод item(index) должен возвращать объект CSSRule с указанным индексом в коллекции. Если в коллекции нет объекта с таким индексом, метод должен возвращать null.

### Property Value

Индекс в коллекции CSS‑правил.

### См. также

* interface [ICSSRule](../../icssrule/)
* interface [ICSSRuleList](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
