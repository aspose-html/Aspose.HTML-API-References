---
title: "TypeInfo क्लास"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.dom.TypeInfo क्लास। TypeInfo वह प्रकार दर्शाता है जो दस्तावेज़ से जुड़े स्कीमा में निर्दिष्ट Element या Attr नोड्स से संदर्भित होता है।"
type: docs

url: /hi/java/com.aspose.html.dom/typeinfo/
---
## TypeInfo class

TypeInfo वह प्रकार दर्शाता है जो Element या Attr नोड्स से संदर्भित होता है, जो दस्तावेज़ से जुड़े स्कीमा में निर्दिष्ट होता है।

```java
public class TypeInfo : DOMObject
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getTypeName](../../com.aspose.html.dom/typeinfo/typename/) संबंधित एलिमेंट या एट्रिब्यूट के लिए घोषित प्रकार का नाम, या यदि अज्ञात हो तो null। |
| [getTypeNamespace](../../com.aspose.html.dom/typeinfo/typepackage/) प्रकार पैकेज प्राप्त करता है। वह पैकेज जिसमें संबंधित एलिमेंट या एट्रिब्यूट के लिए घोषित प्रकार होता है, या यदि एलिमेंट की घोषणा नहीं है या पैकेज जानकारी उपलब्ध नहीं है तो null। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | यह मेथड ECMAScript ऑब्जेक्ट को प्राप्त करने के लिए उपयोग किया जाता है। |
| [isDerivedFrom](../../com.aspose.html.dom/typeinfo/isderivedfrom/)(String, String, ulong) | यह मेथड यह बताता है कि क्या रेफ़रेंस टाइप डिफ़िनिशन (अर्थात वह TypeInfo जिस पर मेथड कॉल किया जा रहा है) और अन्य टाइप डिफ़िनिशन (अर्थात पैरामीटर के रूप में पास किया गया) के बीच डेरिवेशन मौजूद है। |

## फ़ील्ड्स

| नाम | विवरण |
| --- | --- |
| const [DERIVATION_EXTENSION](../../com.aspose.html.dom/typeinfo/derivation_extension/) | यदि दस्तावेज़ का स्कीमा एक XML Schema है [XML Schema Part 1], तो यह कॉन्स्टेंट एक्सटेंशन द्वारा डेरिवेशन को दर्शाता है। |
| const [DERIVATION_LIST](../../com.aspose.html.dom/typeinfo/derivation_list/) | यदि दस्तावेज़ का स्कीमा एक XML Schema है [XML Schema Part 1], तो यह कॉन्स्टेंट सूची को दर्शाता है। |
| const [DERIVATION_RESTRICTION](../../com.aspose.html.dom/typeinfo/derivation_restriction/) | यदि दस्तावेज़ का स्कीमा एक XML Schema है [XML Schema Part 1], तो यह कॉन्स्टेंट जटिल प्रकारों के शामिल होने पर प्रतिबंध द्वारा डेरिवेशन, या सरल प्रकारों के शामिल होने पर प्रतिबंध को दर्शाता है। |
| const [DERIVATION_UNION](../../com.aspose.html.dom/typeinfo/derivation_union/) | यदि दस्तावेज़ का स्कीमा एक XML Schema है [XML Schema Part 1], तो यह कॉन्स्टेंट सरल प्रकारों के शामिल होने पर यूनियन को दर्शाता है। |

### संबंधित देखें

* class [DOMObject](../domobject/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
