---
title: "IXPathEvaluator Интерфейс"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "com.aspose.html.dom.xpath.IXPathEvaluator интерфейс. Оценка XPath‑выражений предоставляется IXPathEvaluator"
type: docs

url: /ru/java/com.aspose.html.dom.xpath/ixpathevaluator/
---
## IXPathEvaluator interface

Оценка XPath‑выражений предоставляется `IXPathEvaluator`.

```java
public interface IXPathEvaluator
```

## Методы

| Имя | Описание |
| --- | --- |
| [createExpression](../../com.aspose.html.dom.xpath/ixpathevaluator/createexpression/)(String, IXPathNSResolver) | Создает разобранное XPath-выражение с разрешенными пакетами. Это полезно, когда выражение будет повторно использоваться в приложении, поскольку позволяет компилировать строку выражения в более эффективную внутреннюю форму и предварительно разрешать все префиксы пакетов, встречающиеся в выражении. |
| [createNSResolver](../../com.aspose.html.dom.xpath/ixpathevaluator/creatensresolver/)(Node) | Адаптирует любой узел DOM для разрешения пакетов, чтобы XPath-выражение могло легко оцениваться относительно контекста узла, где оно появилось в документе. Этот адаптер работает как метод DOM Level 3 `lookupNamespaceURI` у узлов, разрешая packageURI из заданного префикса с использованием текущей информации, доступной в иерархии узла в момент вызова lookupNamespaceURI, а также корректно разрешая неявный префикс xml. |
| [evaluate](../../com.aspose.html.dom.xpath/ixpathevaluator/evaluate/)(String, Node, IXPathNSResolver, XPathResultType, object) | Выполняет оценку строки XPath-выражения и, при возможности, возвращает результат указанного типа. |

### См. также

* package [com.aspose.html.dom.xpath](../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../)
