---
title: "IDocumentTraversal.CreateTreeWalker"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة IDocumentTraversal. إنشاء TreeWalker جديد على الشجرة الفرعية التي جذورها العقدة المحددة."
type: docs

url: /ar/java/com.aspose.html.dom.traversal/idocumenttraversal/createtreewalker/
---
## CreateTreeWalker(Node) {#createtreewalker}

إنشاء TreeWalker جديد على الشجرة الفرعية التي جذورها العقدة المحددة.

```java
public ITreeWalker CreateTreeWalker(Node root)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجذر | Node | العقدة التي ستعمل كجذر لـ TreeWalker. لا تُؤخذ علم whatToShow و NodeFilter في الاعتبار عند تعيين هذه القيمة؛ سيتم قبول أي نوع من العقد كجذر. يتم تهيئة currentNode الخاص بـ TreeWalker إلى هذه العقدة، سواء كانت مرئية أم لا. يعمل الجذر كنقطة توقف لطرق التجوال التي تنظر إلى الأعلى في بنية المستند، مثل parentNode و nextNode. يجب ألا يكون الجذر فارغًا. |

### قيمة الإرجاع

TreeWalker الذي تم إنشاؤه حديثًا.

### انظر أيضًا

* interface [ITreeWalker](../../itreewalker/)
* class [Node](../../../com.aspose.html.dom/node/)
* interface [IDocumentTraversal](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)

---

## CreateTreeWalker(Node, long) {#createtreewalker_1}

إنشاء TreeWalker جديد على الشجرة الفرعية التي جذورها العقدة المحددة.

```java
public ITreeWalker CreateTreeWalker(Node root, long whatToShow)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجذر | Node | العقدة التي ستعمل كجذر لـ TreeWalker. لا تُؤخذ علم whatToShow و NodeFilter في الاعتبار عند تعيين هذه القيمة؛ سيتم قبول أي نوع من العقد كجذر. يتم تهيئة currentNode الخاص بـ TreeWalker إلى هذه العقدة، سواء كانت مرئية أم لا. يعمل الجذر كنقطة توقف لطرق التجوال التي تنظر إلى الأعلى في بنية المستند، مثل parentNode و nextNode. يجب ألا يكون الجذر فارغًا. |
| whatToShow | Int64 | العلم يحدد أنواع العقد التي قد تظهر في العرض المنطقي للشجرة التي يقدمها المتجول الشجري. راجع وصف NodeFilter للحصول على مجموعة القيم الممكنة لـ SHOW_. يمكن دمج هذه العلامات باستخدام OR. |

### قيمة الإرجاع

TreeWalker الذي تم إنشاؤه حديثًا.

### انظر أيضًا

* interface [ITreeWalker](../../itreewalker/)
* class [Node](../../../com.aspose.html.dom/node/)
* interface [IDocumentTraversal](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)

---

## CreateTreeWalker(Node, long, INodeFilter) {#createtreewalker_2}

إنشاء TreeWalker جديد على الشجرة الفرعية التي جذورها العقدة المحددة.

```java
public ITreeWalker CreateTreeWalker(Node root, long whatToShow, INodeFilter filter)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| الجذر | Node | العقدة التي ستعمل كجذر لـ TreeWalker. لا تُؤخذ علم whatToShow و NodeFilter في الاعتبار عند تعيين هذه القيمة؛ سيتم قبول أي نوع من العقد كجذر. يتم تهيئة currentNode الخاص بـ TreeWalker إلى هذه العقدة، سواء كانت مرئية أم لا. يعمل الجذر كنقطة توقف لطرق التجوال التي تنظر إلى الأعلى في بنية المستند، مثل parentNode و nextNode. يجب ألا يكون الجذر فارغًا. |
| whatToShow | Int64 | العلم يحدد أنواع العقد التي قد تظهر في العرض المنطقي للشجرة التي يقدمها المتجول الشجري. راجع وصف NodeFilter للحصول على مجموعة القيم الممكنة لـ SHOW_. يمكن دمج هذه العلامات باستخدام OR. |
| مرشح | INodeFilter | NodeFilter لاستخدامه مع هذا TreeWalker، أو null للإشارة إلى عدم وجود مرشح. |

### قيمة الإرجاع

TreeWalker الذي تم إنشاؤه حديثًا.

### انظر أيضًا

* interface [ITreeWalker](../../itreewalker/)
* class [Node](../../../com.aspose.html.dom/node/)
* interface [INodeFilter](../../inodefilter/)
* interface [IDocumentTraversal](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)
