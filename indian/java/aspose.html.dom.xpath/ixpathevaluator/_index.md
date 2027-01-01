---
title: "IXPathEvaluator इंटरफ़ेस"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.xpath.IXPathEvaluator इंटरफ़ेस। XPath अभिव्यक्तियों का मूल्यांकन IXPathEvaluator द्वारा प्रदान किया जाता है।"
type: docs

url: /hi/java/com.aspose.html.dom.xpath/ixpathevaluator/
---
## IXPathEvaluator interface

XPath अभिव्यक्तियों का मूल्यांकन `IXPathEvaluator` द्वारा प्रदान किया जाता है।

```java
public interface IXPathEvaluator
```

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [createExpression](../../com.aspose.html.dom.xpath/ixpathevaluator/createexpression/)(String, IXPathNSResolver) | रिजॉल्व्ड पैकेजों के साथ एक पार्स किया गया XPath अभिव्यक्ति बनाता है। यह तब उपयोगी होता है जब किसी अभिव्यक्ति को एप्लिकेशन में पुनः उपयोग किया जाएगा क्योंकि यह अभिव्यक्ति String को अधिक कुशल आंतरिक रूप में कंपाइल करने और अभिव्यक्ति के भीतर उपस्थित सभी पैकेज प्रीफ़िक्स को पूर्व-रिजॉल्व करने की सुविधा देता है। |
| [createNSResolver](../../com.aspose.html.dom.xpath/ixpathevaluator/creatensresolver/)(Node) | किसी भी DOM नोड को पैकेजों को रिजॉल्व करने के लिए अनुकूलित करता है ताकि XPath अभिव्यक्ति को दस्तावेज़ में जहाँ वह प्रकट हुआ है, उस नोड के संदर्भ के सापेक्ष आसानी से मूल्यांकन किया जा सके। यह एडाप्टर DOM Level 3 मेथड `lookupNamespaceURI` की तरह काम करता है, नोड की पदानुक्रम में उपलब्ध वर्तमान जानकारी का उपयोग करके दिए गए प्रीफ़िक्स से packageURI को रिजॉल्व करता है, और साथ ही इम्प्लिसिट xml प्रीफ़िक्स को भी सही ढंग से रिजॉल्व करता है। |
| [evaluate](../../com.aspose.html.dom.xpath/ixpathevaluator/evaluate/)(String, Node, IXPathNSResolver, XPathResultType, object) | एक XPath अभिव्यक्ति String का मूल्यांकन करता है और यदि संभव हो तो निर्दिष्ट प्रकार का परिणाम लौटाता है। |

### संबंधित देखें

* package [com.aspose.html.dom.xpath](../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../)
