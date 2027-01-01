---
title: "Document क्लास"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.Document क्लास। Document पूरे HTML, XML या SVG दस्तावेज़ का प्रतिनिधित्व करता है। अवधारणात्मक रूप से यह दस्तावेज़ वृक्ष की जड़ है और दस्तावेज़ के डेटा तक प्राथमिक पहुँच प्रदान करता है।"
type: docs

url: /hi/java/com.aspose.html.dom/document/
---
## Document class

Document पूरे HTML, XML या SVG दस्तावेज़ का प्रतिनिधित्व करता है। अवधारणात्मक रूप से, यह दस्तावेज़ ट्री की जड़ है, और दस्तावेज़ के डेटा तक प्राथमिक पहुँच प्रदान करता है।

```java
public class Document : Node, IDocumentEvent, IDocumentStyle, IDocumentTraversal, 
    IGlobalEventHandlers, INonElementParentNode, IParentNode, IXPathEvaluator
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getBaseURI](../../com.aspose.html.dom/document/baseuri/) इस नोड का पूर्ण बेस URI या null यदि इम्प्लीमेंटेशन पूर्ण URI प्राप्त नहीं कर सका। |
| [getCharacterSet](../../com.aspose.html.dom/document/characterset/) दस्तावेज़ की एन्कोडिंग प्राप्त करता है। |
| [getCharset](../../com.aspose.html.dom/document/charset/) दस्तावेज़ की एन्कोडिंग प्राप्त करता है। |
| [getChildElementCount](../../com.aspose.html.dom/document/childelementcount/) इस एलिमेंट के चाइल्ड एलिमेंट नोड्स की वर्तमान संख्या लौटाता है। यदि इस एलिमेंट के पास nodeType 1 के कोई चाइल्ड नोड नहीं हैं तो 0। |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Node इंटरफ़ेस की केवल‑पढ़ने योग्य childNodes प्रॉपर्टी दिए गए तत्व के चाइल्ड नोड्स की एक लाइव [`NodeList`](../../com.aspose.html.collections/nodelist/) लौटाती है जहाँ पहला चाइल्ड नोड इंडेक्स 0 को सौंपा जाता है। चाइल्ड नोड्स में तत्व, टेक्स्ट और टिप्पणी शामिल हैं। |
| [getChildren](../../com.aspose.html.dom/document/children/) चाइल्ड एलिमेंट्स लौटाता है। |
| [getContentType](../../com.aspose.html.dom/document/contenttype/) दस्तावेज़ की कंटेंट टाइप प्राप्त करता है। |
| [getContext](../../com.aspose.html.dom/document/context/) वर्तमान ब्राउज़िंग कॉन्टेक्स्ट प्राप्त करता है। |
| [getDefaultView](../../com.aspose.html.dom/document/defaultview/) Document इंटरफ़ेस का defaultView IDL एट्रिब्यूट है, इसे प्राप्त करने पर यह इस Document के ब्राउज़िंग कॉन्टेक्स्ट के WindowProxy ऑब्जेक्ट को लौटाना चाहिए, यदि इस Document का संबंधित ब्राउज़िंग कॉन्टेक्स्ट है, अन्यथा null। |
| [getDoctype](../../com.aspose.html.dom/document/doctype/) इस दस्तावेज़ से जुड़ी Document Type Declaration। |
| [getDocumentElement](../../com.aspose.html.dom/document/documentelement/) यह एक सुविधा एट्रिब्यूट है जो दस्तावेज़ के डॉक्यूमेंट एलिमेंट नोड तक सीधे पहुँच प्रदान करता है। |
| [getDocumentURI](../../com.aspose.html.dom/document/documenturi/) दस्तावेज़ का स्थान या null यदि अपरिभाषित है या यदि Document को DOMImplementation.createDocument द्वारा बनाया गया था। |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) [`Node`](../node/) इंटरफ़ेस की read-only firstChild प्रॉपर्टी ट्री में नोड का पहला चाइल्ड लौटाती है, या यदि नोड के कोई चाइल्ड नहीं हैं तो null लौटाती है। |
| [getFirstElementChild](../../com.aspose.html.dom/document/firstelementchild/) इस एलिमेंट का पहला चाइल्ड एलिमेंट नोड लौटाता है। यदि इस एलिमेंट के पास कोई चाइल्ड एलिमेंट नहीं है तो null। |
| [getImplementation](../../com.aspose.html.dom/document/implementation/) वह DOMImplementation ऑब्जेक्ट जो इस दस्तावेज़ को संभालता है। |
| [getInputEncoding](../../com.aspose.html.dom/document/inputencoding/) दस्तावेज़ की एन्कोडिंग प्राप्त करता है। |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) [`Node`](../node/) इंटरफ़ेस की read-only lastChild प्रॉपर्टी नोड का अंतिम चाइल्ड लौटाती है। यदि इसका पैरेंट एक element है, तो चाइल्ड सामान्यतः एक element नोड, एक टेक्स्ट नोड, या एक कमेंट नोड होता है। यदि कोई चाइल्ड एलिमेंट नहीं हैं तो यह null लौटाती है। |
| [getLastElementChild](../../com.aspose.html.dom/document/lastelementchild/) इस एलिमेंट का अंतिम चाइल्ड एलिमेंट नोड लौटाता है। यदि इस एलिमेंट के पास कोई चाइल्ड एलिमेंट नहीं है तो null। |
| [getLocalName](../../com.aspose.html.dom/node/localname/) इस नोड के योग्य नाम के स्थानीय भाग को लौटाता है। किसी भी प्रकार के नोड्स के लिए, सिवाय [`ELEMENT_NODE`](../node/element_node/) और [`ATTRIBUTE_NODE`](../node/attribute_node/) के, तथा DOM Level 1 विधि जैसे [`Document.createElement()`](./createelement/), यह हमेशा null रहता है। |
| [getLocation](../../com.aspose.html.dom/document/location/) दस्तावेज़ का स्थान। |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) Element.packageURI केवल‑पढ़ने‑योग्य प्रॉपर्टी तत्व का पैकेज URI लौटाती है, या null यदि तत्व किसी पैकेज में नहीं है। |
| [getNextElementSibling](../../com.aspose.html.dom/document/nextelementsibling/) इस तत्व का अगला सिब्लिंग एलिमेंट नोड लौटाता है। null यदि इस तत्व के बाद दस्तावेज़ ट्री में कोई एलिमेंट सिब्लिंग नोड नहीं है। |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) [`Node`](../node/) इंटरफ़ेस की read-only nextSibling प्रॉपर्टी निर्दिष्ट नोड के बाद उसके पैरेंट के [`childNodes`](../node/childnodes/) में तुरंत आने वाले नोड को लौटाती है, या यदि निर्दिष्ट नोड पैरेंट एलिमेंट में अंतिम चाइल्ड है तो null लौटाती है। |
| [getNodeName](../../com.aspose.html.dom/document/nodename/) इस नोड का नाम, उसके प्रकार के आधार पर। |
| [getNodeType](../../com.aspose.html.dom/document/nodetype/) आधारभूत ऑब्जेक्ट के प्रकार को दर्शाने वाला कोड। |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | [`Node `](../node/) इंटरफ़ेस की nodeValue प्रॉपर्टी वर्तमान नोड का मान लौटाती या सेट करती है। |
| [getOrigin](../../com.aspose.html.dom/document/origin/) दस्तावेज़ का मूल प्राप्त करता है। |
| [getOwnerDocument](../../com.aspose.html.dom/document/ownerdocument/) मालिक दस्तावेज़ प्राप्त करता है। |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) [`Node`](../node/) इंटरफ़ेस की read-only parentElement प्रॉपर्टी DOM नोड के पैरेंट [`Element`](../element/) को लौटाती है, या यदि नोड का कोई पैरेंट नहीं है या उसका पैरेंट DOM Element नहीं है तो null। |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) पढ़ने‑के‑लिए‑केवल parentNode प्रॉपर्टी Node इंटरफ़ेस का निर्दिष्ट नोड का पैरेंट DOM ट्री में लौटाती है। |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | prefix केवल‑पढ़ने योग्य प्रॉपर्टी निर्दिष्ट तत्व का पैकेज प्रीफ़िक्स लौटाती है, या null यदि कोई प्रीफ़िक्स निर्दिष्ट नहीं है। |
| [getPreviousElementSibling](../../com.aspose.html.dom/document/previouselementsibling/) इस तत्व का पूर्व सिब्लिंग एलिमेंट नोड लौटाता है। null यदि इस तत्व से पहले दस्तावेज़ ट्री में कोई एलिमेंट सिब्लिंग नोड नहीं है। |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) [`Node`](../node/) इंटरफ़ेस की read-only previousSibling प्रॉपर्टी उसके पैरेंट के [`childNodes`](../node/firstchild/) सूची में निर्दिष्ट नोड से तुरंत पहले वाले नोड को लौटाती है, या यदि निर्दिष्ट नोड सूची में पहला है तो null। |
| [getReadyState](../../com.aspose.html.dom/document/readystate/) दस्तावेज़ की तैयार स्थिति लौटाता है। "loading" जब दस्तावेज़ लोड हो रहा है, "interactive" जब पार्सिंग समाप्त हो गई है लेकिन उप‑संसाधन अभी भी लोड हो रहे हैं, और "complete" जब यह पूरी तरह लोड हो गया है। |
[getStrictErrorChecking]
[setStrictErrorChecking] An attribute specifying whether error checking is enforced or not. When set to false, the implementation is free to not test every possible error case normally defined on DOM operations, and not raise any DOMException on DOM operations or report errors while using Document.normalizeDocument(). In case of error, the behavior is undefined. This attribute is true by default. |
| [getStyleSheets](../../com.aspose.html.dom/document/stylesheets/) एक सूची जिसमें सभी स्टाइल शीट्स स्पष्ट रूप से दस्तावेज़ में लिंक या एम्बेड की गई हैं। HTML दस्तावेज़ों के लिए, इसमें बाहरी स्टाइल शीट्स शामिल हैं, जो HTML LINK तत्व के माध्यम से जुड़ी हैं, और इनलाइन STYLE तत्व। |
| [textContent](../../com.aspose.html.dom/node/textcontent/) { get; set; } | [`Node`](../node/) इंटरफ़ेस की textContent प्रॉपर्टी नोड और उसके वंशजों की टेक्स्ट सामग्री को दर्शाती है। |
[getXmlStandalone]
[setXmlStandalone] An attribute specifying, as part of the XML declaration, whether this document is standalone. This is false when unspecified. |
[getXmlVersion]
[setXmlVersion] An attribute specifying, as part of the XML declaration, the version number of this document. If there is no declaration and if this document supports the "XML" feature, the value is "1.0". If this document does not support the "XML" feature, the value is always null. |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | addEventListener() मेथड [`EventTarget `](../eventtarget/) इंटरफ़ेस का एक फ़ंक्शन सेट करता है जो जब भी निर्दिष्ट इवेंट लक्ष्य को वितरित किया जाता है, कॉल किया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | appendChild() मेथड Node इंटरफ़ेस का एक नोड को निर्दिष्ट पैरेंट नोड के बच्चों की सूची के अंत में जोड़ता है। यदि दिया गया चाइल्ड दस्तावेज़ में मौजूदा नोड का रेफ़रेंस है, तो appendChild() इसे उसकी वर्तमान स्थिति से नई स्थिति में ले जाता है (नोड को उसके पैरेंट नोड से हटाने की कोई आवश्यकता नहीं है इससे पहले कि इसे किसी अन्य नोड में जोड़ें)। |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | cloneNode() मेथड Node इंटरफ़ेस का उस नोड की प्रतिलिपि लौटाता है जिस पर यह मेथड कॉल किया गया था। इसका पैरामीटर नियंत्रित करता है कि नोड में मौजूद सबट्री भी क्लोन किया जाए या नहीं। |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | cloneNode() मेथड Node इंटरफ़ेस का उस नोड की प्रतिलिपि लौटाता है जिस पर यह मेथड कॉल किया गया था। इसका पैरामीटर नियंत्रित करता है कि नोड में मौजूद सबट्री भी क्लोन किया जाए या नहीं। |
| [createAttribute](../../com.aspose.html.dom/document/createattribute/)(String) | Document.createAttribute() मेथड एक नया एट्रिब्यूट नोड बनाता है, और उसे वापस करता है। बनाया गया ऑब्जेक्ट एक नोड बनाता है जो [`Attr`](../attr/) इंटरफ़ेस को लागू करता है। DOM यह लागू नहीं करता कि इस तरीके से किसी विशेष तत्व में किस प्रकार के एट्रिब्यूट जोड़े जा सकते हैं। |
| [createAttributeNS](../../com.aspose.html.dom/document/createattributens/)(String, String) | Document.createAttribute() मेथड एक नया एट्रिब्यूट नोड बनाता है, और उसे लौटाता है। बनाया गया ऑब्जेक्ट एक नोड है जो [Attr](T:com.aspose.html.dom.Attr) इंटरफ़ेस को लागू करता है। DOM यह निर्धारित नहीं करता कि किस प्रकार के एट्रिब्यूट्स को इस तरह किसी विशेष तत्व में जोड़ा जा सकता है। |
| [createCDATASection](../../com.aspose.html.dom/document/createcdatasection/)(String) | निर्दिष्ट स्ट्रिंग के मान वाले एक [`CDATASection`](../cdatasection/) नोड बनाता है। |
| [createComment](../../com.aspose.html.dom/document/createcomment/)(String) | निर्दिष्ट स्ट्रिंग के आधार पर एक [`Comment`](../comment/) नोड बनाता है। |
| [createDocumentFragment](../../com.aspose.html.dom/document/createdocumentfragment/)() | एक नया खाली [`DocumentFragment`](../documentfragment/) बनाता है जिसमें DOM नोड्स को जोड़कर एक ऑफस्क्रीन DOM ट्री बनाया जा सकता है। |
| [createDocumentType](../../com.aspose.html.dom/document/createdocumenttype/)(String, String, String, String) | यह मेथड एक [`DocumentType`](../documenttype/) ऑब्जेक्ट लौटाता है जिसे दस्तावेज़ निर्माण के समय DOMImplementation.createDocument के साथ उपयोग किया जा सकता है या Node.insertBefore() या Node.replaceChild() जैसे मेथड्स के माध्यम से दस्तावेज़ में डाला जा सकता है। |
| [createElement](../../com.aspose.html.dom/document/createelement/)(String) | HTML दस्तावेज़ में, document.createElement() मेथड टैगनाम द्वारा निर्दिष्ट HTML तत्व बनाता है, या यदि टैगनाम पहचाना नहीं जाता तो एक [`HTMLUnknownElement`](../../com.aspose.html/htmlunknownelement/) बनाता है। |
| [createElementNS](../../com.aspose.html.dom/document/createelementns/)(String, String) | दिए गए योग्य नाम और पैकेज URI का एक तत्व बनाता है। |
| [createEntityReference](../../com.aspose.html.dom/document/createentityreference/)(String) | एक EntityReference ऑब्जेक्ट बनाता है। अतिरिक्त रूप से, यदि संदर्भित इकाई ज्ञात है, तो EntityReference नोड की चाइल्ड सूची को संबंधित Entity नोड की समान बना दिया जाता है। |
| [createEvent](../../com.aspose.html.dom/document/createevent/)(String) | इम्प्लीमेंटेशन द्वारा समर्थित प्रकार का एक [`Event`](../../com.aspose.html.dom.events/event/) बनाता है। |
| [createExpression](../../com.aspose.html.dom/document/createexpression/)(String, IXPathNSResolver) | रिजॉल्व्ड पैकेजों के साथ एक पार्स किया गया XPath अभिव्यक्ति बनाता है। यह तब उपयोगी होता है जब किसी अभिव्यक्ति को एप्लिकेशन में पुनः उपयोग किया जाएगा क्योंकि यह अभिव्यक्ति String को अधिक कुशल आंतरिक रूप में कंपाइल करने और अभिव्यक्ति के भीतर उपस्थित सभी पैकेज प्रीफ़िक्स को पूर्व-रिजॉल्व करने की सुविधा देता है। |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/#createnodeiterator)(Node) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया NodeIterator बनाएँ। |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/#createnodeiterator_1)(Node, long) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया NodeIterator बनाएँ। |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/#createnodeiterator_2)(Node, long, INodeFilter) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया NodeIterator बनाएँ। |
| [createNSResolver](../../com.aspose.html.dom/document/creatensresolver/)(Node) | किसी भी DOM नोड को पैकेजों को रिजॉल्व करने के लिए अनुकूलित करता है ताकि XPath अभिव्यक्ति को दस्तावेज़ में जहाँ वह प्रकट हुआ है, उस नोड के संदर्भ के सापेक्ष आसानी से मूल्यांकन किया जा सके। यह एडाप्टर DOM Level 3 मेथड `lookupNamespaceURI` की तरह काम करता है, नोड की पदानुक्रम में उपलब्ध वर्तमान जानकारी का उपयोग करके दिए गए प्रीफ़िक्स से packageURI को रिजॉल्व करता है, और साथ ही इम्प्लिसिट xml प्रीफ़िक्स को भी सही ढंग से रिजॉल्व करता है। |
| [createProcessingInstruction](../../com.aspose.html.dom/document/createprocessinginstruction/)(String, String) | निर्दिष्ट नाम और डेटा Strings के साथ एक ProcessingInstruction नोड बनाता है। |
| [createTextNode](../../com.aspose.html.dom/document/createtextnode/)(String) | निर्दिष्ट String के साथ एक Text नोड बनाता है। |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/#createtreewalker)(Node) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया TreeWalker बनाएँ। |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/#createtreewalker_1)(Node, long) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया TreeWalker बनाएँ। |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/#createtreewalker_2)(Node, long, INodeFilter) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया TreeWalker बनाएँ। |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | निर्दिष्ट [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) पर एक इवेंट डिस्पैच करता है, (सिंक्रोनस रूप से) प्रभावित EventListeners को उचित क्रम में बुलाता है। सामान्य इवेंट प्रोसेसिंग नियम (कैप्चरिंग और वैकल्पिक बबलींग चरण सहित) उन इवेंट्स पर भी लागू होते हैं जो मैन्युअली [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) के साथ डिस्पैच किए जाते हैं। |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ऐप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित हैं। |
| [evaluate](../../com.aspose.html.dom/document/evaluate/)(String, Node, IXPathNSResolver, XPathResultType, object) | एक XPath अभिव्यक्ति String का मूल्यांकन करता है और यदि संभव हो तो निर्दिष्ट प्रकार का परिणाम लौटाता है। |
| [getElementById](../../com.aspose.html.dom/document/getelementbyid/)(String) | Document मेथड getElementById() एक [`Element`](../element/) ऑब्जेक्ट लौटाता है जो उस तत्व को दर्शाता है जिसकी id प्रॉपर्टी निर्दिष्ट स्ट्रिंग से मेल खाती है। चूंकि तत्व IDs को निर्दिष्ट करने पर अद्वितीय होना आवश्यक है, यह किसी विशिष्ट तत्व तक जल्दी पहुँचने का उपयोगी तरीका है। |
| [getElementsByClassName](../../com.aspose.html.dom/document/getelementsbyclassname/)(String) | `Document` इंटरफ़ेस का getElementsByClassName मेथड सभी चाइल्ड तत्वों का एक एरे-समतुल्य ऑब्जेक्ट लौटाता है जिनके पास सभी दिए गए क्लास नाम हैं। |
| [getElementsByTagName](../../com.aspose.html.dom/document/getelementsbytagname/)(String) | `Document` इंटरफ़ेस का getElementsByTagName मेथड दिए गए टैग नाम वाले तत्वों की एक [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) लौटाता है। |
| [getElementsByTagNameNS](../../com.aspose.html.dom/document/getelementsbytagnamens/)(String, String) | दिए गए पैकेज से संबंधित दिए गए टैग नाम वाले तत्वों की एक सूची लौटाता है। पूर्ण दस्तावेज़ खोजा जाता है, जिसमें रूट नोड भी शामिल है। |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | hasChildNodes() मेथड Node इंटरफ़ेस का एक बूलियन मान लौटाता है जो दर्शाता है कि दिया गया [`Node`](../node/) के चाइल्ड नोड्स हैं या नहीं। |
| [importNode](../../com.aspose.html.dom/document/importnode/)(Node, bool) | एक नोड को दूसरे दस्तावेज़ से इस दस्तावेज़ में आयात करता है, मूल दस्तावेज़ से स्रोत नोड को बदले या हटाए बिना; यह मेथड स्रोत नोड की एक नई कॉपी बनाता है। |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | insertBefore() मेथड Node इंटरफ़ेस का एक नोड को रेफ़रेंस नोड से पहले निर्दिष्ट पैरेंट नोड के चाइल्ड के रूप में डालता है। |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | isDefaultNamespace() मेथड Node इंटरफ़ेस का एक पैकेज URI को आर्ग्यूमेंट के रूप में स्वीकार करता है। यह एक बूलियन मान लौटाता है जो true होता है यदि पैकेज दिए गए नोड पर डिफ़ॉल्ट पैकेज है और नहीं तो false। |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | isEqualNode() मेथड [`Node`](../node/) इंटरफ़ेस का दो नोड्स समान हैं या नहीं का परीक्षण करता है। दो नोड्स समान होते हैं जब उनका प्रकार समान हो, परिभाषित विशेषताएँ (elements के लिए, यह उनका ID, चाइल्ड की संख्या, आदि) मेल खाती हों, उनके attributes मेल खाते हों, आदि। किन डेटा बिंदुओं का मिलान आवश्यक है, यह नोड्स के प्रकार पर निर्भर करता है। |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | isSameNode() मेथड Node इंटरफ़ेस का एक लेगेसी उपनाम है === सख्त समानता ऑपरेटर का। अर्थात, यह परीक्षण करता है कि दो नोड समान हैं या नहीं (दूसरे शब्दों में, क्या वे एक ही ऑब्जेक्ट को रेफ़रेंस करते हैं)। |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | lookupNamespaceURI() मेथड Node इंटरफ़ेस का एक प्रीफ़िक्स को पैरामीटर के रूप में लेता है और यदि पाया जाए तो दिए गए नोड पर उससे संबंधित पैकेज URI लौटाता है (और यदि नहीं मिला तो null)। |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | lookupPrefix() मेथड Node इंटरफ़ेस का एक String लौटाता है जिसमें दिए गए पैकेज URI के लिए प्रीफ़िक्स होता है, यदि मौजूद हो, और यदि नहीं तो null लौटाता है। जब कई प्रीफ़िक्स संभव हों, तो पहला प्रीफ़िक्स लौटाया जाता है। |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate)(RequestMessage) | निर्दिष्ट अनुरोध ऑब्जेक्ट के आधार पर दस्तावेज़ लोड करता है, पिछले सामग्री को बदलते हुए। |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate_4)(String) | निर्दिष्ट यूनिफॉर्म रिसोर्स लोकेटर (URL) पर दस्तावेज़ को वर्तमान इंस्टेंस में लोड करता है, पिछले सामग्री को बदलते हुए। |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate_1)(Url) | निर्दिष्ट यूनिफॉर्म रिसोर्स लोकेटर (URL) पर दस्तावेज़ को वर्तमान इंस्टेंस में लोड करता है, पिछले सामग्री को बदलते हुए। |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate_3)(Stream, String) | निर्दिष्ट सामग्री से दस्तावेज़ लोड करता है और सापेक्ष संसाधनों को रिजॉल्व करने के लिए baseUri का उपयोग करता है, पिछले सामग्री को बदलते हुए। दस्तावेज़ लोडिंग स्ट्रीम में वर्तमान स्थिति से शुरू होती है। |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate_2)(Stream, Url) | निर्दिष्ट सामग्री से दस्तावेज़ लोड करता है और सापेक्ष संसाधनों को रिजॉल्व करने के लिए baseUri का उपयोग करता है, पिछले सामग्री को बदलते हुए। दस्तावेज़ लोडिंग स्ट्रीम में वर्तमान स्थिति से शुरू होती है। |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate_6)(String, String) | निर्दिष्ट सामग्री से दस्तावेज़ लोड करता है और सापेक्ष संसाधनों को रिजॉल्व करने के लिए baseUri का उपयोग करता है, पिछले सामग्री को बदलते हुए। |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate_5)(String, Url) | निर्दिष्ट सामग्री से दस्तावेज़ लोड करता है और सापेक्ष संसाधनों को रिजॉल्व करने के लिए baseUri का उपयोग करता है, पिछले सामग्री को बदलते हुए। |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | इस नोड के नीचे उप‑वृक्ष की पूरी गहराई में सभी [`Text`](../text/) नोड्स को, गुणधर्म नोड्स सहित, एक "सामान्य" रूप में रखता है जहाँ केवल संरचना (जैसे, [`elements`](../element/), [`comments`](../comment/), [`processing instructions`](../processinginstruction/), [`CDATA sections`](../cdatasection/), और [`entity references`](../entityreference/)) ही [`Text`](../text/) नोड्स को अलग करती है, अर्थात कोई सटे हुए टेक्स्ट नोड्स या खाली टेक्स्ट नोड्स नहीं होते। इसका उपयोग यह सुनिश्चित करने के लिए किया जा सकता है कि किसी दस्तावेज़ का DOM दृश्य उसी तरह हो जैसा कि उसे सहेजा गया हो और पुनः लोड किया गया हो, और यह तब उपयोगी होता है जब ऐसे संचालन (जैसे XPointer [XPointer] लुकअप) जो किसी विशेष दस्तावेज़ वृक्ष संरचना पर निर्भर करते हैं, उपयोग किए जाने हों। यदि [`DOMConfiguration`](../../com.aspose.html/configuration/) ऑब्जेक्ट के "normalize-characters" पैरामीटर, जो [`Node.ownerDocument`](../node/ownerdocument/) से जुड़ा है, सत्य है, तो यह विधि टेक्स्ट नोड्स के अक्षरों को भी पूरी तरह सामान्यीकृत कर देगी। |
| [querySelector](../../com.aspose.html.dom/document/queryselector/)(String) | दस्तावेज़ में पहला Element लौटाता है, जो चयनकर्ता से मेल खाता है। |
| [querySelectorAll](../../com.aspose.html.dom/document/queryselectorall/)(String) | दस्तावेज़ में सभी Elements की एक NodeList लौटाता है, जो चयनकर्ता से मेल खाते हैं। |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Node इंटरफ़ेस का removeChild() मेथड DOM से एक चाइल्ड नोड हटाता है और हटाए गए नोड को लौटाता है। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [renderTo](../../com.aspose.html.dom/document/renderto/)(IDevice) | यह मेथड वर्तमान दस्तावेज़ की सामग्री को एक निर्दिष्ट ग्राफिकल डिवाइस पर रेंडर करने के लिए उपयोग किया जाता है। |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | बच्चे की सूची में बच्चा नोड oldChild को newChild से बदलता है और oldChild नोड को लौटाता है। यदि newChild एक [`DocumentFragment`](../documentfragment/) ऑब्जेक्ट है, तो oldChild को सभी [`DocumentFragment`](../documentfragment/) बच्चों द्वारा बदला जाता है, जिन्हें उसी क्रम में सम्मिलित किया जाता है। यदि newChild पहले से ही वृक्ष में मौजूद है, तो उसे पहले हटा दिया जाता है। |
| [toString](../../com.aspose.html.dom/node/toString/)() | एक स्ट्रिंग लौटाता है जो इस उदाहरण का प्रतिनिधित्व करती है। |
| [write](../../com.aspose.html.dom/document/write/)(params String[]) | open() द्वारा खोले गए दस्तावेज़ स्ट्रीम में टेक्स्ट की एक String लिखें। ध्यान दें कि यह फ़ंक्शन ऐसा दस्तावेज़ उत्पन्न करेगा जो आवश्यक रूप से DTD द्वारा संचालित नहीं है और इसलिए दस्तावेज़ के संदर्भ में अमान्य परिणाम दे सकता है। |
| [writeLn](../../com.aspose.html.dom/document/writeln/)(params String[]) | open() द्वारा खोले गए दस्तावेज़ स्ट्रीम में टेक्स्ट की एक String के बाद नई पंक्ति कैरेक्टर लिखें। ध्यान दें कि यह फ़ंक्शन ऐसा दस्तावेज़ उत्पन्न करेगा जो आवश्यक रूप से DTD द्वारा संचालित नहीं है और इसलिए दस्तावेज़ के संदर्भ में अमान्य परिणाम दे सकता है। |

## इवेंट्स

| नाम | विवरण |
| --- | --- |
| event [OnAbort](../../com.aspose.html.dom/document/onabort/) | OnAbort इवेंट के लिए इवेंट हैंडलर को प्राप्त करता है या सेट करता है। |
| event [OnBlur](../../com.aspose.html.dom/document/onblur/) | OnBlur इवेंट के लिए इवेंट हैंडलर को प्राप्त करता है या सेट करता है। |
| event [OnCancel](../../com.aspose.html.dom/document/oncancel/) | OnCancel इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnCanplay](../../com.aspose.html.dom/document/oncanplay/) | OnCanplay इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnCanPlayThrough](../../com.aspose.html.dom/document/oncanplaythrough/) | OnCanPlayThrough इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnChange](../../com.aspose.html.dom/document/onchange/) | OnChange इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnClick](../../com.aspose.html.dom/document/onclick/) | OnClick इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnCueChange](../../com.aspose.html.dom/document/oncuechange/) | OnCueChange इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnDblClick](../../com.aspose.html.dom/document/ondblclick/) | OnDblClick इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnDurationChange](../../com.aspose.html.dom/document/ondurationchange/) | OnDurationChange इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnEmptied](../../com.aspose.html.dom/document/onemptied/) | OnEmptied इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnEnded](../../com.aspose.html.dom/document/onended/) | OnEnded इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnError](../../com.aspose.html.dom/document/onerror/) | OnError इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnFocus](../../com.aspose.html.dom/document/onfocus/) | OnFocus इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnInput](../../com.aspose.html.dom/document/oninput/) | OnInput इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnInvalid](../../com.aspose.html.dom/document/oninvalid/) | OnInvalid इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnKeyDown](../../com.aspose.html.dom/document/onkeydown/) | OnKeyDown इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnKeyPress](../../com.aspose.html.dom/document/onkeypress/) | OnKeyPress इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnKeyUp](../../com.aspose.html.dom/document/onkeyup/) | OnKeyUp इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnLoad](../../com.aspose.html.dom/document/onload/) | OnLoad इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnLoadedData](../../com.aspose.html.dom/document/onloadeddata/) | OnLoadedData इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnLoadedMetadata](../../com.aspose.html.dom/document/onloadedmetadata/) | OnLoadedMetadata इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnLoadStart](../../com.aspose.html.dom/document/onloadstart/) | OnLoadStart इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnMouseDown](../../com.aspose.html.dom/document/onmousedown/) | OnMouseDown इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnMouseEnter](../../com.aspose.html.dom/document/onmouseenter/) | OnMouseEnter इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnMouseLeave](../../com.aspose.html.dom/document/onmouseleave/) | OnMouseLeave इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnMouseMove](../../com.aspose.html.dom/document/onmousemove/) | OnMouseMove इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnMouseOut](../../com.aspose.html.dom/document/onmouseout/) | OnMouseOut इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnMouseOver](../../com.aspose.html.dom/document/onmouseover/) | OnMouseOver इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnMouseUp](../../com.aspose.html.dom/document/onmouseup/) | OnMouseUp इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnMouseWheel](../../com.aspose.html.dom/document/onmousewheel/) | OnMouseWheel इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnPause](../../com.aspose.html.dom/document/onpause/) | OnPause इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnPlay](../../com.aspose.html.dom/document/onplay/) | OnPlay इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnPlaying](../../com.aspose.html.dom/document/onplaying/) | OnPlaying इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnProgress](../../com.aspose.html.dom/document/onprogress/) | OnProgress इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnRateChange](../../com.aspose.html.dom/document/onratechange/) | OnRateChange इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnReadyStateChange](../../com.aspose.html.dom/document/onreadystatechange/) | OnReadyStateChange इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnReset](../../com.aspose.html.dom/document/onreset/) | OnReset इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnResize](../../com.aspose.html.dom/document/onresize/) | OnResize इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnScroll](../../com.aspose.html.dom/document/onscroll/) | OnScroll इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnSeeked](../../com.aspose.html.dom/document/onseeked/) | OnSeeked इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnSeeking](../../com.aspose.html.dom/document/onseeking/) | OnSeeking इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnSelect](../../com.aspose.html.dom/document/onselect/) | OnSelect इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnShow](../../com.aspose.html.dom/document/onshow/) | OnShow इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnStalled](../../com.aspose.html.dom/document/onstalled/) | OnStalled इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnSubmit](../../com.aspose.html.dom/document/onsubmit/) | OnSubmit इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnSuspend](../../com.aspose.html.dom/document/onsuspend/) | OnSuspend इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnTimeUpdate](../../com.aspose.html.dom/document/ontimeupdate/) | OnTimeUpdate इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnToggle](../../com.aspose.html.dom/document/ontoggle/) | OnToggle इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnVolumeChange](../../com.aspose.html.dom/document/onvolumechange/) | OnVolumeChange इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |
| event [OnWaiting](../../com.aspose.html.dom/document/onwaiting/) | OnWaiting इवेंट के लिए इवेंट हैंडलर प्राप्त करता है या सेट करता है। |

### संबंधित देखें

* class [Node](../node/)
* interface [IDocumentEvent](../../com.aspose.html.dom.events/idocumentevent/)
* interface [IDocumentStyle](../../com.aspose.html.dom.css/idocumentstyle/)
* interface [IDocumentTraversal](../../com.aspose.html.dom.traversal/idocumenttraversal/)
* interface [IGlobalEventHandlers](../iglobaleventhandlers/)
* interface [INonElementParentNode](../inonelementparentnode/)
* interface [IParentNode](../iparentnode/)
* interface [IXPathEvaluator](../../com.aspose.html.dom.xpath/ixpathevaluator/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
