---
title: "ErrorEvent क्लास"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.events.ErrorEvent क्लास। ErrorEvent रनटाइम के दौरान हुई त्रुटियों के बारे में संदर्भात्मक जानकारी प्रदान करता है"
type: docs

url: /hi/java/com.aspose.html.dom.events/errorevent/
---
## ErrorEvent class

ErrorEvent रनटाइम के दौरान हुई त्रुटियों के बारे में संदर्भात्मक जानकारी प्रदान करता है।

```java
public class ErrorEvent : Event
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [ErrorEvent](errorevent/#constructor_1)(Exception) | `ErrorEvent` क्लास का एक नया उदाहरण प्रारंभ करता है। |
| [ErrorEvent](errorevent/#constructor)(IDictionary&lt;String, object&gt;) |  |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) यह संकेत देने के लिए उपयोग किया जाता है कि कोई इवेंट बबलिंग इवेंट है या नहीं। यदि इवेंट बबल कर सकता है तो मान true होता है, अन्यथा मान false होता है। |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) यह संकेत देने के लिए उपयोग किया जाता है कि कोई इवेंट अपनी डिफ़ॉल्ट कार्रवाई को रोका जा सकता है या नहीं। यदि डिफ़ॉल्ट कार्रवाई रोकी जा सकती है तो मान true होता है, अन्यथा मान false होता है। |
| [getColNo](../../com.aspose.html.dom.events/errorevent/colno/) colno गुण को उस मान को लौटाना चाहिए जिससे यह प्रारंभ किया गया था। जब ऑब्जेक्ट बनाया जाता है, तो इस गुण को शून्य से प्रारंभ किया जाना चाहिए। यह स्क्रिप्ट में त्रुटि के हुए कॉलम संख्या को दर्शाता है। |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) यह संकेत देने के लिए उपयोग किया जाता है कि कौन-सा [`IEventTarget`](../ieventtarget/) जिसका [`IEventListener`](../ieventlistener/) वर्तमान में प्रोसेस हो रहा है। यह विशेष रूप से कैप्चरिंग और बबलिंग के दौरान उपयोगी है। |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) यदि cancelable गुण का मान true हो और preventDefault() को बुलाया गया हो तो true लौटाता है, अन्यथा false। |
| [getError](../../com.aspose.html.dom.events/errorevent/error/) error गुण को उस मान को लौटाना चाहिए जिससे यह प्रारंभ किया गया था। जब ऑब्जेक्ट बनाया जाता है, तो इस गुण को null से प्रारंभ किया जाना चाहिए। जहाँ उपयुक्त हो, इसे त्रुटि का प्रतिनिधित्व करने वाले ऑब्जेक्ट पर सेट किया जाता है (उदाहरण के लिए, अनकैच्ड DOM अपवाद के मामले में अपवाद ऑब्जेक्ट)। |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) यह संकेत देने के लिए उपयोग किया जाता है कि इवेंट प्रवाह का कौन-सा चरण वर्तमान में मूल्यांकित हो रहा है। |
| [getFileName](../../com.aspose.html.dom.events/errorevent/filename/) filename गुण को उस मान को लौटाना चाहिए जिससे यह प्रारंभ किया गया था। जब ऑब्जेक्ट बनाया जाता है, तो इस गुण को खाली स्ट्रिंग से प्रारंभ किया जाना चाहिए। यह उस स्क्रिप्ट का पूर्ण URL दर्शाता है जिसमें त्रुटि मूल रूप से हुई थी। |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) isTrusted गुण को उस मान को लौटाना चाहिए जिससे यह प्रारंभ किया गया था। जब इवेंट बनाया जाता है तो इस गुण को false से प्रारंभ किया जाना चाहिए। |
| [getLineNo](../../com.aspose.html.dom.events/errorevent/lineno/) lineno विशेषता को वह मान लौटाना चाहिए जिससे इसे प्रारंभ किया गया था। जब वस्तु बनाई जाती है, तो इस विशेषता को शून्य पर प्रारंभ किया जाना चाहिए। यह स्क्रिप्ट में त्रुटि के होने वाली पंक्ति संख्या का प्रतिनिधित्व करता है। |
| [getMessage](../../com.aspose.html.dom.events/errorevent/message/) message विशेषता को वह मान लौटाना चाहिए जिससे इसे प्रारंभ किया गया था। जब वस्तु बनाई जाती है, तो इस विशेषता को खाली स्ट्रिंग पर प्रारंभ किया जाना चाहिए। यह त्रुटि संदेश का प्रतिनिधित्व करता है। |
| [getTarget](../../com.aspose.html.dom.events/event/target/) उपयोग किया जाता है यह संकेत करने के लिए कि घटना मूल रूप से किस [`IEventTarget`](../ieventtarget/) को भेजी गई थी। |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) उपयोग किया जाता है यह निर्दिष्ट करने के लिए कि घटना किस समय (मिलीसेकंड में, युग के सापेक्ष) बनाई गई थी। चूँकि कुछ प्रणालियाँ यह जानकारी प्रदान नहीं कर सकतीं, सभी घटनाओं के लिए timeStamp मान उपलब्ध नहीं हो सकता। जब उपलब्ध न हो, तो 0 मान लौटाया जाएगा। युग समय के उदाहरण हैं सिस्टम प्रारंभ का समय या 0:0:0 UTC 1 जनवरी 1970। |
| [getType](../../com.aspose.html.dom.events/event/type/) घटना का नाम (केस-इनसेंसिटिव)। नाम एक XML नाम होना चाहिए। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | यह [`InitEvent`](../event/initevent/) विधि का उपयोग किया जाता है [`IDocumentEvent`](../idocumentevent/) इंटरफ़ेस के माध्यम से निर्मित एक [`Event`](../event/) के मान को प्रारंभ करने के लिए। |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | यदि कोई घटना रद्द करने योग्य है, तो [`PreventDefault`](../event/preventdefault/) विधि का उपयोग यह संकेत देने के लिए किया जाता है कि घटना को रद्द किया जाना है, अर्थात् घटना के परिणामस्वरूप कार्यान्वयन द्वारा सामान्यतः ली जाने वाली कोई भी डिफ़ॉल्ट क्रिया नहीं होगी। |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | इस विधि को कॉल करने से घटना वर्तमान श्रोत के बाद पंजीकृत किसी भी घटना श्रोत तक नहीं पहुँचती और जब वृक्ष में प्रेषित की जाती है तो अन्य वस्तुओं तक भी नहीं पहुँचती। |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | यह [`StopPropagation`](../event/stoppropagation/) विधि का उपयोग घटना प्रवाह के दौरान घटना के आगे प्रसार को रोकने के लिए किया जाता है। |

### संबंधित देखें

* class [Event](../event/)
* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
