---
title: "INodeFilter इंटरफ़ेस"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.traversal.INodeFilter इंटरफ़ेस। फ़िल्टर ऐसे ऑब्जेक्ट होते हैं जो नोड्स को फ़िल्टर करना जानते हैं। यदि किसी NodeIterator या TreeWalker को NodeFilter दिया जाता है, तो वह अगला नोड लौटाने से पहले फ़िल्टर लागू करता है। यदि फ़िल्टर नोड को स्वीकार करने को कहता है, तो ट्रैवर्सल लॉजिक उसे लौटाता है, अन्यथा ट्रैवर्सल अगला नोड खोजता है और यह मान लेता है कि अस्वीकृत नोड मौजूद नहीं था।"
type: docs

url: /hi/java/com.aspose.html.dom.traversal/inodefilter/
---
## INodeFilter interface

फ़िल्टर ऐसे ऑब्जेक्ट्स होते हैं जो नोड्स को "filter out" करना जानते हैं। यदि किसी NodeIterator या TreeWalker को NodeFilter दिया जाता है, तो वह अगला नोड लौटाने से पहले फ़िल्टर लागू करता है। यदि फ़िल्टर नोड को स्वीकार करता है, तो ट्रैवर्सल लॉजिक उसे लौटाता है; अन्यथा, ट्रैवर्सल अगले नोड की तलाश करता है और मान लेता है कि अस्वीकृत नोड मौजूद नहीं था।

DOM कोई फ़िल्टर प्रदान नहीं करता है। NodeFilter केवल एक इंटरफ़ेस है जिसे उपयोगकर्ता अपने स्वयं के फ़िल्टर प्रदान करने के लिए लागू कर सकते हैं।

NodeFilters को नोड से नोड तक कैसे ट्रैवर्स करना है, यह जानने की आवश्यकता नहीं होती, न ही उन्हें उस डेटा संरचना के बारे में कुछ जानना पड़ता है जिसे ट्रैवर्स किया जा रहा है। इससे फ़िल्टर लिखना बहुत आसान हो जाता है, क्योंकि उन्हें केवल एकल नोड का मूल्यांकन करना होता है। एक फ़िल्टर को विभिन्न प्रकार के ट्रैवर्सल के साथ उपयोग किया जा सकता है, जिससे कोड पुन: उपयोग को प्रोत्साहन मिलता है।

साथ ही देखें [Document object Model (DOM) Level 2 Traversal and Range Specification](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113). @since DOM Level 2

```java
public interface INodeFilter
```

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [acceptNode](../../com.aspose.html.dom.traversal/inodefilter/acceptnode/)(Node) | जाँचें कि क्या कोई निर्दिष्ट नोड TreeWalker या NodeIterator के तार्किक दृश्य में दिखाई देता है। यह फ़ंक्शन TreeWalker और NodeIterator के कार्यान्वयन द्वारा कॉल किया जाएगा; यह सामान्यतः उपयोगकर्ता कोड से सीधे नहीं बुलाया जाता (हालाँकि यदि आप वही फ़िल्टर अपने स्वयं के एप्लिकेशन लॉजिक को मार्गदर्शन करने के लिए उपयोग करना चाहते हैं तो आप इसे कर सकते हैं)। |

### संबंधित देखें

* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
