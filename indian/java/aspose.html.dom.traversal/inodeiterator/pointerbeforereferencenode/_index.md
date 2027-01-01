---
title: "INodeIterator.PointerBeforeReferenceNode"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "INodeIterator प्रॉपर्टी। इस फ़्लैग का मान निर्धारित करता है कि एंटिटी रेफ़रेंस नोड्स के बच्चे इटररेटर को दिखाई दें या नहीं। यदि false है तो वे और उनके वंशज अस्वीकृत कर दिए जाएंगे। ध्यान दें कि यह अस्वीकृति whatToShow और फ़िल्टर पर प्राथमिकता रखती है। यह भी ध्यान दें कि वर्तमान में यह एकमात्र स्थिति है जहाँ NodeIterators पूर्ण उपवृक्ष को अस्वीकृत कर सकते हैं, व्यक्तिगत नोड्स को छोड़ने के बजाय। दस्तावेज़ का वह दृश्य बनाने के लिए जहाँ एंटिटी रेफ़रेंस विस्तारित हों और एंटिटी रेफ़रेंस नोड स्वयं प्रकट न हो, whatToShow फ़्लैग्स का उपयोग करके एंटिटी रेफ़रेंस नोड को छिपाएँ और इटररेटर बनाते समय expandEntityReferences को true सेट करें। दस्तावेज़ का वह दृश्य बनाने के लिए जहाँ एंटिटी रेफ़रेंस नोड्स हों लेकिन एंटिटी विस्तार न हो, whatToShow फ़्लैग्स का उपयोग करके एंटिटी रेफ़रेंस नोड को दिखाएँ और expandEntityReferences को false सेट करें।"
type: docs

url: /hi/java/com.aspose.html.dom.traversal/inodeiterator/pointerbeforereferencenode/
---
## INodeIterator.PointerBeforeReferenceNode property

इस फ़्लैग का मान निर्धारित करता है कि एंटिटी रेफ़रेंस नोड्स के बच्चे इटररेटर को दिखाई दें या नहीं। यदि false है, तो वे और उनके वंशज अस्वीकृत कर दिए जाएंगे। ध्यान दें कि यह अस्वीकृति whatToShow और फ़िल्टर पर प्राथमिकता रखती है। यह भी ध्यान दें कि वर्तमान में यह एकमात्र स्थिति है जहाँ NodeIterators पूर्ण उपवृक्ष को अस्वीकृत कर सकते हैं, व्यक्तिगत नोड्स को छोड़ने के बजाय। दस्तावेज़ का वह दृश्य बनाने के लिए जहाँ एंटिटी रेफ़रेंस विस्तारित हों और एंटिटी रेफ़रेंस नोड स्वयं प्रकट न हो, whatToShow फ़्लैग्स का उपयोग करके एंटिटी रेफ़रेंस नोड को छिपाएँ और इटररेटर बनाते समय expandEntityReferences को true सेट करें। दस्तावेज़ का वह दृश्य बनाने के लिए जहाँ एंटिटी रेफ़रेंस नोड्स हों लेकिन एंटिटी विस्तार न हो, whatToShow फ़्लैग्स का उपयोग करके एंटिटी रेफ़रेंस नोड को दिखाएँ और expandEntityReferences को false सेट करें।

```java
public bool PointerBeforeReferenceNode { get; }
```

### Property Value

`true` यदि [expand entity references]; अन्यथा, `false`।

### संबंधित देखें

* interface [INodeIterator](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)
