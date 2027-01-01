---
title: "Node.RemoveChild"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "Node method. Node इंटरफ़ेस की removeChild मेथड DOM से एक चाइल्ड नोड को हटाती है और हटाए गए नोड को लौटाती है"
type: docs

url: /hi/java/com.aspose.html.dom/node/removechild/
---
## Node.RemoveChild method

Node इंटरफ़ेस का removeChild() मेथड DOM से एक चाइल्ड नोड हटाता है और हटाए गए नोड को लौटाता है।

ध्यान दें: जब तक हटाए गए चाइल्ड पर एक रेफ़रेंस रखा जाता है, वह मेमोरी में मौजूद रहता है, लेकिन अब DOM का हिस्सा नहीं रहता। इसे कोड में बाद में फिर से उपयोग किया जा सकता है। यदि removeChild() का रिटर्न वैल्यू संग्रहीत नहीं किया जाता, और कोई अन्य रेफ़रेंस नहीं रखा जाता, तो यह थोड़े समय बाद स्वचालित रूप से मेमोरी से हटा दिया जाएगा।

```java
public Node RemoveChild(Node child)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| child | Node | एक [`Node`](../) जो DOM से हटाए जाने वाला चाइल्ड नोड है। |

### रिटर्न वैल्यू

`[`Node.cloneNode()`](../clonenode/)` के विपरीत, रिटर्न वैल्यू उस पर जुड़े हुए [`EventListener`](../../../com.aspose.html.dom.events/ieventlistener/) ऑब्जेक्ट्स को संरक्षित रखती है।

### संबंधित देखें

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
