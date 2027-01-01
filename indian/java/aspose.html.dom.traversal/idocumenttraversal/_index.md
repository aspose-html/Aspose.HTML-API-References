---
title: "IDocumentTraversal इंटरफ़ेस"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.traversal.IDocumentTraversal इंटरफ़ेस। DocumentTraversal में ऐसी विधियाँ होती हैं जो इटरेटर और ट्री‑वॉकर बनाती हैं ताकि एक नोड और उसके बच्चों को दस्तावेज़ क्रम में गहराई‑पहले प्री‑ऑर्डर ट्रैवर्सल के माध्यम से पार किया जा सके, जो दस्तावेज़ के टेक्स्ट प्रतिनिधित्व में स्टार्ट टैग्स के क्रम के बराबर होता है। उन DOMs में जो Traversal सुविधा का समर्थन करते हैं, DocumentTraversal को वही ऑब्जेक्ट्स लागू करेंगे जो Document इंटरफ़ेस को लागू करते हैं।"
type: docs

url: /hi/java/com.aspose.html.dom.traversal/idocumenttraversal/
---
## IDocumentTraversal interface

DocumentTraversal में ऐसी विधियाँ हैं जो इटरेटर और ट्री‑वॉकर बनाती हैं ताकि एक नोड तथा उसके बच्चों को डॉक्यूमेंट क्रम में (डेप्थ फर्स्ट, प्री‑ऑर्डर ट्रैवर्सल, जो दस्तावेज़ के टेक्स्ट प्रतिनिधित्व में स्टार्ट टैग्स के क्रम के बराबर है) ट्रैवर्स किया जा सके। उन DOMs में जो Traversal फीचर का समर्थन करते हैं, DocumentTraversal को वही ऑब्जेक्ट्स लागू करेंगे जो Document इंटरफ़ेस को लागू करते हैं।

साथ ही देखें [Document object Model (DOM) Level 2 Traversal and Range Specification](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113). @since DOM Level 2

```java
public interface IDocumentTraversal
```

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [createNodeIterator](../../com.aspose.html.dom.traversal/idocumenttraversal/createnodeiterator/#createnodeiterator)(Node) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया NodeIterator बनाएँ। |
| [createNodeIterator](../../com.aspose.html.dom.traversal/idocumenttraversal/createnodeiterator/#createnodeiterator_1)(Node, long) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया NodeIterator बनाएँ। |
| [createNodeIterator](../../com.aspose.html.dom.traversal/idocumenttraversal/createnodeiterator/#createnodeiterator_2)(Node, long, INodeFilter) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया NodeIterator बनाएँ। |
| [createTreeWalker](../../com.aspose.html.dom.traversal/idocumenttraversal/createtreewalker/#createtreewalker)(Node) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया TreeWalker बनाएँ। |
| [createTreeWalker](../../com.aspose.html.dom.traversal/idocumenttraversal/createtreewalker/#createtreewalker_1)(Node, long) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया TreeWalker बनाएँ। |
| [createTreeWalker](../../com.aspose.html.dom.traversal/idocumenttraversal/createtreewalker/#createtreewalker_2)(Node, long, INodeFilter) | निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया TreeWalker बनाएँ। |

### संबंधित देखें

* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
