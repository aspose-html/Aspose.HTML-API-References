---
title: "WheelEvent क्लास"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.events.WheelEvent क्लास। WheelEvent इंटरफ़ेस व्हील इवेंट्स से जुड़ी विशिष्ट संदर्भात्मक जानकारी प्रदान करता है। WheelEvent इंटरफ़ेस का एक उदाहरण बनाने के लिए WheelEvent कन्स्ट्रक्टर का उपयोग करें और वैकल्पिक WheelEventInit शब्दकोश पास करें।"
type: docs

url: /hi/java/com.aspose.html.dom.events/wheelevent/
---
## WheelEvent class

WheelEvent इंटरफ़ेस व्हील इवेंट्स से जुड़ी विशिष्ट संदर्भात्मक जानकारी प्रदान करता है। WheelEvent इंटरफ़ेस का एक इंस्टेंस बनाने के लिए, WheelEvent कंस्ट्रक्टर का उपयोग करें और वैकल्पिक WheelEventInit डिक्शनरी पास करें।

```java
public class WheelEvent : MouseEvent
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [WheelEvent](wheelevent/#constructor)(String) | `WheelEvent` क्लास का नया उदाहरण प्रारंभ करता है। |
| [WheelEvent](wheelevent/#constructor_1)(String, IDictionary&lt;String, object&gt;) |  |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getAltKey](../../com.aspose.html.dom.events/mouseevent/altkey/) altKey विशेषता को देखें। |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) यह संकेत देने के लिए उपयोग किया जाता है कि कोई इवेंट बबलिंग इवेंट है या नहीं। यदि इवेंट बबल कर सकता है तो मान true होता है, अन्यथा मान false होता है। |
| [getButton](../../com.aspose.html.dom.events/mouseevent/button/) माउस बटन के दबाने या छोड़ने से उत्पन्न माउस इवेंट्स के दौरान, button का उपयोग यह संकेत देने के लिए किया जाना चाहिए कि कौन सा पॉइंटर डिवाइस बटन स्थिति बदल गया। |
| [getButtons](../../com.aspose.html.dom.events/mouseevent/buttons/) किसी भी माउस इवेंट के दौरान, buttons का उपयोग यह संकेत देने के लिए किया जाना चाहिए कि वर्तमान में कौन सा माउस बटन संयोजन दबा हुआ है, जिसे बिटमास्क के रूप में व्यक्त किया जाता है। |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) यह संकेत देने के लिए उपयोग किया जाता है कि कोई इवेंट अपनी डिफ़ॉल्ट कार्रवाई को रोका जा सकता है या नहीं। यदि डिफ़ॉल्ट कार्रवाई रोकी जा सकती है तो मान true होता है, अन्यथा मान false होता है। |
| [getClientX](../../com.aspose.html.dom.events/mouseevent/clientx/) वह क्षैतिज निर्देशांक जहाँ इवेंट घटित हुआ, जो इवेंट से जुड़े व्यूपोर्ट के सापेक्ष है। |
| [getClientY](../../com.aspose.html.dom.events/mouseevent/clienty/) वह लंबवत निर्देशांक जहाँ इवेंट घटित हुआ, जो इवेंट से जुड़े व्यूपोर्ट के सापेक्ष है। |
| [getCtrlKey](../../com.aspose.html.dom.events/mouseevent/ctrlkey/) ctrlKey विशेषता को देखें। |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) यह संकेत देने के लिए उपयोग किया जाता है कि कौन-सा [`IEventTarget`](../ieventtarget/) जिसका [`IEventListener`](../ieventlistener/) वर्तमान में प्रोसेस हो रहा है। यह विशेष रूप से कैप्चरिंग और बबलिंग के दौरान उपयोगी है। |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) यदि cancelable गुण का मान true हो और preventDefault() को बुलाया गया हो तो true लौटाता है, अन्यथा false। |
| [getDeltaMode](../../com.aspose.html.dom.events/wheelevent/deltamode/) deltaMode विशेषता डेल्टा मानों की माप इकाइयों का संकेत रखती है। डिफ़ॉल्ट मान DOM_DELTA_PIXEL (पिक्सेल) है। |
| [getDeltaX](../../com.aspose.html.dom.events/wheelevent/deltax/) उपयोगकर्ता एजेंट्स में जहाँ व्हील इवेंट की डिफ़ॉल्ट कार्रवाई स्क्रॉल करना है, मान MUST x-अक्ष के साथ माप (पिक्सेल, लाइनों, या पेजों में) होना चाहिए जिसे स्क्रॉल किया जाएगा जब इवेंट रद्द नहीं किया गया हो। अन्यथा, यह एक इम्प्लीमेंटेशन-विशिष्ट माप (पिक्सेल, लाइनों, या पेजों में) है व्हील डिवाइस की x-अक्ष के चारों ओर गति का। |
| [getDeltaY](../../com.aspose.html.dom.events/wheelevent/deltay/) उपयोगकर्ता एजेंट्स में जहाँ व्हील इवेंट की डिफ़ॉल्ट कार्रवाई स्क्रॉल करना है, मान MUST y-अक्ष के साथ माप (पिक्सेल, लाइनों, या पेजों में) होना चाहिए जिसे स्क्रॉल किया जाएगा जब इवेंट रद्द नहीं किया गया हो। अन्यथा, यह एक इम्प्लीमेंटेशन-विशिष्ट माप (पिक्सेल, लाइनों, या पेजों में) है व्हील डिवाइस की y-अक्ष के चारों ओर गति का। |
| [getDeltaZ](../../com.aspose.html.dom.events/wheelevent/deltaz/) उपयोगकर्ता एजेंट्स में जहाँ व्हील इवेंट की डिफ़ॉल्ट कार्रवाई स्क्रॉल करना है, मान MUST z-अक्ष के साथ माप (पिक्सेल, लाइनों, या पेजों में) होना चाहिए जिसे स्क्रॉल किया जाएगा जब इवेंट रद्द नहीं किया गया हो। अन्यथा, यह एक इम्प्लीमेंटेशन-विशिष्ट माप (पिक्सेल, लाइनों, या पेजों में) है व्हील डिवाइस की z-अक्ष के चारों ओर गति का। |
| [getDetail](../../com.aspose.html.dom.events/uievent/detail/) घटना के प्रकार के आधार पर घटना के बारे में कुछ विस्तृत जानकारी निर्दिष्ट करता है। |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) यह संकेत देने के लिए उपयोग किया जाता है कि इवेंट प्रवाह का कौन-सा चरण वर्तमान में मूल्यांकित हो रहा है। |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) isTrusted गुण को उस मान को लौटाना चाहिए जिससे यह प्रारंभ किया गया था। जब इवेंट बनाया जाता है तो इस गुण को false से प्रारंभ किया जाना चाहिए। |
| [getMetaKey](../../com.aspose.html.dom.events/mouseevent/metakey/) metaKey विशेषता को देखें। |
| [getRelatedTarget](../../com.aspose.html.dom.events/mouseevent/relatedtarget/) UI इवेंट के प्रकार के आधार पर, एक द्वितीयक EventTarget को पहचानने के लिए उपयोग किया जाता है जो उस इवेंट से संबंधित है। |
| [getScreenX](../../com.aspose.html.dom.events/mouseevent/screenx/) वह क्षैतिज निर्देशांक जहाँ इवेंट घटित हुआ, जो स्क्रीन निर्देशांक प्रणाली के मूल बिंदु के सापेक्ष है। |
| [getScreenY](../../com.aspose.html.dom.events/mouseevent/screeny/) वह लंबवत निर्देशांक जहाँ इवेंट घटित हुआ, जो स्क्रीन निर्देशांक प्रणाली के मूल बिंदु के सापेक्ष है। |
| [getShiftKey](../../com.aspose.html.dom.events/mouseevent/shiftkey/) shiftKey विशेषता को देखें। |
| [getTarget](../../com.aspose.html.dom.events/event/target/) उपयोग किया जाता है यह संकेत करने के लिए कि घटना मूल रूप से किस [`IEventTarget`](../ieventtarget/) को भेजी गई थी। |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) उपयोग किया जाता है यह निर्दिष्ट करने के लिए कि घटना किस समय (मिलीसेकंड में, युग के सापेक्ष) बनाई गई थी। चूँकि कुछ प्रणालियाँ यह जानकारी प्रदान नहीं कर सकतीं, सभी घटनाओं के लिए timeStamp मान उपलब्ध नहीं हो सकता। जब उपलब्ध न हो, तो 0 मान लौटाया जाएगा। युग समय के उदाहरण हैं सिस्टम प्रारंभ का समय या 0:0:0 UTC 1 जनवरी 1970। |
| [getType](../../com.aspose.html.dom.events/event/type/) घटना का नाम (केस-इनसेंसिटिव)। नाम एक XML नाम होना चाहिए। |
| [getView](../../com.aspose.html.dom.events/uievent/view/) view एट्रिब्यूट उस विंडो की पहचान करता है जिससे इवेंट उत्पन्न हुआ। इस एट्रिब्यूट का अनइनिशियलाइज़्ड मान null होना चाहिए। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | यह [`InitEvent`](../event/initevent/) विधि का उपयोग किया जाता है [`IDocumentEvent`](../idocumentevent/) इंटरफ़ेस के माध्यम से निर्मित एक [`Event`](../event/) के मान को प्रारंभ करने के लिए। |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | यदि कोई घटना रद्द करने योग्य है, तो [`PreventDefault`](../event/preventdefault/) विधि का उपयोग यह संकेत देने के लिए किया जाता है कि घटना को रद्द किया जाना है, अर्थात् घटना के परिणामस्वरूप कार्यान्वयन द्वारा सामान्यतः ली जाने वाली कोई भी डिफ़ॉल्ट क्रिया नहीं होगी। |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | इस विधि को कॉल करने से घटना वर्तमान श्रोत के बाद पंजीकृत किसी भी घटना श्रोत तक नहीं पहुँचती और जब वृक्ष में प्रेषित की जाती है तो अन्य वस्तुओं तक भी नहीं पहुँचती। |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | यह [`StopPropagation`](../event/stoppropagation/) विधि का उपयोग घटना प्रवाह के दौरान घटना के आगे प्रसार को रोकने के लिए किया जाता है। |

## फ़ील्ड्स

| नाम | विवरण |
| --- | --- |
| const [DOM_DELTA_LINE](../../com.aspose.html.dom.events/wheelevent/dom_delta_line/) | डेल्टा के लिए माप की इकाइयाँ MUST व्यक्तिगत टेक्स्ट लाइनों की होनी चाहिए। यह कई फ़ॉर्म कंट्रोल्स के लिए लागू होता है। |
| const [DOM_DELTA_PAGE](../../com.aspose.html.dom.events/wheelevent/dom_delta_page/) | डेल्टा के लिए माप की इकाइयाँ MUST पेजों की होनी चाहिए, चाहे वह एकल स्क्रीन के रूप में परिभाषित हो या एक निर्धारित पेज के रूप में। |
| const [DOM_DELTA_PIXEL](../../com.aspose.html.dom.events/wheelevent/dom_delta_pixel/) | डेल्टा के लिए माप की इकाइयाँ MUST पिक्सेल की होनी चाहिए। यह अधिकांश ऑपरेटिंग सिस्टम और इम्प्लीमेंटेशन कॉन्फ़िगरेशन में सबसे सामान्य मामला है। |

### संबंधित देखें

* class [MouseEvent](../mouseevent/)
* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
