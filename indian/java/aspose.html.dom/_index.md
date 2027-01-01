---
title: "com.aspose.html.dom"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "यह com.aspose.html.dom Document Object Model पैकेज API प्रदान करता है जो किसी भी HTML, XML या SVG दस्तावेज़ का प्रतिनिधित्व करता है और उसके साथ इंटरैक्ट करता है। DOM ब्राउज़र में लोड किया गया एक दस्तावेज़ मॉडल है और दस्तावेज़ को नोड ट्री के रूप में दर्शाता है जहाँ प्रत्येक नोड दस्तावेज़ के भाग का प्रतिनिधित्व करता है, जैसे कि एक तत्व, टेक्स्ट, स्ट्रिंग या टिप्पणी।"
type: docs

url: /hi/java/com.aspose.html.dom/
---
The **com.aspose.html.dom (Document Object Model)** पैकेज API प्रदान करता है जो किसी भी HTML, XML या SVG दस्तावेज़ का प्रतिनिधित्व और इंटरैक्शन करता है। DOM ब्राउज़र में लोड किया गया एक दस्तावेज़ मॉडल है जो दस्तावेज़ को नोड ट्री के रूप में प्रस्तुत करता है, जहाँ प्रत्येक नोड दस्तावेज़ के भाग (जैसे एक एलिमेंट, टेक्स्ट स्ट्रिंग, या टिप्पणी) का प्रतिनिधित्व करता है।

## क्लासेस

| क्लास | विवरण |
| --- | --- |
| [Attr](./attr/) | Attr इंटरफ़ेस एक Element ऑब्जेक्ट में एट्रिब्यूट का प्रतिनिधित्व करता है। सामान्यतः एट्रिब्यूट के अनुमत मान दस्तावेज़ से जुड़े स्कीमा में परिभाषित होते हैं। |
| [CDATASection](./cdatasection/) | CDATA सेक्शन का उपयोग उन टेक्स्ट ब्लॉकों को एस्केप करने के लिए किया जाता है जिनमें ऐसे अक्षर होते हैं जिन्हें अन्यथा मार्कअप माना जाता। |
| [CharacterData](./characterdata/) | CharacterData, Node को उन गुणों और मेथड्स के सेट के साथ विस्तारित करता है जो DOM में कैरेक्टर डेटा तक पहुँच प्रदान करते हैं। |
| [Comment](./comment/) | CharacterData से विरासत में मिलती है और टिप्पणी की सामग्री का प्रतिनिधित्व करती है, अर्थात् शुरुआती '' के बीच के सभी अक्षर। |
| [Document](./document/) | Document पूरे HTML, XML या SVG दस्तावेज़ का प्रतिनिधित्व करता है। अवधारणात्मक रूप से, यह दस्तावेज़ ट्री की जड़ है, और दस्तावेज़ के डेटा तक प्राथमिक पहुँच प्रदान करता है। |
| [DocumentFragment](./documentfragment/) | DocumentFragment एक "लाइटवेट" या "मिनिमल" Document ऑब्जेक्ट है। अक्सर यह आवश्यक होता है कि आप दस्तावेज़ ट्री का कोई भाग निकाल सकें या दस्तावेज़ का नया फ्रैगमेंट बना सकें। |
| [DocumentType](./documenttype/) | DocumentType उन एंटिटीज़ की सूची के लिए एक इंटरफ़ेस प्रदान करता है जो दस्तावेज़ के लिए परिभाषित हैं। |
| [DOMException](./domexception/) | DOMException इंटरफ़ेस एक असामान्य घटना (जिसे एक्सेप्शन कहा जाता है) का प्रतिनिधित्व करता है जो वेब API की किसी मेथड को कॉल करने या प्रॉपर्टी तक पहुँचने के परिणामस्वरूप होती है। यह मूलतः वेब API में त्रुटि स्थितियों का वर्णन करने का तरीका है। |
| [DOMObject](./domobject/) | DOMObject प्रकार पूरे Document Object Model के लिए एक बेस ऑब्जेक्ट का प्रतिनिधित्व करने के लिए उपयोग किया जाता है। Java और ECMAScript के लिए, DOMObject को Object प्रकार से बंधा हुआ है। |
| [Element](./element/) | Element इंटरफ़ेस HTML या XML दस्तावेज़ में एक एलिमेंट का प्रतिनिधित्व करता है। |
| [Entity](./entity/) | XML दस्तावेज़ में एक ज्ञात एंटिटी का प्रतिनिधित्व करता है, चाहे वह पार्स्ड हो या अनपार्स्ड। |
| [EntityReference](./entityreference/) | EntityReference नोड्स का उपयोग ट्री में एक एंटिटी रेफ़रेंस का प्रतिनिधित्व करने के लिए किया जा सकता है। |
| [EventTarget](./eventtarget/) | EventTarget इंटरफ़ेस उन ऑब्जेक्ट्स द्वारा लागू किया जाता है जो इवेंट्स प्राप्त कर सकते हैं और उनके लिए लिस्नर्स रख सकते हैं। दूसरे शब्दों में, इवेंट्स का कोई भी टार्गेट इस इंटरफ़ेस से जुड़े तीन मेथड्स को लागू करता है। |
| [Node](./node/) | Node इंटरफ़ेस पूरे Document Object Model के लिए प्राथमिक डेटा टाइप है। यह दस्तावेज़ ट्री में एकल नोड का प्रतिनिधित्व करता है। जबकि Node इंटरफ़ेस को लागू करने वाले सभी ऑब्जेक्ट्स बच्चों को संभालने के लिए मेथड्स प्रदान करते हैं, सभी ऑब्जेक्ट्स के पास बच्चे नहीं होते। उदाहरण के लिए, [`Text`](../com.aspose.html.dom/text/) नोड्स के पास बच्चे नहीं हो सकते, और ऐसे नोड्स में बच्चे जोड़ने से एक [`DOMException`](../com.aspose.html.dom/domexception/) उत्पन्न होता है। |
| [Notation](./notation/) | DTD में घोषित नोटेशन का प्रतिनिधित्व करता है। |
| [ProcessingInstruction](./processinginstruction/) | ProcessingInstruction "प्रोसेसिंग इंस्ट्रक्शन" का प्रतिनिधित्व करता है, जो XML में दस्तावेज़ के टेक्स्ट में प्रोसेसर-विशिष्ट जानकारी रखने का तरीका है। |
| [QualifiedName](./qualifiedname/) | HTML योग्य नाम का प्रतिनिधित्व करता है। |
| [ShadowRoot](./shadowroot/) | ShadowRoot एक शैडो ट्री का रूट नोड है। |
| [Text](./text/) | Text इंटरफ़ेस CharacterData से विरासत में मिलता है और एक Element या Attr की पाठ्य सामग्री (XML में जिसे character data कहा जाता है) का प्रतिनिधित्व करता है। |
| [TypeInfo](./typeinfo/) | TypeInfo वह प्रकार दर्शाता है जो Element या Attr नोड्स से संदर्भित होता है, जो दस्तावेज़ से जुड़े स्कीमा में निर्दिष्ट होता है। |
## इंटरफ़ेसेस

| इंटरफ़ेस | विवरण |
| --- | --- |
| [IBrowsingContext](./ibrowsingcontext/) | एक browsing context वह वातावरण है जिसमें [`Document`](../com.aspose.html.dom/document/) ऑब्जेक्ट्स उपयोगकर्ता को प्रस्तुत किए जाते हैं। |
| [IChildNode](./ichildnode/) | परिभाषित करता है [`IChildNode`](../com.aspose.html.dom/ichildnode/) इंटरफ़ेस जिसे उन [`Node`](../com.aspose.html.dom/node/) द्वारा लागू किया जाना चाहिए जिनका पैरेंट हो सकता है। |
| [IDOMImplementation](./idomimplementation/) | DOMImplementation इंटरफ़ेस कई मेथड्स प्रदान करता है जो दस्तावेज़ ऑब्जेक्ट मॉडल की किसी विशेष इंस्टेंस से स्वतंत्र ऑपरेशन्स करने के लिए होते हैं। |
| [IGlobalEventHandlers](./iglobaleventhandlers/) | सभी ऐसे एलिमेंट्स द्वारा विरासत में लिया जाना आवश्यक इंटरफ़ेस का प्रतिनिधित्व करता है जो सिस्टम इवेंट हैंडलिंग का समर्थन करते हैं। |
| [INonDocumentTypeChildNode](./inondocumenttypechildnode/) | परिभाषित करता है [`IChildNode`](../com.aspose.html.dom/ichildnode/) जो [`DOCUMENT_TYPE_NODE`](../com.aspose.html.dom/node/document_type_node/) नहीं हैं। |
| [INonElementParentNode](./inonelementparentnode/) | परिभाषित करता है [`IParentNode`](../com.aspose.html.dom/iparentnode/) जो Element प्रकार नहीं हैं। |
| [IParentNode](./iparentnode/) | परिभाषित करता है [`IParentNode`](../com.aspose.html.dom/iparentnode/) इंटरफ़ेस जिसे किसी भी संभावित पैरेंट द्वारा लागू किया जाता है। |
| [IStorage](./istorage/) | Web Storage API का यह इंटरफ़ेस किसी विशेष डोमेन के सत्र या स्थानीय स्टोरेज तक पहुँच प्रदान करता है। Web Storage विनिर्देशन देखें: [https://html.spec.whatwg.org/multipage/webstorage.html#webstorage](https://html.spec.whatwg.org/multipage/webstorage.html#webstorage) |
## एन्यूमरेशन

| एन्यूमरेशन | विवरण |
| --- | --- |
| [ShadowRootMode](./shadowrootmode/) | वे मोड जिनमें ShadowRoot कार्य कर सकता है। |
