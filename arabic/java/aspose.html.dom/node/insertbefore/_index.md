---
title: "Node.InsertBefore"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة العقدة. طريقة insertBefore في واجهة Node تُدرج عقدة قبل عقدة مرجعية كابن لعقدة أصل محددة."
type: docs

url: /ar/java/com.aspose.html.dom/node/insertbefore/
---
## Node.InsertBefore method

طريقة insertBefore() لواجهة Node تُدرج عقدة قبل عقدة مرجعية كطفل لعقدة أصل محددة.

إذا كانت العقدة المعطاة موجودة بالفعل في المستند، فإن insertBefore() تنقلها من موقعها الحالي إلى الموقع الجديد. (أي أنها ستُزال تلقائيًا من الأصل الحالي قبل إلحاقها بالأصل الجديد المحدد.)

هذا يعني أن العقدة لا يمكن أن تكون في موقعين من المستند في آن واحد.

```java
public Node InsertBefore(Node node, Node child)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| عقدة | Node | العقدة التي سيتم إدراجها. |
| عنصر | Node | العقدة التي يُدرج قبلها newNode. إذا كانت هذه null، فسيُدرج newNode في نهاية العقد الفرعية للعقدة. |

### قيمة الإرجاع

تُعيد الطفل المضاف (ما لم يكن newNode هو [`DocumentFragment`](../../documentfragment/)، وفي هذه الحالة تُعاد [`DocumentFragment`](../../documentfragment/) الفارغة).

### انظر أيضًا

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
