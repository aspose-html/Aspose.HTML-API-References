---
title: "SVGPathElement क्लास"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.svg.SVGPathElement क्लास। SVGPathElement इंटरफ़ेस path तत्व से मेल खाता है।"
type: docs

url: /hi/java/com.aspose.html.dom.svg/svgpathelement/
---
## SVGPathElement class

SVGPathElement इंटरफ़ेस ‘path’ तत्व के अनुरूप है।

```java
public class SVGPathElement : SVGGeometryElement, ISVGAnimatedPathData
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getAnimatedPathSegList](../../com.aspose.html.dom.svg/svgpathelement/animatedpathseglist/) वर्तमान में एनिमेटेड ‘d’ एट्रिब्यूट की सामग्री तक पहुँच प्रदान करता है, जो SVG की सिंटैक्स के साथ एक‑से‑एक मेल खाती है। यदि दिया गया एट्रिब्यूट या प्रॉपर्टी एनिमेटेड है, तो यह एट्रिब्यूट या प्रॉपर्टी का वर्तमान एनिमेटेड मान रखता है, और ऑब्जेक्ट तथा उसकी सामग्री दोनों केवल‑पढ़ने योग्य होते हैं। यदि दिया गया एट्रिब्यूट या प्रॉपर्टी वर्तमान में एनिमेटेड नहीं है, तो यह pathSegList के समान मान रखता है। |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) इस नोड के गुणों को समाहित करने वाला एक NamedNodeMap (यदि यह एक Element है) या अन्यथा null। |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Node इंटरफ़ेस की केवल‑पढ़ने योग्य baseURI प्रॉपर्टी उस दस्तावेज़ की पूर्ण बेस URL लौटाती है जिसमें नोड शामिल है। |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) इस तत्व के बच्चों के रूप में मौजूद तत्व नोड्स की वर्तमान संख्या लौटाता है। यदि इस तत्व के पास nodeType 1 वाले कोई भी चाइल्ड नोड नहीं है तो 0 लौटाता है। |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Node इंटरफ़ेस की केवल‑पढ़ने योग्य childNodes प्रॉपर्टी दिए गए तत्व के चाइल्ड नोड्स की एक लाइव [`NodeList`](../../com.aspose.html.collections/nodelist/) लौटाती है जहाँ पहला चाइल्ड नोड इंडेक्स 0 को सौंपा जाता है। चाइल्ड नोड्स में तत्व, टेक्स्ट और टिप्पणी शामिल हैं। |
| [getChildren](../../com.aspose.html.dom/element/children/) वर्तमान तत्व के चाइल्ड तत्वों को लौटाता है। |
| [getClassList](../../com.aspose.html.dom/element/classlist/) एक लाइव DOMTokenList लौटाता है जिसमें "class" एट्रिब्यूट को पार्स करने से प्राप्त टोकन होते हैं। |
| [getClassName](../../com.aspose.html.dom.svg/svgelement/classname/) दिए गए तत्व पर ‘class’ एट्रिब्यूट के अनुरूप है। |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
| [getFarthestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/farthestviewportelement/) सबसे दूर का पूर्वज ‘svg’ एलिमेंट। यदि वर्तमान एलिमेंट सबसे बाहरी svg एलिमेंट है तो Null। |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस की केवल‑पढ़ने योग्य firstChild प्रॉपर्टी नोड के ट्री में पहला चाइल्ड लौटाती है, या यदि नोड के कोई बच्चे नहीं हैं तो null। |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) इस तत्व का पहला चाइल्ड एलिमेंट नोड लौटाता है। यदि इस तत्व के कोई चाइल्ड एलिमेंट नहीं हैं तो null। |
[getId]
[setId] The value of the ‘id’ attribute on the given element, or the empty String if ‘id’ is not present. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस की केवल‑पढ़ने योग्य lastChild प्रॉपर्टी नोड का अंतिम चाइल्ड लौटाती है। यदि इसका पैरेंट एक तत्व है, तो चाइल्ड आमतौर पर एक एलिमेंट नोड, टेक्स्ट नोड, या टिप्पणी नोड होता है। यदि कोई चाइल्ड एलिमेंट नहीं हैं तो यह null लौटाता है। |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) इस तत्व का अंतिम चाइल्ड एलिमेंट नोड लौटाता है। यदि इस तत्व के कोई चाइल्ड एलिमेंट नहीं हैं तो null। |
| [getLocalName](../../com.aspose.html.dom/element/localname/) इस नोड के योग्य नाम का स्थानीय भाग लौटाता है। ELEMENT_NODE और ATTRIBUTE_NODE के अलावा किसी भी प्रकार के नोड्स और DOM Level 1 विधि जैसे Document.createElement() से बनाए गए नोड्स के लिए यह हमेशा null होता है। |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) इस नोड का पैकेज URI, या यदि निर्दिष्ट नहीं है तो null। |
| [getNearestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/nearestviewportelement/) वह तत्व जो वर्तमान व्यूपोर्ट स्थापित करता है। अक्सर, निकटतम पूर्वज ‘svg’ तत्व। यदि वर्तमान तत्व सबसे बाहरी svg तत्व है तो Null। |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) इस तत्व का अगला सिब्लिंग एलिमेंट नोड लौटाता है। यदि इस तत्व के बाद दस्तावेज़ ट्री में कोई एलिमेंट सिब्लिंग नोड नहीं है तो null। |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) पढ़ने‑के‑लिए‑केवल nextSibling प्रॉपर्टी [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस का निर्दिष्ट नोड के बाद तुरंत आने वाले नोड को लौटाती है, या यदि निर्दिष्ट नोड पैरेंट एलिमेंट में अंतिम चाइल्ड है तो null लौटाती है। |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) इस नोड का नाम, उसके प्रकार के आधार पर। |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) अधोस्थ वस्तु के प्रकार को दर्शाने वाला कोड। |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | [`Node `](../../com.aspose.html.dom/node/) इंटरफ़ेस की nodeValue प्रॉपर्टी वर्तमान नोड का मान लौटाती या सेट करती है। |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) पढ़ने‑के‑लिए‑केवल ownerDocument प्रॉपर्टी Node इंटरफ़ेस का नोड का शीर्ष‑स्तरीय दस्तावेज़ ऑब्जेक्ट लौटाती है। |
| [getOwnerSVGElement](../../com.aspose.html.dom.svg/svgelement/ownersvgelement/) सबसे निकटतम पूर्वज ‘svg’ एलिमेंट। यदि दिया गया एलिमेंट बाहरीmost svg एलिमेंट है तो null। |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) पढ़ने‑के‑लिए‑केवल parentElement प्रॉपर्टी [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस का DOM नोड का पैरेंट [`Element`](../../com.aspose.html.dom/element/) लौटाती है, या यदि नोड का कोई पैरेंट नहीं है या उसका पैरेंट DOM Element नहीं है तो null। |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) पढ़ने‑के‑लिए‑केवल parentNode प्रॉपर्टी Node इंटरफ़ेस का निर्दिष्ट नोड का पैरेंट DOM ट्री में लौटाती है। |
| [getPathLength](../../com.aspose.html.dom.svg/svggeometryelement/pathlength/) दिए गए तत्व पर attribute pathLength के अनुरूप है। |
[getPathSegList]
[setPathSegList] Provides access to the base (i.e., static) contents of the ‘d’ attribute in a form which matches one-for-one with SVG's syntax. Thus, if the ‘d’ attribute has an "absolute moveto (M)" and an "absolute arcto (A)" command, then pathSegList will have two entries: a SVG_PATHSEG_MOVETO_ABS and a SVG_PATHSEG_ARC_ABS. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) इस नोड का पैकेज प्रीफ़िक्स, या यदि निर्दिष्ट नहीं है तो null। जब इसे null पर निर्धारित किया जाता है, तो इसे सेट करने से कोई प्रभाव नहीं पड़ता। |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) इस एलिमेंट का पूर्ववर्ती सिब्लिंग एलिमेंट नोड लौटाता है। यदि इस एलिमेंट के पहले कोई एलिमेंट सिब्लिंग नोड नहीं है तो null। |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) पढ़ने‑के‑लिए‑केवल previousSibling प्रॉपर्टी [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस का निर्दिष्ट नोड से पहले तुरंत आने वाले नोड को उसके पैरेंट के [`childNodes`](../../com.aspose.html.dom/node/firstchild/) सूची में लौटाती है, या यदि निर्दिष्ट नोड सूची में पहला है तो null। |
| [getRequiredExtensions](../../com.aspose.html.dom.svg/svggraphicselement/requiredextensions/) दिए गए तत्व पर ‘requiredExtensions’ विशेषता के अनुरूप है। |
| [getRequiredFeatures](../../com.aspose.html.dom.svg/svggraphicselement/requiredfeatures/) दिए गए तत्व पर ‘requiredFeatures’ विशेषता के अनुरूप है। |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) इस एलिमेंट पर संग्रहीत shadowRoot लौटाता है या यदि यह बंद है तो null। |
| [getStyle](../../com.aspose.html.dom.svg/svgelement/style/) दिए गए एलिमेंट के ‘style’ एट्रिब्यूट के अनुरूप है। यदि यूज़र एजेंट CSS के साथ स्टाइलिंग का समर्थन नहीं करता, तो इस एट्रिब्यूट का मान हमेशा null होना चाहिए। |
| [getSystemLanguage](../../com.aspose.html.dom.svg/svggraphicselement/systemlanguage/) दिए गए तत्व पर ‘systemLanguage’ विशेषता के अनुरूप है। |
| [getTagName](../../com.aspose.html.dom/element/tagname/) एलिमेंट का नाम। |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | यह एट्रिब्यूट इस नोड और उसके सभी वंशजों का टेक्स्ट कंटेंट लौटाता है। जब इसे null पर निर्धारित किया जाता है, तो इसे सेट करने से कोई प्रभाव नहीं पड़ता। सेट करने पर, इस नोड के सभी संभावित चाइल्ड हटाए जाते हैं और यदि नया स्ट्रिंग खाली या null नहीं है, तो उसे एकल Text नोड से प्रतिस्थापित किया जाता है जिसमें वह स्ट्रिंग हो। |
| [getTransform](../../com.aspose.html.dom.svg/svggraphicselement/transform/) दिए गए तत्व पर ‘transform’ विशेषता के अनुरूप है। |
| [getViewportElement](../../com.aspose.html.dom.svg/svgelement/viewportelement/) वर्तमान व्यूपोर्ट स्थापित करने वाला एलिमेंट। अक्सर, सबसे निकटतम पूर्वज ‘svg’ एलिमेंट। यदि दिया गया एलिमेंट बाहरीmost svg एलिमेंट है तो null। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | [`EventTarget `](../../com.aspose.html.dom/eventtarget/) इंटरफ़ेस की addEventListener() मेथड एक फ़ंक्शन सेट करती है जो निर्दिष्ट इवेंट लक्ष्य को पहुँचने पर कॉल किया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | addEventListener() मेथड [EventTarget ](T:com.aspose.html.dom.EventTarget) इंटरफ़ेस का सेट अप करता है एक फ़ंक्शन जो तब बुलाया जाएगा जब निर्दिष्ट इवेंट लक्ष्य को पहुँचाया जाएगा। |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | appendChild() मेथड Node इंटरफ़ेस का एक नोड को निर्दिष्ट पैरेंट नोड के बच्चों की सूची के अंत में जोड़ता है। यदि दिया गया चाइल्ड दस्तावेज़ में मौजूदा नोड का रेफ़रेंस है, तो appendChild() इसे उसकी वर्तमान स्थिति से नई स्थिति में ले जाता है (नोड को उसके पैरेंट नोड से हटाने की कोई आवश्यकता नहीं है इससे पहले कि इसे किसी अन्य नोड में जोड़ें)। |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | एक शैडो रूट बनाता है और उसे वर्तमान तत्व से संलग्न करता है। |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | cloneNode() मेथड Node इंटरफ़ेस का उस नोड की प्रतिलिपि लौटाता है जिस पर यह मेथड कॉल किया गया था। इसका पैरामीटर नियंत्रित करता है कि नोड में मौजूद सबट्री भी क्लोन किया जाए या नहीं। |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | cloneNode() मेथड Node इंटरफ़ेस का उस नोड की प्रतिलिपि लौटाता है जिस पर यह मेथड कॉल किया गया था। इसका पैरामीटर नियंत्रित करता है कि नोड में मौजूद सबट्री भी क्लोन किया जाए या नहीं। |
| [createSVGPathSegArcAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegarcabs/)(float, float, float, float, float, bool, bool) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegArcAbs ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegArcRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegarcrel/)(float, float, float, float, float, bool, bool) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegArcRel ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegClosePath](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegclosepath/)() | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegClosePath ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegCurvetoCubicAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetocubicabs/)(float, float, float, float, float, float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegCurvetoCubicAbs ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegCurvetoCubicRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetocubicrel/)(float, float, float, float, float, float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegCurvetoCubicRel ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegCurvetoCubicSmoothAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetocubicsmoothabs/)(float, float, float, float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegCurvetoCubicSmoothAbs ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegCurvetoCubicSmoothRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetocubicsmoothrel/)(float, float, float, float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegCurvetoCubicSmoothRel ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegCurvetoQuadraticAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetoquadraticabs/)(float, float, float, float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegCurvetoQuadraticAbs ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegCurvetoQuadraticRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetoquadraticrel/)(float, float, float, float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegCurvetoQuadraticRel ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegCurvetoQuadraticSmoothAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetoquadraticsmoothabs/)(float, float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegCurvetoQuadraticSmoothAbs ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegCurvetoQuadraticSmoothRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegcurvetoquadraticsmoothrel/)(float, float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegCurvetoQuadraticSmoothRel ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegLinetoAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathseglinetoabs/)(float, float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegLinetoAbs ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegLinetoHorizontalAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathseglinetohorizontalabs/)(float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegLinetoHorizontalAbs ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegLinetoHorizontalRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathseglinetohorizontalrel/)(float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegLinetoHorizontalRel ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegLinetoRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathseglinetorel/)(float, float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegLinetoRel ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegLinetoVerticalAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathseglinetoverticalabs/)(float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegLinetoVerticalAbs ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegLinetoVerticalRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathseglinetoverticalrel/)(float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegLinetoVerticalRel ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegMovetoAbs](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegmovetoabs/)(float, float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegMovetoAbs ऑब्जेक्ट लौटाता है। |
| [createSVGPathSegMovetoRel](../../com.aspose.html.dom.svg/svgpathelement/createsvgpathsegmovetorel/)(float, float) | एक स्वतंत्र, बिना पैरेंट वाला SVGPathSegMovetoRel ऑब्जेक्ट लौटाता है। |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | निर्दिष्ट [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) पर एक इवेंट डिस्पैच करता है, (सिंक्रोनस रूप से) प्रभावित EventListeners को उचित क्रम में बुलाता है। सामान्य इवेंट प्रोसेसिंग नियम (कैप्चरिंग और वैकल्पिक बबलींग चरण सहित) उन इवेंट्स पर भी लागू होते हैं जो मैन्युअली [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) के साथ डिस्पैच किए जाते हैं। |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | ऐप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित हैं। |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | नाम द्वारा एक एट्रिब्यूट मान प्राप्त करता है। |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | तत्व के एट्रिब्यूट नामों को स्ट्रिंग्स की एरे के रूप में लौटाता है। यदि तत्व के पास कोई एट्रिब्यूट नहीं है तो यह एक खाली एरे लौटाता है। |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | नाम द्वारा एक एट्रिब्यूट नोड प्राप्त करता है। |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | स्थानीय नाम और पैकेज URI द्वारा एक Attr नोड प्राप्त करता है। |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | स्थानीय नाम और पैकेज URI द्वारा एक एट्रिब्यूट मान प्राप्त करता है। |
| [getBBox](../../com.aspose.html.dom.svg/svggraphicselement/getbbox/)() | वर्तमान उपयोगकर्ता स्थान में (अर्थात, यदि कोई ‘transform’ विशेषता लागू की गई हो तो उसके बाद) सभी सम्मिलित ग्राफ़िक्स तत्वों की ज्यामिति पर सघन बाउंडिंग बॉक्स लौटाता है, स्ट्रोकिंग, क्लिपिंग, मास्किंग और फ़िल्टर प्रभावों को छोड़कर। ध्यान दें कि getBBox को उस समय वास्तविक बाउंडिंग बॉक्स लौटाना चाहिए जब विधि को बुलाया गया था, भले ही तत्व अभी तक रेंडर न हुआ हो। |
| [getCTM](../../com.aspose.html.dom.svg/svggraphicselement/getctm/)() | वर्तमान उपयोगकर्ता इकाइयों (अर्थात, यदि कोई ‘transform’ विशेषता लागू की गई हो तो उसके बाद) से nearestViewportElement के व्यूपोर्ट निर्देशांक प्रणाली तक परिवर्तन मैट्रिक्स लौटाता है। |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | सभी उन तत्वों को शामिल करने वाला [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) ऑब्जेक्ट लौटाता है जो [`element`](../../com.aspose.html.dom/element/) के भीतर हैं और जिनमें तर्क में निर्दिष्ट सभी क्लासेज़ हैं। |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | दिए गए टैग नाम वाले सभी [`elements`](../../com.aspose.html.dom/element/) को दस्तावेज़ क्रम में शामिल करने वाला [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) ऑब्जेक्ट लौटाता है। |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | दिए गए स्थानीय नाम और पैकेज URI स्ट्रिंग वाले सभी [`elements`](../../com.aspose.html.dom/element/) को दस्तावेज़ क्रम में शामिल करने वाला [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) ऑब्जेक्ट लौटाता है। |
| [getEquivalentPath](../../com.aspose.html.dom.svg/svggeometryelement/getequivalentpath/)() | एक नया instance लौटाता है [`SVGPathSegList`](../../com.aspose.html.dom.svg.paths/svgpathseglist/) का, जो [`SVGGeometryElement`](../svggeometryelement/) को पाथ सेगमेंट के रूप में दर्शाता है। |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [getPointAtLength](../../com.aspose.html.dom.svg/svggeometryelement/getpointatlength/)(float) | पाथ के साथ दूरी इकाइयों में उपयोगकर्ता स्पेस में (x,y) निर्देशांक लौटाता है, उपयोगकर्ता एजेंट के distance-along-a-path एल्गोरिद्म का उपयोग करके। |
| [getScreenCTM](../../com.aspose.html.dom.svg/svggraphicselement/getscreenctm/)() | वर्तमान उपयोगकर्ता इकाइयों (अर्थात, यदि कोई ‘transform’ विशेषता लागू की गई हो तो उसके बाद) से पैरेंट उपयोगकर्ता एजेंट के "pixel" के नोटिस तक परिवर्तन मैट्रिक्स लौटाता है। डिस्प्ले उपकरणों के लिए, यह आदर्श रूप से एक भौतिक स्क्रीन पिक्सेल को दर्शाता है। अन्य उपकरणों या वातावरणों में जहाँ भौतिक पिक्सेल आकार ज्ञात नहीं होते, तो CSS2 की "pixel" परिभाषा के समान एक एल्गोरिथ्म का उपयोग किया जा सकता है। ध्यान दें कि यदि यह तत्व दस्तावेज़ वृक्ष में जुड़ा नहीं है तो null लौटाया जाता है। इस विधि का नाम अधिक उपयुक्त रूप से getClientCTM रखा जा सकता था, लेकिन ऐतिहासिक कारणों से नाम getScreenCTM ही रखा गया है। |
| [getTotalLength](../../com.aspose.html.dom.svg/svggeometryelement/gettotallength/)() | उपयोगकर्ता एजेंट के distance-along-a-path एल्गोरिद्म का उपयोग करके पाथ की कुल लंबाई का गणना किया गया मान लौटाता है, जो वर्तमान उपयोगकर्ता निर्देशांक प्रणाली में दूरी के रूप में है। |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | जब इस तत्व पर दिया गया नाम वाला एट्रिब्यूट निर्दिष्ट हो या उसका डिफ़ॉल्ट मान हो तो true लौटाता है, अन्यथा false। |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | जब इस तत्व पर दिया गया स्थानीय नाम और पैकेज URI वाला एट्रिब्यूट निर्दिष्ट हो या उसका डिफ़ॉल्ट मान हो तो true लौटाता है, अन्यथा false। |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | यह बताता है कि यह नोड (यदि यह एक तत्व है) के पास कोई एट्रिब्यूट हैं या नहीं |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | hasChildNodes() मेथड Node इंटरफ़ेस का यह बताता है कि दिए गए [`Node`](../../com.aspose.html.dom/node/) के पास चाइल्ड नोड्स हैं या नहीं, एक बूलियन मान लौटाता है। |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | insertBefore() मेथड Node इंटरफ़ेस का एक नोड को रेफ़रेंस नोड से पहले निर्दिष्ट पैरेंट नोड के चाइल्ड के रूप में डालता है। |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | isDefaultNamespace() मेथड Node इंटरफ़ेस का एक पैकेज URI को आर्ग्यूमेंट के रूप में स्वीकार करता है। यह एक बूलियन मान लौटाता है जो true होता है यदि पैकेज दिए गए नोड पर डिफ़ॉल्ट पैकेज है और नहीं तो false। |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | isEqualNode() मेथड [`Node`](../../com.aspose.html.dom/node/) इंटरफ़ेस का यह परीक्षण करता है कि दो नोड समान हैं या नहीं। दो नोड समान होते हैं जब उनका प्रकार, परिभाषित विशेषताएँ (तत्वों के लिए, यह उनका ID, चाइल्ड की संख्या आदि) समान हों, उनके एट्रिब्यूट मेल खाते हों, आदि। मिलान करने वाले डेटा पॉइंट्स का विशिष्ट सेट नोड के प्रकार पर निर्भर करता है। |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | isSameNode() मेथड Node इंटरफ़ेस का एक लेगेसी उपनाम है === सख्त समानता ऑपरेटर का। अर्थात, यह परीक्षण करता है कि दो नोड समान हैं या नहीं (दूसरे शब्दों में, क्या वे एक ही ऑब्जेक्ट को रेफ़रेंस करते हैं)। |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | lookupNamespaceURI() मेथड Node इंटरफ़ेस का एक प्रीफ़िक्स को पैरामीटर के रूप में लेता है और यदि पाया जाए तो दिए गए नोड पर उससे संबंधित पैकेज URI लौटाता है (और यदि नहीं मिला तो null)। |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | lookupPrefix() मेथड Node इंटरफ़ेस का एक String लौटाता है जिसमें दिए गए पैकेज URI के लिए प्रीफ़िक्स होता है, यदि मौजूद हो, और यदि नहीं तो null लौटाता है। जब कई प्रीफ़िक्स संभव हों, तो पहला प्रीफ़िक्स लौटाया जाता है। |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | सभी [`Text`](../../com.aspose.html.dom/text/) नोड्स को इस नोड के नीचे सब‑ट्री की पूरी गहराई में रखता है, जिसमें एट्रिब्यूट नोड्स भी शामिल हैं, और उन्हें एक "normal" रूप में बदलता है जहाँ केवल संरचना (जैसे, [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), और [`entity references`](../../com.aspose.html.dom/entityreference/)) ही [`Text`](../../com.aspose.html.dom/text/) नोड्स को अलग करती है, अर्थात् पास‑पास के Text नोड्स या खाली Text नोड्स नहीं होते। इसका उपयोग यह सुनिश्चित करने के लिए किया जा सकता है कि दस्तावेज़ का DOM दृश्य उसी तरह हो जैसा कि इसे सहेजा गया हो और पुनः लोड किया गया हो, और यह तब उपयोगी होता है जब ऐसे ऑपरेशन (जैसे XPointer [XPointer] लुकअप) जो किसी विशेष दस्तावेज़ ट्री संरचना पर निर्भर होते हैं, उपयोग किए जाने हों। यदि [`DOMConfiguration`](../../com.aspose.html/configuration/) ऑब्जेक्ट के "normalize-characters" पैरामीटर, जो [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) से जुड़ा है, true है, तो यह मेथड Text नोड्स के अक्षरों को भी पूरी तरह से सामान्यीकृत करेगा। |
| [querySelector](../../com.aspose.html.dom/element/queryselector/)(String) | दस्तावेज़ में पहला Element लौटाता है, जो चयनकर्ता से मेल खाता है। |
| [querySelectorAll](../../com.aspose.html.dom/element/queryselectorall/)(String) | दस्तावेज़ में सभी Elements की एक NodeList लौटाता है, जो चयनकर्ता से मेल खाते हैं। |
| [remove](../../com.aspose.html.dom/element/remove/)() | इस इंस्टेंस को हटाता है। |
| [removeAttribute](../../com.aspose.html.dom/element/removeattribute/)(String) | नाम द्वारा एक एट्रिब्यूट हटाता है। |
| [removeAttributeNode](../../com.aspose.html.dom/element/removeattributenode/)(Attr) | निर्दिष्ट एट्रिब्यूट नोड को हटाता है। |
| [removeAttributeNS](../../com.aspose.html.dom/element/removeattributens/)(String, String) | स्थानीय नाम और पैकेज URI द्वारा एक एट्रिब्यूट हटाता है। |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Node इंटरफ़ेस का removeChild() मेथड DOM से एक चाइल्ड नोड हटाता है और हटाए गए नोड को लौटाता है। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | यह मेथड इवेंट टार्गेट से इवेंट लिस्नर्स को हटाने की अनुमति देता है। यदि कोई इवेंट लिस्नर इवेंट प्रोसेस कर रहा हो तो उसे हटाया जाता है, तो वह वर्तमान क्रियाओं द्वारा ट्रिगर नहीं होगा। इवेंट लिस्नर्स को हटाए जाने के बाद कभी भी बुलाया नहीं जा सकता। |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | चाइल्ड नोड oldChild को newChild से बच्चों की सूची में बदलता है, और oldChild नोड को लौटाता है। यदि newChild एक [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) ऑब्जेक्ट है, तो oldChild को सभी [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) बच्चों द्वारा बदल दिया जाता है, जो उसी क्रम में डाले जाते हैं। यदि newChild पहले से ही ट्री में है, तो उसे पहले हटाया जाता है। |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | एक नया एट्रिब्यूट जोड़ता है। यदि उसी नाम का एट्रिब्यूट तत्व में पहले से मौजूद है, तो उसका मान value पैरामीटर के मान में बदल दिया जाता है। |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | एक नया एट्रिब्यूट नोड जोड़ता है। यदि उसी नाम (nodeName) वाला एट्रिब्यूट तत्व में पहले से मौजूद है, तो उसे नए नोड से बदल दिया जाता है। |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | एक नया एट्रिब्यूट जोड़ता है। यदि उसी स्थानीय नाम और पैकेज URI वाला एट्रिब्यूट तत्व में पहले से मौजूद है, तो उसे नए एट्रिब्यूट से बदल दिया जाता है। |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | एक नया एट्रिब्यूट जोड़ता है। यदि समान स्थानीय नाम और पैकेज URI वाला एट्रिब्यूट तत्व पर पहले से मौजूद है, तो उसका प्रीफ़िक्स qualifiedName के प्रीफ़िक्स भाग में बदल दिया जाता है, और उसका मान value पैरामीटर के मान में बदल दिया जाता है। |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | यदि force दिया नहीं गया है, तो "toggles" qualifiedName करता है, यदि वह मौजूद है तो उसे हटाता है और यदि नहीं है तो जोड़ता है। यदि force true है, तो qualifiedName जोड़ता है। यदि force false है, तो qualifiedName हटाता है। |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | यदि force दिया नहीं गया है, तो "toggles" qualifiedName करता है, यदि वह मौजूद है तो उसे हटाता है और यदि नहीं है तो जोड़ता है। यदि force true है, तो qualifiedName जोड़ता है। यदि force false है, तो qualifiedName हटाता है। |
| [toString](../../com.aspose.html.dom/node/toString/)() | एक स्ट्रिंग लौटाता है जो इस उदाहरण का प्रतिनिधित्व करती है। |

### संबंधित देखें

* class [SVGGeometryElement](../svggeometryelement/)
* interface [ISVGAnimatedPathData](../../com.aspose.html.dom.svg.paths/isvganimatedpathdata/)
* package [com.aspose.html.dom.svg](../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../)
