---
title: "HTMLDocument वर्ग"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.HTMLDocument वर्ग। एक HTML दस्तावेज़ का प्रतिनिधित्व करता है। सभी शीर्ष स्तर के HTML ऑब्जेक्ट इस ऑब्जेक्ट में जोड़े जाते हैं। यह वर्ग ब्राउज़र में हम जो देखते हैं, उसी रूप में HTML पेज का प्रतिनिधित्व करता है। सभी फ़ॉर्म, टेबल, स्क्रिप्ट ... इस वर्ग के इंटरफ़ेस के माध्यम से HTML पेज में जोड़े जाते हैं। HTMLDocument सबसे सामान्य Document इंटरफ़ेस का HTML कार्यान्वयन है और दोनों DOM - Document Object Model के मूल बिंदु हैं। ये अवधारणाएँ आधिकारिक वेब विकास आधार या मानकों के पूर्ण अनुरूप हैं। वेब विकास के उद्देश्यों के लिए आप सामान्यतः HTMLDocument को उस Document का उपनाम मान सकते हैं जिस पर HTMLDocument आधारित है।"
type: docs

url: /hi/java/com.aspose.html/htmldocument/
---
## HTMLDocument class

एक HTML दस्तावेज़ को दर्शाता है। सभी शीर्ष स्तर के HTML ऑब्जेक्ट्स इस ऑब्जेक्ट में जोड़े जाते हैं। यह क्लास HTML पेज को उस रूप में प्रस्तुत करती है जैसा हम ब्राउज़र में देखते हैं। सभी फॉर्म, टेबल, स्क्रिप्ट आदि इस क्लास के इंटरफ़ेस के माध्यम से HTML पेज में जोड़े जाते हैं। [HTMLDocument](https://dom.spec.whatwg.org/#ref-for-dom-domimplementation-createhtmldocument) अधिकांश सामान्य [Document](https://dom.spec.whatwg.org/#document) इंटरफ़ेस का HTML कार्यान्वयन है और दोनों [DOM](https://dom.spec.whatwg.org/) - Document Object Model के कोर या रूट पॉइंट हैं। ये अवधारणाएँ आधिकारिक वेब विकास आधार या मानकों के पूर्ण अनुरूप हैं। वेब विकास के उद्देश्यों के लिए, आप सामान्यतः HTMLDocument को Document का उपनाम मान सकते हैं, जिस पर HTMLDocument आधारित है।

```java
public class HTMLDocument : Document, IDocumentCSS
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [HTMLDocument](htmldocument/#constructor)() | HTMLDocument कंस्ट्रक्टर एक नया HTML दस्तावेज़ ऑब्जेक्ट बनाता है जो ब्राउज़र में लोड किया गया वेब पेज है और पेज की सामग्री में प्रवेश बिंदु के रूप में कार्य करता है। |
| [HTMLDocument](htmldocument/#constructor_1)(Configuration) | HTMLDocument कंस्ट्रक्टर एक नया HTML दस्तावेज़ ऑब्जेक्ट बनाता है जो ब्राउज़र में लोड किया गया वेब पेज है और पेज की सामग्री में प्रवेश बिंदु के रूप में कार्य करता है। |
| [HTMLDocument](htmldocument/#constructor_2)(RequestMessage) | [`RequestMessage`](../../com.aspose.html.net/requestmessage/) ऑब्जेक्ट से एक HTML दस्तावेज़ बनाता है। |
| [HTMLDocument](htmldocument/#constructor_10)(String) | एक पते से HTML दस्तावेज़ लोड करता है। |
| [HTMLDocument](htmldocument/#constructor_4)(Url) | एक URL से HTML दस्तावेज़ लोड करता है। |
| [HTMLDocument](htmldocument/#constructor_3)(RequestMessage, Configuration) | [RequestMessage](T:com.aspose.html.net.RequestMessage) ऑब्जेक्ट से एक HTML दस्तावेज़ बनाता है। |
| [HTMLDocument](htmldocument/#constructor_8)(Stream, String) | [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream) सामग्री से निर्दिष्ट base-uri के साथ एक HTML दस्तावेज़ बनाता है, जिसका उपयोग सापेक्ष संसाधनों के पथ को हल करने के लिए किया जाता है। |
| [HTMLDocument](htmldocument/#constructor_6)(Stream, Url) | [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream) सामग्री से निर्दिष्ट base-uri के साथ एक HTML दस्तावेज़ बनाता है, जिसका उपयोग सापेक्ष संसाधनों के पथ को हल करने के लिए किया जाता है। |
| [HTMLDocument](htmldocument/#constructor_11)(String, Configuration) | निर्दिष्ट पर्यावरण कॉन्फ़िगरेशन सेटिंग्स के साथ एक पते से HTML दस्तावेज़ लोड करता है। |
| [HTMLDocument](htmldocument/#constructor_14)(String, String) | निर्दिष्ट base-uri के साथ स्ट्रिंग सामग्री से एक HTML दस्तावेज़ बनाता है। |
| [HTMLDocument](htmldocument/#constructor_12)(String, Url) | निर्दिष्ट base-uri के साथ स्ट्रिंग सामग्री से एक HTML दस्तावेज़ बनाता है। |
| [HTMLDocument](htmldocument/#constructor_5)(Url, Configuration) | निर्दिष्ट पर्यावरण कॉन्फ़िगरेशन सेटिंग्स के साथ एक URL से HTML दस्तावेज़ लोड करता है। |
| [HTMLDocument](htmldocument/#constructor_9)(Stream, String, Configuration) | [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream) सामग्री से निर्दिष्ट base-uri और पर्यावरण कॉन्फ़िगरेशन सेटिंग्स के साथ एक HTML दस्तावेज़ बनाता है। |
| [HTMLDocument](htmldocument/#constructor_7)(Stream, Url, Configuration) | [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream) सामग्री से निर्दिष्ट base-uri और पर्यावरण कॉन्फ़िगरेशन सेटिंग्स के साथ एक HTML दस्तावेज़ बनाता है। |
| [HTMLDocument](htmldocument/#constructor_15)(String, String, Configuration) | निर्दिष्ट base-uri और पर्यावरण कॉन्फ़िगरेशन सेटिंग्स के साथ स्ट्रिंग सामग्री से एक HTML दस्तावेज़ बनाता है। |
| [HTMLDocument](htmldocument/#constructor_13)(String, Url, Configuration) | निर्दिष्ट base-uri और पर्यावरण कॉन्फ़िगरेशन सेटिंग्स के साथ स्ट्रिंग सामग्री से एक HTML दस्तावेज़ बनाता है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getAnchors](../../com.aspose.html/htmldocument/anchors/) दस्तावेज़ में सभी एंकर (`A`) तत्वों का संग्रह, जिनमें `name` एट्रिब्यूट का मान होता है। पिछली संगतता के कारण, लौटाया गया एंकर सेट केवल उन एंकर को शामिल करता है जो `name` एट्रिब्यूट के साथ बनाए गए हैं, न कि `id` एट्रिब्यूट वाले। ध्यान दें कि [[XHTML 1.0](http://www.w3.org/TR/2002/REC-xhtml1-20020801)] में `name` एट्रिब्यूट (सेक्शन 4.10 देखें) का कोई अर्थ नहीं है और यह केवल लेगेसी यूज़र एजेंट्स के लिए मौजूद है: इसके बजाय `id` एट्रिब्यूट उपयोग किया जाता है। उपयोगकर्ताओं को [[DOM Level 2 Traversal](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113)] द्वारा प्रदान किए गए इटरटर मेकेनिज़्म को प्राथमिकता देनी चाहिए। |
| [getApplets](../../com.aspose.html/htmldocument/applets/) दस्तावेज़ में सभी `OBJECT` तत्वों का संग्रह जो एप्प्लेट्स और `APPLET` (अप्रचलित) तत्वों को शामिल करते हैं। |
| [getBaseURI](../../com.aspose.html.dom/document/baseuri/) इस नोड का पूर्ण बेस URI या null यदि इम्प्लीमेंटेशन पूर्ण URI प्राप्त नहीं कर सका। |
[getBody]
[setBody] The element that contains the content for the document. In documents with `BODY` contents, returns the `BODY`element. In frameset documents, this returns the outermost `FRAMESET` element. |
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
| [getDomain](../../com.aspose.html/htmldocument/domain/) सर्वर का डोमेन नाम जिसने दस्तावेज़ सर्व किया, या `null` यदि सर्वर को डोमेन नाम से पहचाना नहीं जा सकता। |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस की केवल‑पढ़ने योग्य firstChild प्रॉपर्टी नोड के ट्री में पहला चाइल्ड लौटाती है, या यदि नोड के कोई बच्चे नहीं हैं तो null। |
| [getFirstElementChild](../../com.aspose.html.dom/document/firstelementchild/) इस एलिमेंट का पहला चाइल्ड एलिमेंट नोड लौटाता है। यदि इस एलिमेंट के पास कोई चाइल्ड एलिमेंट नहीं है तो null। |
| [getForms](../../com.aspose.html/htmldocument/forms/) दस्तावेज़ के सभी फ़ॉर्म का संग्रह। |
| [getImages](../../com.aspose.html/htmldocument/images/) दस्तावेज़ में सभी `IMG` तत्वों का संग्रह। पिछली संगतता के लिए व्यवहार केवल `IMG` तत्वों तक सीमित है। [[HTML 4.01](http://www.w3.org/TR/1999/REC-html401-19991224)] के अनुसार, छवियों को शामिल करने के लिए लेखक `OBJECT` तत्व या `IMG` तत्व का उपयोग कर सकते हैं। इसलिए, इस एट्रिब्यूट का उपयोग करके दस्तावेज़ में छवियों को खोजने की बजाय HTML 4.01 के साथ `getElementsByTagName` या XHTML 1.0 के साथ `getElementsByTagNameNS` का उपयोग करने की सलाह दी जाती है। |
| [getImplementation](../../com.aspose.html.dom/document/implementation/) वह DOMImplementation ऑब्जेक्ट जो इस दस्तावेज़ को संभालता है। |
| [getInputEncoding](../../com.aspose.html.dom/document/inputencoding/) दस्तावेज़ की एन्कोडिंग प्राप्त करता है। |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस की केवल‑पढ़ने योग्य lastChild प्रॉपर्टी नोड का अंतिम चाइल्ड लौटाती है। यदि इसका पैरेंट एक तत्व है, तो चाइल्ड आमतौर पर एक एलिमेंट नोड, टेक्स्ट नोड, या टिप्पणी नोड होता है। यदि कोई चाइल्ड एलिमेंट नहीं हैं तो यह null लौटाता है। |
| [getLastElementChild](../../com.aspose.html.dom/document/lastelementchild/) इस एलिमेंट का अंतिम चाइल्ड एलिमेंट नोड लौटाता है। यदि इस एलिमेंट के पास कोई चाइल्ड एलिमेंट नहीं है तो null। |
| [getLinks](../../com.aspose.html/htmldocument/links/) सभी `AREA` तत्वों और एंकर (`A`) तत्वों का संग्रह है जो दस्तावेज़ में `href` विशेषता के मान के साथ होते हैं। |
| [getLocalName](../../com.aspose.html.dom/node/localname/) इस नोड के क्वालिफाइड नाम का स्थानीय भाग लौटाता है। किसी भी प्रकार के नोड्स के लिए जो [`ELEMENT_NODE`](../../com.aspose.html.dom/node/element_node/) और [`ATTRIBUTE_NODE`](../../com.aspose.html.dom/node/attribute_node/) नहीं हैं और जो DOM Level 1 मेथड से बनाए गए हैं, जैसे [`Document.createElement()`](../../com.aspose.html.dom/document/createelement/), यह हमेशा null रहता है। |
| [getLocation](../../com.aspose.html.dom/document/location/) दस्तावेज़ का स्थान। |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) Element.packageURI केवल‑पढ़ने‑योग्य प्रॉपर्टी तत्व का पैकेज URI लौटाती है, या null यदि तत्व किसी पैकेज में नहीं है। |
| [getNextElementSibling](../../com.aspose.html.dom/document/nextelementsibling/) इस तत्व का अगला सिब्लिंग एलिमेंट नोड लौटाता है। null यदि इस तत्व के बाद दस्तावेज़ ट्री में कोई एलिमेंट सिब्लिंग नोड नहीं है। |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) पढ़ने‑के‑लिए‑केवल nextSibling प्रॉपर्टी [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस का निर्दिष्ट नोड के बाद तुरंत आने वाले नोड को लौटाती है, या यदि निर्दिष्ट नोड पैरेंट एलिमेंट में अंतिम चाइल्ड है तो null लौटाती है। |
| [getNodeName](../../com.aspose.html.dom/document/nodename/) इस नोड का नाम, उसके प्रकार के आधार पर। |
| [getNodeType](../../com.aspose.html.dom/document/nodetype/) आधारभूत ऑब्जेक्ट के प्रकार को दर्शाने वाला कोड। |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | [`Node `](../../com.aspose.html.dom/node/) इंटरफ़ेस की nodeValue प्रॉपर्टी वर्तमान नोड का मान लौटाती या सेट करती है। |
| [getOrigin](../../com.aspose.html.dom/document/origin/) दस्तावेज़ का मूल प्राप्त करता है। |
| [getOwnerDocument](../../com.aspose.html.dom/document/ownerdocument/) मालिक दस्तावेज़ प्राप्त करता है। |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) पढ़ने‑के‑लिए‑केवल parentElement प्रॉपर्टी [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस का DOM नोड का पैरेंट [`Element`](../../com.aspose.html.dom/element/) लौटाती है, या यदि नोड का कोई पैरेंट नहीं है या उसका पैरेंट DOM Element नहीं है तो null। |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) पढ़ने‑के‑लिए‑केवल parentNode प्रॉपर्टी Node इंटरफ़ेस का निर्दिष्ट नोड का पैरेंट DOM ट्री में लौटाती है। |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | prefix केवल‑पढ़ने योग्य प्रॉपर्टी निर्दिष्ट तत्व का पैकेज प्रीफ़िक्स लौटाती है, या null यदि कोई प्रीफ़िक्स निर्दिष्ट नहीं है। |
| [getPreviousElementSibling](../../com.aspose.html.dom/document/previouselementsibling/) इस तत्व का पूर्व सिब्लिंग एलिमेंट नोड लौटाता है। null यदि इस तत्व से पहले दस्तावेज़ ट्री में कोई एलिमेंट सिब्लिंग नोड नहीं है। |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) पढ़ने‑के‑लिए‑केवल previousSibling प्रॉपर्टी [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस का निर्दिष्ट नोड से पहले तुरंत आने वाले नोड को उसके पैरेंट के [`childNodes`](../../com.aspose.html.dom/node/firstchild/) सूची में लौटाती है, या यदि निर्दिष्ट नोड सूची में पहला है तो null। |
| [getReadyState](../../com.aspose.html.dom/document/readystate/) दस्तावेज़ की तैयार स्थिति लौटाता है। "loading" जब दस्तावेज़ लोड हो रहा है, "interactive" जब पार्सिंग समाप्त हो गई है लेकिन उप‑संसाधन अभी भी लोड हो रहे हैं, और "complete" जब यह पूरी तरह लोड हो गया है। |
| [getReferrer](../../com.aspose.html/htmldocument/referrer/) इस पृष्ठ को लिंक करने वाले पृष्ठ का URI [[IETF RFC 2396](http://www.ietf.org/rfc/rfc2396.txt)] लौटाता है। यदि उपयोगकर्ता सीधे (लिंक के माध्यम से नहीं, बल्कि उदाहरण के लिए बुकमार्क द्वारा) पृष्ठ पर गया हो तो मान एक खाली स्ट्रिंग होगा। |
[getStrictErrorChecking]
[setStrictErrorChecking] An attribute specifying whether error checking is enforced or not. When set to false, the implementation is free to not test every possible error case normally defined on DOM operations, and not raise any DOMException on DOM operations or report errors while using Document.normalizeDocument(). In case of error, the behavior is undefined. This attribute is true by default. |
| [getStyleSheets](../../com.aspose.html.dom/document/stylesheets/) एक सूची जिसमें सभी स्टाइल शीट्स स्पष्ट रूप से दस्तावेज़ में लिंक या एम्बेड की गई हैं। HTML दस्तावेज़ों के लिए, इसमें बाहरी स्टाइल शीट्स शामिल हैं, जो HTML LINK तत्व के माध्यम से जुड़ी हैं, और इनलाइन STYLE तत्व। |
| [textContent](../../com.aspose.html.dom/node/textcontent/) { get; set; } | [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस की textContent प्रॉपर्टी नोड और उसकी संतानों की पाठ सामग्री का प्रतिनिधित्व करती है। |
[getTitle]
[setTitle] The title of a document as specified by the `TITLE` element in the head of the document. |
[getXmlStandalone]
[setXmlStandalone] An attribute specifying, as part of the XML declaration, whether this document is standalone. This is false when unspecified. |
[getXmlVersion]
[setXmlVersion] An attribute specifying, as part of the XML declaration, the version number of this document. If there is no declaration and if this document supports the "XML" feature, the value is "1.0". If this document does not support the "XML" feature, the value is always null. |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | [`EventTarget `](../../com.aspose.html.dom/eventtarget/) इंटरफ़ेस की addEventListener() मेथड एक फ़ंक्शन सेट करती है जो निर्दिष्ट इवेंट लक्ष्य को पहुँचने पर कॉल किया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | appendChild() मेथड Node इंटरफ़ेस का एक नोड को निर्दिष्ट पैरेंट नोड के बच्चों की सूची के अंत में जोड़ता है। यदि दिया गया चाइल्ड दस्तावेज़ में मौजूदा नोड का रेफ़रेंस है, तो appendChild() इसे उसकी वर्तमान स्थिति से नई स्थिति में ले जाता है (नोड को उसके पैरेंट नोड से हटाने की कोई आवश्यकता नहीं है इससे पहले कि इसे किसी अन्य नोड में जोड़ें)। |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | cloneNode() मेथड Node इंटरफ़ेस का उस नोड की प्रतिलिपि लौटाता है जिस पर यह मेथड कॉल किया गया था। इसका पैरामीटर नियंत्रित करता है कि नोड में मौजूद सबट्री भी क्लोन किया जाए या नहीं। |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | cloneNode() मेथड Node इंटरफ़ेस का उस नोड की प्रतिलिपि लौटाता है जिस पर यह मेथड कॉल किया गया था। इसका पैरामीटर नियंत्रित करता है कि नोड में मौजूद सबट्री भी क्लोन किया जाए या नहीं। |
| [createAttribute](../../com.aspose.html.dom/document/createattribute/)(String) | Document.createAttribute() मेथड एक नया एट्रिब्यूट नोड बनाता है, और उसे लौटाता है। बनाया गया ऑब्जेक्ट एक नोड है जो [`Attr`](../../com.aspose.html.dom/attr/) इंटरफ़ेस को लागू करता है। DOM यह निर्धारित नहीं करता कि किस प्रकार के एट्रिब्यूट्स को इस तरह किसी विशेष तत्व में जोड़ा जा सकता है। |
| [createAttributeNS](../../com.aspose.html.dom/document/createattributens/)(String, String) | Document.createAttribute() मेथड एक नया एट्रिब्यूट नोड बनाता है, और उसे लौटाता है। बनाया गया ऑब्जेक्ट एक नोड है जो [Attr](T:com.aspose.html.dom.Attr) इंटरफ़ेस को लागू करता है। DOM यह निर्धारित नहीं करता कि किस प्रकार के एट्रिब्यूट्स को इस तरह किसी विशेष तत्व में जोड़ा जा सकता है। |
| [createCDATASection](../../com.aspose.html.dom/document/createcdatasection/)(String) | [`CDATASection`](../../com.aspose.html.dom/cdatasection/) नोड बनाता है जिसकी मान निर्दिष्ट स्ट्रिंग है। |
| [createComment](../../com.aspose.html.dom/document/createcomment/)(String) | [`Comment`](../../com.aspose.html.dom/comment/) नोड बनाता है जो निर्दिष्ट स्ट्रिंग को लेता है। |
| [createDocumentFragment](../../com.aspose.html.dom/document/createdocumentfragment/)() | [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) एक नया खाली नोड बनाता है जिसमें DOM नोड्स जोड़े जा सकते हैं ताकि एक ऑफ‑स्क्रीन DOM ट्री बनाया जा सके। |
| [createDocumentType](../../com.aspose.html.dom/document/createdocumenttype/)(String, String, String, String) | यह मेथड एक [`DocumentType`](../../com.aspose.html.dom/documenttype/) ऑब्जेक्ट लौटाता है जिसे दस्तावेज़ निर्माण के समय DOMImplementation.createDocument के साथ उपयोग किया जा सकता है या Node.insertBefore() या Node.replaceChild() जैसे मेथड्स के द्वारा दस्तावेज़ में डाला जा सकता है। |
| [createElement](../../com.aspose.html.dom/document/createelement/)(String) | एक HTML दस्तावेज़ में, document.createElement() मेथड टैगनाम द्वारा निर्दिष्ट HTML तत्व बनाता है, या यदि टैगनाम पहचाना नहीं जाता है तो एक [`HTMLUnknownElement`](../htmlunknownelement/) बनाता है। |
| [createElementNS](../../com.aspose.html.dom/document/createelementns/)(String, String) | दिए गए योग्य नाम और पैकेज URI का एक तत्व बनाता है। |
| [createEntityReference](../../com.aspose.html.dom/document/createentityreference/)(String) | एक EntityReference ऑब्जेक्ट बनाता है। अतिरिक्त रूप से, यदि संदर्भित इकाई ज्ञात है, तो EntityReference नोड की चाइल्ड सूची को संबंधित Entity नोड की समान बना दिया जाता है। |
| [createEvent](../../com.aspose.html.dom/document/createevent/)(String) | इम्प्लीमेंटेशन द्वारा समर्थित प्रकार का एक [`Event`](../../com.aspose.html.dom.events/event/) बनाता है। |
| [createExpression](../../com.aspose.html.dom/document/createexpression/)(String, IXPathNSResolver) | रिजॉल्व्ड पैकेजों के साथ एक पार्स किया गया XPath अभिव्यक्ति बनाता है। यह तब उपयोगी होता है जब किसी अभिव्यक्ति को एप्लिकेशन में पुनः उपयोग किया जाएगा क्योंकि यह अभिव्यक्ति String को अधिक कुशल आंतरिक रूप में कंपाइल करने और अभिव्यक्ति के भीतर उपस्थित सभी पैकेज प्रीफ़िक्स को पूर्व-रिजॉल्व करने की सुविधा देता है। |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/)(Node) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया NodeIterator बनाएँ। |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/)(Node, long) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया NodeIterator बनाएँ। |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/)(Node, long, INodeFilter) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया NodeIterator बनाएँ। |
| [createNSResolver](../../com.aspose.html.dom/document/creatensresolver/)(Node) | किसी भी DOM नोड को पैकेजों को रिजॉल्व करने के लिए अनुकूलित करता है ताकि XPath अभिव्यक्ति को दस्तावेज़ में जहाँ वह प्रकट हुआ है, उस नोड के संदर्भ के सापेक्ष आसानी से मूल्यांकन किया जा सके। यह एडाप्टर DOM Level 3 मेथड `lookupNamespaceURI` की तरह काम करता है, नोड की पदानुक्रम में उपलब्ध वर्तमान जानकारी का उपयोग करके दिए गए प्रीफ़िक्स से packageURI को रिजॉल्व करता है, और साथ ही इम्प्लिसिट xml प्रीफ़िक्स को भी सही ढंग से रिजॉल्व करता है। |
| [createProcessingInstruction](../../com.aspose.html.dom/document/createprocessinginstruction/)(String, String) | निर्दिष्ट नाम और डेटा Strings के साथ एक ProcessingInstruction नोड बनाता है। |
| [createTextNode](../../com.aspose.html.dom/document/createtextnode/)(String) | निर्दिष्ट String के साथ एक Text नोड बनाता है। |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/)(Node) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया TreeWalker बनाएँ। |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/)(Node, long) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया TreeWalker बनाएँ। |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/)(Node, long, INodeFilter) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया TreeWalker बनाएँ। |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | निर्दिष्ट [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) पर एक इवेंट डिस्पैच करता है, (सिंक्रोनस रूप से) प्रभावित EventListeners को उचित क्रम में बुलाता है। सामान्य इवेंट प्रोसेसिंग नियम (कैप्चरिंग और वैकल्पिक बबलींग चरण सहित) उन इवेंट्स पर भी लागू होते हैं जो मैन्युअली [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) के साथ डिस्पैच किए जाते हैं। |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ऐप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित हैं। |
| [evaluate](../../com.aspose.html.dom/document/evaluate/)(String, Node, IXPathNSResolver, XPathResultType, object) | एक XPath अभिव्यक्ति String का मूल्यांकन करता है और यदि संभव हो तो निर्दिष्ट प्रकार का परिणाम लौटाता है। |
| [getElementById](../../com.aspose.html.dom/document/getelementbyid/)(String) | Document मेथड getElementById() एक [`Element`](../../com.aspose.html.dom/element/) ऑब्जेक्ट लौटाता है जो उस तत्व को दर्शाता है जिसकी id प्रॉपर्टी निर्दिष्ट String से मेल खाती है। चूँकि तत्व IDs को विशिष्ट होना आवश्यक है यदि निर्दिष्ट किया गया हो, इसलिए यह एक विशिष्ट तत्व तक जल्दी पहुँचने का उपयोगी तरीका है। |
| [getElementsByClassName](../../com.aspose.html.dom/document/getelementsbyclassname/)(String) | [`Document`](../../com.aspose.html.dom/document/) इंटरफ़ेस की getElementsByClassName मेथड सभी चाइल्ड तत्वों का एक एरे-सम समान ऑब्जेक्ट लौटाती है जिनके पास सभी दिए गए क्लास नाम हैं। |
| [getElementsByTagName](../../com.aspose.html.dom/document/getelementsbytagname/)(String) | [`Document`](../../com.aspose.html.dom/document/) इंटरफ़ेस की getElementsByTagName मेथड दिए गए टैग नाम वाले तत्वों की एक [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) लौटाती है। |
| [getElementsByTagNameNS](../../com.aspose.html.dom/document/getelementsbytagnamens/)(String, String) | दिए गए पैकेज से संबंधित दिए गए टैग नाम वाले तत्वों की एक सूची लौटाता है। पूर्ण दस्तावेज़ खोजा जाता है, जिसमें रूट नोड भी शामिल है। |
| [getOverrideStyle](../../com.aspose.html/htmldocument/getoverridestyle/)(Element, String) | यह मेथड निर्दिष्ट तत्व और निर्दिष्ट प्स्यूडो-एलिमेंट के लिए ओवरराइड स्टाइल घोषणा प्राप्त करने के लिए उपयोग किया जाता है। |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | hasChildNodes() मेथड Node इंटरफ़ेस का यह बताता है कि दिए गए [`Node`](../../com.aspose.html.dom/node/) के पास चाइल्ड नोड्स हैं या नहीं, एक बूलियन मान लौटाता है। |
| [importNode](../../com.aspose.html.dom/document/importnode/)(Node, bool) | एक नोड को दूसरे दस्तावेज़ से इस दस्तावेज़ में आयात करता है, मूल दस्तावेज़ से स्रोत नोड को बदले या हटाए बिना; यह मेथड स्रोत नोड की एक नई कॉपी बनाता है। |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | insertBefore() मेथड Node इंटरफ़ेस का एक नोड को रेफ़रेंस नोड से पहले निर्दिष्ट पैरेंट नोड के चाइल्ड के रूप में डालता है। |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | isDefaultNamespace() मेथड Node इंटरफ़ेस का एक पैकेज URI को आर्ग्यूमेंट के रूप में स्वीकार करता है। यह एक बूलियन मान लौटाता है जो true होता है यदि पैकेज दिए गए नोड पर डिफ़ॉल्ट पैकेज है और नहीं तो false। |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | isEqualNode() मेथड [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस का यह परीक्षण करता है कि दो नोड समान हैं या नहीं। दो नोड समान होते हैं जब उनका प्रकार, परिभाषित विशेषताएँ (तत्वों के लिए, यह उनका ID, चाइल्ड की संख्या आदि) समान हों, उनके एट्रिब्यूट मेल खाते हों, आदि। मिलान करने वाले डेटा पॉइंट्स का विशिष्ट सेट नोड के प्रकार पर निर्भर करता है। |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | isSameNode() मेथड Node इंटरफ़ेस का एक लेगेसी उपनाम है === सख्त समानता ऑपरेटर का। अर्थात, यह परीक्षण करता है कि दो नोड समान हैं या नहीं (दूसरे शब्दों में, क्या वे एक ही ऑब्जेक्ट को रेफ़रेंस करते हैं)। |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | lookupNamespaceURI() मेथड Node इंटरफ़ेस का एक प्रीफ़िक्स को पैरामीटर के रूप में लेता है और यदि पाया जाए तो दिए गए नोड पर उससे संबंधित पैकेज URI लौटाता है (और यदि नहीं मिला तो null)। |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | lookupPrefix() मेथड Node इंटरफ़ेस का एक String लौटाता है जिसमें दिए गए पैकेज URI के लिए प्रीफ़िक्स होता है, यदि मौजूद हो, और यदि नहीं तो null लौटाता है। जब कई प्रीफ़िक्स संभव हों, तो पहला प्रीफ़िक्स लौटाया जाता है। |
| [navigate](../../com.aspose.html.dom/document/navigate/)(RequestMessage) | निर्दिष्ट अनुरोध ऑब्जेक्ट के आधार पर दस्तावेज़ लोड करता है, पिछले सामग्री को बदलते हुए। |
| [navigate](../../com.aspose.html.dom/document/navigate/)(String) | निर्दिष्ट यूनिफॉर्म रिसोर्स लोकेटर (URL) पर दस्तावेज़ को वर्तमान इंस्टेंस में लोड करता है, पिछले सामग्री को बदलते हुए। |
| [navigate](../../com.aspose.html.dom/document/navigate/)(Url) | निर्दिष्ट यूनिफॉर्म रिसोर्स लोकेटर (URL) पर दस्तावेज़ को वर्तमान इंस्टेंस में लोड करता है, पिछले सामग्री को बदलते हुए। |
| [navigate](../../com.aspose.html.dom/document/navigate/)(Stream, String) | निर्दिष्ट सामग्री से दस्तावेज़ लोड करता है और सापेक्ष संसाधनों को रिजॉल्व करने के लिए baseUri का उपयोग करता है, पिछले सामग्री को बदलते हुए। दस्तावेज़ लोडिंग स्ट्रीम में वर्तमान स्थिति से शुरू होती है। |
| [navigate](../../com.aspose.html.dom/document/navigate/)(Stream, Url) | निर्दिष्ट सामग्री से दस्तावेज़ लोड करता है और सापेक्ष संसाधनों को रिजॉल्व करने के लिए baseUri का उपयोग करता है, पिछले सामग्री को बदलते हुए। दस्तावेज़ लोडिंग स्ट्रीम में वर्तमान स्थिति से शुरू होती है। |
| [navigate](../../com.aspose.html.dom/document/navigate/)(String, String) | निर्दिष्ट सामग्री से दस्तावेज़ लोड करता है और सापेक्ष संसाधनों को रिजॉल्व करने के लिए baseUri का उपयोग करता है, पिछले सामग्री को बदलते हुए। |
| [navigate](../../com.aspose.html.dom/document/navigate/)(String, Url) | निर्दिष्ट सामग्री से दस्तावेज़ लोड करता है और सापेक्ष संसाधनों को रिजॉल्व करने के लिए baseUri का उपयोग करता है, पिछले सामग्री को बदलते हुए। |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | सभी [`Text`](../../com.aspose.html.dom/text/) नोड्स को इस नोड के नीचे उप‑वृक्ष की पूरी गहराई में, गुणधर्म नोड्स सहित, एक "सामान्य" रूप में रखता है जहाँ केवल संरचना (उदा., [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), और [`entity references`](../../com.aspose.html.dom/entityreference/)) [`Text`](../../com.aspose.html.dom/text/) नोड्स को अलग करती है, अर्थात् न तो क्रमिक Text नोड्स होते हैं और न ही खाली Text नोड्स। इसका उपयोग यह सुनिश्चित करने के लिए किया जा सकता है कि दस्तावेज़ का DOM दृश्य उसी तरह हो जैसा कि इसे सहेजा और पुनः लोड किया गया हो, और यह उन कार्यों के लिए उपयोगी है (जैसे XPointer [XPointer] लुकअप) जो किसी विशिष्ट दस्तावेज़ वृक्ष संरचना पर निर्भर होते हैं। यदि [`DOMConfiguration`](../configuration/) ऑब्जेक्ट के "normalize-characters" पैरामीटर, जो [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) से जुड़ा है, सत्य है, तो यह विधि Text नोड्स के अक्षरों को भी पूरी तरह सामान्यीकृत करेगी। |
| [querySelector](../../com.aspose.html.dom/document/queryselector/)(String) | दस्तावेज़ में पहला Element लौटाता है, जो चयनकर्ता से मेल खाता है। |
| [querySelectorAll](../../com.aspose.html.dom/document/queryselectorall/)(String) | दस्तावेज़ में सभी Elements की एक NodeList लौटाता है, जो चयनकर्ता से मेल खाते हैं। |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Node इंटरफ़ेस का removeChild() मेथड DOM से एक चाइल्ड नोड हटाता है और हटाए गए नोड को लौटाता है। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [renderTo](../../com.aspose.html/htmldocument/renderto/)(IDevice) | यह मेथड वर्तमान दस्तावेज़ की सामग्री को निर्दिष्ट डिवाइस पर प्रिंट करने के लिए उपयोग किया जाता है। |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | चाइल्ड नोड oldChild को newChild से बच्चों की सूची में बदलता है, और oldChild नोड को लौटाता है। यदि newChild एक [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) ऑब्जेक्ट है, तो oldChild को सभी [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) बच्चों द्वारा बदल दिया जाता है, जो उसी क्रम में डाले जाते हैं। यदि newChild पहले से ही ट्री में है, तो उसे पहले हटाया जाता है। |
| [save](../../com.aspose.html/htmldocument/save/#save)(ResourceHandler) | [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/) का उपयोग करके दस्तावेज़ की सामग्री और संसाधनों को सहेजता है। |
| [save](../../com.aspose.html/htmldocument/save/#save_10)(String) | दस्तावेज़ को निर्दिष्ट पथ द्वारा स्थानीय फ़ाइल में सहेजता है। इस दस्तावेज़ में उपयोग किए गए सभी संसाधन एक सन्निहित फ़ोल्डर में सहेजे जाएंगे, जिसका नाम इस प्रकार बनाया जाएगा: output_file_name + "_files"। |
| [save](../../com.aspose.html/htmldocument/save/#save_5)(Url) | दस्तावेज़ को निर्दिष्ट URL द्वारा स्थानीय फ़ाइल में सहेजता है। इस दस्तावेज़ में उपयोग किए गए सभी संसाधन एक सन्निहित फ़ोल्डर में सहेजे जाएंगे, जिसका नाम इस प्रकार बनाया जाएगा: output_file_name + "_files"। |
| [save](../../com.aspose.html/htmldocument/save/#save_1)(ResourceHandler, HTMLSaveFormat) | [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/) का उपयोग करके दस्तावेज़ की सामग्री और संसाधनों को सहेजता है। |
| [save](../../com.aspose.html/htmldocument/save/#save_2)(ResourceHandler, HTMLSaveOptions) | [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/) का उपयोग करके दस्तावेज़ की सामग्री और संसाधनों को सहेजता है। |
| [save](../../com.aspose.html/htmldocument/save/#save_3)(ResourceHandler, MarkdownSaveOptions) | [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/) का उपयोग करके दस्तावेज़ की सामग्री और संसाधनों को सहेजता है। |
| [save](../../com.aspose.html/htmldocument/save/#save_4)(ResourceHandler, MHTMLSaveOptions) | [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/) का उपयोग करके दस्तावेज़ की सामग्री और संसाधनों को सहेजता है। |
| [save](../../com.aspose.html/htmldocument/save/#save_11)(String, HTMLSaveFormat) | दस्तावेज़ को निर्दिष्ट पथ द्वारा स्थानीय फ़ाइल में सहेजता है। इस दस्तावेज़ में उपयोग किए गए सभी संसाधन एक सन्निहित फ़ोल्डर में सहेजे जाएंगे, जिसका नाम इस प्रकार बनाया जाएगा: output_file_name + "_files"। |
| [save](../../com.aspose.html/htmldocument/save/#save_12)(String, HTMLSaveOptions) | दस्तावेज़ को निर्दिष्ट पथ द्वारा स्थानीय फ़ाइल में सहेजता है। इस दस्तावेज़ में उपयोग किए गए सभी संसाधन एक सन्निहित फ़ोल्डर में सहेजे जाएंगे, जिसका नाम इस प्रकार बनाया जाएगा: output_file_name + "_files"। |
| [save](../../com.aspose.html/htmldocument/save/#save_13)(String, MarkdownSaveOptions) | दस्तावेज़ को निर्दिष्ट पथ द्वारा स्थानीय फ़ाइल में सहेजता है। इस दस्तावेज़ में उपयोग किए गए सभी संसाधन एक सन्निहित फ़ोल्डर में सहेजे जाएंगे, जिसका नाम इस प्रकार बनाया जाएगा: output_file_name + "_files"। |
| [save](../../com.aspose.html/htmldocument/save/#save_14)(String, MHTMLSaveOptions) | दस्तावेज़ को निर्दिष्ट पथ द्वारा स्थानीय फ़ाइल में सहेजता है। इस दस्तावेज़ में उपयोग किए गए सभी संसाधन एक सन्निहित फ़ोल्डर में सहेजे जाएंगे, जिसका नाम इस प्रकार बनाया जाएगा: output_file_name + "_files"। |
| [save](../../com.aspose.html/htmldocument/save/#save_6)(Url, HTMLSaveFormat) | दस्तावेज़ को निर्दिष्ट URL द्वारा स्थानीय फ़ाइल में सहेजता है। इस दस्तावेज़ में उपयोग किए गए सभी संसाधन एक सन्निहित फ़ोल्डर में सहेजे जाएंगे, जिसका नाम इस प्रकार बनाया जाएगा: output_file_name + "_files"। |
| [save](../../com.aspose.html/htmldocument/save/#save_7)(Url, HTMLSaveOptions) | दस्तावेज़ को निर्दिष्ट URL द्वारा स्थानीय फ़ाइल में सहेजता है। इस दस्तावेज़ में उपयोग किए गए सभी संसाधन एक सन्निहित फ़ोल्डर में सहेजे जाएंगे, जिसका नाम इस प्रकार बनाया जाएगा: output_file_name + "_files"। |
| [save](../../com.aspose.html/htmldocument/save/#save_8)(Url, MarkdownSaveOptions) | दस्तावेज़ को निर्दिष्ट URL द्वारा स्थानीय फ़ाइल में सहेजता है। इस दस्तावेज़ में उपयोग किए गए सभी संसाधन एक सन्निहित फ़ोल्डर में सहेजे जाएंगे, जिसका नाम इस प्रकार बनाया जाएगा: output_file_name + "_files"। |
| [save](../../com.aspose.html/htmldocument/save/#save_9)(Url, MHTMLSaveOptions) | दस्तावेज़ को निर्दिष्ट URL द्वारा स्थानीय फ़ाइल में सहेजता है। इस दस्तावेज़ में उपयोग किए गए सभी संसाधन एक सन्निहित फ़ोल्डर में सहेजे जाएंगे, जिसका नाम इस प्रकार बनाया जाएगा: output_file_name + "_files"। |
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

## टिप्पणियाँ

HTMLDocument, Document और DOM के बारे में अधिक जानकारी लोकप्रिय वेब विकास संसाधनों में प्राप्त की जा सकती है:

[General Document interface](https://developer.mozilla.org/en-US/docs/Web/API/Document).[Html specific HTMLDocument interface](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDocument).[What is the HTML DOM](https://www.w3schools.com/js/js_htmldom.asp).

मानक संदर्भ:

[DOM Standard](https://dom.spec.whatwg.org/) - defines a platform-neutral model for events, aborting activities, and node trees.[DOM Standard (DOM) # htmldocument](https://html.spec.whatwg.org/multipage/window-object.html#htmldocument).[GitHub](https://github.com/whatwg/dom) - repository hosts the DOM Standard.

## उदाहरण

```java
    // एक HTML दस्तावेज़ का एक उदाहरण बनाएं
	using (var document = new HTMLDocument())
      {
        // एक style तत्व बनाएं और सभी उन तत्वों को हरा रंग असाइन करें जिनका class-name 'gr' है।
        var style = document.CreateElement("style");
        style.TextContent = ".gr { color: green }";

        // दस्तावेज़ के हेडर तत्व को खोजें और style तत्व को हेडर में जोड़ें
        var head = document.GetElementsByTagName("head").First();
        head.AppendChild(style);

        // class-name 'gr' के साथ एक पैराग्राफ तत्व बनाएं।
        var p = (HTMLParagraphElement)document.CreateElement("p");
        p.ClassName = "gr";

        // एक टेक्स्ट नोड बनाएं
        var text = document.CreateTextNode("Hello World!!");

        // टेक्स्ट नोड को पैराग्राफ में जोड़ें
        p.AppendChild(text);

        // पैराग्राफ को दस्तावेज़ के बॉडी तत्व में जोड़ें
        document.Body.AppendChild(p);

        // HTML दस्तावेज़ को फ़ाइल में सहेजें 
        document.Save(Path.Combine(OutputDir, "using-dom.html"));

        // PDF आउटपुट डिवाइस का एक उदाहरण बनाएं और दस्तावेज़ को इस डिवाइस में रेंडर करें
        using (var device = new PdfDevice(Path.Combine(OutputDir, "using-dom.pdf")))
        {
          // HTML को PDF में रेंडर करें
          document.RenderTo(device);
        }
      }       
```

### संबंधित देखें

* class [Document](../../com.aspose.html.dom/document/)
* interface [IDocumentCSS](../../com.aspose.html.dom.css/idocumentcss/)
* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
