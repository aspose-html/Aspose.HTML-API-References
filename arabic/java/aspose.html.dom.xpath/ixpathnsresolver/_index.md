---
title: "واجهة IXPathNSResolver"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "واجهة com.aspose.html.dom.xpath.IXPathNSResolver. تسمح واجهة XPathNSResolver بسلاسل البادئة في التعبير بأن تُربط بشكل صحيح بسلاسل packageURI. يمكن لـ IXPathEvaluator إنشاء تنفيذ لـ IXPathNSResolver من عقدة أو قد تُنفذ الواجهة من قبل أي تطبيق"
type: docs

url: /ar/java/com.aspose.html.dom.xpath/ixpathnsresolver/
---
## IXPathNSResolver interface

تسمح واجهة `XPathNSResolver` بسلاسل `prefix` في التعبير بأن تُربط بشكل صحيح بسلاسل `packageURI`. يمكن لـ [`IXPathEvaluator`](../ixpathevaluator/) إنشاء تنفيذ لـ `IXPathNSResolver` من عقدة، أو قد تُنفذ الواجهة من قبل أي تطبيق.

```java
public interface IXPathNSResolver
```

## الطرق

| الاسم | الوصف |
| --- | --- |
| [lookupNamespaceURI](../../com.aspose.html.dom.xpath/ixpathnsresolver/lookuppackageuri/)(String) | ابحث عن URI الحزمة المرتبط بالبادئة المحددة. يجب ألا يستدعي مُقيم XPath هذا أبداً مع وسيط `null` أو فارغ، لأن نتيجة القيام بذلك غير معرفة. |

### انظر أيضًا

* package [com.aspose.html.dom.xpath](../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../)
