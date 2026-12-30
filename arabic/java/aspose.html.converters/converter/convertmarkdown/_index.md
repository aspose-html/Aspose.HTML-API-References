---
title: "Converter.ConvertMarkdown"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة Converter. تحويل مصدر MD (markdown) المقدم عبر تدفق الإدخال إلى HTML. النتيجة هي HTMLDocument يمكن حفظها عبر مسار ملف الإخراج."
type: docs

url: /ar/java/com.aspose.html.converters/converter/convertmarkdown/
---
## ConvertMarkdown(Stream, String) {#convertmarkdown}

تحويل مصدر MD (markdown) المقدم عبر تدفق الإدخال إلى HTML. النتيجة هي [`HTMLDocument`](../../../com.aspose.html/htmldocument/) التي يمكن حفظها عبر مسار ملف الإخراج.

```java
public static HTMLDocument ConvertMarkdown(Stream stream, String baseUri)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات إدخال تحويل MD (Markdown). |
| baseUri | سلسلة | عنوان URI الأساسي للمستند. سيتم دمجه مع مسار الدليل الحالي لتكوين عنوان URL مطلق. |

### قيمة الإرجاع

تم إنشاء [`HTMLDocument`](../../../com.aspose.html/htmldocument/) كنتيجة للتحويل ويمكن حفظها عبر مسار ملف الإخراج.

## ملاحظات

محول ماركداون

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

خطوات التحويل

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

مصدر التحويل. اكتشف ملف MD محلي موجود أو أنشئ تدفق بيانات الإدخال كمصدر للتحويل. نتيجة التحويل. يمكنك الحصول مباشرة على [`HTMLDocument`](../../../com.aspose.html/htmldocument/) أو تحديد مسار ملف الإخراج للنتيجة اعتمادًا على توقيع الطريقة. استخدم طريقة ConvertMarkdown() من فئة Converter لحفظ MD كنتيجة HTML. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. محول MD عبر الإنترنت

قد تكون مهتمًا أيضًا بأداة تحويل مجانية عبر الإنترنت [MD to HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) التي تحول MD إلى HTML بجودة عالية، وسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج خلال بضع ثوانٍ! يمكنك أيضًا الاطلاع على أدوات تحويل MD الأخرى عبر الإنترنت: [MD to PDF](https://products.aspose.app/html/en/conversion/md-to-pdf)، [MD to DOCX](https://products.aspose.app/html/en/conversion/md-to-docx)، [MD to XPS](https://products.aspose.app/html/en/conversion/md-to-xps) وإيجاد [MD to image converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // مسار ملف مصدر النموذج
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.html");
       
      // فتح ملف المصدر كتيار
      using (var sourceStream = File.OpenRead(sourcePath))
      {
        // بدء عملية التحويل
        var document = Converter.ConvertMarkdown(sourceStream, String.Empty);
         
        // حفظ نتيجة التحويل
        document.Save(resultPath);
      }





*InputFolder - user source folder path.



```

*OutputFolder - user output file path.

### انظر أيضًا

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(Stream, String, Configuration) {#convertmarkdown_1}

تحويل مصدر MD (markdown) المقدم عبر تدفق الإدخال إلى HTML. النتيجة هي [`HTMLDocument`](../../../com.aspose.html/htmldocument/) التي يمكن حفظها عبر مسار ملف الإخراج.

```java
public static HTMLDocument ConvertMarkdown(Stream stream, String baseUri, 
    Configuration configuration)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات إدخال تحويل MD (Markdown). |
| baseUri | سلسلة | عنوان URI الأساسي للمستند. سيتم دمجه مع مسار الدليل الحالي لتكوين عنوان URL مطلق. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |

### قيمة الإرجاع

تم إنشاء [`HTMLDocument`](../../../com.aspose.html/htmldocument/) كنتيجة للتحويل ويمكن حفظها عبر مسار ملف الإخراج.

## ملاحظات

محول ماركداون

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

خطوات التحويل

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

مصدر التحويل. اكتشف ملف MD محلي موجود أو أنشئ تدفق بيانات الإدخال كمصدر للتحويل. نتيجة التحويل. يمكنك الحصول مباشرة على [`HTMLDocument`](../../../com.aspose.html/htmldocument/) أو تحديد مسار ملف الإخراج للنتيجة اعتمادًا على توقيع الطريقة. استخدم طريقة ConvertMarkdown() من فئة Converter لحفظ MD كنتيجة HTML. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. محول MD عبر الإنترنت

قد تكون مهتمًا أيضًا بأداة تحويل مجانية عبر الإنترنت [MD to HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) التي تحول MD إلى HTML بجودة عالية، وسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج خلال بضع ثوانٍ! يمكنك أيضًا الاطلاع على أدوات تحويل MD الأخرى عبر الإنترنت: [MD to PDF](https://products.aspose.app/html/en/conversion/md-to-pdf)، [MD to DOCX](https://products.aspose.app/html/en/conversion/md-to-docx)، [MD to XPS](https://products.aspose.app/html/en/conversion/md-to-xps) وإيجاد [MD to image converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // مسار ملف مصدر النموذج
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // فتح ملف المصدر كتيار
      using (var sourceStream = File.OpenRead(sourcePath))
      {
        // بدء عملية التحويل باستخدام التكوين الافتراضي
        var document = Converter.ConvertMarkdown(sourceStream, String.Empty, new Configuration());

        // حفظ نتيجة التحويل
        document.Save(resultPath);
      }





*InputFolder - user source folder path.

```

*OutputFolder - user output file path.

### انظر أيضًا

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(Stream, String, String) {#convertmarkdown_5}

تحويل مصدر MD (markdown) المقدم عبر دفق الإدخال إلى html. النتيجة هي ملف html تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMarkdown(Stream stream, String baseUri, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات إدخال تحويل MD (Markdown). |
| baseUri | سلسلة | عنوان URI الأساسي للمستند. سيتم دمجه مع مسار الدليل الحالي لتكوين عنوان URL مطلق. |
| outputPath | سلسلة | المسار الكامل لملف HTML كناتج تحويل الإخراج. |

## ملاحظات

محول ماركداون

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

خطوات التحويل

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

مصدر التحويل. اكتشف ملف MD محلي موجود أو أنشئ تدفق بيانات الإدخال كمصدر للتحويل. نتيجة التحويل. يمكنك الحصول مباشرة على [`HTMLDocument`](../../../com.aspose.html/htmldocument/) أو تحديد مسار ملف الإخراج للنتيجة اعتمادًا على توقيع الطريقة. استخدم طريقة ConvertMarkdown() من فئة Converter لحفظ MD كنتيجة HTML. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. محول MD عبر الإنترنت

قد تكون مهتمًا أيضًا بأداة تحويل مجانية عبر الإنترنت [MD to HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) التي تحول MD إلى HTML بجودة عالية، وسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج خلال بضع ثوانٍ! يمكنك أيضًا الاطلاع على أدوات تحويل MD الأخرى عبر الإنترنت: [MD to PDF](https://products.aspose.app/html/en/conversion/md-to-pdf)، [MD to DOCX](https://products.aspose.app/html/en/conversion/md-to-docx)، [MD to XPS](https://products.aspose.app/html/en/conversion/md-to-xps) وإيجاد [MD to image converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // مسار ملف مصدر النموذج
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // فتح ملف المصدر كتيار
      using (var sourceStream = File.OpenRead(sourcePath))
      {
        // بدء عملية التحويل
        Converter.ConvertMarkdown(sourceStream, String.Empty, resultPath);
      }





*InputFolder - user source folder path.

```

*OutputFolder - user output file path.

### انظر أيضًا

* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(Stream, String, Configuration, String) {#convertmarkdown_4}

تحويل مصدر MD (markdown) المقدم عبر دفق الإدخال إلى html. النتيجة هي ملف html تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMarkdown(Stream stream, String baseUri, Configuration configuration, 
    String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات إدخال تحويل MD (Markdown). |
| baseUri | سلسلة | عنوان URI الأساسي للمستند. سيتم دمجه مع مسار الدليل الحالي لتكوين عنوان URL مطلق. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| outputPath | سلسلة | المسار الكامل لملف HTML كناتج تحويل الإخراج. |

## ملاحظات

محول ماركداون

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

خطوات التحويل

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

مصدر التحويل. اكتشف ملف MD محلي موجود أو أنشئ تدفق بيانات الإدخال كمصدر للتحويل. نتيجة التحويل. يمكنك الحصول مباشرة على [`HTMLDocument`](../../../com.aspose.html/htmldocument/) أو تحديد مسار ملف الإخراج للنتيجة اعتمادًا على توقيع الطريقة. استخدم طريقة ConvertMarkdown() من فئة Converter لحفظ MD كنتيجة HTML. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. محول MD عبر الإنترنت

قد تكون مهتمًا أيضًا بأداة تحويل مجانية عبر الإنترنت [MD to HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) التي تحول MD إلى HTML بجودة عالية، وسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج خلال بضع ثوانٍ! يمكنك أيضًا الاطلاع على أدوات تحويل MD الأخرى عبر الإنترنت: [MD to PDF](https://products.aspose.app/html/en/conversion/md-to-pdf)، [MD to DOCX](https://products.aspose.app/html/en/conversion/md-to-docx)، [MD to XPS](https://products.aspose.app/html/en/conversion/md-to-xps) وإيجاد [MD to image converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // مسار ملف مصدر النموذج
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // فتح ملف المصدر كتيار
      using (var sourceStream = File.OpenRead(sourcePath))
      {
        // بدء عملية التحويل باستخدام التكوين الافتراضي
        Converter.ConvertMarkdown(sourceStream, String.Empty, new Configuration(), resultPath);
      }
```

*InputFolder - user source folder path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(String) {#convertmarkdown_2}

تحويل مصدر MD (markdown) المقدم عبر مسار ملف كامل إلى HTML. النتيجة هي [`HTMLDocument`](../../../com.aspose.html/htmldocument/) التي يمكن حفظها عبر مسار ملف الإخراج.

```java
public static HTMLDocument ConvertMarkdown(String sourcePath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف كامل لمصدر MD (Markdown). |

### قيمة الإرجاع

تم إنشاء [`HTMLDocument`](../../../com.aspose.html/htmldocument/) كنتيجة للتحويل ويمكن حفظها عبر مسار ملف الإخراج.

## ملاحظات

محول ماركداون

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

خطوات التحويل

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

مصدر التحويل. اكتشف ملف MD محلي موجود أو أنشئ تدفق بيانات الإدخال كمصدر للتحويل. نتيجة التحويل. يمكنك الحصول مباشرة على [`HTMLDocument`](../../../com.aspose.html/htmldocument/) أو تحديد مسار ملف الإخراج للنتيجة اعتمادًا على توقيع الطريقة. استخدم طريقة ConvertMarkdown() من فئة Converter لحفظ MD كنتيجة HTML. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. محول MD عبر الإنترنت

قد تكون مهتمًا أيضًا بأداة تحويل مجانية عبر الإنترنت [MD to HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) التي تحول MD إلى HTML بجودة عالية، وسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج خلال بضع ثوانٍ! يمكنك أيضًا الاطلاع على أدوات تحويل MD الأخرى عبر الإنترنت: [MD to PDF](https://products.aspose.app/html/en/conversion/md-to-pdf)، [MD to DOCX](https://products.aspose.app/html/en/conversion/md-to-docx)، [MD to XPS](https://products.aspose.app/html/en/conversion/md-to-xps) وإيجاد [MD to image converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // مسار ملف مصدر النموذج
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // بدء عملية التحويل
      using (HTMLDocument document = Converter.ConvertMarkdown(sourcePath))
      {
        // حفظ نتيجة التحويل كملف محلي
        document.Save(resultPath);
      }
```

*InputFolder - user source template folder.

*OutputFolder - user output file path.

### انظر أيضًا

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(String, Configuration) {#convertmarkdown_3}

تحويل مصدر MD (markdown) المقدم عبر مسار ملف كامل إلى HTML. النتيجة هي [`HTMLDocument`](../../../com.aspose.html/htmldocument/) التي يمكن حفظها عبر مسار ملف الإخراج.

```java
public static HTMLDocument ConvertMarkdown(String sourcePath, Configuration configuration)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف كامل لمصدر MD (Markdown). |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |

### قيمة الإرجاع

تم إنشاء [`HTMLDocument`](../../../com.aspose.html/htmldocument/) كنتيجة للتحويل ويمكن حفظها عبر مسار ملف الإخراج.

## ملاحظات

محول ماركداون

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

خطوات التحويل

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

مصدر التحويل. اكتشف ملف MD محلي موجود أو أنشئ تدفق بيانات الإدخال كمصدر للتحويل. نتيجة التحويل. يمكنك الحصول مباشرة على [`HTMLDocument`](../../../com.aspose.html/htmldocument/) أو تحديد مسار ملف الإخراج للنتيجة اعتمادًا على توقيع الطريقة. استخدم طريقة ConvertMarkdown() من فئة Converter لحفظ MD كنتيجة HTML. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. محول MD عبر الإنترنت

قد تكون مهتمًا أيضًا بأداة تحويل مجانية عبر الإنترنت [MD to HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) التي تحول MD إلى HTML بجودة عالية، وسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج خلال بضع ثوانٍ! يمكنك أيضًا الاطلاع على أدوات تحويل MD الأخرى عبر الإنترنت: [MD to PDF](https://products.aspose.app/html/en/conversion/md-to-pdf)، [MD to DOCX](https://products.aspose.app/html/en/conversion/md-to-docx)، [MD to XPS](https://products.aspose.app/html/en/conversion/md-to-xps) وإيجاد [MD to image converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // مسار ملف مصدر النموذج
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      using (HTMLDocument document = Converter.ConvertMarkdown(sourcePath, new Configuration()))
      {
        // حفظ نتيجة التحويل كملف محلي
        document.Save(resultPath);
      }
```

*InputFolder - user source template folder.

*OutputFolder - user output file path.

### انظر أيضًا

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(String, String) {#convertmarkdown_7}

تحويل مصدر MD (markdown) المقدم عبر مسار الملف الكامل إلى html. النتيجة هي ملف html تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMarkdown(String sourcePath, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف Markdown المصدر. سيتم دمجه مع مسار الدليل الحالي لتكوين URL مطلق. |
| outputPath | سلسلة | المسار الكامل لملف HTML كناتج تحويل الإخراج. |

## ملاحظات

محول ماركداون

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

خطوات التحويل

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

مصدر التحويل. اكتشف ملف MD محلي موجود أو أنشئ تدفق بيانات الإدخال كمصدر للتحويل. نتيجة التحويل. يمكنك الحصول مباشرة على [`HTMLDocument`](../../../com.aspose.html/htmldocument/) أو تحديد مسار ملف الإخراج للنتيجة اعتمادًا على توقيع الطريقة. استخدم طريقة ConvertMarkdown() من فئة Converter لحفظ MD كنتيجة HTML. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. محول MD عبر الإنترنت

قد تكون مهتمًا أيضًا بأداة تحويل مجانية عبر الإنترنت [MD to HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) التي تحول MD إلى HTML بجودة عالية، وسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج خلال بضع ثوانٍ! يمكنك أيضًا الاطلاع على أدوات تحويل MD الأخرى عبر الإنترنت: [MD to PDF](https://products.aspose.app/html/en/conversion/md-to-pdf)، [MD to DOCX](https://products.aspose.app/html/en/conversion/md-to-docx)، [MD to XPS](https://products.aspose.app/html/en/conversion/md-to-xps) وإيجاد [MD to image converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // مسار ملف مصدر النموذج
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // بدء عملية التحويل
      Converter.ConvertMarkdown(sourcePath, resultPath);
```

*InputFolder - user source template folder.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(String, Configuration, String) {#convertmarkdown_6}

تحويل مصدر MD (markdown) المقدم عبر مسار الملف الكامل إلى html. النتيجة هي ملف html تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMarkdown(String sourcePath, Configuration configuration, 
    String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف Markdown المصدر. سيتم دمجه مع مسار الدليل الحالي لتكوين URL مطلق. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| outputPath | سلسلة | المسار الكامل لملف HTML كناتج تحويل الإخراج. |

## ملاحظات

محول ماركداون

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

خطوات التحويل

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

مصدر التحويل. اكتشف ملف MD محلي موجود أو أنشئ تدفق بيانات الإدخال كمصدر للتحويل. نتيجة التحويل. يمكنك الحصول مباشرة على [`HTMLDocument`](../../../com.aspose.html/htmldocument/) أو تحديد مسار ملف الإخراج للنتيجة اعتمادًا على توقيع الطريقة. استخدم طريقة ConvertMarkdown() من فئة Converter لحفظ MD كنتيجة HTML. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. محول MD عبر الإنترنت

قد تكون مهتمًا أيضًا بأداة تحويل مجانية عبر الإنترنت [MD to HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) التي تحول MD إلى HTML بجودة عالية، وسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج خلال بضع ثوانٍ! يمكنك أيضًا الاطلاع على أدوات تحويل MD الأخرى عبر الإنترنت: [MD to PDF](https://products.aspose.app/html/en/conversion/md-to-pdf)، [MD to DOCX](https://products.aspose.app/html/en/conversion/md-to-docx)، [MD to XPS](https://products.aspose.app/html/en/conversion/md-to-xps) وإيجاد [MD to image converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // مسار ملف مصدر النموذج
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMarkdown(sourcePath, new Configuration(), resultPath);
```

*InputFolder - user source template folder.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)
