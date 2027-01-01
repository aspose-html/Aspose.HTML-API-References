---
title: "FormEditor क्लास"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.forms.FormEditor class. यह क्लास HTMLFormElement के ऊपर एडिटर का प्रतिनिधित्व करती है जो .net डेवलपर्स के लिए HTML फ़ॉर्म को संपादित करने का आसान तरीका प्रदान करती है।"
type: docs

url: /hi/java/com.aspose.html.forms/formeditor/
---
## FormEditor class

यह क्लास [`HTMLFormElement`](../../com.aspose.html/htmlformelement/) के ऊपर एडिटर का प्रतिनिधित्व करती है जो .net डेवलपर्स के लिए HTML फ़ॉर्म को संपादित करने का आसान तरीका प्रदान करती है।

```java
public class FormEditor : IDisposable, IEnumerable<FormElement>
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
[getAction]
[setAction] Server-side form handler. See the action attribute definition in HTML 4.01. |
| [getCount](../../com.aspose.html.forms/formeditor/count/) फ़ॉर्म में फ़ॉर्म कंट्रोल्स की संख्या। |
| [getForm](../../com.aspose.html.forms/formeditor/form/) मूल [`HTMLFormElement`](../../com.aspose.html/htmlformelement/) जो वर्तमान `FormEditor` इंस्टेंस के साथ जुड़ा हुआ है। |
| [getItem](../../com.aspose.html.forms/formeditor/item/) निर्दिष्ट इंडेक्स द्वारा तत्व लौटाता है। (2 इंडेक्सर) |
[getMethod]
[setMethod] HTTP method [[IETF RFC 2616](http://www.ietf.org/rfc/rfc2616.txt)] used to submit form. See the method attribute definition in HTML 4.01. |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| static [Create](../../com.aspose.html.forms/formeditor/create/#create_2)(HTMLFormElement) | `FormEditor` को नई बनाता है जो [`HTMLFormElement`](../../com.aspose.html/htmlformelement/) पर आधारित है। |
| static [Create](../../com.aspose.html.forms/formeditor/create/#create)(HTMLDocument, int) | इंडेक्स द्वारा चयनित [`Forms`](../../com.aspose.html/htmldocument/forms/) संग्रह से चुने गए [`HTMLFormElement`](../../com.aspose.html/htmlformelement/) के आधार पर नई `FormEditor` बनाता है। |
| static [Create](../../com.aspose.html.forms/formeditor/create/#create_1)(HTMLDocument, String) | दस्तावेज़ से आईडी द्वारा चयनित [`HTMLFormElement`](../../com.aspose.html/htmlformelement/) के आधार पर नई `FormEditor` बनाता है। |
| static [CreateNew](../../com.aspose.html.forms/formeditor/createnew/)(HTMLDocument) | नई [`HTMLFormElement`](../../com.aspose.html/htmlformelement/) बनाता है और उसे `FormEditor` के साथ जोड़ता है। [`HTMLFormElement`](../../com.aspose.html/htmlformelement/) दस्तावेज़ से अलग स्थिति में बनाई गई है; इसे दस्तावेज़ से जोड़ने के लिए, कृपया उचित स्थान चुनें और [`AppendChild`](../../com.aspose.html.dom/node/appendchild/) मेथड का उपयोग करें। |
| [Add&lt;T&gt;](../../com.aspose.html.forms/formeditor/add/)(String) | नई [`HTMLElement`](../../com.aspose.html/htmlelement/) बनाता है और उसे फ़ॉर्म के अंत में जोड़ता है। |
| [addInput](../../com.aspose.html.forms/formeditor/addinput/#addinput)(String) | नई [`InputElement`](../inputelement/) बनाता है और उसे फ़ॉर्म के अंत में जोड़ता है। |
| [addInput](../../com.aspose.html.forms/formeditor/addinput/#addinput_1)(String, InputElementType) | नई [`InputElement`](../inputelement/) बनाता है और उसे फ़ॉर्म के अंत में जोड़ता है। |
| [dispose](../../com.aspose.html.forms/formeditor/dispose/)() | अनमैनेज्ड और मैनेज्ड संसाधनों को रिलीज़ करता है। |
| [fill](../../com.aspose.html.forms/formeditor/fill/)(Dictionary&lt;String, String&gt;) |  |
| [GetElement&lt;T&gt;](../../com.aspose.html.forms/formeditor/getelement/#getelement)(int) | निर्दिष्ट इंडेक्स द्वारा तत्व लौटाता है। |
| [GetElement&lt;T&gt;](../../com.aspose.html.forms/formeditor/getelement/#getelement_1)(String) | निर्दिष्ट नाम द्वारा तत्व लौटाता है। |
| [getEnumerator](../../com.aspose.html.forms/formeditor/getenumerator/)() | एन्यूमरेटर प्राप्त करता है। |

### संबंधित देखें

* class [FormElement](../formelement/)
* package [com.aspose.html.forms](../../com.aspose.html.forms/)
* package [Aspose.HTML](../../)
