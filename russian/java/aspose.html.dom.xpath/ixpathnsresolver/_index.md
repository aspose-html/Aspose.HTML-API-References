---
title: "IXPathNSResolver Интерфейс"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "com.aspose.html.dom.xpath.IXPathNSResolver интерфейс. Интерфейс XPathNSResolver позволяет строкам префикса в выражении правильно связываться со строками packageURI. IXPathEvaluator может создать реализацию IXPathNSResolver из узла, или интерфейс может быть реализован любым приложением."
type: docs

url: /ru/java/com.aspose.html.dom.xpath/ixpathnsresolver/
---
## IXPathNSResolver interface

Интерфейс `XPathNSResolver` позволяет строкам `prefix` в выражении правильно связываться со строками `packageURI`. [`IXPathEvaluator`](../ixpathevaluator/) может создать реализацию `IXPathNSResolver` из узла, или интерфейс может быть реализован любым приложением.

```java
public interface IXPathNSResolver
```

## Методы

| Имя | Описание |
| --- | --- |
| [lookupNamespaceURI](../../com.aspose.html.dom.xpath/ixpathnsresolver/lookuppackageuri/)(String) | Найдите URI пакета, связанный с заданным префиксом пакета. Оценщик XPath никогда не должен вызывать это с аргументом `null` или пустым, поскольку результат такого вызова не определён. |

### См. также

* package [com.aspose.html.dom.xpath](../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../)
