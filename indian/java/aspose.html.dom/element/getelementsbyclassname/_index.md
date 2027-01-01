---
title: "Element.GetElementsByClassName"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "Element मेथड। सभी उन तत्वों को शामिल करने वाला HTMLCollection ऑब्जेक्ट लौटाता है जो तत्व के भीतर हैं और तर्क में निर्दिष्ट सभी क्लासेज़ रखते हैं।"
type: docs

url: /hi/java/com.aspose.html.dom/element/getelementsbyclassname/
---
## Element.GetElementsByClassName method

[`HTMLCollection`](../../../com.aspose.html.collections/htmlcollection/) ऑब्जेक्ट लौटाता है जिसमें सभी तत्व शामिल हैं जो [`element`](../) के भीतर हैं और तर्क में निर्दिष्ट सभी क्लासेज़ रखते हैं।

```java
public HTMLCollection GetElementsByClassName(String classNames)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| classNames | String | वह String String जो क्लासों (class names) का प्रतिनिधित्व करने वाले अद्वितीय स्पेस-सेपरेटेड टोकन्स का अनऑर्डर्ड सेट रखती है। |

### रिटर्न वैल्यू

एक [`HTMLCollection`](../../../com.aspose.html.collections/htmlcollection/) ऑब्जेक्ट एक array‑like सूची है [`elements`](../) की।

## टिप्पणियाँ

आधिकारिक [spec](https://dom.spec.whatwg.org/#dom-element-getelementsbyclassname) देखें।

आप भी [documentation](https://docs.aspose.com/html/net/) में रुचि ले सकते हैं।

आप पूर्ण उदाहरण और डेटा फ़ाइलें [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation) से डाउनलोड कर सकते हैं।

## उदाहरण

```java
# HTML source content
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Title</title>
</head>
<body>
<div id="divElementContainerId">
	<p class="pStyle">The paragraph styled pStyle class content...</p>
	<p>The second paragraph content...</p>
	<p>The third paragraph content...</p>
	<div class="pStyle">The div element styled pStyle class...</div>
</div>
</body>
</html>

# C# code
import System;
import Aspose.Html;
import com.aspose.html.collections;
import com.aspose.html.dom;
...
import (var document = new HTMLDocument(inputHtmlPath))
{
	// उपयोगकर्ता कोड यहाँ जाता है

	Element container = document.GetElementById("divElementContainerId");
	HTMLCollection htmlCollection = container.GetElementsByClassName("pStyle");

	Console.WriteLine($"Found: {htmlCollection.Length}");
	foreach (Element element in htmlCollection)
	{
		Console.WriteLine(element.InnerHTML);
	}

	// उपयोगकर्ता कोड यहाँ जाता है
}
```

*inputHtmlPath - user input html file path.

# Console output

मिला: 2

पैराग्राफ styled pStyle class सामग्री...

pStyle क्लास से स्टाइल किया गया div तत्व...

### संबंधित देखें

* class [HTMLCollection](../../../com.aspose.html.collections/htmlcollection/)
* class [Element](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
