---
title: "SVGListBase-1.InsertItemBefore"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "SVGListBase मेथड। निर्दिष्ट स्थिति पर सूची में एक नया आइटम सम्मिलित करता है। पहला आइटम संख्या 0 है।"
type: docs

url: /hi/java/com.aspose.html.dom.svg.collections/svglistbase-1/insertitembefore/
---
## SVGListBase&lt;T&gt;.InsertItemBefore method

निर्दिष्ट स्थिति पर सूची में एक नया आइटम सम्मिलित करता है। पहला आइटम संख्या 0 है।

```java
public T InsertItemBefore(T newItem, ulong index)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| newItem | T | सूची में सम्मिलित किए जाने वाला आइटम। |
| index | UInt64 | नए आइटम को सम्मिलित करने से पहले वाले आइटम का इंडेक्स। पहला आइटम संख्या 0 है। यदि इंडेक्स 0 के बराबर है, तो नया आइटम सूची के सामने सम्मिलित किया जाता है। यदि इंडेक्स numberOfItems के बराबर या उससे अधिक है, तो नया आइटम सूची के अंत में जोड़ा जाता है। |

### रिटर्न वैल्यू

सम्मिलित किया गया आइटम।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | कोड [`NO_MODIFICATION_ALLOWED_ERR`](../../../com.aspose.html.dom/domexception/no_modification_allowed_err/). तब उठाया जाता है जब सूची को संशोधित नहीं किया जा सकता। |

### संबंधित देखें

* class [SVGListBase&lt;T&gt;](../)
* package [com.aspose.html.dom.svg.collections](../../../com.aspose.html.dom.svg.collections/)
* package [Aspose.HTML](../../../)
