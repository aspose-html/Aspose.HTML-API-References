---
title: "IXPathEvaluator.CreateExpression"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "IXPathEvaluator मेथड। हल किए गए पैकेजों के साथ एक पार्स्ड XPath अभिव्यक्ति बनाता है। यह तब उपयोगी होता है जब किसी अभिव्यक्ति को एप्लिकेशन में पुनः उपयोग किया जाएगा, क्योंकि यह अभिव्यक्ति स्ट्रिंग को अधिक कुशल आंतरिक रूप में संकलित करने और अभिव्यक्ति में उपस्थित सभी पैकेज प्रीफ़िक्स को पूर्व-हल करने की सुविधा देता है।"
type: docs

url: /hi/java/com.aspose.html.dom.xpath/ixpathevaluator/createexpression/
---
## IXPathEvaluator.CreateExpression method

रिजॉल्व्ड पैकेजों के साथ एक पार्स किया गया XPath अभिव्यक्ति बनाता है। यह तब उपयोगी होता है जब किसी अभिव्यक्ति को एप्लिकेशन में पुनः उपयोग किया जाएगा क्योंकि यह अभिव्यक्ति String को अधिक कुशल आंतरिक रूप में कंपाइल करने और अभिव्यक्ति के भीतर उपस्थित सभी पैकेज प्रीफ़िक्स को पूर्व-रिजॉल्व करने की सुविधा देता है।

```java
public IXPathExpression CreateExpression(String expression, IXPathNSResolver resolver)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| expression | String | पार्स करने के लिए XPath अभिव्यक्ति स्ट्रिंग। |
| resolver | IXPathNSResolver | `resolver` XPath अभिव्यक्ति के भीतर सभी प्रीफ़िक्स, जिसमें `xml` पैकेज प्रीफ़िक्स भी शामिल है, को उपयुक्त पैकेज URI में अनुवाद करने की अनुमति देता है। यदि इसे `null` के रूप में निर्दिष्ट किया जाता है, तो अभिव्यक्ति के भीतर कोई भी पैकेज प्रीफ़िक्स [`DOMException`](../../../com.aspose.html.dom/domexception/) को कोड `NAMESPACE_ERR` के साथ फेंक देगा। |

### रिटर्न वैल्यू

XPath अभिव्यक्ति का संकलित रूप।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | INVALID_EXPRESSION_ERR: तब उठाया जाता है जब अभिव्यक्ति [`IXPathEvaluator`](../) के नियमों के अनुसार वैध नहीं होती है। |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NAMESPACE_ERR: तब उठाया जाता है जब अभिव्यक्ति में ऐसे पैकेज प्रीफ़िक्स होते हैं जिन्हें निर्दिष्ट [`IXPathNSResolver`](../../ixpathnsresolver/) द्वारा हल नहीं किया जा सकता। |

### संबंधित देखें

* interface [IXPathExpression](../../ixpathexpression/)
* interface [IXPathNSResolver](../../ixpathnsresolver/)
* interface [IXPathEvaluator](../)
* package [com.aspose.html.dom.xpath](../../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../../)
