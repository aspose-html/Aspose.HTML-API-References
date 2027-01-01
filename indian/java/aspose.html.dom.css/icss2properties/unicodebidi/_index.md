---
title: "ICSS2Properties.UnicodeBidi"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "ICSS2Properties गुण। Values for this property have the following meanings"
type: docs

url: /hi/java/com.aspose.html.dom.css/icss2properties/unicodebidi/
---
## ICSS2Properties.UnicodeBidi property

Values for this property have the following meanings:

normal - तत्व बिडायरेक्शनल एल्गोरिदम के संदर्भ में अतिरिक्त एम्बेडिंग स्तर नहीं खोलता है। इनलाइन-लेवल तत्वों के लिए, अप्रत्यक्ष पुनःक्रमण तत्व सीमाओं के पार काम करता है।embed - यदि तत्व इनलाइन-लेवल है, तो यह मान बिडायरेक्शनल एल्गोरिदम के संदर्भ में अतिरिक्त एम्बेडिंग स्तर खोलता है। इस एम्बेडिंग स्तर की दिशा ['direction'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-direction) प्रॉपर्टी द्वारा निर्धारित होती है। तत्व के भीतर, पुनःक्रमण अप्रत्यक्ष रूप से किया जाता है। यह तत्व की शुरुआत में LRE (U+202A; for 'direction: ltr') या RLE (U+202B; for 'direction: rtl') और अंत में PDF (U+202C) जोड़ने के बराबर है।bidi-override - यदि तत्व इनलाइन-लेवल है या ऐसा ब्लॉक-लेवल तत्व है जिसमें केवल इनलाइन-लेवल तत्व ही हैं, तो यह एक ओवरराइड बनाता है। इसका अर्थ है कि तत्व के भीतर पुनःक्रमण केवल ['direction'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-direction) प्रॉपर्टी के अनुसार क्रमबद्ध रहता है; बिडायरेक्शनल एल्गोरिदम का अप्रत्यक्ष भाग अनदेखा किया जाता है। यह तत्व की शुरुआत में LRO (U+202D; for 'direction: ltr') या RLO (U+202E; for 'direction: rtl') और अंत में PDF (U+202C) जोड़ने के बराबर है।

```java
public String UnicodeBidi { get; set; }
```

### रिटर्न वैल्यू

unicode-bidi प्रॉपर्टी

### संबंधित देखें

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
