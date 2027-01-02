---
title: "Document.CreateNSResolver"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод Document. Приводит любой узел DOM к разрешению пакетов, чтобы XPath-выражение могло быть легко вычислено относительно контекста узла, где оно появилось в документе. Этот адаптер работает как метод DOM Level 3 lookupNamespaceURI на узлах, разрешая packageURI из заданного префикса, используя текущую информацию, доступную в иерархии узлов в момент вызова lookupNamespaceURI, а также корректно разрешая неявный префикс xml"
type: docs

url: /ru/java/com.aspose.html.dom/document/creatensresolver/
---
## Document.CreateNSResolver method

Адаптирует любой узел DOM для разрешения пакетов, чтобы XPath-выражение могло легко оцениваться относительно контекста узла, где оно появилось в документе. Этот адаптер работает как метод DOM Level 3 `lookupNamespaceURI` у узлов, разрешая packageURI из заданного префикса с использованием текущей информации, доступной в иерархии узла в момент вызова lookupNamespaceURI, а также корректно разрешая неявный префикс xml.

```java
public IXPathNSResolver CreateNSResolver(Node nodeResolver)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| nodeResolver | Узел | Узел, используемый в качестве контекста для разрешения пакетов. |

### Возвращаемое значение

[`IXPathNSResolver`](../../../com.aspose.html.dom.xpath/ixpathnsresolver/) which resolves packages with respect to the definitions in scope for a specified node.

### См. также

* interface [IXPathNSResolver](../../../com.aspose.html.dom.xpath/ixpathnsresolver/)
* class [Node](../../node/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
