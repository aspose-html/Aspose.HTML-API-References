---
title: "IEventListener इंटरफ़ेस"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.events.IEventListener इंटरफ़ेस। यह इंटरफ़ेस इवेंट्स को संभालने की मुख्य विधि है। उपयोगकर्ता इस इंटरफ़ेस को लागू करते हैं और किसी विधि का उपयोग करके अपना लिस्नर पंजीकृत करते हैं। उपयोगकर्ताओं को लिस्नर के उपयोग समाप्त होने के बाद इसे हटाना भी चाहिए।"
type: docs

url: /hi/java/com.aspose.html.dom.events/ieventlistener/
---
## IEventListener interface

इंटरफ़ेस इवेंट्स को संभालने की मुख्य विधि है। उपयोगकर्ता इंटरफ़ेस को लागू करते हैं और विधि का उपयोग करके अपना लिस्नर पंजीकृत करते हैं। उपयोगकर्ताओं को लिस्नर का उपयोग समाप्त करने के बाद उसे हटाना भी चाहिए।

```java
public interface IEventListener
```

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [handleEvent](../../com.aspose.html.dom.events/ieventlistener/handleevent/)(Event) | यह विधि तब कॉल की जाती है जब भी उस प्रकार का इवेंट होता है जिसके लिए इंटरफ़ेस पंजीकृत किया गया था। |

## टिप्पणियाँ

जब किसी Node को cloneNode विधि से कॉपी किया जाता है तो स्रोत Node से जुड़े Event Listeners कॉपी किए गए Node में नहीं जुड़ते। यदि उपयोगकर्ता चाहता है कि वही Event Listeners नई बनाई गई कॉपी में जोड़ें, तो उसे उन्हें मैन्युअल रूप से जोड़ना होगा।

### संबंधित देखें

* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
