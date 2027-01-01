---
title: "Element.AttachShadow"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "Element method. shadow root बनाता है और इसे वर्तमान element से जोड़ता है।"
type: docs

url: /hi/java/com.aspose.html.dom/element/attachshadow/
---
## Element.AttachShadow method

एक शैडो रूट बनाता है और उसे वर्तमान तत्व से संलग्न करता है।

```java
public ShadowRoot AttachShadow(ShadowRootMode mode)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| mode | ShadowRootMode | shadow root जिस मोड में बनाया जाएगा। |

### रिटर्न वैल्यू

बनाया गया [`ShadowRoot`](../../shadowroot/).

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| त्रुटि | NotSupportedError: Element shadow tree को समर्थन नहीं देता। |
| त्रुटि | InvalidStateError: तत्व में पहले से ही शैडो ट्री है। |

### संबंधित देखें

* class [ShadowRoot](../../shadowroot/)
* enum [ShadowRootMode](../../shadowrootmode/)
* class [Element](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
