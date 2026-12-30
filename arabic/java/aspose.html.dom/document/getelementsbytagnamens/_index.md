---
title: "Document.GetElementsByTagNameNS"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة Document. تُرجع قائمة بالعناصر التي لها اسم العلامة المحدد والتي تنتمي إلى الحزمة المحددة. يتم البحث في المستند بالكامل بما في ذلك العقدة الجذرية"
type: docs

url: /ar/java/com.aspose.html.dom/document/getelementsbytagnamens/
---
## Document.GetElementsByTagNameNS method

يعيد قائمة بالعناصر التي تحمل اسم الوسم المحدد وتخص الحزمة المحددة. يتم البحث في المستند بالكامل، بما في ذلك العقدة الجذرية.

```java
public HTMLCollection GetElementsByTagNameNS(String packageURI, String localName)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| packageURI | سلسلة | معرف URI الخاص بالحزمة للعناصر التي يجب البحث عنها. |
| localName | سلسلة | إما اسم العنصر المحلي الذي يجب البحث عنه أو القيمة الخاصة *, التي تطابق جميع العناصر. |

### قيمة الإرجاع

قائمة [`NodeList`](../../../com.aspose.html.collections/nodelist/) حية (لكن راجع الملاحظة أدناه) للعناصر التي تم العثور عليها بالترتيب الذي تظهر به في الشجرة.

## ملاحظات

راجع المواصفة الرسمية [spec](https://dom.spec.whatwg.org/#dom-document-getelementsbytagnamens).

يمكن العثور على محتوى تطوير الويب العملي في [w3schools](https://www.w3schools.com/xml/met_document_getelementsbytagnamens.asp).

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation).

## أمثلة

```java
var elements = document.GetElementsByTagNameNS(@package, name);
```

```java
# HTML content. File extension - xhtml
<!DOCTYPE html>
<html lang="en"
	xmlns="http://www.w3.org/1999/xhtml"
	xmlns:xml="http://www.w3.org/XML/1998/package">
...
<xml:uniquetag>
  xml package uniquetag content goes here...
</xml:uniquetag>
...
</html>

# C# code
import System;
import Aspose.Html;
import com.aspose.html.collections;
import com.aspose.html.dom;
...
import (var document = new HTMLDocument(inputHtmlPath))
{
    HTMLCollection htmlCollection = document.GetElementsByTagNameNS("http://www.w3.org/XML/1998/package","uniquetag");
    Console.WriteLine($"Found: {htmlCollection.Length}" );
    foreach (Element element in htmlCollection)
    {
      Console.WriteLine(element.InnerHTML);
    }  
    // كود المستخدم يوضع هنا
}





# Console output

Found: 1

xml package uniquetag content goes here...




```

*inputHtmlPath - user input xhtml file path

```java
# HTML content. File extension - xhtml
<!DOCTYPE html>
<html lang="en"
   xmlns="http://www.w3.org/1999/xhtml"
   xmlns:custom="http://www.company.com"
   xmlns:xml="http://www.w3.org/XML/1998/package">
...
<xml:CATALOG>
	<xml:CD>
    <xml:TITLE>Empire Burlesque</xml:TITLE>
    <xml:ARTIST>Bob Dylan</xml:ARTIST>
    <xml:COUNTRY>USA</xml:COUNTRY>
    <xml:COMPANY>Columbia</xml:COMPANY>
    <xml:PRICE>10.90</xml:PRICE>
    <xml:YEAR>1985</xml:YEAR>
  </xml:CD>
...

# C# code
import System;
import Aspose.Html;
import com.aspose.html.collections;
import com.aspose.html.dom;
...
import (var document = new HTMLDocument(inputHtmlPath))
{
	HTMLCollection htmlCollection = 
          document.GetElementsByTagNameNS("http://www.w3.org/XML/1998/package", "ARTIST");
	Console.WriteLine($"Found: {htmlCollection.Length}" );
	foreach (Element element in htmlCollection)
	{
		Console.WriteLine(element.InnerHTML);
	}
         
	// كود المستخدم يوضع هنا
}
```

# Console output

تم العثور على: 3

Bob Dylan

Bonnie Tyler

Dolly Parton

*inputHtmlPath - user input xhtml file path

### انظر أيضًا

* class [HTMLCollection](../../../com.aspose.html.collections/htmlcollection/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
