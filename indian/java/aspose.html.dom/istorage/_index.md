---
title: "IStorage इंटरफ़ेस"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.IStorage इंटरफ़ेस। Web Storage API का यह इंटरफ़ेस किसी विशेष डोमेन के सत्र या स्थानीय स्टोरेज तक पहुँच प्रदान करता है। Web Storage विनिर्देश देखें https//html.spec.whatwg.org/multipage/webstorage.htmlwebstorage"
type: docs

url: /hi/java/com.aspose.html.dom/istorage/
---
## IStorage interface

Web Storage API का यह इंटरफ़ेस किसी विशेष डोमेन के सत्र या स्थानीय स्टोरेज तक पहुँच प्रदान करता है। Web Storage विनिर्देशन देखें: [https://html.spec.whatwg.org/multipage/webstorage.html#webstorage](https://html.spec.whatwg.org/multipage/webstorage.html#webstorage)

```java
public interface IStorage
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getLength](../../com.aspose.html.dom/istorage/length/) कुंजी/मान युग्मों की संख्या लौटाता है। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [clear](../../com.aspose.html.dom/istorage/clear/)() | यदि कोई हों तो सभी कुंजी/मान युग्म हटाता है। |
| [getItem](../../com.aspose.html.dom/istorage/getitem/)(String) | दिए गए कुंजी से जुड़ा वर्तमान मान लौटाता है, या यदि कुंजी मौजूद नहीं है तो null लौटाता है। |
| [key](../../com.aspose.html.dom/istorage/key/)(long) | n‑वें कुंजी का नाम लौटाता है, या यदि n कुंजी/मान युग्मों की संख्या से बड़ा या बराबर है तो null लौटाता है। |
| [removeItem](../../com.aspose.html.dom/istorage/removeitem/)(String) | यदि दिया गया कुंजी मौजूद है तो उस कुंजी/मान युग्म को हटाता है। |
| [setItem](../../com.aspose.html.dom/istorage/setitem/)(String, String) | कुंजी द्वारा पहचाने गए युग्म का मान सेट करता है, यदि पहले कोई कुंजी/मान युग्म नहीं था तो नया युग्म बनाता है। |

### संबंधित देखें

* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
