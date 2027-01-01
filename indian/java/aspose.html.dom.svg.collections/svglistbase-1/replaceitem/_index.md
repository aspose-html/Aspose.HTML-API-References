---
title: "SVGListBase-1.ReplaceItem"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "SVGListBase मेथड। सूची में मौजूदा आइटम को एक नए आइटम से बदलता है।"
type: docs

url: /hi/java/com.aspose.html.dom.svg.collections/svglistbase-1/replaceitem/
---
## SVGListBase&lt;T&gt;.ReplaceItem method

सूची में मौजूदा आइटम को एक नए आइटम से बदलता है।

```java
public T ReplaceItem(T newItem, ulong index)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| newItem | T | सूची में सम्मिलित किए जाने वाला आइटम। |
| index | UInt64 | उस आइटम का इंडेक्स जिसे बदलना है। पहला आइटम संख्या 0 है। |

### रिटर्न वैल्यू

सम्मिलित किया गया आइटम।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | कोड [`NO_MODIFICATION_ALLOWED_ERR`](../../../com.aspose.html.dom/domexception/no_modification_allowed_err/). तब उठाया जाता है जब सूची को संशोधित नहीं किया जा सकता। |
| [dOMException](../../../com.aspose.html.dom/domexception/) | कोड [`INDEX_SIZE_ERR`](../../../com.aspose.html.dom/domexception/index_size_err/). तब उठाया जाता है जब इंडेक्स संख्या numberOfItems के बराबर या उससे अधिक हो। |

### संबंधित देखें

* class [SVGListBase&lt;T&gt;](../)
* package [com.aspose.html.dom.svg.collections](../../../com.aspose.html.dom.svg.collections/)
* package [Aspose.HTML](../../../)
