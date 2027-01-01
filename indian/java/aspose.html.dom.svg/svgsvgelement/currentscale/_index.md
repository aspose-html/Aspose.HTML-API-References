---
title: "SVGSVGElement.CurrentScale"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "SVGSVGElement प्रॉपर्टी। सबसे बाहरी svg तत्व पर यह एट्रिब्यूट वर्तमान स्केल फैक्टर को दर्शाता है जो प्रारंभिक दृश्य के सापेक्ष होता है, उपयोगकर्ता के ज़ूम और पैन ऑपरेशनों को ध्यान में रखते हुए जैसा कि Magnification और panning में वर्णित है। DOM एट्रिब्यूट currentScale और currentTranslate 2x3 मैट्रिक्स a b c d e f के बराबर होते हैं: currentScale 0 0 currentScale currentTranslate.x currentTranslate.y। यदि ज़ूम (zoomAndPan=magnify) सक्षम है तो प्रभाव ऐसा है जैसे SVG दस्तावेज़ फ्रैगमेंट के सबसे बाहरी स्तर पर एक अतिरिक्त ट्रांसफ़ॉर्मेशन लगाया गया हो, अर्थात सबसे बाहरी svg तत्व के बाहर। जब इसे किसी ऐसे svg तत्व पर एक्सेस किया जाता है जो सबसे बाहरी नहीं है, तो इस एट्रिब्यूट का व्यवहार अपरिभाषित रहता है।"
type: docs

url: /hi/java/com.aspose.html.dom.svg/svgsvgelement/currentscale/
---
## SVGSVGElement.CurrentScale property

सबसे बाहरी svg तत्व पर यह एट्रिब्यूट वर्तमान स्केल फैक्टर को दर्शाता है जो प्रारंभिक दृश्य के सापेक्ष है, उपयोगकर्ता के ज़ूम और पैन ऑपरेशनों को ध्यान में रखते हुए, जैसा कि Magnification और panning में बताया गया है। DOM एट्रिब्यूट currentScale और currentTranslate 2x3 मैट्रिक्स [a b c d e f] = [currentScale 0 0 currentScale currentTranslate.x currentTranslate.y] के बराबर हैं। यदि "magnification" सक्षम है (जैसे zoomAndPan="magnify"), तो प्रभाव ऐसा है जैसे SVG दस्तावेज़ फ्रैगमेंट के सबसे बाहरी स्तर पर अतिरिक्त ट्रांसफ़ॉर्मेशन लगाया गया हो (अर्थात सबसे बाहरी svg तत्व के बाहर)। जब इसे किसी ‘svg’ तत्व पर एक्सेस किया जाता है जो सबसे बाहरी नहीं है, तो इस एट्रिब्यूट का व्यवहार अपरिभाषित रहता है।

```java
public float CurrentScale { get; set; }
```

### Property Value

वर्तमान स्केल।

### संबंधित देखें

* class [SVGSVGElement](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)
