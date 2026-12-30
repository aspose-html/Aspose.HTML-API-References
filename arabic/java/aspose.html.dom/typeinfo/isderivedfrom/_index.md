---
title: "TypeInfo.IsDerivedFrom"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة TypeInfo. تُعيد هذه الطريقة ما إذا كان هناك اشتقاق بين تعريف النوع المرجعي أي TypeInfo الذي تُستدعى عليه الطريقة وتعريف النوع الآخر أي الذي يُمرَّر كمعامل"
type: docs

url: /ar/java/com.aspose.html.dom/typeinfo/isderivedfrom/
---
## TypeInfo.IsDerivedFrom method

تُعيد هذه الطريقة ما إذا كان هناك اشتقاق بين تعريف نوع المرجع، أي TypeInfo التي تُستدعى عليها الطريقة، وتعريف النوع الآخر، أي ذلك الممرَّر كمعامل.

```java
public bool IsDerivedFrom(String typeNamespaceArg, String typeNameArg, ulong derivationMethod)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| typeNamespaceArg | سلسلة | حزمة تعريف النوع الآخر |
| typeNameArg | سلسلة | اسم تعريف النوع الآخر. |
| derivationMethod | UInt64 | نوع الاشتقاق والشروط المطبقة بين نوعين، كما هو موضح في قائمة الثوابت المقدمة في هذه الواجهة. |

### قيمة الإرجاع

إذا كان مخطط المستند DTD أو لا يوجد مخطط مرتبط بالمستند، ستُعيد هذه الطريقة دائمًا false. إذا كان مخطط المستند XML Schema، ستُعيد الطريقة true إذا كان تعريف النوع المرجعي مشتقًا من تعريف النوع الآخر وفقًا لمعلمة الاشتقاق. إذا كانت قيمة المعلمة 0 (لم يتم تعيين أي بت إلى 1 لمعلمة derivationMethod)، ستُعيد الطريقة true إذا كان يمكن الوصول إلى تعريف النوع الآخر عن طريق تكرار أي تركيبة من {base type definition}، {item type definition} أو {member type definitions} من تعريف النوع المرجعي.

### انظر أيضًا

* class [TypeInfo](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
