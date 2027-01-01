---
title: "ICanvasPathMethods इंटरफ़ेस"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.canvas.ICanvasPathMethods इंटरफ़ेस। ICanvasPathMethods इंटरफ़ेस वस्तुओं के पथ को संशोधित करने के लिए उपयोग किया जाता है।"
type: docs

url: /hi/java/com.aspose.html.dom.canvas/icanvaspathmethods/
---
## ICanvasPathMethods interface

ICanvasPathMethods इंटरफ़ेस ऑब्जेक्ट्स के पाथ को बदलने के लिए उपयोग किया जाता है।

```java
public interface ICanvasPathMethods
```

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [arc](../../com.aspose.html.dom.canvas/icanvaspathmethods/arc/#arc)(double, double, double, double, double) | पथ में एक चाप जोड़ता है जिसका केंद्र (x, y) स्थिति पर है, त्रिज्या r के साथ, जो startAngle से शुरू होकर endAngle पर समाप्त होता है और दिए गए दिशा में विपरीत घड़ी की दिशा (डिफ़ॉल्ट रूप से घड़ी की दिशा) में चलता है। |
| [arc](../../com.aspose.html.dom.canvas/icanvaspathmethods/arc/#arc_1)(double, double, double, double, double, bool) | पथ में एक चाप जोड़ता है जिसका केंद्र (x, y) स्थिति पर है, त्रिज्या r के साथ, जो startAngle से शुरू होकर endAngle पर समाप्त होता है और दिए गए दिशा में विपरीत घड़ी की दिशा (डिफ़ॉल्ट रूप से घड़ी की दिशा) में चलता है। |
| [arcTo](../../com.aspose.html.dom.canvas/icanvaspathmethods/arcto/)(double, double, double, double, double) | दिए गए नियंत्रण बिंदुओं और त्रिज्या के साथ पथ में एक चाप जोड़ता है, जो पिछले बिंदु से सीधी रेखा द्वारा जुड़ा होता है। |
| [bezierCurveTo](../../com.aspose.html.dom.canvas/icanvaspathmethods/beziercurveto/)(double, double, double, double, double, double) | पथ में एक क्यूबिक Bézier वक्र जोड़ता है। इसके लिए तीन बिंदु आवश्यक होते हैं। पहले दो बिंदु नियंत्रण बिंदु होते हैं और तीसरा अंत बिंदु। प्रारंभिक बिंदु वर्तमान पथ का अंतिम बिंदु होता है, जिसे Bézier वक्र बनाने से पहले moveTo() का उपयोग करके बदला जा सकता है। |
| [closePath](../../com.aspose.html.dom.canvas/icanvaspathmethods/closepath/)() | पेन के बिंदु को वर्तमान उप‑पथ की शुरुआत में वापस ले जाता है। यह वर्तमान बिंदु से शुरुआत तक सीधी रेखा खींचने का प्रयास करता है। यदि आकार पहले ही बंद हो चुका है या केवल एक बिंदु है, तो यह फ़ंक्शन कुछ नहीं करता। |
| [ellipse](../../com.aspose.html.dom.canvas/icanvaspathmethods/ellipse/#ellipse)(double, double, double, double, double, double, double) | पथ में एक दीर्घवृत्त जोड़ता है जिसका केंद्र (x, y) स्थिति पर है, त्रिज्याएँ radiusX और radiusY के साथ, जो startAngle से शुरू होकर endAngle पर समाप्त होता है और दिए गए दिशा में विपरीत घड़ी की दिशा (डिफ़ॉल्ट रूप से घड़ी की दिशा) में चलता है। |
| [ellipse](../../com.aspose.html.dom.canvas/icanvaspathmethods/ellipse/#ellipse_1)(double, double, double, double, double, double, double, bool) | पथ में एक दीर्घवृत्त जोड़ता है जिसका केंद्र (x, y) स्थिति पर है, त्रिज्याएँ radiusX और radiusY के साथ, जो startAngle से शुरू होकर endAngle पर समाप्त होता है और दिए गए दिशा में विपरीत घड़ी की दिशा (डिफ़ॉल्ट रूप से घड़ी की दिशा) में चलता है। |
| [lineTo](../../com.aspose.html.dom.canvas/icanvaspathmethods/lineto/)(double, double) | उप‑पथ के अंतिम बिंदु को x, y निर्देशांक से सीधी रेखा द्वारा जोड़ता है। |
| [moveTo](../../com.aspose.html.dom.canvas/icanvaspathmethods/moveto/)(double, double) | नए उप‑पथ के प्रारंभ बिंदु को (x, y) निर्देशांक पर ले जाता है। |
| [quadraticCurveTo](../../com.aspose.html.dom.canvas/icanvaspathmethods/quadraticcurveto/)(double, double, double, double) | वर्तमान पथ में एक द्विघात Bézier वक्र जोड़ता है। |
| [rect](../../com.aspose.html.dom.canvas/icanvaspathmethods/rect/)(double, double, double, double) | स्थिति (x, y) पर एक आयत के लिए पथ बनाता है, जिसका आकार चौड़ाई और ऊँचाई द्वारा निर्धारित होता है। |

### संबंधित देखें

* package [com.aspose.html.dom.canvas](../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../)
