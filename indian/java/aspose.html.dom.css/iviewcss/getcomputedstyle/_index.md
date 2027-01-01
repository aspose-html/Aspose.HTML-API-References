---
title: "IViewCSS.GetComputedStyle"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "IViewCSS मेथड। IViewCSS.getComputedStyle मेथड एक ऑब्जेक्ट लौटाता है जिसमें किसी तत्व की सभी CSS प्रॉपर्टीज़ के मान होते हैं, सक्रिय स्टाइलशीट्स लागू करने और उन मानों की किसी भी बुनियादी गणना को हल करने के बाद।"
type: docs

url: /hi/java/com.aspose.html.dom.css/iviewcss/getcomputedstyle/
---
## GetComputedStyle(Element) {#getcomputedstyle}

IViewCSS.getComputedStyle() मेथड एक ऑब्जेक्ट लौटाता है जिसमें किसी तत्व की सभी CSS प्रॉपर्टी मान होते हैं, सक्रिय स्टाइलशीट्स लागू करने और उन मानों की किसी भी बुनियादी गणना को हल करने के बाद।

व्यक्तिगत CSS प्रॉपर्टी मानों तक ऑब्जेक्ट द्वारा प्रदान किए गए API के माध्यम से, या CSS प्रॉपर्टी नामों के द्वारा इंडेक्सिंग करके पहुंचा जाता है।

```java
public ICSSStyleDeclaration GetComputedStyle(Element element)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| element | Element | जिस [`Element`](../../../com.aspose.html.dom/element/) के लिए गणना किया गया स्टाइल प्राप्त करना है। यह पैरामीटर null नहीं हो सकता। |

### रिटर्न वैल्यू

वापसी वाला स्टाइल एक लाइव [`CSSStyleDeclaration`](../../icssstyledeclaration/) ऑब्जेक्ट है, जो तत्व के स्टाइल बदलने पर स्वतः अपडेट हो जाता है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| TypeError | यदि पास किया गया ऑब्जेक्ट Element नहीं है या pseudoElt एक मान्य pseudo-element चयनकर्ता नहीं है। |

## टिप्पणियाँ

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

संदर्भ

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-window-getcomputedstyle](https://drafts.csswg.org/cssom/#dom-window-getcomputedstyle) – The CSSOM definition.

### संबंधित देखें

* interface [ICSSStyleDeclaration](../../icssstyledeclaration/)
* class [Element](../../../com.aspose.html.dom/element/)
* interface [IViewCSS](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)

---

## GetComputedStyle(Element, String) {#getcomputedstyle_1}

IViewCSS.getComputedStyle() मेथड एक ऑब्जेक्ट लौटाता है जिसमें किसी तत्व की सभी CSS प्रॉपर्टी मान होते हैं, सक्रिय स्टाइलशीट्स लागू करने और उन मानों की किसी भी बुनियादी गणना को हल करने के बाद।

व्यक्तिगत CSS प्रॉपर्टी मानों तक ऑब्जेक्ट द्वारा प्रदान किए गए API के माध्यम से, या CSS प्रॉपर्टी नामों के द्वारा इंडेक्सिंग करके पहुंचा जाता है।

```java
public ICSSStyleDeclaration GetComputedStyle(Element element, String pseudoElement)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| element | Element | जिस [`Element`](../../../com.aspose.html.dom/element/) के लिए गणना किया गया स्टाइल प्राप्त करना है। यह पैरामीटर null नहीं हो सकता। |
| pseudoElement | String | एक String जो मिलाने के लिए pseudo-element निर्दिष्ट करता है। वास्तविक तत्वों के लिए इसे छोड़ दिया जाता है (या null)। |

### रिटर्न वैल्यू

वापसी वाला स्टाइल एक लाइव [`CSSStyleDeclaration`](../../icssstyledeclaration/) ऑब्जेक्ट है, जो तत्व के स्टाइल बदलने पर स्वतः अपडेट हो जाता है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| TypeError | यदि पास किया गया ऑब्जेक्ट Element नहीं है या pseudoElt एक मान्य pseudo-element चयनकर्ता नहीं है। |

## टिप्पणियाँ

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

संदर्भ

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-window-getcomputedstyle](https://drafts.csswg.org/cssom/#dom-window-getcomputedstyle) – The CSSOM definition.

### संबंधित देखें

* interface [ICSSStyleDeclaration](../../icssstyledeclaration/)
* class [Element](../../../com.aspose.html.dom/element/)
* interface [IViewCSS](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
