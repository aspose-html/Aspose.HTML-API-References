---
title: "Element.GetElementsByTagName"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "Element मेथड। Returns HTMLCollection ऑब्जेक्ट जिसमें सभी तत्व दिए गए टैग नाम के साथ दस्तावेज़ क्रम में होते हैं।"
type: docs

url: /hi/java/com.aspose.html.dom/element/getelementsbytagname/
---
## Element.GetElementsByTagName method

Returns [`HTMLCollection`](../../../com.aspose.html.collections/htmlcollection/) ऑब्जेक्ट जिसमें सभी [`elements`](../) दिए गए टैग नाम के साथ, दस्तावेज़ क्रम में होते हैं।

```java
public HTMLCollection GetElementsByTagName(String name)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| name | String | टैग नाम। टैग नाम का स्ट्रिंग प्रतिनिधित्व। |

### रिटर्न वैल्यू

एक [`HTMLCollection`](../../../com.aspose.html.collections/htmlcollection/) ऑब्जेक्ट एक array‑like सूची है [`elements`](../) की।

## टिप्पणियाँ

आधिकारिक [spec](https://dom.spec.whatwg.org/#dom-element-getelementsbytagname) को देखें।

आप भी [documentation](https://docs.aspose.com/html/net/) में रुचि ले सकते हैं।

आप पूर्ण उदाहरण और डेटा फ़ाइलें [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation) से डाउनलोड कर सकते हैं।

## उदाहरण

```java
# Html input content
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

	HTMLCollection htmlCollection = document.GetElementsByTagName("p");
	Console.WriteLine($"Found: {htmlCollection.Length}" );
	foreach (Element element in htmlCollection)
	{
		Console.WriteLine(element.InnerHTML);
	}
         
	// उपयोगकर्ता कोड यहाँ जाता है
}
```

*inputHtmlPath - user input html file.

# Console output

पाया गया: 3

पैराग्राफ styled pStyle class सामग्री...

दूसरे पैराग्राफ की सामग्री...

तीसरे पैराग्राफ की सामग्री...

### संबंधित देखें

* class [HTMLCollection](../../../com.aspose.html.collections/htmlcollection/)
* class [Element](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
