---
title: "NodeFilter.AcceptNode"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة NodeFilter. اختبار ما إذا كان العقدة المحددة مرئية في العرض المنطقي لـ TreeWalker أو NodeIterator. سيتم استدعاء هذه الدالة من قبل تنفيذ TreeWalker و NodeIterator ولا يتم استدعاؤها عادةً مباشرةً من شفرة المستخدم. ومع ذلك يمكنك فعل ذلك إذا أردت استخدام نفس الفلتر لتوجيه منطق تطبيقك الخاص."
type: docs

url: /ar/java/com.aspose.html.dom.traversal.filters/nodefilter/acceptnode/
---
## NodeFilter.AcceptNode method

اختبر ما إذا كانت العقدة المحددة مرئية في العرض المنطقي لـ TreeWalker أو NodeIterator. سيتم استدعاء هذه الدالة من قبل تنفيذ TreeWalker و NodeIterator؛ عادةً لا يتم استدعاؤها مباشرةً من شفرة المستخدم. (مع أنه يمكنك القيام بذلك إذا أردت استخدام نفس الفلتر لتوجيه منطق تطبيقك الخاص.)

```java
public abstract short AcceptNode(Node n)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| n | Node | العقدة للتحقق مما إذا كانت تجتاز الفلتر أم لا. |

### قيمة الإرجاع

ثابت لتحديد ما إذا كانت العقدة مقبولة أو مرفوضة أو متخطاة، كما هو موضح أعلاه.

### انظر أيضًا

* class [Node](../../../com.aspose.html.dom/node/)
* class [NodeFilter](../)
* package [com.aspose.html.dom.traversal.filters](../../../com.aspose.html.dom.traversal.filters/)
* package [Aspose.HTML](../../../)
