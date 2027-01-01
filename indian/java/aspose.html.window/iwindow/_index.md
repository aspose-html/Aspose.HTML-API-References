---
title: "IWindow इंटरफ़ेस"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.window.IWindow इंटरफ़ेस। विंडो ऑब्जेक्ट एक DOM दस्तावेज़ वाली विंडो का प्रतिनिधित्व करता है।"
type: docs

url: /hi/java/com.aspose.html.window/iwindow/
---
## IWindow interface

विंडो ऑब्जेक्ट एक DOM दस्तावेज़ को सम्मिलित करने वाले विंडो का प्रतिनिधित्व करता है।

```java
public interface IWindow : IDisposable, IDocumentView, IEventTarget, IGlobalEventHandlers, 
    IWindowEventHandlers, IWindowTimers
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getDocument](../../com.aspose.html.window/iwindow/document/) दस्तावेज़ एट्रिब्यूट को Window ऑब्जेक्ट की नवीनतम Document ऑब्जेक्ट लौटाना चाहिए। |
| [getFrameElement](../../com.aspose.html.window/iwindow/frameelement/) एक Document का frameElement ऑब्जेक्ट। |
| [getLocalStorage](../../com.aspose.html.window/iwindow/localstorage/) एक Storage ऑब्जेक्ट लौटाता है जो आपको यूज़र एजेंट में कुंजी/मान जोड़े सहेजने की अनुमति देता है। |
| [getLocation](../../com.aspose.html.window/iwindow/location/) Window इंटरफ़ेस का location एट्रिब्यूट उस Window ऑब्जेक्ट के Document के लिए Location ऑब्जेक्ट लौटाना चाहिए। |
[getName]
[setName] The name attribute of the Window object must, on getting, return the current name of the browsing context, and, on setting, set the name of the browsing context to the new value. |
| [getOpener](../../com.aspose.html.window/iwindow/opener/) Window ऑब्जेक्ट पर opener IDL एट्रिब्यूट, प्राप्त करने पर, यदि मौजूद हो, अभी भी उपलब्ध हो, और वर्तमान ब्राउज़िंग कॉन्टेक्स्ट ने अपने opener को त्यागा नहीं है, तो उस ब्राउज़िंग कॉन्टेक्स्ट (जिसके opener ब्राउज़िंग कॉन्टेक्स्ट) का WindowProxy ऑब्जेक्ट लौटाना चाहिए; अन्यथा null लौटाना चाहिए। सेट करने पर, यदि नया मान null है तो वर्तमान ब्राउज़िंग कॉन्टेक्स्ट को अपना opener त्यागना चाहिए; यदि नया मान कुछ और है तो यूज़र एजेंट को Window ऑब्जेक्ट की आंतरिक विधि [[DefineOwnProperty]] को कॉल करना चाहिए, प्रॉपर्टी नाम "opener" को प्रॉपर्टी कुंजी के रूप में पास करते हुए, और प्रॉपर्टी डिस्क्रिप्टर { [[Value]]: value, [[Writable]]: true, [[Enumerable]]: true, [[Configurable]]: true } को प्रॉपर्टी डिस्क्रिप्टर के रूप में, जहाँ value नया मान है। |
| [getParent](../../com.aspose.html.window/iwindow/parent/) ब्राउज़िंग कॉन्टेक्स्ट b में एक Document के Window ऑब्जेक्ट पर parent IDL एट्रिब्यूट को, यदि मौजूद हो (अर्थात b एक चाइल्ड ब्राउज़िंग कॉन्टेक्स्ट है), तो पैरेंट ब्राउज़िंग कॉन्टेक्स्ट का WindowProxy ऑब्जेक्ट लौटाना चाहिए, अन्यथा (अर्थात यह टॉप‑लेवल या डिटैच्ड नेस्टेड ब्राउज़िंग कॉन्टेक्स्ट है) ब्राउज़िंग कॉन्टेक्स्ट b स्वयं का WindowProxy ऑब्जेक्ट लौटाना चाहिए। |
| [getSelf](../../com.aspose.html.window/iwindow/self/) Window ऑब्जेक्ट के ब्राउज़िंग कॉन्टेक्स्ट का WindowProxy ऑब्जेक्ट लौटाता है। |
| [getTop](../../com.aspose.html.window/iwindow/top/) ब्राउज़िंग कॉन्टेक्स्ट b में एक Document के Window ऑब्जेक्ट पर top IDL एट्रिब्यूट को, यदि उसके पास टॉप‑लेवल ब्राउज़िंग कॉन्टेक्स्ट है तो उस टॉप‑लेवल ब्राउज़िंग कॉन्टेक्स्ट का WindowProxy ऑब्जेक्ट (यदि वह स्वयं टॉप‑लेवल है तो उसका अपना WindowProxy ऑब्जेक्ट) लौटाना चाहिए, अन्यथा उसका अपना WindowProxy ऑब्जेक्ट लौटाना चाहिए (जैसे कि वह डिटैच्ड नेस्टेड ब्राउज़िंग कॉन्टेक्स्ट था)। |
| [getWindow](../../com.aspose.html.window/iwindow/window/) Window ऑब्जेक्ट के ब्राउज़िंग कॉन्टेक्स्ट का WindowProxy ऑब्जेक्ट लौटाता है। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [alert](../../com.aspose.html.window/iwindow/alert/)(String) | दिए गए संदेश के साथ एक मोडल अलर्ट प्रदर्शित करता है, और उपयोगकर्ता के इसे बंद करने की प्रतीक्षा करता है। |
| [atob](../../com.aspose.html.window/iwindow/atob/)(String) | इनपुट डेटा लेता है, जो बेस64‑एन्कोडेड बाइनरी डेटा वाली यूनिकोड स्ट्रिंग के रूप में होता है, उसे डिकोड करता है, और एक स्ट्रिंग लौटाता है जिसमें U+0000 से U+00FF तक के रेंज के अक्षर होते हैं, प्रत्येक बाइनरी बाइट को 0x00 से 0xFF तक के मानों के साथ दर्शाता है, जो उस बाइनरी डेटा से मेल खाते हैं। |
| [btoa](../../com.aspose.html.window/iwindow/btoa/)(String) | इनपुट डेटा को लेता है, जो U+0000 से U+00FF की रेंज में केवल अक्षरों वाले यूनिकोड स्ट्रिंग के रूप में होता है, प्रत्येक बाइनरी बाइट को 0x00 से 0xFF मानों के साथ दर्शाता है, और इसे उसके बेस64 प्रतिनिधित्व में बदलता है, जिसे यह लौटाता है। |
| [confirm](../../com.aspose.html.window/iwindow/confirm/)(String) | दिए गए संदेश के साथ एक मोडल OK/Cancel प्रॉम्प्ट दिखाता है, उपयोगकर्ता के इसे बंद करने की प्रतीक्षा करता है, और यदि उपयोगकर्ता OK क्लिक करता है तो true और यदि Cancel क्लिक करता है तो false लौटाता है। |
| [matchMedia](../../com.aspose.html.window/iwindow/matchmedia/)(String) | एक नया MediaQueryList ऑब्जेक्ट लौटाता है जिसे फिर दस्तावेज़ के मीडिया क्वेरी स्ट्रिंग से मेल खाने का निर्धारण करने और दस्तावेज़ को मॉनिटर करके यह पता लगाने के लिए उपयोग किया जा सकता है कि वह मेल खाता है (या मेल नहीं खाता)। देखें CSSOM View Module विनिर्देशन: [https://www.w3.org/TR/cssom-view/#extensions-to-the-window-interface](https://www.w3.org/TR/cssom-view/#extensions-to-the-window-interface) |
| [prompt](../../com.aspose.html.window/iwindow/prompt/)(String, String) | दिए गए संदेश के साथ एक मोडल टेक्स्ट फ़ील्ड प्रॉम्प्ट दिखाता है, उपयोगकर्ता के इसे बंद करने की प्रतीक्षा करता है, और उपयोगकर्ता द्वारा दर्ज किया गया मान लौटाता है। यदि उपयोगकर्ता प्रॉम्प्ट को रद्द करता है, तो इसके बजाय null लौटाता है। यदि दूसरा तर्क मौजूद है, तो दिया गया मान डिफ़ॉल्ट के रूप में उपयोग किया जाता है। |

### संबंधित देखें

* interface [IDocumentView](../../com.aspose.html.dom.views/idocumentview/)
* interface [IEventTarget](../../com.aspose.html.dom.events/ieventtarget/)
* interface [IGlobalEventHandlers](../../com.aspose.html.dom/iglobaleventhandlers/)
* interface [IWindowEventHandlers](../iwindoweventhandlers/)
* interface [IWindowTimers](../iwindowtimers/)
* package [com.aspose.html.window](../../com.aspose.html.window/)
* package [Aspose.HTML](../../)
