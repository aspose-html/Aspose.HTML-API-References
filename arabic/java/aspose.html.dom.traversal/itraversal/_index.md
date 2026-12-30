---
title: "واجهة ITraversal"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "واجهة com.aspose.html.dom.traversal.ITraversal. تُستخدم المتكررات للتنقل عبر مجموعة من العقد مثل مجموعة العقد في NodeList، شجرة المستند التي يتحكم فيها عقدة معينة، نتائج استعلام أو أي مجموعة أخرى من العقد. يتم تحديد مجموعة العقد التي سيتم تكرارها بواسطة تنفيذ NodeIterator. يحدد DOM Level 2 تنفيذًا واحدًا لـ NodeIterator لتجوال المستند بترتيب المستند. يتم إنشاء مثيلات هذه المتكررات عن طريق استدعاء DocumentTraversal .createNodeIterator"
type: docs

url: /ar/java/com.aspose.html.dom.traversal/itraversal/
---
## ITraversal interface

يُستخدم الـ iterators للانتقال عبر مجموعة من العقد، مثل مجموعة العقد في NodeList، أو الشجرة الفرعية للمستند التي تحكمها عقدة معينة، أو نتائج استعلام، أو أي مجموعة أخرى من العقد. تُحدَّد مجموعة العقد التي سيتم تكرارها بواسطة تنفيذ NodeIterator. يحدد DOM Level 2 تنفيذًا واحدًا لـ NodeIterator لتصفح شجرة المستند بترتيب المستند. تُنشأ مثيلات هذه الـ iterators عن طريق استدعاء DocumentTraversal .createNodeIterator().

انظر أيضًا إلى [Document object Model (DOM) Level 2 Traversal and Range Specification](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113). @since DOM Level 2

```java
public interface ITraversal : IDisposable
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getFilter](../../com.aspose.html.dom.traversal/itraversal/filter/) الـ NodeFilter المستخدم لتصفية العقد. |
| [getRoot](../../com.aspose.html.dom.traversal/itraversal/root/) عقدة الجذر لـ NodeIterator، كما تم تحديدها عند إنشائه. |
| [getWhatToShow](../../com.aspose.html.dom.traversal/itraversal/whattoshow/) تحدد هذه الخاصية أي أنواع العقد التي تُعرض عبر المتكرر. مجموعة الثوابت المتاحة معرفة في واجهة NodeFilter. العقد التي لا يقبلها whatToShow سيتم تخطيها، لكن قد تُؤخذ أبناؤها في الاعتبار. لاحظ أن هذا التخطي له أولوية على الفلتر، إن وجد. |

### انظر أيضًا

* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
