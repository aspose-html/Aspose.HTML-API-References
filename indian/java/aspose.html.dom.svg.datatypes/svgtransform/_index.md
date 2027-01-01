---
title: "SVGTransform क्लास"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.svg.datatypes.SVGTransform class. SVGTransform एक इंटरफ़ेस है जो SVGTransformList के भीतर एक घटक परिवर्तन के लिए है, इसलिए एक SVGTransform ऑब्जेक्ट एकल घटक के अनुरूप होता है, जैसे स्केल या मैट्रिक्स, जो ट्रांसफ़ॉर्म एट्रिब्यूट विनिर्देशन में होता है।"
type: docs

url: /hi/java/com.aspose.html.dom.svg.datatypes/svgtransform/
---
## SVGTransform class

SVGTransform SVGTransformList के भीतर एक घटक परिवर्तन के लिए इंटरफ़ेस है; इसलिए, एक SVGTransform ऑब्जेक्ट ‘transform’ एट्रिब्यूट विनिर्देशन के भीतर एकल घटक (जैसे, 'scale(…)' या 'matrix(…)') से मेल खाता है।

```java
public class SVGTransform : SVGValueType
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getAngle](../../com.aspose.html.dom.svg.datatypes/svgtransform/angle/) एक सुविधा एट्रिब्यूट है SVG_TRANSFORM_ROTATE, SVG_TRANSFORM_SKEWX और SVG_TRANSFORM_SKEWY के लिए। यह निर्दिष्ट किया गया कोण रखता है। SVG_TRANSFORM_MATRIX, SVG_TRANSFORM_TRANSLATE और SVG_TRANSFORM_SCALE के लिए, कोण शून्य होगा। |
| [getMatrix](../../com.aspose.html.dom.svg.datatypes/svgtransform/matrix/) यह मैट्रिक्स है जो इस परिवर्तन को दर्शाता है। मैट्रिक्स ऑब्जेक्ट लाइव है, अर्थात SVGTransform ऑब्जेक्ट में किए गए कोई भी परिवर्तन तुरंत मैट्रिक्स ऑब्जेक्ट में परिलक्षित होते हैं और इसके विपरीत भी। यदि मैट्रिक्स ऑब्जेक्ट को सीधे बदला जाता है (यानी, SVGTransform इंटरफ़ेस की विधियों का उपयोग किए बिना) तो SVGTransform का प्रकार SVG_TRANSFORM_MATRIX में बदल जाता है। SVG_TRANSFORM_MATRIX के लिए, मैट्रिक्स में उपयोगकर्ता द्वारा प्रदान किए गए a, b, c, d, e, f मान होते हैं। SVG_TRANSFORM_TRANSLATE के लिए, e और f अनुवाद मात्रा को दर्शाते हैं (a=1, b=0, c=0 और d=1)। SVG_TRANSFORM_SCALE के लिए, a और d स्केल मात्रा को दर्शाते हैं (b=0, c=0, e=0 और f=0)। SVG_TRANSFORM_SKEWX और SVG_TRANSFORM_SKEWY के लिए, a, b, c और d वह मैट्रिक्स दर्शाते हैं जो दिए गए स्क्यू का परिणाम देगा (e=0 और f=0)। SVG_TRANSFORM_ROTATE के लिए, a, b, c, d, e और f मिलकर वह मैट्रिक्स बनाते हैं जो दिए गए घूर्णन का परिणाम देगा। जब घूर्णन केंद्र बिंदु (0, 0) के आसपास होता है, तो e और f शून्य होंगे। |
| [getType](../../com.aspose.html.dom.svg.datatypes/svgtransform/type/) मान का प्रकार वह है जैसा कि इस इंटरफ़ेस पर परिभाषित SVG_TRANSFORM_* स्थिरांक में से एक द्वारा निर्दिष्ट किया गया है। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [dispose](../../com.aspose.html.dom.svg.datatypes/svgvaluetype/dispose/)() | अप्रबंधित और - वैकल्पिक रूप से - प्रबंधित संसाधनों को रिलीज़ करता है। |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [setMatrix](../../com.aspose.html.dom.svg.datatypes/svgtransform/setmatrix/)(SVGMatrix) | ट्रांसफ़ॉर्म प्रकार को SVG_TRANSFORM_MATRIX पर सेट करता है, जिसमें पैरामीटर matrix नई परिवर्तन को परिभाषित करता है। पैरामीटर matrix से मान कॉपी किए जाते हैं, matrix पैरामीटर SVGTransform::matrix को प्रतिस्थापित नहीं करता। |
| [setRotate](../../com.aspose.html.dom.svg.datatypes/svgtransform/setrotate/)(float, float, float) | ट्रांसफ़ॉर्म प्रकार को SVG_TRANSFORM_ROTATE पर सेट करता है, जिसमें पैरामीटर angle घूर्णन कोण को परिभाषित करता है और पैरामीटर cx और cy वैकल्पिक घूर्णन केंद्र को परिभाषित करते हैं। |
| [setScale](../../com.aspose.html.dom.svg.datatypes/svgtransform/setscale/)(float, float) | ट्रांसफ़ॉर्म प्रकार को SVG_TRANSFORM_SCALE पर सेट करता है, जिसमें पैरामीटर sx और sy स्केल मात्रा को परिभाषित करते हैं। |
| [setSkewX](../../com.aspose.html.dom.svg.datatypes/svgtransform/setskewx/)(float) | ट्रांसफ़ॉर्म प्रकार को SVG_TRANSFORM_SKEWX पर सेट करता है, जिसमें पैरामीटर angle स्क्यू की मात्रा को परिभाषित करता है। |
| [setSkewY](../../com.aspose.html.dom.svg.datatypes/svgtransform/setskewy/)(float) | ट्रांसफ़ॉर्म प्रकार को SVG_TRANSFORM_SKEWY पर सेट करता है, जिसमें पैरामीटर angle स्क्यू की मात्रा को परिभाषित करता है। |
| [setTranslate](../../com.aspose.html.dom.svg.datatypes/svgtransform/settranslate/)(float, float) | ट्रांसफ़ॉर्म प्रकार को SVG_TRANSFORM_TRANSLATE पर सेट करता है, जिसमें पैरामीटर tx और ty अनुवाद मात्रा को परिभाषित करते हैं। |
| [toString](../../com.aspose.html.dom.svg.datatypes/svgtransform/toString/)() | एक स्ट्रिंग लौटाता है जो इस उदाहरण का प्रतिनिधित्व करती है। |

## फ़ील्ड्स

| नाम | विवरण |
| --- | --- |
| const [SVG_TRANSFORM_MATRIX](../../com.aspose.html.dom.svg.datatypes/svgtransform/svg_transform_matrix/) | एक 'matrix(…)' परिवर्तन। |
| const [SVG_TRANSFORM_ROTATE](../../com.aspose.html.dom.svg.datatypes/svgtransform/svg_transform_rotate/) | एक 'rotate(…)' परिवर्तन। |
| const [SVG_TRANSFORM_SCALE](../../com.aspose.html.dom.svg.datatypes/svgtransform/svg_transform_scale/) | एक 'scale(…)' परिवर्तन। |
| const [SVG_TRANSFORM_SKEWX](../../com.aspose.html.dom.svg.datatypes/svgtransform/svg_transform_skewx/) | एक 'skewX(…)' परिवर्तन। |
| const [SVG_TRANSFORM_SKEWY](../../com.aspose.html.dom.svg.datatypes/svgtransform/svg_transform_skewy/) | एक 'skewY(…)' परिवर्तन। |
| const [SVG_TRANSFORM_TRANSLATE](../../com.aspose.html.dom.svg.datatypes/svgtransform/svg_transform_translate/) | एक 'translate(…)' परिवर्तन। |
| const [SVG_TRANSFORM_UNKNOWN](../../com.aspose.html.dom.svg.datatypes/svgtransform/svg_transform_unknown/) | यूनिट प्रकार पूर्वनिर्धारित प्रकारों में से एक नहीं है। इस प्रकार का नया मान परिभाषित करने या मौजूदा मान को इस प्रकार में बदलने का प्रयास करना अमान्य है। |

### संबंधित देखें

* class [SVGValueType](../svgvaluetype/)
* package [com.aspose.html.dom.svg.datatypes](../../com.aspose.html.dom.svg.datatypes/)
* package [Aspose.HTML](../../)
