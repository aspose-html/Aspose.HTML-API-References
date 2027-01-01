---
title: "SVGAngle क्लास"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.svg.datatypes.SVGAngle क्लास। SVGAngle इंटरफ़ेस कोण के बुनियादी डेटा प्रकार के अनुरूप है"
type: docs

url: /hi/java/com.aspose.html.dom.svg.datatypes/svgangle/
---
## SVGAngle class

यह SVGAngle इंटरफ़ेस कोण बुनियादी डेटा प्रकार के अनुरूप है।

```java
public class SVGAngle : SVGValueType
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getUnitType](../../com.aspose.html.dom.svg.datatypes/svgangle/unittype/) मान का प्रकार, जैसा कि इस इंटरफ़ेस पर परिभाषित SVG_ANGLETYPE_* स्थिरांक में से एक द्वारा निर्दिष्ट किया गया है। |
[getValue]
[setValue] The angle value as a floating point value, in degrees. Setting this attribute will cause valueInSpecifiedUnits and valueAsString to be updated automatically to reflect this setting. |
[getValueAsString]
[setValueAsString] The angle value as a String value, in the units expressed by unitType. Setting this attribute will cause value, valueInSpecifiedUnits and unitType to be updated automatically to reflect this setting. |
[getValueInSpecifiedUnits]
[setValueInSpecifiedUnits] The angle value as a floating point value, in the units expressed by unitType. Setting this attribute will cause value and valueAsString to be updated automatically to reflect this setting. |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [convertToSpecifiedUnits](../../com.aspose.html.dom.svg.datatypes/svgangle/converttospecifiedunits/)(ushort) | अंतर्निहित संग्रहीत मान को समान रखें, लेकिन संग्रहीत यूनिट पहचानकर्ता को दिए गए unitType पर रीसेट करें। इस मेथड के परिणामस्वरूप ऑब्जेक्ट एट्रिब्यूट्स unitType, valueInSpecifiedUnits और valueAsString संशोधित हो सकते हैं। |
| [dispose](../../com.aspose.html.dom.svg.datatypes/svgvaluetype/dispose/)() | अप्रबंधित और - वैकल्पिक रूप से - प्रबंधित संसाधनों को रिलीज़ करता है। |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [newValueSpecifiedUnits](../../com.aspose.html.dom.svg.datatypes/svgangle/newvaluespecifiedunits/)(ushort, float) | मान को एक संख्या के रूप में रीसेट करें जिसमें संबंधित unitType हो, इस प्रकार ऑब्जेक्ट के सभी एट्रिब्यूट्स के मानों को बदल दिया जाता है। |
| [toString](../../com.aspose.html.dom.svg.datatypes/svgangle/toString/)() | एक स्ट्रिंग लौटाता है जो इस उदाहरण का प्रतिनिधित्व करती है। |

## फ़ील्ड्स

| नाम | विवरण |
| --- | --- |
| const [SVG_ANGLETYPE_DEG](../../com.aspose.html.dom.svg.datatypes/svgangle/svg_angletype_deg/) | यूनिट प्रकार स्पष्ट रूप से डिग्रीज़ पर सेट किया गया था। |
| const [SVG_ANGLETYPE_GRAD](../../com.aspose.html.dom.svg.datatypes/svgangle/svg_angletype_grad/) | यूनिट प्रकार रैडियन है। |
| const [SVG_ANGLETYPE_RAD](../../com.aspose.html.dom.svg.datatypes/svgangle/svg_angletype_rad/) | यूनिट प्रकार रैडियन है। |
| const [SVG_ANGLETYPE_UNKNOWN](../../com.aspose.html.dom.svg.datatypes/svgangle/svg_angletype_unknown/) | यूनिट प्रकार पूर्वनिर्धारित यूनिट प्रकारों में से नहीं है। इस प्रकार का नया मान परिभाषित करने या मौजूदा मान को इस प्रकार में बदलने का प्रयास अवैध है। |
| const [SVG_ANGLETYPE_UNSPECIFIED](../../com.aspose.html.dom.svg.datatypes/svgangle/svg_angletype_unspecified/) | कोई यूनिट प्रकार प्रदान नहीं किया गया (अर्थात, एक यूनिट-रहित मान निर्दिष्ट किया गया)। कोणों के लिए, यूनिट-रहित मान को उसी तरह माना जाता है जैसे डिग्रीज़ निर्दिष्ट किए गए हों। |

### संबंधित देखें

* class [SVGValueType](../svgvaluetype/)
* package [com.aspose.html.dom.svg.datatypes](../../com.aspose.html.dom.svg.datatypes/)
* package [Aspose.HTML](../../)
