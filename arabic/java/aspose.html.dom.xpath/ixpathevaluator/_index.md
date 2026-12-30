---
title: "واجهة IXPathEvaluator"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "واجهة com.aspose.html.dom.xpath.IXPathEvaluator. يتم توفير تقييم تعبيرات XPath بواسطة IXPathEvaluator"
type: docs

url: /ar/java/com.aspose.html.dom.xpath/ixpathevaluator/
---
## IXPathEvaluator interface

يتم توفير تقييم تعبيرات XPath بواسطة `IXPathEvaluator`.

```java
public interface IXPathEvaluator
```

## الطرق

| الاسم | الوصف |
| --- | --- |
| [createExpression](../../com.aspose.html.dom.xpath/ixpathevaluator/createexpression/)(String, IXPathNSResolver) | ينشئ تعبير XPath محلل مع حزم محلولة. هذا مفيد عندما يتم إعادة استخدام التعبير في تطبيق لأنه يجعل من الممكن تجميع سلسلة String إلى شكل داخلي أكثر كفاءة وإعادة حل جميع بادئات الحزم التي تظهر داخل التعبير مسبقًا. |
| [createNSResolver](../../com.aspose.html.dom.xpath/ixpathevaluator/creatensresolver/)(Node) | يتكيف مع أي عقدة DOM لحل الحزم بحيث يمكن تقييم تعبير XPath بسهولة بالنسبة لسياق العقدة التي ظهرت فيها داخل المستند. يعمل هذا المحول مثل طريقة DOM Level 3 `lookupNamespaceURI` على العقد في حل packageURI من بادئة معينة باستخدام المعلومات الحالية المتاحة في تسلسل العقدة الهرمي في الوقت الذي يتم فيه استدعاء lookupNamespaceURI، كما يقوم بحل البادئة الضمنية xml بشكل صحيح. |
| [evaluate](../../com.aspose.html.dom.xpath/ixpathevaluator/evaluate/)(String, Node, IXPathNSResolver, XPathResultType, object) | يقيم سلسلة تعبير XPath String ويعيد نتيجة من النوع المحدد إذا كان ذلك ممكنًا. |

### انظر أيضًا

* package [com.aspose.html.dom.xpath](../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../)
