---
title: "ResourceHandler.HandleResourceReference"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "ResourceHandler मेथड। यह मेथड संसाधन रेफ़रेंस को संभालने के लिए जिम्मेदार है। इस मेथड में आप यह निर्धारित कर सकते हैं कि संभाले जा रहे संसाधन का रेफ़रेंस कैसा दिखेगा।"
type: docs

url: /hi/java/com.aspose.html.saving.resourcehandlers/resourcehandler/handleresourcereference/
---
## ResourceHandler.HandleResourceReference method

यह मेथड संसाधन संदर्भ को संभालने के लिए जिम्मेदार है। इस मेथड में आप निर्धारित कर सकते हैं कि संभाले जा रहे संसाधन का संदर्भ कैसे दिखेगा।

```java
public String HandleResourceReference(Resource resource, ResourceHandlingContext context)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| resource | Resource | वह [`Resource`](../../../com.aspose.html.saving/resource/) जिसे संभाला जाएगा। |
| context | ResourceHandlingContext | संसाधन हैंडलिंग कॉन्टेक्स्ट। |

### रिटर्न वैल्यू

एक स्ट्रिंग जो पैरेंट रिसोर्स में लिखी जाएगी और वर्तमान में संभाले जा रहे संसाधन का रेफ़रेंस दर्शाती है।

### अपवाद

| अपवाद | शर्त |
| --- | --- |
| InvalidOperationException | यदि [`OutputUrl`](../../../com.aspose.html.saving/resource/outputurl/) `null` है और [`Status`](../../../com.aspose.html.saving/resource/status/) Saved है तो यह उत्पन्न होता है। [`OutputUrl`](../../../com.aspose.html.saving/resource/outputurl/) सहेजे गए रिसोर्स के लिए निर्दिष्ट किया जाना चाहिए क्योंकि अन्यथा इस रिसोर्स को संदर्भित करने वाले रिसोर्सेज़ में सही रेफ़रेंस निर्दिष्ट करना असंभव है। |

### संबंधित देखें

* class [Resource](../../../com.aspose.html.saving/resource/)
* class [ResourceHandlingContext](../../../com.aspose.html.saving/resourcehandlingcontext/)
* class [ResourceHandler](../)
* package [com.aspose.html.saving.ResourceHandlers](../../../com.aspose.html.saving.resourcehandlers/)
* package [Aspose.HTML](../../../)
