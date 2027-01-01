---
title: "HTMLTableSectionElement.InsertRow"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "HTMLTableSectionElement मेथड। इस सेक्शन में एक रो इन्सर्ट करें। नई रो इस सेक्शन में वर्तमान indexth रो के ठीक पहले इन्सर्ट की जाती है। यदि इंडेक्स -1 है या इस सेक्शन में रो की संख्या के बराबर है तो नई रो को अंत में जोड़ा जाता है।"
type: docs

url: /hi/java/com.aspose.html/htmltablesectionelement/insertrow/
---
## HTMLTableSectionElement.InsertRow method

इस अनुभाग में एक पंक्ति डालें। नई पंक्ति वर्तमान `index`वीं पंक्ति से ठीक पहले डाल दी जाती है। यदि `index` -1 है या इस अनुभाग में पंक्तियों की संख्या के बराबर है, तो नई पंक्ति अंत में जोड़ दी जाती है।

```java
public HTMLElement InsertRow(int index)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| index | Int32 | नयी रो इन्सर्ट करने के लिए रो नंबर। यह इंडेक्स 0 से शुरू होता है और केवल इस सेक्शन के भीतर मौजूद रो के सापेक्ष है, टेबल की सभी रो नहीं। |

### रिटर्न वैल्यू

नव निर्मित पंक्ति।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | INDEX_SIZE_ERR: यदि निर्दिष्ट इंडेक्स रो की संख्या से अधिक है या यदि इंडेक्स -1 के अलावा कोई नकारात्मक संख्या है तो उत्पन्न होता है। @version DOM Level 2 |

### संबंधित देखें

* class [HTMLElement](../../htmlelement/)
* class [HTMLTableSectionElement](../)
* package [com.aspose.html](../../../com.aspose.html/)
* package [Aspose.HTML](../../../)
