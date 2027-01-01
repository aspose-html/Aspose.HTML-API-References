---
title: "ISVGAnimatedPathData इंटरफ़ेस"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.svg.paths.ISVGAnimatedPathData इंटरफ़ेस। यह SVGAnimatedPathData इंटरफ़ेस उन तत्वों का समर्थन करता है जिनमें d विशेषता होती है जो SVG पाथ डेटा रखती है और उस विशेषता को एनिमेट करने की क्षमता का समर्थन करती है"
type: docs

url: /hi/java/com.aspose.html.dom.svg.paths/isvganimatedpathdata/
---
## ISVGAnimatedPathData interface

यह SVGAnimatedPathData इंटरफ़ेस उन तत्वों का समर्थन करता है जिनमें ‘d’ एट्रिब्यूट होता है जो SVG पाथ डेटा रखता है, और उस एट्रिब्यूट को एनीमेट करने की क्षमता का समर्थन करता है।

```java
public interface ISVGAnimatedPathData
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getAnimatedPathSegList](../../com.aspose.html.dom.svg.paths/isvganimatedpathdata/animatedpathseglist/) SVG की सिंटैक्स के साथ एक‑से‑एक मेल खाने वाले रूप में ‘d’ विशेषता की वर्तमान एनिमेटेड सामग्री तक पहुँच प्रदान करता है। यदि दी गई विशेषता या प्रॉपर्टी एनिमेट की जा रही है, तो यह विशेषता या प्रॉपर्टी का वर्तमान एनिमेटेड मान रखती है, और वस्तु स्वयं तथा उसकी सामग्री केवल‑पढ़ने योग्य होती है। यदि दी गई विशेषता या प्रॉपर्टी वर्तमान में एनिमेट नहीं हो रही है, तो यह pathSegList के समान मान रखती है। |
| [getPathSegList](../../com.aspose.html.dom.svg.paths/isvganimatedpathdata/pathseglist/) SVG की सिंटैक्स के साथ एक‑से‑एक मेल खाने वाले रूप में ‘d’ विशेषता की मूल (अर्थात स्थिर) सामग्री तक पहुँच प्रदान करता है। इस प्रकार, यदि ‘d’ विशेषता में "absolute moveto (M)" और "absolute arcto (A)" कमांड हैं, तो pathSegList में दो प्रविष्टियाँ होंगी: एक SVG_PATHSEG_MOVETO_ABS और एक SVG_PATHSEG_ARC_ABS। |

### संबंधित देखें

* package [com.aspose.html.dom.svg.paths](../../com.aspose.html.dom.svg.paths/)
* package [Aspose.HTML](../../)
