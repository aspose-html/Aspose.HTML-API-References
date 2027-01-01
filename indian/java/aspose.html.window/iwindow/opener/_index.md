---
title: "IWindow.Opener"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "IWindow प्रॉपर्टी। Window ऑब्जेक्ट पर opener IDL एट्रिब्यूट को, प्राप्त करने पर, उस ब्राउज़िंग कॉन्टेक्स्ट का WindowProxy ऑब्जेक्ट लौटाना चाहिए जिससे वर्तमान ब्राउज़िंग कॉन्टेक्स्ट बनाया गया था (उसका opener ब्राउज़िंग कॉन्टेक्स्ट), यदि वह मौजूद है, अभी भी उपलब्ध है, और वर्तमान ब्राउज़िंग कॉन्टेक्स्ट ने अपना opener नहीं छोड़ा है; अन्यथा इसे null लौटाना चाहिए। सेट करने पर, यदि नया मान null है तो वर्तमान ब्राउज़िंग कॉन्टेक्स्ट को अपना opener छोड़ना चाहिए; यदि नया मान कुछ और है तो यूज़र एजेंट को Window ऑब्जेक्ट की DefineOwnProperty आंतरिक मेथड को कॉल करना चाहिए, जिसमें प्रॉपर्टी नाम opener को प्रॉपर्टी कुंजी के रूप में पास किया जाए और Property Descriptor को Value = नया मान, Writable = true, Enumerable = true, Configurable = true के रूप में सेट किया जाए।"
type: docs

url: /hi/java/com.aspose.html.window/iwindow/opener/
---
## IWindow.Opener property

The opener IDL attribute on the Window object, on getting, must return the WindowProxy object of the browsing context from which the current browsing context was created (its opener browsing context), if there is one, if it is still available, and if the current browsing context has not disowned its opener; otherwise, it must return null. On setting, if the new value is null then the current browsing context must disown its opener; if the new value is anything else then the user agent must call the [[DefineOwnProperty]] internal method of the Window object, passing the property name "opener" as the property key, and the Property Descriptor { [[Value]]: value, [[Writable]]: true, [[Enumerable]]: true, [[Configurable]]: true } as the property descriptor, where value is the new value.

```java
public IWindow Opener { get; }
```

### Property Value

opener।

### संबंधित देखें

* interface [IWindow](../)
* package [com.aspose.html.window](../../../com.aspose.html.window/)
* package [Aspose.HTML](../../../)
