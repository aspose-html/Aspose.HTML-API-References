---
title: "Document.CreateTreeWalker"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "Document मेथड। निर्दिष्ट नोड पर जड़ित उपवृक्ष के ऊपर एक नया TreeWalker बनाता है।"
type: docs

url: /hi/java/com.aspose.html.dom/document/createtreewalker/
---
## CreateTreeWalker(Node) {#createtreewalker}

निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया TreeWalker बनाएँ।

```java
public ITreeWalker CreateTreeWalker(Node root)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| रूट | Node | वह नोड जो TreeWalker के लिए रूट के रूप में कार्य करेगा। इस मान को सेट करते समय whatToShow फ़्लैग्स और NodeFilter पर विचार नहीं किया जाता; किसी भी नोड प्रकार को रूट के रूप में स्वीकार किया जाएगा। TreeWalker का currentNode इस नोड पर प्रारंभ किया जाता है, चाहे वह दृश्यमान हो या न हो। रूट दस्तावेज़ संरचना में ऊपर की ओर देखती traversal विधियों जैसे parentNode और nextNode के लिए एक रोक बिंदु के रूप में कार्य करता है। रूट null नहीं होना चाहिए। |

### रिटर्न वैल्यू

नया बनाया गया TreeWalker।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [dOMException](../../domexception/) | NOT_SUPPORTED_ERR: यदि निर्दिष्ट रूट null है तो उत्पन्न होता है। |

### संबंधित देखें

* interface [ITreeWalker](../../../com.aspose.html.dom.traversal/itreewalker/)
* class [Node](../../node/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## CreateTreeWalker(Node, long) {#createtreewalker_1}

निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया TreeWalker बनाएँ।

```java
public ITreeWalker CreateTreeWalker(Node root, long whatToShow)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| रूट | Node | वह नोड जो TreeWalker के लिए रूट के रूप में कार्य करेगा। इस मान को सेट करते समय whatToShow फ़्लैग्स और NodeFilter पर विचार नहीं किया जाता; किसी भी नोड प्रकार को रूट के रूप में स्वीकार किया जाएगा। TreeWalker का currentNode इस नोड पर प्रारंभ किया जाता है, चाहे वह दृश्यमान हो या न हो। रूट दस्तावेज़ संरचना में ऊपर की ओर देखती traversal विधियों जैसे parentNode और nextNode के लिए एक रोक बिंदु के रूप में कार्य करता है। रूट null नहीं होना चाहिए। |
| whatToShow | Int64 | फ़्लैग यह निर्दिष्ट करता है कि ट्री-वाल्कर द्वारा प्रस्तुत पेड़ के तार्किक दृश्य में कौन से नोड प्रकार दिखाई दे सकते हैं। संभावित SHOW_ मानों के सेट के लिए NodeFilter का विवरण देखें। इन फ़्लैग्स को OR का उपयोग करके संयोजित किया जा सकता है। |

### रिटर्न वैल्यू

नया बनाया गया TreeWalker।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [dOMException](../../domexception/) | NOT_SUPPORTED_ERR: यदि निर्दिष्ट रूट null है तो उत्पन्न होता है। |

### संबंधित देखें

* interface [ITreeWalker](../../../com.aspose.html.dom.traversal/itreewalker/)
* class [Node](../../node/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## CreateTreeWalker(Node, long, INodeFilter) {#createtreewalker_2}

निर्दिष्ट नोड को मूल बनाकर उपवृक्ष पर एक नया TreeWalker बनाएँ।

```java
public ITreeWalker CreateTreeWalker(Node root, long whatToShow, INodeFilter filter)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| रूट | Node | वह नोड जो TreeWalker के लिए रूट के रूप में कार्य करेगा। इस मान को सेट करते समय whatToShow फ़्लैग्स और NodeFilter पर विचार नहीं किया जाता; किसी भी नोड प्रकार को रूट के रूप में स्वीकार किया जाएगा। TreeWalker का currentNode इस नोड पर प्रारंभ किया जाता है, चाहे वह दृश्यमान हो या न हो। रूट दस्तावेज़ संरचना में ऊपर की ओर देखती traversal विधियों जैसे parentNode और nextNode के लिए एक रोक बिंदु के रूप में कार्य करता है। रूट null नहीं होना चाहिए। |
| whatToShow | Int64 | फ़्लैग यह निर्दिष्ट करता है कि ट्री-वाल्कर द्वारा प्रस्तुत पेड़ के तार्किक दृश्य में कौन से नोड प्रकार दिखाई दे सकते हैं। संभावित SHOW_ मानों के सेट के लिए NodeFilter का विवरण देखें। इन फ़्लैग्स को OR का उपयोग करके संयोजित किया जा सकता है। |
| फ़िल्टर | INodeFilter | इस TreeWalker के साथ उपयोग करने के लिए NodeFilter, या कोई फ़िल्टर न होने को दर्शाने के लिए null। |

### रिटर्न वैल्यू

नया बनाया गया TreeWalker।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [dOMException](../../domexception/) | NOT_SUPPORTED_ERR: यदि निर्दिष्ट रूट null है तो उत्पन्न होता है। |

### संबंधित देखें

* interface [ITreeWalker](../../../com.aspose.html.dom.traversal/itreewalker/)
* class [Node](../../node/)
* interface [INodeFilter](../../../com.aspose.html.dom.traversal/inodefilter/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
