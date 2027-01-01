---
title: "INodeIterator.NextNode"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "INodeIterator मेथड। सेट में अगला नोड लौटाता है और सेट में इटररेटर की स्थिति को आगे बढ़ाता है। जब एक NodeIterator बनाया जाता है, तो nextNode की पहली कॉल सेट में पहला नोड लौटाती है।"
type: docs

url: /hi/java/com.aspose.html.dom.traversal/inodeiterator/nextnode/
---
## INodeIterator.NextNode method

सेट में अगला नोड लौटाता है और सेट में इटरेटर की स्थिति को आगे बढ़ाता है। एक NodeIterator बन जाने के बाद, nextNode() का पहला कॉल सेट में पहला नोड लौटाता है।

```java
public Node NextNode()
```

### रिटर्न वैल्यू

सेट में इटररेट किए जा रहे अगला नोड, या यदि उस सेट में और सदस्य नहीं हैं तो null।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | INVALID_STATE_ERR: यदि इस मेथड को डिटैच मेथड को बुलाने के बाद कॉल किया जाता है तो उत्पन्न होता है। |

### संबंधित देखें

* class [Node](../../../com.aspose.html.dom/node/)
* interface [INodeIterator](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)
