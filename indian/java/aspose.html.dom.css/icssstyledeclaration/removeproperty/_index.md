---
title: "ICSSStyleDeclaration.RemoveProperty"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "ICSSStyleDeclaration मेथड। CSSStyleDeclaration.removeProperty मेथड इंटरफ़ेस एक CSS स्टाइल घोषणा ऑब्जेक्ट से प्रॉपर्टी को हटाता है।"
type: docs

url: /hi/java/com.aspose.html.dom.css/icssstyledeclaration/removeproperty/
---
## ICSSStyleDeclaration.RemoveProperty method

CSSStyleDeclaration.removeProperty() मेथड इंटरफ़ेस CSS स्टाइल घोषणा ऑब्जेक्ट से एक प्रॉपर्टी को हटाता है।

```java
public String RemoveProperty(String propertyName)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| propertyName | String | `propertyName` एक स्ट्रिंग है जो हटाई जाने वाली प्रॉपर्टी का नाम दर्शाती है। ध्यान दें कि बहु‑शब्दीय प्रॉपर्टी नाम हाइफ़न से जुड़े होते हैं, कैमेल‑केस नहीं। |

### रिटर्न वैल्यू

`oldValue` एक DOMString है जो प्रॉपर्टी को हटाने से पहले उसके मान के बराबर है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| DOMException | NO_MODIFICATION_ALLOWED_ERR: यदि प्रॉपर्टी या घोषणा ब्लॉक केवल‑पढ़ने योग्य है। |

### संबंधित देखें

* interface [ICSSStyleDeclaration](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
