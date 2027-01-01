---
title: "IEventTarget.AddEventListener"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "IEventTarget मेथड। EventTarget मेथड addEventListener एक फ़ंक्शन सेट करता है जो तब कॉल किया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को डिलीवर किया जाएगा।"
type: docs

url: /hi/java/com.aspose.html.dom.events/ieventtarget/addeventlistener/
---
## AddEventListener(String, IEventListener) {#addeventlistener}

EventTarget मेथड addEventListener() एक फ़ंक्शन सेट करता है जो तब कॉल किया जाएगा जब भी निर्दिष्ट इवेंट लक्ष्य को प्रदान किया जाता है।

सामान्य लक्ष्य Element, Document, और Window होते हैं, लेकिन लक्ष्य कोई भी ऑब्जेक्ट हो सकता है जो इवेंट्स को सपोर्ट करता हो (जैसे XMLHttpRequest)।

```java
public void AddEventListener(String type, IEventListener listener)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| type | String | एक केस‑सेंसिटिव स्ट्रिंग जो सुनने के लिए इवेंट प्रकार को दर्शाती है। |
| लिस्नर | IEventListener | एक इंटरफ़ेस लेता है जिसे उपयोगकर्ता ने लागू किया हो, जिसमें वह मेथड्स होते हैं जिन्हें इवेंट होने पर कॉल किया जाएगा। |

## टिप्पणियाँ

यदि **an** को **is** में जोड़ा जाता है जबकि वह इवेंट प्रोसेस कर रहा हो, तो यह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा लेकिन इवेंट फ्लो के बाद के चरण, जैसे बबलिंग चरण में ट्रिगर हो सकता है। यदि समान पैरामीटरों के साथ कई समान Event Listeners एक ही **with** पर पंजीकृत किए गए हैं, तो डुप्लिकेट इंस्टेंस को त्याग दिया जाता है। वे इवेंट को दो बार कॉल नहीं करते और क्योंकि वे त्याग दिए गए हैं, उन्हें मेथड के साथ हटाने की आवश्यकता नहीं है।

### संबंधित देखें

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener, bool) {#addeventlistener_1}

EventTarget मेथड addEventListener() एक फ़ंक्शन सेट करता है जो तब कॉल किया जाएगा जब भी निर्दिष्ट इवेंट लक्ष्य को प्रदान किया जाता है।

सामान्य लक्ष्य Element, Document, और Window होते हैं, लेकिन लक्ष्य कोई भी ऑब्जेक्ट हो सकता है जो इवेंट्स को सपोर्ट करता हो (जैसे XMLHttpRequest)।

```java
public void AddEventListener(String type, IEventListener listener, bool useCapture)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| type | String | एक केस‑सेंसिटिव स्ट्रिंग जो सुनने के लिए इवेंट प्रकार को दर्शाती है। |
| लिस्नर | IEventListener | एक इंटरफ़ेस लेता है जिसे उपयोगकर्ता ने लागू किया हो, जिसमें वह मेथड्स होते हैं जिन्हें इवेंट होने पर कॉल किया जाएगा। |
| useCapture | Boolean | यदि true है, तो useCapture दर्शाता है कि उपयोगकर्ता कैप्चर शुरू करना चाहता है। कैप्चर शुरू करने के बाद, निर्दिष्ट प्रकार के सभी इवेंट्स को पहले पंजीकृत **before** को डिस्पैच किया जाएगा, फिर ट्री में उनके नीचे स्थित किसी भी Event Targets को। ट्री के माध्यम से ऊपर की ओर बबलिंग करने वाले इवेंट्स **to** को कैप्चर उपयोग करने के लिए ट्रिगर नहीं करेंगे। |

## टिप्पणियाँ

यदि **an** को **is** में जोड़ा जाता है जबकि वह इवेंट प्रोसेस कर रहा हो, तो यह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा लेकिन इवेंट फ्लो के बाद के चरण, जैसे बबलिंग चरण में ट्रिगर हो सकता है। यदि समान पैरामीटरों के साथ कई समान Event Listeners एक ही **with** पर पंजीकृत किए गए हैं, तो डुप्लिकेट इंस्टेंस को त्याग दिया जाता है। वे इवेंट को दो बार कॉल नहीं करते और क्योंकि वे त्याग दिए गए हैं, उन्हें मेथड के साथ हटाने की आवश्यकता नहीं है।

### संबंधित देखें

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
