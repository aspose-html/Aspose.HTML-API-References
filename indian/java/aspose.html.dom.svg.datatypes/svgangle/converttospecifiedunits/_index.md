---
title: "SVGAngle.ConvertToSpecifiedUnits"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "SVGAngle method. समान अंतर्निहित संग्रहीत मान को बनाए रखें लेकिन संग्रहीत यूनिट पहचानकर्ता को दिए गए unitType में रीसेट करें। इस मेथड के परिणामस्वरूप ऑब्जेक्ट एट्रिब्यूट्स unitType, valueInSpecifiedUnits और valueAsString संशोधित हो सकते हैं।"
type: docs

url: /hi/java/com.aspose.html.dom.svg.datatypes/svgangle/converttospecifiedunits/
---
## SVGAngle.ConvertToSpecifiedUnits method

अंतर्निहित संग्रहीत मान को समान रखें, लेकिन संग्रहीत यूनिट पहचानकर्ता को दिए गए unitType पर रीसेट करें। इस मेथड के परिणामस्वरूप ऑब्जेक्ट एट्रिब्यूट्स unitType, valueInSpecifiedUnits और valueAsString संशोधित हो सकते हैं।

```java
public void ConvertToSpecifiedUnits(ushort unitType)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| unitType | UInt16 | स्विच करने के लिए यूनिट प्रकार (उदा., SVG_ANGLETYPE_DEG)। |

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | कोड [`NOT_SUPPORTED_ERR`](../../../com.aspose.html.dom/domexception/not_supported_err/) तब उठाया जाता है यदि unitType SVG_ANGLETYPE_UNKNOWN है या वैध यूनिट टाइप कॉन्स्टेंट नहीं है (इस इंटरफ़ेस पर परिभाषित अन्य SVG_ANGLETYPE_* कॉन्स्टेंट्स में से एक)। |
| [dOMException](../../../com.aspose.html.dom/domexception/) | कोड [`NO_MODIFICATION_ALLOWED_ERR`](../../../com.aspose.html.dom/domexception/no_modification_allowed_err/) तब उठाया जाता है जब कोण एक केवल-पढ़ने योग्य एट्रिब्यूट से संबंधित हो या जब ऑब्जेक्ट स्वयं केवल-पढ़ने योग्य हो। |

### संबंधित देखें

* class [SVGAngle](../)
* package [com.aspose.html.dom.svg.datatypes](../../../com.aspose.html.dom.svg.datatypes/)
* package [Aspose.HTML](../../../)
