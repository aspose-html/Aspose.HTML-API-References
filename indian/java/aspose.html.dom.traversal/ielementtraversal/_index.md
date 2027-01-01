---
title: "IElementTraversal इंटरफ़ेस"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.traversal.IElementTraversal इंटरफ़ेस। The ElementTraversal इंटरफ़ेस एक सेट है पढ़ने‑के‑लिए‑केवल गुणों का जो लेखक को दस्तावेज़ में तत्वों के बीच आसानी से नेविगेट करने की अनुमति देता है। Element Traversal के अनुरूप कार्यान्वयन में सभी वस्तुओं को जो Element को लागू करती हैं, उन्हें भी ElementTraversal इंटरफ़ेस को लागू करना चाहिए।"
type: docs

url: /hi/java/com.aspose.html.dom.traversal/ielementtraversal/
---
## IElementTraversal interface

ElementTraversal इंटरफ़ेस रीड‑ऑनली एट्रिब्यूट्स का सेट है जो लेखक को दस्तावेज़ में तत्वों के बीच आसानी से नेविगेट करने देता है। Element Traversal के अनुरूप कार्यान्वयनों में, सभी ऑब्जेक्ट्स जो Element को लागू करते हैं, उन्हें ElementTraversal इंटरफ़ेस भी लागू करना आवश्यक है।

```java
public interface IElementTraversal
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getChildElementCount](../../com.aspose.html.dom.traversal/ielementtraversal/childelementcount/) इस तत्व के बच्चों के रूप में मौजूद तत्व नोड्स की वर्तमान संख्या लौटाता है। 0 यदि इस तत्व के पास nodeType 1 के कोई चाइल्ड नोड नहीं हैं। |
| [getFirstElementChild](../../com.aspose.html.dom.traversal/ielementtraversal/firstelementchild/) इस तत्व का पहला चाइल्ड तत्व नोड लौटाता है। null यदि इस तत्व के पास कोई चाइल्ड तत्व नहीं हैं। |
| [getLastElementChild](../../com.aspose.html.dom.traversal/ielementtraversal/lastelementchild/) इस तत्व का अंतिम चाइल्ड तत्व नोड लौटाता है। null यदि इस तत्व के पास कोई चाइल्ड तत्व नहीं हैं। |
| [getNextElementSibling](../../com.aspose.html.dom.traversal/ielementtraversal/nextelementsibling/) इस तत्व का अगला सिब्लिंग तत्व नोड लौटाता है। null यदि इस तत्व के बाद दस्तावेज़ वृक्ष में कोई सिब्लिंग तत्व नोड नहीं है। |
| [getPreviousElementSibling](../../com.aspose.html.dom.traversal/ielementtraversal/previouselementsibling/) इस तत्व का पिछला सिब्लिंग तत्व नोड लौटाता है। null यदि इस तत्व से पहले दस्तावेज़ वृक्ष में कोई सिब्लिंग तत्व नोड नहीं है। |

### संबंधित देखें

* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
