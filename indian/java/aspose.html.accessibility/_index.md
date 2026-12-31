---
title: "com.aspose.html.accessibility"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.accessibility पैकेज सभी वेब एक्सेसिबिलिटी संबंधित हेरफेरों के लिए है। यह अंतर्राष्ट्रीय मानकों W3C वेब एक्सेसिबिलिटी इनिशिएटिव के अनुरूप है।"
type: docs

url: /hi/java/com.aspose.html.accessibility/
---
The **com.aspose.html.accessibility** पैकेज सभी वेब एक्सेसेबिलिटी संबंधित हेरफेर के लिए है। यह अंतर्राष्ट्रीय मानकों W3C Web Accessibility Initiative के अनुरूप है।

## क्लासेस

| क्लास | विवरण |
| --- | --- |
| [AccessibilityRules](./accessibilityrules/) | वेब कंटेंट एक्सेसिबिलिटी गाइडलाइन्स (WCAG) 2 की आवश्यकताओं (सफलता मानदंड) और तकनीकों के लिए त्वरित संदर्भ। इसमें सिद्धांतों की सूची शामिल है। https://www.w3.org/WAI/WCAG21/quickref/ |
| [AccessibilityValidator](./accessibilityvalidator/) | वैलिडेटर क्लास त्वरित संदर्भ नियमों को संभालती है। इसमें एक्सेसिबिलिटी जाँचने के लिए एक Validate मेथड शामिल है। |
| [Criterion](./criterion/) | प्रत्येक सिफ़ारिश के लिए सत्यापनीय सफलता मानदंड प्रदान किए गए हैं, जिससे WCAG 2.0 को उन क्षेत्रों में लागू किया जा सकता है जहाँ अनुपालन परीक्षण आवश्यक है। https://www.w3.org/WAI/WCAG21/Understanding/understanding-techniques |
| [Guideline](./guideline/) | गाइडलाइन्स - सिद्धांतों के बाद का अगला स्तर। ये परीक्षण योग्य नहीं हैं, लेकिन रूपरेखा ढाँचे और सामान्य लक्ष्य प्रदान करती हैं जो लेखकों को सफलता मानदंड समझने और तकनीकों को बेहतर लागू करने में मदद करती हैं। गाइडलाइन्स RuleDirectory{Criterion} प्रकार के स्वीकृति मानदंडों की सूची हैं। |
| [Principle](./principle/) | एक्सेसिबिलिटी प्रिंसिपल - वे सबसे उच्च स्तर हैं जो वेब एक्सेसिबिलिटी की नींव प्रदान करते हैं, जिसमें RuleCollection{Guideline} प्रकार की गाइडलाइन्स की सूची होती है। इस ऑब्जेक्ट को असेंबली के बाहर बनाया नहीं जा सकता। https://www.w3.org/WAI/fundamentals/accessibility-principles/ |
| [Rule](./rule/) | एक सारभूत वर्ग जो नियम की विशेषताओं को परिभाषित करता है और इंटरफ़ेस IRule को लागू करता है |
| [Target](./target/) | वर्ग में उस HTML या CSS तत्व का आइटम शामिल है जहाँ त्रुटि पाई गई थी। |
| [ValidationBuilder](./validationbuilder/) | ValidationBuilder वर्ग कॉन्फ़िगरेशन चरणों की ठोस कार्यान्वयन प्रदान करता है। यह वर्ग ValidationSettings के लिए विधियों और सेटिंग्स को परिभाषित करता है। |
| [WebAccessibility](./webaccessibility/) | ऑब्जेक्ट वेब कंटेंट एक्सेसेबिलिटी गाइडलाइन्स (WCAG) 2 की आवश्यकताओं (सफलता मानदंड) और तकनीकों के अनुरूप है। https://www.w3.org/WAI/WCAG21/quickref/ |
## इंटरफ़ेसेस

| इंटरफ़ेस | विवरण |
| --- | --- |
| [IError](./ierror/) | इंटरफ़ेस मान्यकरण की त्रुटि का वर्णन करता है |
| [IRule](./irule/) | इंटरफ़ेस नियमों की मुख्य विशेषताओं का वर्णन करता है। |
| [ITechniqueResult](./itechniqueresult/) | तकनीक मान्यकरण के परिणाम का वर्णन करता है। |
## एन्यूमरेशन

| एन्यूमरेशन | विवरण |
| --- | --- |
| [TargetTypes](./targettypes/) | त्रुटि वाले HTML दस्तावेज़ से प्राप्त होने वाले ऑब्जेक्ट के प्रकारों का एनम। |
