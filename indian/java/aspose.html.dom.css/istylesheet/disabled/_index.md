---
title: "IStyleSheet.Disabled"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "IStyleSheet प्रॉपर्टी। StyleSheet इंटरफ़ेस की disabled प्रॉपर्टी निर्धारित करती है कि क्या स्टाइल शीट को दस्तावेज़ पर लागू होने से रोका गया है।"
type: docs

url: /hi/java/com.aspose.html.dom.css/istylesheet/disabled/
---
## IStyleSheet.Disabled property

यह [`StyleSheet`](../) इंटरफ़ेस की disabled प्रॉपर्टी निर्धारित करती है कि क्या स्टाइल शीट को दस्तावेज़ पर लागू होने से रोका गया है।

एक स्टाइल शीट को इस प्रॉपर्टी को मैन्युअल रूप से true सेट करके या यदि यह एक निष्क्रिय वैकल्पिक स्टाइल शीट है, तो disabled किया जा सकता है। ध्यान दें कि disabled == false होने से यह गारंटी नहीं मिलती कि स्टाइल शीट लागू होगी (उदाहरण के लिए, इसे दस्तावेज़ से हटाया जा सकता है)।

इस एट्रिब्यूट को बदलने से दस्तावेज़ के लिए नई स्टाइल रिज़ॉल्यूशन हो सकती है। एक स्टाइल शीट तभी लागू होती है जब उपयुक्त मीडिया परिभाषा मौजूद हो और disabled एट्रिब्यूट false हो। इसलिए, यदि मीडिया वर्तमान यूज़र एजेंट पर लागू नहीं होता, तो disabled एट्रिब्यूट को अनदेखा किया जाता है।

```java
public bool Disabled { get; set; }
```

### रिटर्न वैल्यू

disabled एट्रिब्यूट को प्राप्त करने पर, यदि disabled फ़्लैग सेट है तो true लौटाना चाहिए, अन्यथा false। सेट करने पर, यदि नया मान true है तो disabled एट्रिब्यूट को disabled फ़्लैग सेट करना चाहिए, अन्यथा फ़्लैग को अनसेट करना चाहिए।

### Property Value

disabled एट्रिब्यूट को प्राप्त करने पर, यदि disabled फ़्लैग सेट है तो true लौटाना चाहिए, अन्यथा false। सेट करने पर, यदि नया मान true है तो disabled एट्रिब्यूट को disabled फ़्लैग सेट करना चाहिए, अन्यथा फ़्लैग को अनसेट करना चाहिए।

## टिप्पणियाँ

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

संदर्भ

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-stylesheet-disabled](https://drafts.csswg.org/cssom/#dom-stylesheet-disabled) – The CSSOM definition.

### संबंधित देखें

* interface [IStyleSheet](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
