---
title: "MediaQueryList Class"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.window.MediaQueryList class. एक MediaQueryList ऑब्जेक्ट दस्तावेज़ पर लागू मीडिया क्वेरी की जानकारी संग्रहीत करता है, जो दस्तावेज़ की स्थिति के विरुद्ध तत्काल और इवेंट-ड्रिवेन मैचिंग दोनों का समर्थन करता है। CSSOM View Module विनिर्देशन देखें https//www.w3.org/TR/cssom-view/the-mediaquerylist-interface"
type: docs

url: /hi/java/com.aspose.html.window/mediaquerylist/
---
## MediaQueryList class

एक MediaQueryList ऑब्जेक्ट दस्तावेज़ पर लागू मीडिया क्वेरी की जानकारी संग्रहीत करता है, जो दस्तावेज़ की स्थिति के विरुद्ध त्वरित और इवेंट‑ड्रिवेन दोनों प्रकार की मैचिंग का समर्थन करता है। देखें CSSOM View Module स्पेसिफिकेशन: [https://www.w3.org/TR/cssom-view/#the-mediaquerylist-interface](https://www.w3.org/TR/cssom-view/#the-mediaquerylist-interface)

```java
public class MediaQueryList : EventTarget
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getDocument](../../com.aspose.html.window/mediaquerylist/document/) कॉन्टेक्स्ट ऑब्जेक्ट का संबंधित दस्तावेज़। |
| [getMatches](../../com.aspose.html.window/mediaquerylist/matches/) एक बूलियन मान जो true लौटाता है यदि दस्तावेज़ वर्तमान में मीडिया क्वेरी सूची से मेल खाता है, अन्यथा false। |
| [getMedia](../../com.aspose.html.window/mediaquerylist/media/) एक स्ट्रिंग जो सीरियलाइज़्ड मीडिया क्वेरी का प्रतिनिधित्व करती है। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | [`EventTarget `](../../com.aspose.html.dom/eventtarget/) इंटरफ़ेस की addEventListener() मेथड एक फ़ंक्शन सेट करती है जो निर्दिष्ट इवेंट लक्ष्य को पहुँचने पर कॉल किया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [addListener](../../com.aspose.html.window/mediaquerylist/addlistener/)(IEventListener) | MediaQueryList मैच स्थिति परिवर्तन इवेंट लिस्नर जोड़ें। |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | निर्दिष्ट [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) पर एक इवेंट डिस्पैच करता है, (सिंक्रोनस रूप से) प्रभावित EventListeners को उचित क्रम में बुलाता है। सामान्य इवेंट प्रोसेसिंग नियम (कैप्चरिंग और वैकल्पिक बबलींग चरण सहित) उन इवेंट्स पर भी लागू होते हैं जो मैन्युअली [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) के साथ डिस्पैच किए जाते हैं। |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ऐप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित हैं। |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeListener](../../com.aspose.html.window/mediaquerylist/removelistener/)(IEventListener) | MediaQueryList मैच स्थिति परिवर्तन इवेंट लिस्नर हटाएँ। |

## इवेंट्स

| नाम | विवरण |
| --- | --- |
| event [OnChange](../../com.aspose.html.window/mediaquerylist/onchange/) | इवेंट जो MediaQueryList पर तब फायर होता है जब मैच स्थिति बदलती है। |

### संबंधित देखें

* class [EventTarget](../../com.aspose.html.dom/eventtarget/)
* package [com.aspose.html.window](../../com.aspose.html.window/)
* package [Aspose.HTML](../../)
