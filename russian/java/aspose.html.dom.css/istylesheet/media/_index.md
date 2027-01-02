---
title: "IStyleSheet.Media"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Свойство IStyleSheet. Свойство media интерфейса StyleSheet указывает целевой носитель для информации о стилях. Это объект MediaList, похожий на массив, только для чтения, и его можно удалить с помощью deleteMedium и добавить с помощью appendMedium."
type: docs

url: /ru/java/com.aspose.html.dom.css/istylesheet/media/
---
## IStyleSheet.Media property

Свойство media интерфейса [`StyleSheet`](../) указывает целевой носитель для информации о стилях. Это объект [`MediaList`](../../imedialist/), похожий на массив, только для чтения, и его можно удалить с помощью deleteMedium() и добавить с помощью appendMedium().

```java
public IMediaList Media { get; }
```

### Property Value

Атрибут media должен возвращать объект [`MediaList`](../../imedialist/), связанный с CSS‑таблицей стилей.

## Примечания

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

Ссылка

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-stylesheet-media](https://drafts.csswg.org/cssom/#dom-stylesheet-media) – The CSSOM definition.

### См. также

* interface [IMediaList](../../imedialist/)
* interface [IStyleSheet](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
