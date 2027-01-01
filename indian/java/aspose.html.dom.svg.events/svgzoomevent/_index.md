---
title: "SVGZoomEvent क्लास"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.svg.events.SVGZoomEvent class. ज़ूम इवेंट तब होता है जब उपयोगकर्ता कोई कार्रवाई शुरू करता है जो SVG दस्तावेज़ फ्रैगमेंट के वर्तमान दृश्य को पुनः स्केल करती है। इवेंट हैंडलर केवल svg तत्वों पर मान्य होते हैं।"
type: docs

url: /hi/java/com.aspose.html.dom.svg.events/svgzoomevent/
---
## SVGZoomEvent class

ज़ूम इवेंट तब होता है जब उपयोगकर्ता कोई कार्रवाई शुरू करता है जो SVG दस्तावेज़ फ्रैगमेंट के वर्तमान दृश्य को पुनः स्केल करता है। इवेंट हैंडलर केवल ‘svg’ तत्वों पर मान्य होते हैं।

```java
public class SVGZoomEvent : Event
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) यह संकेत देने के लिए उपयोग किया जाता है कि कोई इवेंट बबलिंग इवेंट है या नहीं। यदि इवेंट बबल कर सकता है तो मान true होता है, अन्यथा मान false होता है। |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) यह संकेत देने के लिए उपयोग किया जाता है कि कोई इवेंट अपनी डिफ़ॉल्ट कार्रवाई को रोका जा सकता है या नहीं। यदि डिफ़ॉल्ट कार्रवाई रोकी जा सकती है तो मान true होता है, अन्यथा मान false होता है। |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) उपयोग किया जाता है यह संकेत करने के लिए कि कौन सा [`IEventTarget`](../../com.aspose.html.dom.events/ieventtarget/) है जिसका [`IEventListener`](../../com.aspose.html.dom.events/ieventlistener/) वर्तमान में प्रोसेस हो रहा है। यह विशेष रूप से कैप्चरिंग और बबलिंग के दौरान उपयोगी है। |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) यदि cancelable गुण का मान true हो और preventDefault() को बुलाया गया हो तो true लौटाता है, अन्यथा false। |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) यह संकेत देने के लिए उपयोग किया जाता है कि इवेंट प्रवाह का कौन-सा चरण वर्तमान में मूल्यांकित हो रहा है। |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) isTrusted गुण को उस मान को लौटाना चाहिए जिससे यह प्रारंभ किया गया था। जब इवेंट बनाया जाता है तो इस गुण को false से प्रारंभ किया जाना चाहिए। |
| [getNewScale](../../com.aspose.html.dom.svg.events/svgzoomevent/newscale/) वह स्केल फैक्टर जो ज़ूम ऑपरेशन के प्रोसेस होने के बाद लागू रहेगा। |
| [getNewTranslate](../../com.aspose.html.dom.svg.events/svgzoomevent/newtranslate/) वह ट्रांसलेशन मान जो ज़ूम ऑपरेशन के प्रोसेस होने के बाद लागू रहेगा। SVGPoint ऑब्जेक्ट केवल पढ़ने योग्य है। |
| [getPreviousScale](../../com.aspose.html.dom.svg.events/svgzoomevent/previousscale/) वह स्केल फैक्टर जो पिछले ज़ूम ऑपरेशनों से था और ज़ूम ऑपरेशन शुरू होने से पहले लागू था। |
| [getPreviousTranslate](../../com.aspose.html.dom.svg.events/svgzoomevent/previoustranslate/) वह ट्रांसलेशन मान जो पिछले ज़ूम ऑपरेशनों से था और ज़ूम ऑपरेशन शुरू होने से पहले लागू था। SVGPoint ऑब्जेक्ट केवल पढ़ने योग्य है। |
| [getTarget](../../com.aspose.html.dom.events/event/target/) उपयोग किया जाता है यह संकेत करने के लिए कि कौन से [`IEventTarget`](../../com.aspose.html.dom.events/ieventtarget/) को इवेंट मूल रूप से डिस्पैच किया गया था। |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) उपयोग किया जाता है यह निर्दिष्ट करने के लिए कि घटना किस समय (मिलीसेकंड में, युग के सापेक्ष) बनाई गई थी। चूँकि कुछ प्रणालियाँ यह जानकारी प्रदान नहीं कर सकतीं, सभी घटनाओं के लिए timeStamp मान उपलब्ध नहीं हो सकता। जब उपलब्ध न हो, तो 0 मान लौटाया जाएगा। युग समय के उदाहरण हैं सिस्टम प्रारंभ का समय या 0:0:0 UTC 1 जनवरी 1970। |
| [getType](../../com.aspose.html.dom.events/event/type/) घटना का नाम (केस-इनसेंसिटिव)। नाम एक XML नाम होना चाहिए। |
| [getZoomRectScreen](../../com.aspose.html.dom.svg.events/svgzoomevent/zoomrectscreen/) निर्दिष्ट ज़ूम आयत स्क्रीन इकाइयों में। SVGRect ऑब्जेक्ट केवल पढ़ने योग्य है। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | यह [`InitEvent`](../../com.aspose.html.dom.events/event/initevent/) मेथड का उपयोग करके एक [`Event`](../../com.aspose.html.dom.events/event/) का मान प्रारंभ किया जाता है जो [`IDocumentEvent`](../../com.aspose.html.dom.events/idocumentevent/) इंटरफ़ेस के माध्यम से बनाया गया है। |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | यदि कोई इवेंट रद्द करने योग्य है, तो [`PreventDefault`](../../com.aspose.html.dom.events/event/preventdefault/) मेथड का उपयोग यह संकेत देने के लिए किया जाता है कि इवेंट को रद्द किया जाना है, अर्थात् इवेंट के परिणामस्वरूप कार्यान्वयन द्वारा सामान्यतः ली जाने वाली कोई भी डिफ़ॉल्ट कार्रवाई नहीं होगी। |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | इस विधि को कॉल करने से घटना वर्तमान श्रोत के बाद पंजीकृत किसी भी घटना श्रोत तक नहीं पहुँचती और जब वृक्ष में प्रेषित की जाती है तो अन्य वस्तुओं तक भी नहीं पहुँचती। |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | यह [`StopPropagation`](../../com.aspose.html.dom.events/event/stoppropagation/) मेथड इवेंट प्रवाह के दौरान इवेंट के आगे प्रसार को रोकने के लिए उपयोग किया जाता है। |

### संबंधित देखें

* class [Event](../../com.aspose.html.dom.events/event/)
* package [com.aspose.html.dom.svg.events](../../com.aspose.html.dom.svg.events/)
* package [Aspose.HTML](../../)
