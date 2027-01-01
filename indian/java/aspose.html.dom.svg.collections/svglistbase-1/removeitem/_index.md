---
title: "SVGListBase-1.RemoveItem"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "SVGListBase मेथड। सूची से मौजूदा आइटम हटाता है।"
type: docs

url: /hi/java/com.aspose.html.dom.svg.collections/svglistbase-1/removeitem/
---
## SVGListBase&lt;T&gt;.RemoveItem method

सूची से एक मौजूदा आइटम हटाता है।

```java
public T RemoveItem(ulong index)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| index | UInt64 | हटाने वाले आइटम का इंडेक्स। पहला आइटम संख्या 0 है। |

### रिटर्न वैल्यू

हटाया गया आइटम।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | कोड [`NO_MODIFICATION_ALLOWED_ERR`](../../../com.aspose.html.dom/domexception/no_modification_allowed_err/). तब उठाया जाता है जब सूची को संशोधित नहीं किया जा सकता। |
| [dOMException](../../../com.aspose.html.dom/domexception/) | कोड [`INDEX_SIZE_ERR`](../../../com.aspose.html.dom/domexception/index_size_err/). तब उठाया जाता है जब इंडेक्स संख्या numberOfItems के बराबर या उससे अधिक हो। |

### संबंधित देखें

* class [SVGListBase&lt;T&gt;](../)
* package [com.aspose.html.dom.svg.collections](../../../com.aspose.html.dom.svg.collections/)
* package [Aspose.HTML](../../../)
