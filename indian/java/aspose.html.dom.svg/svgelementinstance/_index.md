---
title: "SVGElementInstance वर्ग"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.svg.SVGElementInstance वर्ग। प्रत्येक use-element शैडो ट्री की मूल वस्तु SVGUseElementShadowRoot इंटरफ़ेस को लागू करती है। यह इंटरफ़ेस वर्तमान में ShadowRoot इंटरफ़ेस और DocumentOrShadowRoot मिक्सिन के लिए परिभाषित गुणों और विधियों में कोई विस्तार नहीं परिभाषित करता है। हालांकि इस नोड पर आधारित ट्री लेखक स्क्रिप्ट्स के दृष्टिकोण से पूरी तरह से केवल-पढ़ने योग्य है।"
type: docs

url: /hi/java/com.aspose.html.dom.svg/svgelementinstance/
---
## SVGElementInstance class

प्रत्येक use‑element शैडो ट्री की जड़ ऑब्जेक्ट SVGUseElementShadowRoot इंटरफ़ेस को लागू करती है। यह इंटरफ़ेस वर्तमान में ShadowRoot इंटरफ़ेस और DocumentOrShadowRoot मिक्सिन के लिए परिभाषित गुणों और विधियों में कोई विस्तार निर्धारित नहीं करता है। हालांकि, इस नोड पर आधारित ट्री लेखक स्क्रिप्ट्स के दृष्टिकोण से पूरी तरह पढ़ने‑के‑लिए‑सिर्फ है।

```java
public class SVGElementInstance : ShadowRoot
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Node इंटरफ़ेस की केवल‑पढ़ने योग्य baseURI प्रॉपर्टी उस दस्तावेज़ की पूर्ण बेस URL लौटाती है जिसमें नोड शामिल है। |
| [getChildElementCount](../../com.aspose.html.dom/documentfragment/childelementcount/) इस तत्व के बच्चों के रूप में मौजूद तत्व नोड्स की वर्तमान संख्या लौटाता है। यदि इस तत्व के पास nodeType 1 वाले कोई भी चाइल्ड नोड नहीं है तो 0 लौटाता है। |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Node इंटरफ़ेस की केवल‑पढ़ने योग्य childNodes प्रॉपर्टी दिए गए तत्व के चाइल्ड नोड्स की एक लाइव [`NodeList`](../../com.aspose.html.collections/nodelist/) लौटाती है जहाँ पहला चाइल्ड नोड इंडेक्स 0 को सौंपा जाता है। चाइल्ड नोड्स में तत्व, टेक्स्ट और टिप्पणी शामिल हैं। |
| [getChildren](../../com.aspose.html.dom/documentfragment/children/) वर्तमान तत्व के चाइल्ड तत्वों को लौटाता है। |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस की केवल‑पढ़ने योग्य firstChild प्रॉपर्टी नोड के ट्री में पहला चाइल्ड लौटाती है, या यदि नोड के कोई बच्चे नहीं हैं तो null। |
| [getFirstElementChild](../../com.aspose.html.dom/documentfragment/firstelementchild/) इस तत्व का पहला चाइल्ड तत्व नोड लौटाता है। यदि इस तत्व के पास कोई चाइल्ड तत्व नहीं है तो null लौटाता है। |
| [getHost](../../com.aspose.html.dom/shadowroot/host/) Host वह तत्व है जो इस ShadowRoot को सम्मिलित करता है। |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस की केवल‑पढ़ने योग्य lastChild प्रॉपर्टी नोड का अंतिम चाइल्ड लौटाती है। यदि इसका पैरेंट एक तत्व है, तो चाइल्ड आमतौर पर एक एलिमेंट नोड, टेक्स्ट नोड, या टिप्पणी नोड होता है। यदि कोई चाइल्ड एलिमेंट नहीं हैं तो यह null लौटाता है। |
| [getLastElementChild](../../com.aspose.html.dom/documentfragment/lastelementchild/) इस तत्व का अंतिम चाइल्ड तत्व नोड लौटाता है। यदि इस तत्व के पास कोई चाइल्ड तत्व नहीं है तो null लौटाता है। |
| [getLocalName](../../com.aspose.html.dom/node/localname/) इस नोड के क्वालिफाइड नाम का स्थानीय भाग लौटाता है। किसी भी प्रकार के नोड्स के लिए जो [`ELEMENT_NODE`](../../com.aspose.html.dom/node/element_node/) और [`ATTRIBUTE_NODE`](../../com.aspose.html.dom/node/attribute_node/) नहीं हैं और जो DOM Level 1 मेथड से बनाए गए हैं, जैसे [`Document.createElement()`](../../com.aspose.html.dom/document/createelement/), यह हमेशा null रहता है। |
| [getMode](../../com.aspose.html.dom/shadowroot/mode/) वह मोड जिसमें यह ShadowRoot कार्य करता है। |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) Element.packageURI केवल‑पढ़ने‑योग्य प्रॉपर्टी तत्व का पैकेज URI लौटाती है, या null यदि तत्व किसी पैकेज में नहीं है। |
| [getNextElementSibling](../../com.aspose.html.dom/documentfragment/nextelementsibling/) इस तत्व का अगला सिब्लिंग तत्व नोड लौटाता है। यदि इस तत्व के बाद दस्तावेज़ ट्री में कोई सिब्लिंग तत्व नोड नहीं है तो null लौटाता है। |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) पढ़ने‑के‑लिए‑केवल nextSibling प्रॉपर्टी [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस का निर्दिष्ट नोड के बाद तुरंत आने वाले नोड को लौटाती है, या यदि निर्दिष्ट नोड पैरेंट एलिमेंट में अंतिम चाइल्ड है तो null लौटाती है। |
| [getNodeName](../../com.aspose.html.dom/documentfragment/nodename/) इस नोड का नाम, उसके प्रकार के आधार पर। |
| [getNodeType](../../com.aspose.html.dom/documentfragment/nodetype/) आधारभूत वस्तु के प्रकार को दर्शाने वाला कोड। |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | [`Node `](../../com.aspose.html.dom/node/) इंटरफ़ेस की nodeValue प्रॉपर्टी वर्तमान नोड का मान लौटाती या सेट करती है। |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) पढ़ने‑के‑लिए‑केवल ownerDocument प्रॉपर्टी Node इंटरफ़ेस का नोड का शीर्ष‑स्तरीय दस्तावेज़ ऑब्जेक्ट लौटाती है। |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) पढ़ने‑के‑लिए‑केवल parentElement प्रॉपर्टी [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस का DOM नोड का पैरेंट [`Element`](../../com.aspose.html.dom/element/) लौटाती है, या यदि नोड का कोई पैरेंट नहीं है या उसका पैरेंट DOM Element नहीं है तो null। |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) पढ़ने‑के‑लिए‑केवल parentNode प्रॉपर्टी Node इंटरफ़ेस का निर्दिष्ट नोड का पैरेंट DOM ट्री में लौटाती है। |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | prefix केवल‑पढ़ने योग्य प्रॉपर्टी निर्दिष्ट तत्व का पैकेज प्रीफ़िक्स लौटाती है, या null यदि कोई प्रीफ़िक्स निर्दिष्ट नहीं है। |
| [getPreviousElementSibling](../../com.aspose.html.dom/documentfragment/previouselementsibling/) इस तत्व का पूर्ववर्ती भाई तत्व नोड वापस देता है। null यदि इस तत्व के कोई पूर्ववर्ती तत्व भाई नोड नहीं हैं जो दस्तावेज़ वृक्ष में इस से पहले आते हैं। |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) पढ़ने‑के‑लिए‑केवल previousSibling प्रॉपर्टी [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस का निर्दिष्ट नोड से पहले तुरंत आने वाले नोड को उसके पैरेंट के [`childNodes`](../../com.aspose.html.dom/node/firstchild/) सूची में लौटाती है, या यदि निर्दिष्ट नोड सूची में पहला है तो null। |
| [textContent](../../com.aspose.html.dom/documentfragment/textcontent/) { get; set; } | यह एट्रिब्यूट इस नोड और उसके सभी वंशजों का टेक्स्ट कंटेंट लौटाता है। जब इसे null पर निर्धारित किया जाता है, तो इसे सेट करने से कोई प्रभाव नहीं पड़ता। सेट करने पर, इस नोड के सभी संभावित चाइल्ड हटाए जाते हैं और यदि नया स्ट्रिंग खाली या null नहीं है, तो उसे एकल Text नोड से प्रतिस्थापित किया जाता है जिसमें वह स्ट्रिंग हो। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | [`EventTarget `](../../com.aspose.html.dom/eventtarget/) इंटरफ़ेस की addEventListener() मेथड एक फ़ंक्शन सेट करती है जो निर्दिष्ट इवेंट लक्ष्य को पहुँचने पर कॉल किया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | appendChild() मेथड Node इंटरफ़ेस का एक नोड को निर्दिष्ट पैरेंट नोड के बच्चों की सूची के अंत में जोड़ता है। यदि दिया गया चाइल्ड दस्तावेज़ में मौजूदा नोड का रेफ़रेंस है, तो appendChild() इसे उसकी वर्तमान स्थिति से नई स्थिति में ले जाता है (नोड को उसके पैरेंट नोड से हटाने की कोई आवश्यकता नहीं है इससे पहले कि इसे किसी अन्य नोड में जोड़ें)। |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | cloneNode() मेथड Node इंटरफ़ेस का उस नोड की प्रतिलिपि लौटाता है जिस पर यह मेथड कॉल किया गया था। इसका पैरामीटर नियंत्रित करता है कि नोड में मौजूद सबट्री भी क्लोन किया जाए या नहीं। |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | cloneNode() मेथड Node इंटरफ़ेस का उस नोड की प्रतिलिपि लौटाता है जिस पर यह मेथड कॉल किया गया था। इसका पैरामीटर नियंत्रित करता है कि नोड में मौजूद सबट्री भी क्लोन किया जाए या नहीं। |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | निर्दिष्ट [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) पर एक इवेंट डिस्पैच करता है, (सिंक्रोनस रूप से) प्रभावित EventListeners को उचित क्रम में बुलाता है। सामान्य इवेंट प्रोसेसिंग नियम (कैप्चरिंग और वैकल्पिक बबलींग चरण सहित) उन इवेंट्स पर भी लागू होते हैं जो मैन्युअली [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) के साथ डिस्पैच किए जाते हैं। |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ऐप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित हैं। |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | hasChildNodes() मेथड Node इंटरफ़ेस का यह बताता है कि दिए गए [`Node`](../../com.aspose.html.dom/node/) के पास चाइल्ड नोड्स हैं या नहीं, एक बूलियन मान लौटाता है। |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | insertBefore() मेथड Node इंटरफ़ेस का एक नोड को रेफ़रेंस नोड से पहले निर्दिष्ट पैरेंट नोड के चाइल्ड के रूप में डालता है। |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | isDefaultNamespace() मेथड Node इंटरफ़ेस का एक पैकेज URI को आर्ग्यूमेंट के रूप में स्वीकार करता है। यह एक बूलियन मान लौटाता है जो true होता है यदि पैकेज दिए गए नोड पर डिफ़ॉल्ट पैकेज है और नहीं तो false। |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | isEqualNode() मेथड [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस का यह परीक्षण करता है कि दो नोड समान हैं या नहीं। दो नोड समान होते हैं जब उनका प्रकार, परिभाषित विशेषताएँ (तत्वों के लिए, यह उनका ID, चाइल्ड की संख्या आदि) समान हों, उनके एट्रिब्यूट मेल खाते हों, आदि। मिलान करने वाले डेटा पॉइंट्स का विशिष्ट सेट नोड के प्रकार पर निर्भर करता है। |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | isSameNode() मेथड Node इंटरफ़ेस का एक लेगेसी उपनाम है === सख्त समानता ऑपरेटर का। अर्थात, यह परीक्षण करता है कि दो नोड समान हैं या नहीं (दूसरे शब्दों में, क्या वे एक ही ऑब्जेक्ट को रेफ़रेंस करते हैं)। |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | lookupNamespaceURI() मेथड Node इंटरफ़ेस का एक प्रीफ़िक्स को पैरामीटर के रूप में लेता है और यदि पाया जाए तो दिए गए नोड पर उससे संबंधित पैकेज URI लौटाता है (और यदि नहीं मिला तो null)। |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | lookupPrefix() मेथड Node इंटरफ़ेस का एक String लौटाता है जिसमें दिए गए पैकेज URI के लिए प्रीफ़िक्स होता है, यदि मौजूद हो, और यदि नहीं तो null लौटाता है। जब कई प्रीफ़िक्स संभव हों, तो पहला प्रीफ़िक्स लौटाया जाता है। |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | सभी [`Text`](../../com.aspose.html.dom/text/) नोड्स को इस नोड के नीचे सब‑ट्री की पूरी गहराई में रखता है, जिसमें एट्रिब्यूट नोड्स भी शामिल हैं, और उन्हें एक "normal" रूप में बदलता है जहाँ केवल संरचना (जैसे, [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), और [`entity references`](../../com.aspose.html.dom/entityreference/)) ही [`Text`](../../com.aspose.html.dom/text/) नोड्स को अलग करती है, अर्थात् पास‑पास के Text नोड्स या खाली Text नोड्स नहीं होते। इसका उपयोग यह सुनिश्चित करने के लिए किया जा सकता है कि दस्तावेज़ का DOM दृश्य उसी तरह हो जैसा कि इसे सहेजा गया हो और पुनः लोड किया गया हो, और यह तब उपयोगी होता है जब ऐसे ऑपरेशन (जैसे XPointer [XPointer] लुकअप) जो किसी विशेष दस्तावेज़ ट्री संरचना पर निर्भर होते हैं, उपयोग किए जाने हों। यदि [`DOMConfiguration`](../../com.aspose.html/configuration/) ऑब्जेक्ट के "normalize-characters" पैरामीटर, जो [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) से जुड़ा है, true है, तो यह मेथड Text नोड्स के अक्षरों को भी पूरी तरह से सामान्यीकृत करेगा। |
| [querySelector](../../com.aspose.html.dom/documentfragment/queryselector/)(String) | दस्तावेज़ में पहला Element लौटाता है, जो चयनकर्ता से मेल खाता है। |
| [querySelectorAll](../../com.aspose.html.dom/documentfragment/queryselectorall/)(String) | दस्तावेज़ में सभी Elements की एक NodeList लौटाता है, जो चयनकर्ता से मेल खाते हैं। |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Node इंटरफ़ेस का removeChild() मेथड DOM से एक चाइल्ड नोड हटाता है और हटाए गए नोड को लौटाता है। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | चाइल्ड नोड oldChild को newChild से बच्चों की सूची में बदलता है, और oldChild नोड को लौटाता है। यदि newChild एक [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) ऑब्जेक्ट है, तो oldChild को सभी [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) बच्चों द्वारा बदल दिया जाता है, जो उसी क्रम में डाले जाते हैं। यदि newChild पहले से ही ट्री में है, तो उसे पहले हटाया जाता है। |
| [toString](../../com.aspose.html.dom/node/toString/)() | एक स्ट्रिंग लौटाता है जो इस उदाहरण का प्रतिनिधित्व करती है। |

### संबंधित देखें

* class [ShadowRoot](../../com.aspose.html.dom/shadowroot/)
* package [com.aspose.html.dom.svg](../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../)
