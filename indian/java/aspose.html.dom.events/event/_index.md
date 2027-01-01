---
title: "Event क्लास"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.events.Event क्लास। यह इवेंट के बारे में संदर्भात्मक जानकारी प्रदान करने के लिए उपयोग किया जाता है जो इवेंट को प्रोसेस करने वाले हैंडलर को देती है।"
type: docs

url: /hi/java/com.aspose.html.dom.events/event/
---
## Event class

यह इवेंट को प्रोसेस करने वाले हैंडलर को इवेंट के बारे में संदर्भात्मक जानकारी प्रदान करने के लिए उपयोग किया जाता है।

```java
public class Event : DOMObject
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Event](event/#constructor)(String) | `Event` क्लास का नया उदाहरण प्रारंभ करता है। |
| [Event](event/#constructor_1)(String, IDictionary&lt;String, object&gt;) |  |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) यह संकेत देने के लिए उपयोग किया जाता है कि कोई इवेंट बबलिंग इवेंट है या नहीं। यदि इवेंट बबल कर सकता है तो मान true होता है, अन्यथा मान false होता है। |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) यह संकेत देने के लिए उपयोग किया जाता है कि कोई इवेंट अपनी डिफ़ॉल्ट कार्रवाई को रोका जा सकता है या नहीं। यदि डिफ़ॉल्ट कार्रवाई रोकी जा सकती है तो मान true होता है, अन्यथा मान false होता है। |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) यह संकेत देने के लिए उपयोग किया जाता है कि कौन-सा [`IEventTarget`](../ieventtarget/) जिसका [`IEventListener`](../ieventlistener/) वर्तमान में प्रोसेस हो रहा है। यह विशेष रूप से कैप्चरिंग और बबलिंग के दौरान उपयोगी है। |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) यदि cancelable गुण का मान true हो और preventDefault() को बुलाया गया हो तो true लौटाता है, अन्यथा false। |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) यह संकेत देने के लिए उपयोग किया जाता है कि इवेंट प्रवाह का कौन-सा चरण वर्तमान में मूल्यांकित हो रहा है। |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) isTrusted गुण को उस मान को लौटाना चाहिए जिससे यह प्रारंभ किया गया था। जब इवेंट बनाया जाता है तो इस गुण को false से प्रारंभ किया जाना चाहिए। |
| [getTarget](../../com.aspose.html.dom.events/event/target/) उपयोग किया जाता है यह संकेत करने के लिए कि घटना मूल रूप से किस [`IEventTarget`](../ieventtarget/) को भेजी गई थी। |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) उपयोग किया जाता है यह निर्दिष्ट करने के लिए कि घटना किस समय (मिलीसेकंड में, युग के सापेक्ष) बनाई गई थी। चूँकि कुछ प्रणालियाँ यह जानकारी प्रदान नहीं कर सकतीं, सभी घटनाओं के लिए timeStamp मान उपलब्ध नहीं हो सकता। जब उपलब्ध न हो, तो 0 मान लौटाया जाएगा। युग समय के उदाहरण हैं सिस्टम प्रारंभ का समय या 0:0:0 UTC 1 जनवरी 1970। |
| [getType](../../com.aspose.html.dom.events/event/type/) घटना का नाम (केस-इनसेंसिटिव)। नाम एक XML नाम होना चाहिए। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | [`InitEvent`](./initevent/) मेथड का उपयोग `Event` के मान को प्रारंभ करने के लिए किया जाता है जो [`IDocumentEvent`](../idocumentevent/) इंटरफ़ेस के माध्यम से बनाया गया है। |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | यदि कोई इवेंट रद्द करने योग्य है, तो [`PreventDefault`](./preventdefault/) मेथड का उपयोग यह संकेत देने के लिए किया जाता है कि इवेंट को रद्द किया जाना है, अर्थात् इवेंट के परिणामस्वरूप कार्यान्वयन द्वारा सामान्यतः ली जाने वाली कोई भी डिफ़ॉल्ट कार्रवाई नहीं होगी। |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | इस विधि को कॉल करने से घटना वर्तमान श्रोत के बाद पंजीकृत किसी भी घटना श्रोत तक नहीं पहुँचती और जब वृक्ष में प्रेषित की जाती है तो अन्य वस्तुओं तक भी नहीं पहुँचती। |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | [`StopPropagation`](./stoppropagation/) मेथड का उपयोग इवेंट प्रवाह के दौरान इवेंट के आगे के प्रसार को रोकने के लिए किया जाता है। |

## फ़ील्ड्स

| नाम | विवरण |
| --- | --- |
| const [AtTargetPhase](../../com.aspose.html.dom.events/event/attargetphase/) | वर्तमान इवेंट चरण कैप्चरिंग चरण है। |
| const [BubblingPhase](../../com.aspose.html.dom.events/event/bubblingphase/) | वर्तमान इवेंट चरण बबलींग चरण है। |
| const [CapturingPhase](../../com.aspose.html.dom.events/event/capturingphase/) | इवेंट वर्तमान में लक्ष्य [`IEventTarget`](../ieventtarget/) पर मूल्यांकन किया जा रहा है। |
| const [NonePhase](../../com.aspose.html.dom.events/event/nonephase/) | जो इवेंट्स अभी तक डिस्पैच नहीं हुए हैं, वे इस चरण में होते हैं। |

## टिप्पणियाँ

एक ऑब्जेक्ट जो इसे लागू करता है, आमतौर पर इवेंट हैंडलर को पहला पैरामीटर के रूप में पास किया जाता है। अधिक विशिष्ट संदर्भ जानकारी इवेंट हैंडलरों को अतिरिक्त इंटरफ़ेस को व्युत्पन्न करके पास की जाती है, जिनमें वह जानकारी होती है जो उनके साथ जुड़े इवेंट प्रकार से सीधे संबंधित होती है। ये व्युत्पन्न इंटरफ़ेस भी उस ऑब्जेक्ट द्वारा लागू किए जाते हैं जो इवेंट लिस्नर को पास किया जाता है।

### संबंधित देखें

* class [DOMObject](../../com.aspose.html.dom/domobject/)
* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
