---
title: "KeyboardEvent वर्ग"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.events.KeyboardEvent वर्ग। KeyboardEvent इंटरफ़ेस कीबोर्ड उपकरणों से संबंधित विशिष्ट संदर्भात्मक जानकारी प्रदान करता है। प्रत्येक कीबोर्ड घटना एक मान का उपयोग करके कुंजी को संदर्भित करती है। कीबोर्ड घटनाएँ सामान्यतः उस तत्व की ओर निर्देशित होती हैं जिसका फोकस है।"
type: docs

url: /hi/java/com.aspose.html.dom.events/keyboardevent/
---
## KeyboardEvent class

KeyboardEvent इंटरफ़ेस कीबोर्ड डिवाइसों से जुड़ी विशिष्ट संदर्भात्मक जानकारी प्रदान करता है। प्रत्येक कीबोर्ड इवेंट एक कुंजी को मान के माध्यम से संदर्भित करता है। कीबोर्ड इवेंट्स आमतौर पर उस तत्व की ओर निर्देशित होते हैं जिसका फोकस हो।

```java
public class KeyboardEvent : UIEvent
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [KeyboardEvent](keyboardevent/#constructor)(String) | `KeyboardEvent` वर्ग का एक नया उदाहरण प्रारंभ करता है। |
| [KeyboardEvent](keyboardevent/#constructor_1)(String, IDictionary&lt;String, object&gt;) |  |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getAltKey](../../com.aspose.html.dom.events/keyboardevent/altkey/) यदि Alt (वैकल्पिक) (या "Option") कुंजी संशोधक सक्रिय था तो true। इस विशेषता का अनप्रारम्भित मान FALSE होना अनिवार्य है। |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) यह संकेत देने के लिए उपयोग किया जाता है कि कोई इवेंट बबलिंग इवेंट है या नहीं। यदि इवेंट बबल कर सकता है तो मान true होता है, अन्यथा मान false होता है। |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) यह संकेत देने के लिए उपयोग किया जाता है कि कोई इवेंट अपनी डिफ़ॉल्ट कार्रवाई को रोका जा सकता है या नहीं। यदि डिफ़ॉल्ट कार्रवाई रोकी जा सकती है तो मान true होता है, अन्यथा मान false होता है। |
| [getCode](../../com.aspose.html.dom.events/keyboardevent/code/) कोड एक स्ट्रिंग रखता है जो दबाई जा रही भौतिक कुंजी की पहचान करता है। यह मान वर्तमान कीबोर्ड लेआउट या संशोधक स्थिति से प्रभावित नहीं होता, इसलिए किसी विशिष्ट कुंजी का मान हमेशा समान रहेगा। |
| [getCtrlKey](../../com.aspose.html.dom.events/keyboardevent/ctrlkey/) यदि Control (नियंत्रण) कुंजी संशोधक सक्रिय था तो true। इस विशेषता का अनप्रारम्भित मान FALSE होना अनिवार्य है। |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) यह संकेत देने के लिए उपयोग किया जाता है कि कौन-सा [`IEventTarget`](../ieventtarget/) जिसका [`IEventListener`](../ieventlistener/) वर्तमान में प्रोसेस हो रहा है। यह विशेष रूप से कैप्चरिंग और बबलिंग के दौरान उपयोगी है। |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) यदि cancelable गुण का मान true हो और preventDefault() को बुलाया गया हो तो true लौटाता है, अन्यथा false। |
| [getDetail](../../com.aspose.html.dom.events/uievent/detail/) घटना के प्रकार के आधार पर घटना के बारे में कुछ विस्तृत जानकारी निर्दिष्ट करता है। |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) यह संकेत देने के लिए उपयोग किया जाता है कि इवेंट प्रवाह का कौन-सा चरण वर्तमान में मूल्यांकित हो रहा है। |
| [getIsComposing](../../com.aspose.html.dom.events/keyboardevent/iscomposing/) यदि कुंजी घटना एक संयोजन सत्र का हिस्सा के रूप में होती है, अर्थात् compositionstart घटना के बाद और संबंधित compositionend घटना से पहले, तो true। इस विशेषता का अनप्रारम्भित मान FALSE होना अनिवार्य है। |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) isTrusted गुण को उस मान को लौटाना चाहिए जिससे यह प्रारंभ किया गया था। जब इवेंट बनाया जाता है तो इस गुण को false से प्रारंभ किया जाना चाहिए। |
| [getKey](../../com.aspose.html.dom.events/keyboardevent/key/) कुंजी दबाई गई कुंजी का मान रखती है। यदि इस मान का मुद्रित प्रतिनिधित्व है, तो यह एक गैर-खाली यूनिकोड अक्षर स्ट्रिंग होना चाहिए, जो इस विनिर्देशन में परिभाषित कुंजी मान निर्धारित करने के एल्गोरिदम के अनुरूप हो। यदि मान एक नियंत्रण कुंजी है जिसका कोई मुद्रित प्रतिनिधित्व नहीं है, तो यह कुंजी मान सेट में परिभाषित कुंजी मानों में से एक होना चाहिए, जैसा कि कुंजी मान निर्धारित करने के एल्गोरिदम द्वारा निर्धारित किया गया है। जो कार्यान्वयन कुंजी की पहचान नहीं कर सकते, उन्हें कुंजी मान Unidentified का उपयोग करना अनिवार्य है। |
| [getLocation](../../com.aspose.html.dom.events/keyboardevent/location/) स्थान एट्रिब्यूट कुंजी की डिवाइस पर तार्किक स्थिति का संकेत देता है। |
| [getMetaKey](../../com.aspose.html.dom.events/keyboardevent/metakey/) सही यदि मेटा (Meta) कुंजी संशोधक सक्रिय था। |
| [getRepeat](../../com.aspose.html.dom.events/keyboardevent/repeat/) सही यदि कुंजी निरंतर रूप से दबाई गई हो। कुंजी को दबाए रखने पर सिस्टम कॉन्फ़िगरेशन द्वारा निर्धारित गति से क्रमशः keydown, beforeinput, input इवेंट्स दोहराए जाने चाहिए। मोबाइल डिवाइसों में जहाँ लंबी‑की‑प्रेस व्यवहार है, repeat एट्रिब्यूट का मान true वाला पहला कुंजी इवेंट लंबी‑की‑प्रेस का संकेत होना चाहिए। दोहराव शुरू करने के लिए कुंजी को दबाए रखने का समय कॉन्फ़िगरेशन‑निर्भर है। |
| [getShiftKey](../../com.aspose.html.dom.events/keyboardevent/shiftkey/) सही यदि शिफ्ट (Shift) कुंजी संशोधक सक्रिय था। |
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
| const [DOM_KEY_LOCATION_LEFT](../../com.aspose.html.dom.events/keyboardevent/dom_key_location_left/) | सक्रिय कुंजी बाएँ कुंजी स्थान से उत्पन्न हुई (जब इस कुंजी के लिए एक से अधिक संभावित स्थान हों)। |
| const [DOM_KEY_LOCATION_NUMPAD](../../com.aspose.html.dom.events/keyboardevent/dom_key_location_numpad/) | कुंजी सक्रियता संख्यात्मक पैड या संख्यात्मक पैड के अनुरूप वर्चुअल कुंजी से उत्पन्न हुई (जब इस कुंजी के लिए एक से अधिक संभावित स्थान हों)। ध्यान दें कि NumLock कुंजी को हमेशा DOM_KEY_LOCATION_STANDARD स्थान के साथ एन्कोड किया जाना चाहिए। |
| const [DOM_KEY_LOCATION_RIGHT](../../com.aspose.html.dom.events/keyboardevent/dom_key_location_right/) | कुंजी सक्रियता दाएँ कुंजी स्थान से उत्पन्न हुई (जब इस कुंजी के लिए एक से अधिक संभावित स्थान हों)। |
| const [DOM_KEY_LOCATION_STANDARD](../../com.aspose.html.dom.events/keyboardevent/dom_key_location_standard/) | कुंजी सक्रियता को बाएँ या दाएँ संस्करण के रूप में अलग नहीं किया जाना चाहिए, और (NumLock कुंजी को छोड़कर) संख्यात्मक पैड से उत्पन्न नहीं हुई (या संख्यात्मक पैड के अनुरूप वर्चुअल कुंजी से उत्पन्न नहीं हुई)। |

### संबंधित देखें

* class [UIEvent](../uievent/)
* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
