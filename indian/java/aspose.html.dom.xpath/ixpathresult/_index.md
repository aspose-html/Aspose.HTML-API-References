---
title: "IXPathResult इंटरफ़ेस"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.xpath.IXPathResult interface. XPathResult इंटरफ़ेस एक विशिष्ट नोड के संदर्भ में XPath 1.0 अभिव्यक्ति के मूल्यांकन के परिणाम को दर्शाता है। चूँकि XPath अभिव्यक्ति का मूल्यांकन विभिन्न परिणाम प्रकारों में हो सकता है, यह ऑब्जेक्ट परिणाम के प्रकार और मान को खोजने और संशोधित करने की सुविधा प्रदान करता है।"
type: docs

url: /hi/java/com.aspose.html.dom.xpath/ixpathresult/
---
## IXPathResult interface

`XPathResult` इंटरफ़ेस एक विशिष्ट नोड के संदर्भ में XPath 1.0 अभिव्यक्ति के मूल्यांकन का परिणाम दर्शाता है। चूँकि XPath अभिव्यक्ति का मूल्यांकन विभिन्न परिणाम प्रकारों में हो सकता है, यह ऑब्जेक्ट परिणाम के प्रकार और मान को खोजने और संशोधित करने की सुविधा प्रदान करता है।

```java
public interface IXPathResult
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getBooleanValue](../../com.aspose.html.dom.xpath/ixpathresult/booleanvalue/) इस बूलियन परिणाम का मान। |
| [getInvalidIteratorState](../../com.aspose.html.dom.xpath/ixpathresult/invaliditeratorstate/) इसे दर्शाता है कि इटररेटर अमान्य हो गया है। सत्य यदि `resultType` `UnorderedNodeIterator` प्रकार या `OrderedNodeIterator` प्रकार है और इस परिणाम के लौटाए जाने के बाद दस्तावेज़ संशोधित किया गया हो। |
| [getNumberValue](../../com.aspose.html.dom.xpath/ixpathresult/numbervalue/) इस संख्या परिणाम का मान। |
| [getResultType](../../com.aspose.html.dom.xpath/ixpathresult/resulttype/) इस परिणाम के प्रकार को दर्शाने वाला कोड, जैसा कि http://www.w3.org/TR/DOM-Level-3-XPath/xpath.html#XPathResult[`XPathResultType`](../xpathresulttype/) enum द्वारा परिभाषित है। |
| [getSingleNodeValue](../../com.aspose.html.dom.xpath/ixpathresult/singlenodevalue/) इस एकल नोड परिणाम का मान, जो `null` हो सकता है। |
| [getSnapshotLength](../../com.aspose.html.dom.xpath/ixpathresult/snapshotlength/) परिणाम स्नैपशॉट में नोड्स की संख्या। snapshotItem सूचकांकों के लिए मान्य मान `0` से `snapshotLength-1` तक शामिल हैं। |
| [getStringValue](../../com.aspose.html.dom.xpath/ixpathresult/Stringvalue/) इस स्ट्रिंग परिणाम का मान। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [iterateNext](../../com.aspose.html.dom.xpath/ixpathresult/iteratenext/)() | नोड सेट से अगला नोड इटररेट करता है और लौटाता है, या यदि और नोड नहीं हैं तो `null` लौटाता है। |
| [snapshotItem](../../com.aspose.html.dom.xpath/ixpathresult/snapshotitem/)(int) | `index`वें आइटम को स्नैपशॉट संग्रह में लौटाता है। यदि `index` सूची में नोड्स की संख्या के बराबर या अधिक है, तो यह मेथड `null` लौटाता है। इटररेटर परिणाम के विपरीत, स्नैपशॉट अमान्य नहीं होता, लेकिन यदि दस्तावेज़ संशोधित किया गया हो तो यह वर्तमान दस्तावेज़ से मेल नहीं खा सकता। |

### संबंधित देखें

* package [com.aspose.html.dom.xpath](../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../)
