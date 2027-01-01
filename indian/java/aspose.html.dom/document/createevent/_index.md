---
title: "Document.CreateEvent"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "Document मेथड। कार्यान्वयन द्वारा समर्थित प्रकार का इवेंट बनाता है।"
type: docs

url: /hi/java/com.aspose.html.dom/document/createevent/
---
## Document.CreateEvent method

कार्यक्रम द्वारा समर्थित प्रकार की एक [`Event`](../../../com.aspose.html.dom.events/event/) बनाता है।

```java
public Event CreateEvent(String eventType)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| eventType | String | eventType पैरामीटर यह निर्दिष्ट करता है कि कौन से [`Event`](../../../com.aspose.html.dom.events/event/) इंटरफ़ेस को बनाया जाना है। यदि निर्दिष्ट [`Event`](../../../com.aspose.html.dom.events/event/) इंटरफ़ेस कार्यान्वयन द्वारा समर्थित है तो यह मेथड अनुरोधित इंटरफ़ेस प्रकार का नया [`Event`](../../../com.aspose.html.dom.events/event/) लौटाएगा। यदि [`Event`](../../../com.aspose.html.dom.events/event/) को [`DispatchEvent`](../../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) मेथड के माध्यम से डिस्पैच किया जाना है तो निर्माण के बाद उपयुक्त [`InitEvent`](../../../com.aspose.html.dom.events/event/initevent/) मेथड को कॉल करना आवश्यक है ताकि [`Event`](../../../com.aspose.html.dom.events/event/)'s मानों को प्रारंभ किया जा सके। |

### रिटर्न वैल्यू

नया निर्मित [`Event`](../../../com.aspose.html.dom.events/event/)

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [dOMException](../../domexception/) | NOT_SUPPORTED_ERR: यदि कार्यान्वयन अनुरोधित [`Event`](../../../com.aspose.html.dom.events/event/) इंटरफ़ेस के प्रकार को समर्थन नहीं देता है तो उत्पन्न होता है |

### संबंधित देखें

* class [Event](../../../com.aspose.html.dom.events/event/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
