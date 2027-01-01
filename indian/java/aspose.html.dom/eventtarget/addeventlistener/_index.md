---
title: "EventTarget.AddEventListener"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "EventTarget मेथड। EventTarget इंटरफ़ेस का addEventListener मेथड एक फ़ंक्शन सेट करता है जिसे निर्दिष्ट इवेंट लक्ष्य पर पहुँचने पर कॉल किया जाएगा"
type: docs

url: /hi/java/com.aspose.html.dom/eventtarget/addeventlistener/
---
## AddEventListener(String, DOMEventHandler, bool) {#addeventlistener}

addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा।

यह काम करता है फ़ंक्शन या ऐसा ऑब्जेक्ट जोड़कर जो [EventListener](T:com.aspose.html.dom.events.IEventListener) को लागू करता है, निर्दिष्ट इवेंट प्रकार के इवेंट लिस्नर्स की सूची में, उस EventTarget पर जिस पर इसे कॉल किया गया है। यदि फ़ंक्शन या ऑब्जेक्ट पहले से इस लक्ष्य के इवेंट लिस्नर्स की सूची में मौजूद है, तो उन्हें दूसरी बार नहीं जोड़ा जाता।

```java
public void AddEventListener(String type, DOMEventHandler handler, bool useCapture)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| type | String | इवेंट प्रकार जिसके लिए उपयोगकर्ता पंजीकरण कर रहा है |
| हैंडलर | DOMEventHandler | इवेंट होने पर कॉल किया जाने वाला एक फ़ंक्शन लेता है। |
| useCapture | Boolean | यदि true है, तो useCapture दर्शाता है कि उपयोगकर्ता कैप्चर शुरू करना चाहता है। कैप्चर शुरू करने के बाद, निर्दिष्ट प्रकार के सभी इवेंट्स को पहले पंजीकृत **before** को डिस्पैच किया जाएगा, फिर ट्री में उनके नीचे स्थित किसी भी Event Targets को। ट्री के माध्यम से ऊपर की ओर बबलिंग करने वाले इवेंट्स **to** को कैप्चर उपयोग करने के लिए ट्रिगर नहीं करेंगे। |

## टिप्पणियाँ

यदि **an** को **is** में जोड़ा जाता है जबकि वह इवेंट प्रोसेस कर रहा हो, तो यह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा लेकिन इवेंट फ्लो के बाद के चरण, जैसे बबलिंग चरण में ट्रिगर हो सकता है। यदि समान पैरामीटरों के साथ कई समान Event Listeners एक ही **with** पर पंजीकृत किए गए हैं, तो डुप्लिकेट इंस्टेंस को त्याग दिया जाता है। वे इवेंट को दो बार कॉल नहीं करते और क्योंकि वे त्याग दिए गए हैं, उन्हें मेथड के साथ हटाने की आवश्यकता नहीं है।

### संबंधित देखें

* delegate [DOMEventHandler](../../../com.aspose.html.dom.events/domeventhandler/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener) {#addeventlistener_1}

[`EventTarget `](../) इंटरफ़ेस की addEventListener() मेथड एक फ़ंक्शन सेट करती है जिसे निर्दिष्ट इवेंट लक्ष्य पर पहुँचने पर कॉल किया जाएगा।

यह काम करता है फ़ंक्शन या ऐसा ऑब्जेक्ट जोड़कर जो [`EventListener`](../../../com.aspose.html.dom.events/ieventlistener/) को लागू करता है, निर्दिष्ट इवेंट प्रकार के इवेंट लिस्नर्स की सूची में, उस EventTarget पर जिस पर इसे कॉल किया गया है। यदि फ़ंक्शन या ऑब्जेक्ट पहले से इस लक्ष्य के इवेंट लिस्नर्स की सूची में मौजूद है, तो उन्हें दूसरी बार नहीं जोड़ा जाता।

```java
public void AddEventListener(String type, IEventListener listener)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| type | String | इवेंट प्रकार जिसके लिए उपयोगकर्ता पंजीकरण कर रहा है |
| लिस्नर | IEventListener | एक इंटरफ़ेस लेता है जिसे उपयोगकर्ता ने लागू किया हो, जिसमें वह मेथड्स होते हैं जिन्हें इवेंट होने पर कॉल किया जाएगा। |

## टिप्पणियाँ

यदि **an** को **is** में जोड़ा जाता है जबकि वह इवेंट प्रोसेस कर रहा हो, तो यह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा लेकिन इवेंट फ्लो के बाद के चरण, जैसे बबलिंग चरण में ट्रिगर हो सकता है। यदि समान पैरामीटरों के साथ कई समान Event Listeners एक ही **with** पर पंजीकृत किए गए हैं, तो डुप्लिकेट इंस्टेंस को त्याग दिया जाता है। वे इवेंट को दो बार कॉल नहीं करते और क्योंकि वे त्याग दिए गए हैं, उन्हें मेथड के साथ हटाने की आवश्यकता नहीं है।

### संबंधित देखें

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener, bool) {#addeventlistener_2}

addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा।

यह काम करता है फ़ंक्शन या ऐसा ऑब्जेक्ट जोड़कर जो [EventListener](T:com.aspose.html.dom.events.IEventListener) को लागू करता है, निर्दिष्ट इवेंट प्रकार के इवेंट लिस्नर्स की सूची में, उस EventTarget पर जिस पर इसे कॉल किया गया है। यदि फ़ंक्शन या ऑब्जेक्ट पहले से इस लक्ष्य के इवेंट लिस्नर्स की सूची में मौजूद है, तो उन्हें दूसरी बार नहीं जोड़ा जाता।

```java
public void AddEventListener(String type, IEventListener listener, bool useCapture)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| type | String | इवेंट प्रकार जिसके लिए उपयोगकर्ता पंजीकरण कर रहा है |
| लिस्नर | IEventListener | एक इंटरफ़ेस लेता है जिसे उपयोगकर्ता ने लागू किया हो, जिसमें वह मेथड्स होते हैं जिन्हें इवेंट होने पर कॉल किया जाएगा। |
| useCapture | Boolean | यदि true है, तो useCapture दर्शाता है कि उपयोगकर्ता कैप्चर शुरू करना चाहता है। कैप्चर शुरू करने के बाद, निर्दिष्ट प्रकार के सभी इवेंट्स को पहले पंजीकृत **before** को डिस्पैच किया जाएगा, फिर ट्री में उनके नीचे स्थित किसी भी Event Targets को। ट्री के माध्यम से ऊपर की ओर बबलिंग करने वाले इवेंट्स **to** को कैप्चर उपयोग करने के लिए ट्रिगर नहीं करेंगे। |

## टिप्पणियाँ

यदि **an** को **is** में जोड़ा जाता है जबकि वह इवेंट प्रोसेस कर रहा हो, तो यह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा लेकिन इवेंट फ्लो के बाद के चरण, जैसे बबलिंग चरण में ट्रिगर हो सकता है। यदि समान पैरामीटरों के साथ कई समान Event Listeners एक ही **with** पर पंजीकृत किए गए हैं, तो डुप्लिकेट इंस्टेंस को त्याग दिया जाता है। वे इवेंट को दो बार कॉल नहीं करते और क्योंकि वे त्याग दिए गए हैं, उन्हें मेथड के साथ हटाने की आवश्यकता नहीं है।

### संबंधित देखें

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
