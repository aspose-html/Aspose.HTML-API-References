---
title: "ICSSStyleDeclaration.GetPropertyCSSValue"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "ICSSStyleDeclaration मेथड। इसका उपयोग इस घोषणा ब्लॉक के भीतर स्पष्ट रूप से सेट की गई CSS प्रॉपर्टी के मान का ऑब्जेक्ट प्रतिनिधित्व प्राप्त करने के लिए किया जाता है। यदि प्रॉपर्टी शॉर्टहैंड प्रॉपर्टी है तो यह मेथड Null लौटाता है। शॉर्टहैंड प्रॉपर्टी मान केवल स्ट्रिंग्स के रूप में getPropertyValue और setProperty मेथड्स का उपयोग करके ही एक्सेस और संशोधित किए जा सकते हैं।"
type: docs

url: /hi/java/com.aspose.html.dom.css/icssstyledeclaration/getpropertycssvalue/
---
## ICSSStyleDeclaration.GetPropertyCSSValue method

यदि इस घोषणा ब्लॉक में कोई CSS प्रॉपर्टी स्पष्ट रूप से सेट की गई है, तो उसकी मान की ऑब्जेक्ट प्रतिनिधित्व प्राप्त करने के लिए उपयोग किया जाता है। यदि प्रॉपर्टी शॉर्टहैंड प्रॉपर्टी है तो यह मेथड null लौटाता है। शॉर्टहैंड प्रॉपर्टी मानों को केवल स्ट्रिंग्स के रूप में एक्सेस और संशोधित किया जा सकता है, getPropertyValue और setProperty मेथड्स का उपयोग करके।

```java
public CSSValue GetPropertyCSSValue(String propertyName)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| propertyName | String | propertyName एक String है जो प्राप्त किए जाने वाले प्रॉपर्टी नाम का प्रतिनिधित्व करती है। |

### रिटर्न वैल्यू

value एक CSSValue है जिसमें प्रॉपर्टी के लिए CSS मान होता है। यदि कोई मान नहीं है, तो Null लौटाता है।

### संबंधित देखें

* class [CSSValue](../../cssvalue/)
* interface [ICSSStyleDeclaration](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
