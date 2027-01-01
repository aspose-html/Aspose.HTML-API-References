---
title: "ICSSStyleSheet.InsertRule"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "ICSSStyleSheet मेथड। CSSStyleSheet.insertRule मेथड वर्तमान स्टाइल शीट में कुछ प्रतिबंधों के साथ एक नया CSS नियम सम्मिलित करता है।"
type: docs

url: /hi/java/com.aspose.html.dom.css/icssstylesheet/insertrule/
---
## ICSSStyleSheet.InsertRule method

CSSStyleSheet.insertRule() मेथड वर्तमान स्टाइलशीट में एक नया CSS नियम सम्मिलित करता है, कुछ प्रतिबंधों के साथ।

ध्यान दें: यद्यपि insertRule() केवल [`CSSStyleSheet`](../) की एक मेथड है, यह वास्तव में नियम को CSSStyleSheet.cssRules — उसके आंतरिक [`CSSRuleList`](../../icssrulelist/) में सम्मिलित करता है।

```java
public long InsertRule(String rule, int index)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| नियम | String | एक स्ट्रिंग जिसमें सम्मिलित किया जाने वाला नियम होता है। सम्मिलित नियम की सामग्री उसके प्रकार पर निर्भर करती है: |
| index | Int32 | एक सकारात्मक पूर्णांक जो stylesheet.cssRules.length से कम या बराबर हो, जो CSSStyleSheet.cssRules में नवीनतम सम्मिलित नियम की स्थिति दर्शाता है। डिफ़ॉल्ट 0 है। |

### रिटर्न वैल्यू

स्टाइलशीट की नियम-सूची में नवीनतम सम्मिलित नियम का सूचकांक।

## टिप्पणियाँ

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

संदर्भ

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-cssstylesheet-insertrule](https://drafts.csswg.org/cssom/#dom-cssstylesheet-insertrule) – The CSSOM definition.

### संबंधित देखें

* interface [ICSSStyleSheet](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
