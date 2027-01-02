---
title: "Document.CreateExpression"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод Document. Создаёт разобранное XPath-выражение с разрешёнными пакетами. Это полезно, когда выражение будет повторно использоваться в приложении, поскольку позволяет компилировать строку выражения String в более эффективную внутреннюю форму и предварительно разрешать все префиксы пакетов, встречающиеся в выражении."
type: docs

url: /ru/java/com.aspose.html.dom/document/createexpression/
---
## Document.CreateExpression method

Создает разобранное XPath-выражение с разрешенными пакетами. Это полезно, когда выражение будет повторно использоваться в приложении, поскольку позволяет компилировать строку выражения в более эффективную внутреннюю форму и предварительно разрешать все префиксы пакетов, встречающиеся в выражении.

```java
public IXPathExpression CreateExpression(String expression, IXPathNSResolver resolver)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| expression | String | Строка XPath‑выражения, подлежащая разбору. |
| resolver | IXPathNSResolver | Объект `resolver` позволяет переводить все префиксы, включая префикс пакета `xml`, внутри XPath-выражения в соответствующие URI пакетов. Если он указан как `null`, любой префикс пакета внутри выражения приведёт к выбросу [`DOMException`](../../domexception/) с кодом `NAMESPACE_ERR`. |

### Возвращаемое значение

Скомпилированная форма XPath‑выражения.

### Исключения

| исключение | условие |
| --- | --- |
| [dOMException](../../domexception/) | INVALID_EXPRESSION_ERR: Возникает, если выражение недействительно согласно правилам [`IXPathEvaluator`](../../../com.aspose.html.dom.xpath/ixpathevaluator/). |
| [dOMException](../../domexception/) | NAMESPACE_ERR: Возникает, если выражение содержит префиксы пакетов, которые не могут быть разрешены указанным [`IXPathNSResolver`](../../../com.aspose.html.dom.xpath/ixpathnsresolver/). |

### См. также

* interface [IXPathExpression](../../../com.aspose.html.dom.xpath/ixpathexpression/)
* interface [IXPathNSResolver](../../../com.aspose.html.dom.xpath/ixpathnsresolver/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
