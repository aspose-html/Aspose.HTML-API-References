---
title: "CustomEvent.InitCustomEvent"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "CustomEvent मेथड। /// InitEvent मेथड का उपयोग IDocumentEvent इंटरफ़ेस के माध्यम से निर्मित Event के मान को प्रारंभ करने के लिए किया जाता है"
type: docs

url: /hi/java/com.aspose.html.dom.events/customevent/initcustomevent/
---
## CustomEvent.InitCustomEvent method

/// [`InitEvent`](../../event/initevent/) मेथड का उपयोग [`IDocumentEvent`](../../idocumentevent/) इंटरफ़ेस के माध्यम से निर्मित [`Event`](../../event/) के मान को प्रारंभ करने के लिए किया जाता है।

```java
public void InitCustomEvent(String type, bool bubbles, bool cancelable, object detail)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| type | String | इवेंट प्रकार। |
| bubbles | Boolean | यदि `true` पर सेट किया गया है तो [bubbles]। |
| cancelable | Boolean | यदि `true` पर सेट किया गया है तो [cancelable]। |
| detail | Object | कस्टम डेटा। |

## टिप्पणियाँ

यह मेथड केवल तब ही कॉल किया जा सकता है जब तक Event को [`DispatchEvent`](../../ieventtarget/dispatchevent/) मेथड के माध्यम से डिस्पैच नहीं किया गया हो, हालांकि आवश्यक होने पर इस चरण के दौरान इसे कई बार कॉल किया जा सकता है। यदि कई बार कॉल किया जाता है तो अंतिम कॉल को प्राथमिकता दी जाती है। यदि Event इंटरफ़ेस के सबक्लास से कॉल किया जाता है तो केवल initEvent मेथड में निर्दिष्ट मानों को संशोधित किया जाता है, अन्य सभी एट्रिब्यूट अपरिवर्तित रहते हैं।

### संबंधित देखें

* class [CustomEvent](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
