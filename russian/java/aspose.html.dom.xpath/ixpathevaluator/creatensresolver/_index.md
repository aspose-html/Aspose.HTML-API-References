---
title: "IXPathEvaluator.CreateNSResolver"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод IXPathEvaluator. Адаптирует любой DOM‑узел для разрешения пакетов, чтобы XPath‑выражение могло быть легко вычислено относительно контекста узла, в котором оно появилось в документе. Этот адаптер работает как метод DOM Level 3 lookupNamespaceURI у узлов, разрешая packageURI из заданного префикса, используя текущую информацию, доступную в иерархии узлов в момент вызова lookupNamespaceURI, а также корректно разрешая неявный префикс xml."
type: docs

url: /ru/java/com.aspose.html.dom.xpath/ixpathevaluator/creatensresolver/
---
## IXPathEvaluator.CreateNSResolver method

Адаптирует любой узел DOM для разрешения пакетов, чтобы XPath-выражение могло легко оцениваться относительно контекста узла, где оно появилось в документе. Этот адаптер работает как метод DOM Level 3 `lookupNamespaceURI` у узлов, разрешая packageURI из заданного префикса с использованием текущей информации, доступной в иерархии узла в момент вызова lookupNamespaceURI, а также корректно разрешая неявный префикс xml.

```java
public IXPathNSResolver CreateNSResolver(Node nodeResolver)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| nodeResolver | Узел | Узел, используемый в качестве контекста для разрешения пакетов. |

### Возвращаемое значение

[`IXPathNSResolver`](../../ixpathnsresolver/) which resolves packages with respect to the definitions in scope for a specified node.

### См. также

* interface [IXPathNSResolver](../../ixpathnsresolver/)
* class [Node](../../../com.aspose.html.dom/node/)
* interface [IXPathEvaluator](../)
* package [com.aspose.html.dom.xpath](../../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../../)
