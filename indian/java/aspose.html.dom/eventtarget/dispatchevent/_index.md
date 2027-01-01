---
title: "EventTarget.DispatchEvent"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "EventTarget मेथड। निर्दिष्ट EventTarget पर इवेंट को सिंक्रोनस रूप से डिस्पैच करता है, जिससे प्रभावित EventListeners उचित क्रम में बुलाए जाते हैं। सामान्य इवेंट प्रोसेसिंग नियम, जिसमें कैप्चरिंग और वैकल्पिक बबलींग चरण शामिल हैं, मैन्युअली dispatchEvent के साथ डिस्पैच किए गए इवेंट्स पर भी लागू होते हैं।"
type: docs

url: /hi/java/com.aspose.html.dom/eventtarget/dispatchevent/
---
## EventTarget.DispatchEvent method

निर्दिष्ट [`EventTarget`](../../../com.aspose.html.dom.events/ieventtarget/) पर एक इवेंट डिस्पैच करता है, (सिंक्रोनस रूप से) प्रभावित EventListeners को उचित क्रम में बुलाता है। सामान्य इवेंट प्रोसेसिंग नियम (जिसमें कैप्चरिंग और वैकल्पिक बबलींग चरण शामिल हैं) मैन्युअली [`dispatchEvent()`](../../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) के साथ डिस्पैच किए गए इवेंट्स पर भी लागू होते हैं।

```java
public bool DispatchEvent(Event @event)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| इवेंट | इवेंट | इवेंट को प्रोसेस करने के लिए उपयोग किए जाने वाले इवेंट प्रकार, व्यवहार और संदर्भात्मक जानकारी को निर्दिष्ट करता है। |

### रिटर्न वैल्यू

रिटर्न वैल्यू यह दर्शाती है कि इवेंट को हैंडल करने वाले किसी भी लिस्नर को कॉल किया गया था या नहीं। यदि कॉल किया गया हो तो मान false होता है, अन्यथा मान true होता है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [dOMException](../../domexception/) |  |

## टिप्पणियाँ

इवेंट का लक्ष्य वह ऑब्जेक्ट है जिस पर इसे कॉल किया जाता है।

### संबंधित देखें

* class [Event](../../../com.aspose.html.dom.events/event/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
