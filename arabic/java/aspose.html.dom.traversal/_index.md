---
title: "com.aspose.html.dom.traversal"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "حزمة com.aspose.html.dom.traversal تحتوي على طرق تُنشئ iterators وtree-walkers للتنقل بين العناصر وتصفح عقدة وأطفالها بترتيب المستند."
type: docs

url: /ar/java/com.aspose.html.dom.traversal/
---
الحزمة **com.aspose.html.dom.traversal** تحتوي على طرق تُنشئ مكررات ومُتجولات شجرية للتنقل بين العناصر وتصفح عقدة وأطفالها بترتيب المستند.

## الواجهات

| واجهة | الوصف |
| --- | --- |
| [IDocumentTraversal](./idocumenttraversal/) | DocumentTraversal يحتوي على طرق تُنشئ iterators وtree-walkers لتصفح عقدة وأطفالها بترتيب المستند (عمق أولاً، تصفح مسبق، وهو ما يعادل الترتيب الذي تظهر فيه وسوم البداية في تمثيل النص للمستند). في DOMs التي تدعم ميزة Traversal، سيتم تنفيذ DocumentTraversal بواسطة نفس الكائنات التي تُنفّذ واجهة Document. |
| [IElementTraversal](./ielementtraversal/) | واجهة ElementTraversal هي مجموعة من السمات للقراءة فقط تسمح للمؤلف بالتنقل بسهولة بين العناصر في المستند. في التطبيقات المتوافقة مع Element Traversal، يجب على جميع الكائنات التي تُنفّذ Element أن تُنفّذ أيضًا واجهة ElementTraversal. |
| [INodeFilter](./inodefilter/) | الفلاتر هي كائنات تعرف كيفية \"تصفية\" العقد. إذا تم إعطاء NodeIterator أو TreeWalker كائن NodeFilter، فإنها تطبق الفلتر قبل إرجاع العقدة التالية. إذا قال الفلتر بقبول العقدة، فإن منطق التصفح يُعيدها؛ وإلا، يبحث التصفح عن العقدة التالية ويتظاهر أن العقدة المرفوضة غير موجودة. |
| [INodeIterator](./inodeiterator/) | يُستخدم الـ iterators للانتقال عبر مجموعة من العقد، مثل مجموعة العقد في NodeList، أو الشجرة الفرعية للمستند التي تحكمها عقدة معينة، أو نتائج استعلام، أو أي مجموعة أخرى من العقد. تُحدَّد مجموعة العقد التي سيتم تكرارها بواسطة تنفيذ NodeIterator. يحدد DOM Level 2 تنفيذًا واحدًا لـ NodeIterator لتصفح شجرة المستند بترتيب المستند. تُنشأ مثيلات هذه الـ iterators عن طريق استدعاء DocumentTraversal .createNodeIterator(). |
| [ITraversal](./itraversal/) | يُستخدم الـ iterators للانتقال عبر مجموعة من العقد، مثل مجموعة العقد في NodeList، أو الشجرة الفرعية للمستند التي تحكمها عقدة معينة، أو نتائج استعلام، أو أي مجموعة أخرى من العقد. تُحدَّد مجموعة العقد التي سيتم تكرارها بواسطة تنفيذ NodeIterator. يحدد DOM Level 2 تنفيذًا واحدًا لـ NodeIterator لتصفح شجرة المستند بترتيب المستند. تُنشأ مثيلات هذه الـ iterators عن طريق استدعاء DocumentTraversal .createNodeIterator(). |
| [ITreeWalker](./itreewalker/) | يتم استخدام كائنات TreeWalker للتنقل في شجرة المستند أو شجرة فرعية باستخدام عرض المستند المحدد بواسطة أعلام whatToShow والفلاتر (إن وجدت). أي دالة تقوم بالتنقل باستخدام TreeWalker ستدعم تلقائيًا أي عرض يتم تعريفه بواسطة TreeWalker. |
