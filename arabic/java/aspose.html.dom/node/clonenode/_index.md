---
title: "Node.CloneNode"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة Node. تُعيد طريقة cloneNode في واجهة Node نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الشجرة الفرعية الموجودة داخل العقدة تُستنسخ أيضًا أم لا."
type: docs

url: /ar/java/com.aspose.html.dom/node/clonenode/
---
## CloneNode() {#clonenode}

طريقة cloneNode() لواجهة Node تُعيد نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الجزء الفرعي الموجود داخل العقدة يُستنسخ أيضًا أم لا.

نسخ عقدة ينسخ جميع سماتها وقيمها، بما في ذلك المستمعين الأصليين (المضمنين). لا ينسخ مستمعي الأحداث الذين تم إضافتهم باستخدام [`addEventListener()`](../../../com.aspose.html.dom.events/ieventtarget/addeventlistener/) أو الذين تم تعيينهم لخصائص العنصر (مثال: node.onclick = someFunction). بالإضافة إلى ذلك، بالنسبة لعنصر [`&lt;canvas&gt;`](../../../com.aspose.html/htmlcanvaselement/)، لا يتم نسخ الصورة المرسومة.

```java
public Node CloneNode()
```

### قيمة الإرجاع

العقدة الجديدة [`Node`](../) المستنسخة. العقدة المستنسخة لا تمتلك أبًا ولا تكون جزءًا من المستند، حتى تُضاف إلى عقدة أخرى هي جزء من المستند، باستخدام [`Node.appendChild()`](../appendchild/) أو طريقة مشابهة.

### انظر أيضًا

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## CloneNode(bool) {#clonenode_1}

طريقة cloneNode() لواجهة Node تُعيد نسخة مكررة من العقدة التي تم استدعاء هذه الطريقة عليها. يتحكم معاملها فيما إذا كان الجزء الفرعي الموجود داخل العقدة يُستنسخ أيضًا أم لا.

نسخ عقدة ينسخ جميع سماتها وقيمها، بما في ذلك المستمعين الأصليين (المضمنين). لا ينسخ مستمعي الأحداث الذين تم إضافتهم باستخدام [addEventListener()](M:com.aspose.html.dom.events.IEventTarget.AddEventListener(System.String,com.aspose.html.dom.events.IEventListener)) أو الذين تم تعيينهم لخصائص العنصر (مثال: node.onclick = someFunction). بالإضافة إلى ذلك، بالنسبة لعنصر [&lt;canvas&gt;](T:Aspose.Html.HTMLCanvasElement)، لا يتم نسخ الصورة المرسومة.

```java
public Node CloneNode(bool deep)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| deep | Boolean | إذا كان true، فإن العقدة وشجرتها الفرعية بالكامل، بما في ذلك النص الذي قد يكون في عقد الأطفال [`Text`](../../text/)، تُنسخ أيضًا. |

### قيمة الإرجاع

العقدة الجديدة [Node](T:com.aspose.html.dom.Node) المستنسخة. العقدة المستنسخة لا تمتلك أبًا ولا تكون جزءًا من المستند، حتى تُضاف إلى عقدة أخرى هي جزء من المستند، باستخدام [Node.appendChild()](M:com.aspose.html.dom.Node.AppendChild(com.aspose.html.dom.Node)) أو طريقة مشابهة.

### انظر أيضًا

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
