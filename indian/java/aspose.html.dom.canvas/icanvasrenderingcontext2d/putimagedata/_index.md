---
title: "ICanvasRenderingContext2D.PutImageData"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "ICanvasRenderingContext2D method. दिए गए ImageData ऑब्जेक्ट से डेटा को बिटमैप पर पेंट करता है। यदि एक डर्टी रेक्टेंगल प्रदान किया गया है तो केवल उस रेक्टेंगल के पिक्सेल पेंट होते हैं। यह मेथड कैनवास ट्रांसफ़ॉर्मेशन मैट्रिक्स से प्रभावित नहीं होता।"
type: docs

url: /hi/java/com.aspose.html.dom.canvas/icanvasrenderingcontext2d/putimagedata/
---
## PutImageData(IImageData, double, double) {#putimagedata}

दिए गए ImageData ऑब्जेक्ट से डेटा को बिटमैप पर पेंट करता है। यदि एक डर्टी आयत प्रदान की गई है, तो केवल उस आयत के पिक्सेल पेंट किए जाते हैं। यह मेथड कैनवास ट्रांसफ़ॉर्मेशन मैट्रिक्स से प्रभावित नहीं होता।

```java
public void PutImageData(IImageData imagedata, double dx, double dy)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| imagedata | IImageData | पिक्सेल मानों की ऐरे को समाहित करने वाला एक ImageData ऑब्जेक्ट। |
| dx | डबल | गंतव्य कैनवास में इमेज डेटा रखने के लिए क्षैतिज स्थिति (x-निर्देशांक)। |
| dy | डबल | गंतव्य कैनवास में इमेज डेटा रखने के लिए लंबवत स्थिति (y-निर्देशांक)। |

### संबंधित देखें

* interface [IImageData](../../iimagedata/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## PutImageData(IImageData, double, double, double, double, double, double) {#putimagedata_1}

दिए गए ImageData ऑब्जेक्ट से डेटा को बिटमैप पर पेंट करता है। यदि एक डर्टी आयत प्रदान की गई है, तो केवल उस आयत के पिक्सेल पेंट किए जाते हैं। यह मेथड कैनवास ट्रांसफ़ॉर्मेशन मैट्रिक्स से प्रभावित नहीं होता।

```java
public void PutImageData(IImageData imagedata, double dx, double dy, double dirtyX, double dirtyY, 
    double dirtyWidth, double dirtyHeight)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| imagedata | IImageData | पिक्सेल मानों की ऐरे को समाहित करने वाला एक ImageData ऑब्जेक्ट। |
| dx | डबल | गंतव्य कैनवास में इमेज डेटा रखने के लिए क्षैतिज स्थिति (x-निर्देशांक)। |
| dy | डबल | गंतव्य कैनवास में इमेज डेटा रखने के लिए लंबवत स्थिति (y-निर्देशांक)। |
| dirtyX | डबल | क्षैतिज स्थिति (x-निर्देशांक)। आपके इमेज डेटा के शीर्ष बाएँ कोने का x निर्देशांक। डिफ़ॉल्ट 0 है। |
| dirtyY | डबल | लंबवत स्थिति (y-निर्देशांक)। आपके इमेज डेटा के शीर्ष बाएँ कोने का y निर्देशांक। डिफ़ॉल्ट 0 है। |
| dirtyWidth | डबल | पेंट किए जाने वाले आयत की चौड़ाई। डिफ़ॉल्ट इमेज डेटा की चौड़ाई है। |
| dirtyHeight | डबल | पेंट किए जाने वाले आयत की ऊँचाई। डिफ़ॉल्ट इमेज डेटा की ऊँचाई है। |

### संबंधित देखें

* interface [IImageData](../../iimagedata/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
