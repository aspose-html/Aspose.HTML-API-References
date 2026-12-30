---
title: "Converter.ConvertMHTML"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة Converter. حوّل مصدر MHTML المقدم عبر تدفق الإدخال. النتيجة هي ملف xps يتم إنشاؤه بواسطة مسار ملف الإخراج."
type: docs

url: /ar/java/com.aspose.html.converters/converter/convertmhtml/
---
## ConvertMHTML(Stream, XpsSaveOptions, String) {#convertmhtml_31}

تحويل مصدر MHTML المقدم عبر الإدخال [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-5.0). النتيجة هي ملف xps تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Stream stream, XpsSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات mhtml (.mht) الإدخال. |
| options | XpsSaveOptions | استخدام كائن [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) يتيح لك ضبط عملية التصيير. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| outputPath | سلسلة | مسار ملف XPS الكامل كناتج التحويل. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى [XPS](https://docs.fileformat.com/page-description-language/xps/) مطلوبة للاستفادة من تنسيق XPS لمهام محددة. ملف XPS يمثل ملفات تخطيط الصفحات التي تعتمد على مواصفات XML Paper، التي أنشأتها Microsoft.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى XPS باستخدام طرق ConvertHTML() في فئة [`Converter`](../) وكيفية تطبيق معلمات [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) و [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى XPS

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى XPS. لتحويل MHTML إلى XPS، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) معروف أو مخصص كقائمة بيانات الإخراج. أنشئ كائنًا جديدًا من [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() في فئة Converter لحفظ MHTML كنتيجة XPS مع ثلاثة أو أكثر من المعاملات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML أداة مجانية على الإنترنت [محول MHTML إلى XPS](https://products.aspose.app/html/en/conversion/mhtml-to-xps) التي تحول MHTML إلى XPS بجودة عالية، سهلة وسريعة. فقط قم بتحميل ملفاتك، وحولها واحصل على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // مسار ملف مصدر النموذج
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // تعريف كائن XpsSaveOptions الافتراضي
      var options = new XpsSaveOptions();

      // بدء عملية التحويل
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, XpsSaveOptions, String) {#convertmhtml_47}

تحويل مصدر MHTML المقدم عبر مسار الملف الكامل إلى XPS. النتيجة هي ملف xps تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(String sourcePath, XpsSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| options | XpsSaveOptions | استخدام كائن [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) يتيح لك ضبط عملية التصيير. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| outputPath | سلسلة | مسار ملف XPS الكامل كناتج التحويل. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى [XPS](https://docs.fileformat.com/page-description-language/xps/) مطلوبة للاستفادة من تنسيق XPS لمهام محددة. ملف XPS يمثل ملفات تخطيط الصفحات التي تعتمد على مواصفات XML Paper، التي أنشأتها Microsoft.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى XPS باستخدام طرق ConvertHTML() في فئة [`Converter`](../) وكيفية تطبيق معلمات [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) و [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى XPS

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى XPS. لتحويل MHTML إلى XPS، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) معروف أو مخصص كقائمة بيانات الإخراج. أنشئ كائنًا جديدًا من [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() في فئة Converter لحفظ MHTML كنتيجة XPS مع ثلاثة أو أكثر من المعاملات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML أداة مجانية على الإنترنت [محول MHTML إلى XPS](https://products.aspose.app/html/en/conversion/mhtml-to-xps) التي تحول MHTML إلى XPS بجودة عالية، سهلة وسريعة. فقط قم بتحميل ملفاتك، وحولها واحصل على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
	// مسار ملف مصدر النموذج
	var sourcePath = Path.Combine(InputFolder, "sample.mht");

	// إنشاء مسار ملف النتيجة
	var resultPath = Path.Combine(OutputFolder, "result.xps");

	// تعريف كائن XpsSaveOptions الافتراضي
	var options = new XpsSaveOptions();

	// بدء عملية التحويل
	Converter.ConvertMHTML(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, XpsSaveOptions, String) {#convertmhtml_15}

تحويل مصدر MHTML المقدم عبر URL. النتيجة هي ملف xps تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Url sourceUrl, XpsSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| options | XpsSaveOptions | استخدام كائن [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) يتيح لك ضبط عملية التصيير. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| outputPath | سلسلة | مسار ملف XPS الكامل كناتج التحويل. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى [XPS](https://docs.fileformat.com/page-description-language/xps/) مطلوبة للاستفادة من تنسيق XPS لمهام محددة. ملف XPS يمثل ملفات تخطيط الصفحات التي تعتمد على مواصفات XML Paper، التي أنشأتها Microsoft.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى XPS باستخدام طرق ConvertHTML() في فئة [`Converter`](../) وكيفية تطبيق معلمات [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) و [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى XPS

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى XPS. لتحويل MHTML إلى XPS، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) معروف أو مخصص كقائمة بيانات الإخراج. أنشئ كائنًا جديدًا من [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() في فئة Converter لحفظ MHTML كنتيجة XPS مع ثلاثة أو أكثر من المعاملات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML أداة مجانية على الإنترنت [محول MHTML إلى XPS](https://products.aspose.app/html/en/conversion/mhtml-to-xps) التي تحول MHTML إلى XPS بجودة عالية، سهلة وسريعة. فقط قم بتحميل ملفاتك، وحولها واحصل على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
	// مسار ملف مصدر النموذج
	var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

	// إنشاء مسار ملف النتيجة
	var resultPath = Path.Combine(OutputFolder, "result.xps");

	// تعريف كائن XpsSaveOptions الافتراضي
	var options = new XpsSaveOptions();

	// بدء عملية التحويل
	Converter.ConvertMHTML(sourceUrl, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, XpsSaveOptions, String) {#convertmhtml_23}

تحويل مصدر MHTML المقدم عبر الإدخال [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0). النتيجة هي ملف xps تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, XpsSaveOptions options, 
    String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات مصدر التحويل mhtml (.mht). |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | XpsSaveOptions | استخدام كائن [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) يتيح لك ضبط عملية التصيير. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| outputPath | سلسلة | مسار ملف XPS الكامل كناتج التحويل. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى [XPS](https://docs.fileformat.com/page-description-language/xps/) مطلوبة للاستفادة من تنسيق XPS لمهام محددة. ملف XPS يمثل ملفات تخطيط الصفحات التي تعتمد على مواصفات XML Paper، التي أنشأتها Microsoft.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى XPS باستخدام طرق ConvertHTML() في فئة [`Converter`](../) وكيفية تطبيق معلمات [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) و [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى XPS

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى XPS. لتحويل MHTML إلى XPS، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) معروف أو مخصص كقائمة بيانات الإخراج. أنشئ كائنًا جديدًا من [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() في فئة Converter لحفظ MHTML كنتيجة XPS مع ثلاثة أو أكثر من المعاملات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML أداة مجانية على الإنترنت [محول MHTML إلى XPS](https://products.aspose.app/html/en/conversion/mhtml-to-xps) التي تحول MHTML إلى XPS بجودة عالية، سهلة وسريعة. فقط قم بتحميل ملفاتك، وحولها واحصل على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // مسار ملف مصدر النموذج
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // تعريف كائن XpsSaveOptions الافتراضي
      var options = new XpsSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(File.OpenRead(sourcePath), new Configuration(), options, resultPath);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, Configuration, XpsSaveOptions, String) {#convertmhtml_39}

تحويل مصدر MHTML المقدم عبر مسار الملف الكامل إلى XPS. النتيجة هي ملف xps تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    XpsSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | XpsSaveOptions | استخدام كائن [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) يتيح لك ضبط عملية التصيير. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| outputPath | سلسلة | مسار ملف XPS الكامل كناتج التحويل. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى [XPS](https://docs.fileformat.com/page-description-language/xps/) مطلوبة للاستفادة من تنسيق XPS لمهام محددة. ملف XPS يمثل ملفات تخطيط الصفحات التي تعتمد على مواصفات XML Paper، التي أنشأتها Microsoft.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى XPS باستخدام طرق ConvertHTML() في فئة [`Converter`](../) وكيفية تطبيق معلمات [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) و [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى XPS

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى XPS. لتحويل MHTML إلى XPS، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) معروف أو مخصص كقائمة بيانات الإخراج. أنشئ كائنًا جديدًا من [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() في فئة Converter لحفظ MHTML كنتيجة XPS مع ثلاثة أو أكثر من المعاملات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML أداة مجانية على الإنترنت [محول MHTML إلى XPS](https://products.aspose.app/html/en/conversion/mhtml-to-xps) التي تحول MHTML إلى XPS بجودة عالية، سهلة وسريعة. فقط قم بتحميل ملفاتك، وحولها واحصل على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // مسار ملف مصدر النموذج
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // تعريف كائن XpsSaveOptions الافتراضي
      var options = new XpsSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, Configuration, XpsSaveOptions, String) {#convertmhtml_7}

تحويل مصدر MHTML المقدم عبر URL. النتيجة هي ملف xps تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, XpsSaveOptions options, 
    String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | XpsSaveOptions | استخدام كائن [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) يتيح لك ضبط عملية التصيير. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| outputPath | سلسلة | مسار ملف XPS الكامل كناتج التحويل. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى [XPS](https://docs.fileformat.com/page-description-language/xps/) مطلوبة للاستفادة من تنسيق XPS لمهام محددة. ملف XPS يمثل ملفات تخطيط الصفحات التي تعتمد على مواصفات XML Paper، التي أنشأتها Microsoft.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى XPS باستخدام طرق ConvertHTML() في فئة [`Converter`](../) وكيفية تطبيق معلمات [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) و [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى XPS

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى XPS. لتحويل MHTML إلى XPS، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) معروف أو مخصص كقائمة بيانات الإخراج. أنشئ كائنًا جديدًا من [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() في فئة Converter لحفظ MHTML كنتيجة XPS مع ثلاثة أو أكثر من المعاملات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML أداة مجانية على الإنترنت [محول MHTML إلى XPS](https://products.aspose.app/html/en/conversion/mhtml-to-xps) التي تحول MHTML إلى XPS بجودة عالية، سهلة وسريعة. فقط قم بتحميل ملفاتك، وحولها واحصل على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // مسار ملف مصدر النموذج
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // تعريف كائن XpsSaveOptions الافتراضي
      var options = new XpsSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, XpsSaveOptions, ICreateStreamProvider) {#convertmhtml_30}

تحويل مصدر MHTML المقدم عبر تدفق الإدخال. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Stream stream, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات مصدر التحويل mhtml (.mht). |
| options | XpsSaveOptions | استخدام كائن [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) يتيح لك ضبط عملية التصيير. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى [XPS](https://docs.fileformat.com/page-description-language/xps/) مطلوبة للاستفادة من تنسيق XPS لمهام محددة. ملف XPS يمثل ملفات تخطيط الصفحات التي تعتمد على مواصفات XML Paper، التي أنشأتها Microsoft.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى XPS باستخدام طرق ConvertHTML() في فئة [`Converter`](../) وكيفية تطبيق معلمات [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) و [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى XPS

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى XPS. لتحويل MHTML إلى XPS، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) معروف أو مخصص كقائمة بيانات الإخراج. أنشئ كائنًا جديدًا من [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() في فئة Converter لحفظ MHTML كنتيجة XPS مع ثلاثة أو أكثر من المعاملات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML أداة مجانية على الإنترنت [محول MHTML إلى XPS](https://products.aspose.app/html/en/conversion/mhtml-to-xps) التي تحول MHTML إلى XPS بجودة عالية، سهلة وسريعة. فقط قم بتحميل ملفاتك، وحولها واحصل على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // تعريف كائن XpsSaveOptions الافتراضي
      var options = new XpsSaveOptions();

      // بدء عملية التحويل
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### انظر أيضًا

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, XpsSaveOptions, ICreateStreamProvider) {#convertmhtml_46}

تحويل مصدر MHTML المقدم عبر مسار ملف كامل إلى XPS. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(String sourcePath, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| options | XpsSaveOptions | استخدام كائن [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) يتيح لك ضبط عملية التصيير. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| provider | ICreateStreamProvider | معروف (انظر [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) أو تنفيذ مخصص لواجهة [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى [XPS](https://docs.fileformat.com/page-description-language/xps/) مطلوبة للاستفادة من تنسيق XPS لمهام محددة. ملف XPS يمثل ملفات تخطيط الصفحات التي تعتمد على مواصفات XML Paper، التي أنشأتها Microsoft.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى XPS باستخدام طرق ConvertHTML() في فئة [`Converter`](../) وكيفية تطبيق معلمات [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) و [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى XPS

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى XPS. لتحويل MHTML إلى XPS، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) معروف أو مخصص كقائمة بيانات الإخراج. أنشئ كائنًا جديدًا من [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() في فئة Converter لحفظ MHTML كنتيجة XPS مع ثلاثة أو أكثر من المعاملات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML أداة مجانية على الإنترنت [محول MHTML إلى XPS](https://products.aspose.app/html/en/conversion/mhtml-to-xps) التي تحول MHTML إلى XPS بجودة عالية، سهلة وسريعة. فقط قم بتحميل ملفاتك، وحولها واحصل على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // تعريف كائن XpsSaveOptions الافتراضي
      var options = new XpsSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourcePath, options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### انظر أيضًا

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, XpsSaveOptions, ICreateStreamProvider) {#convertmhtml_14}

تحويل مصدر MHTML المقدم عبر [`URL`](../../../com.aspose.html/url/). النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Url sourceUrl, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| options | XpsSaveOptions | استخدام كائن [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) يتيح لك ضبط عملية التصيير. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى [XPS](https://docs.fileformat.com/page-description-language/xps/) مطلوبة للاستفادة من تنسيق XPS لمهام محددة. ملف XPS يمثل ملفات تخطيط الصفحات التي تعتمد على مواصفات XML Paper، التي أنشأتها Microsoft.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى XPS باستخدام طرق ConvertHTML() في فئة [`Converter`](../) وكيفية تطبيق معلمات [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) و [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى XPS

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى XPS. لتحويل MHTML إلى XPS، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) معروف أو مخصص كقائمة بيانات الإخراج. أنشئ كائنًا جديدًا من [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() في فئة Converter لحفظ MHTML كنتيجة XPS مع ثلاثة أو أكثر من المعاملات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML أداة مجانية على الإنترنت [محول MHTML إلى XPS](https://products.aspose.app/html/en/conversion/mhtml-to-xps) التي تحول MHTML إلى XPS بجودة عالية، سهلة وسريعة. فقط قم بتحميل ملفاتك، وحولها واحصل على النتائج في بضع ثوانٍ!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // تعريف كائن XpsSaveOptions الافتراضي
      var options = new XpsSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourceUrl, options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, XpsSaveOptions, ICreateStreamProvider) {#convertmhtml_22}

تحويل مصدر MHTML المقدم عبر تدفق الإدخال. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات مصدر التحويل mhtml (.mht). |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | XpsSaveOptions | استخدام كائن [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) يتيح لك ضبط عملية التصيير. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى [XPS](https://docs.fileformat.com/page-description-language/xps/) مطلوبة للاستفادة من تنسيق XPS لمهام محددة. ملف XPS يمثل ملفات تخطيط الصفحات التي تعتمد على مواصفات XML Paper، التي أنشأتها Microsoft.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى XPS باستخدام طرق ConvertHTML() في فئة [`Converter`](../) وكيفية تطبيق معلمات [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) و [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى XPS

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى XPS. لتحويل MHTML إلى XPS، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) معروف أو مخصص كقائمة بيانات الإخراج. أنشئ كائنًا جديدًا من [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() في فئة Converter لحفظ MHTML كنتيجة XPS مع ثلاثة أو أكثر من المعاملات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML أداة مجانية على الإنترنت [محول MHTML إلى XPS](https://products.aspose.app/html/en/conversion/mhtml-to-xps) التي تحول MHTML إلى XPS بجودة عالية، سهلة وسريعة. فقط قم بتحميل ملفاتك، وحولها واحصل على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // تعريف كائن XpsSaveOptions الافتراضي
      var options = new XpsSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, Configuration, XpsSaveOptions, ICreateStreamProvider) {#convertmhtml_38}

تحويل مصدر MHTML المقدم عبر مسار ملف كامل إلى XPS. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    XpsSaveOptions options, ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | XpsSaveOptions | استخدام كائن [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) يتيح لك ضبط عملية التصيير. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| provider | ICreateStreamProvider | معروف (انظر [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) أو تنفيذ مخصص لواجهة [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى [XPS](https://docs.fileformat.com/page-description-language/xps/) مطلوبة للاستفادة من تنسيق XPS لمهام محددة. ملف XPS يمثل ملفات تخطيط الصفحات التي تعتمد على مواصفات XML Paper، التي أنشأتها Microsoft.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى XPS باستخدام طرق ConvertHTML() في فئة [`Converter`](../) وكيفية تطبيق معلمات [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) و [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى XPS

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى XPS. لتحويل MHTML إلى XPS، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) معروف أو مخصص كقائمة بيانات الإخراج. أنشئ كائنًا جديدًا من [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() في فئة Converter لحفظ MHTML كنتيجة XPS مع ثلاثة أو أكثر من المعاملات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML أداة مجانية على الإنترنت [محول MHTML إلى XPS](https://products.aspose.app/html/en/conversion/mhtml-to-xps) التي تحول MHTML إلى XPS بجودة عالية، سهلة وسريعة. فقط قم بتحميل ملفاتك، وحولها واحصل على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // تعريف كائن XpsSaveOptions الافتراضي
      var options = new XpsSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, Configuration, XpsSaveOptions, ICreateStreamProvider) {#convertmhtml_6}

تحويل مصدر MHTML المقدم عبر URL. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | XpsSaveOptions | استخدام كائن [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) يتيح لك ضبط عملية التصيير. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| provider | ICreateStreamProvider | معروف (انظر [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) أو تنفيذ مخصص لواجهة [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى [XPS](https://docs.fileformat.com/page-description-language/xps/) مطلوبة للاستفادة من تنسيق XPS لمهام محددة. ملف XPS يمثل ملفات تخطيط الصفحات التي تعتمد على مواصفات XML Paper، التي أنشأتها Microsoft.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى XPS باستخدام طرق ConvertHTML() في فئة [`Converter`](../) وكيفية تطبيق معلمات [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) و [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى XPS

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى XPS. لتحويل MHTML إلى XPS، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) معروف أو مخصص كقائمة بيانات الإخراج. أنشئ كائنًا جديدًا من [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() في فئة Converter لحفظ MHTML كنتيجة XPS مع ثلاثة أو أكثر من المعاملات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML أداة مجانية على الإنترنت [محول MHTML إلى XPS](https://products.aspose.app/html/en/conversion/mhtml-to-xps) التي تحول MHTML إلى XPS بجودة عالية، سهلة وسريعة. فقط قم بتحميل ملفاتك، وحولها واحصل على النتائج في بضع ثوانٍ!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // تعريف كائن XpsSaveOptions الافتراضي
      var options = new XpsSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, DocSaveOptions, String) {#convertmhtml_25}

تحويل مصدر MHTML المقدم عبر دفق الإدخال. النتيجة هي ملف docx تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Stream stream, DocSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات الإدخال لتحويل MHTML. |
| options | DocSaveOptions | استخدام كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) يتيح لك ضبط عملية العرض. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| outputPath | سلسلة | المسار الكامل لملف docx كنتيجة تحويل الإخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى DOCX مطلوبة للاستفادة من تنسيق [DOCX](https://docs.fileformat.com/word-processing/docx/) لمهام محددة. DOCX هو تنسيق معروف جيدًا لمستندات Microsoft Word. يمكنه احتواء مجموعة واسعة من البيانات، بما في ذلك النصوص والجداول والرسومات النقطية والمتجهة والفيديو والأصوات والرسوم التخطيطية. هذا التنسيق شائع لأنه يدعم ميزات تنسيق معقدة ويقدم للمستخدمين مجموعة متنوعة من الخيارات لكتابة أي نوع من المستندات.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى DOCX باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق معلمات [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى DOCX

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى DOCX. لتحويل MHTML إلى DOCX، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروف أو المخصص كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة DOCX مع ثلاثة معلمات أو أكثر حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [محول MHTML إلى DOCX](https://products.aspose.app/html/en/conversion/mhtml-to-docx) يقوم بتحويل MHTML إلى DOCX بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك وتحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // حدد كائن DocSaveOptions الافتراضي
      var options = new DocSaveOptions();

      // بدء عملية التحويل
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, resultPath);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### انظر أيضًا

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, DocSaveOptions, String) {#convertmhtml_41}

تحويل مصدر MHTML المقدم عبر مسار الملف الكامل إلى DOCX. النتيجة هي ملف docx تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(String sourcePath, DocSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML. سيتم دمجه مع مسار الدليل الحالي لتكوين URL مطلق. |
| options | DocSaveOptions | استخدام كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) يتيح لك ضبط عملية العرض. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| outputPath | سلسلة | المسار الكامل لملف docx كنتيجة تحويل الإخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى DOCX مطلوبة للاستفادة من تنسيق [DOCX](https://docs.fileformat.com/word-processing/docx/) لمهام محددة. DOCX هو تنسيق معروف جيدًا لمستندات Microsoft Word. يمكنه احتواء مجموعة واسعة من البيانات، بما في ذلك النصوص والجداول والرسومات النقطية والمتجهة والفيديو والأصوات والرسوم التخطيطية. هذا التنسيق شائع لأنه يدعم ميزات تنسيق معقدة ويقدم للمستخدمين مجموعة متنوعة من الخيارات لكتابة أي نوع من المستندات.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى DOCX باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق معلمات [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى DOCX

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى DOCX. لتحويل MHTML إلى DOCX، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروف أو المخصص كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة DOCX مع ثلاثة معلمات أو أكثر حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [محول MHTML إلى DOCX](https://products.aspose.app/html/en/conversion/mhtml-to-docx) يقوم بتحويل MHTML إلى DOCX بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك وتحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // حدد كائن DocSaveOptions الافتراضي
      var options = new DocSaveOptions();

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, DocSaveOptions, String) {#convertmhtml_9}

تحويل مصدر MHTML المقدم عبر URL. النتيجة هي ملف docx تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Url sourceUrl, DocSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| options | DocSaveOptions | استخدام كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) يتيح لك ضبط عملية العرض. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| outputPath | سلسلة | المسار الكامل لملف docx كنتيجة تحويل الإخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى DOCX مطلوبة للاستفادة من تنسيق [DOCX](https://docs.fileformat.com/word-processing/docx/) لمهام محددة. DOCX هو تنسيق معروف جيدًا لمستندات Microsoft Word. يمكنه احتواء مجموعة واسعة من البيانات، بما في ذلك النصوص والجداول والرسومات النقطية والمتجهة والفيديو والأصوات والرسوم التخطيطية. هذا التنسيق شائع لأنه يدعم ميزات تنسيق معقدة ويقدم للمستخدمين مجموعة متنوعة من الخيارات لكتابة أي نوع من المستندات.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى DOCX باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق معلمات [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى DOCX

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى DOCX. لتحويل MHTML إلى DOCX، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروف أو المخصص كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة DOCX مع ثلاثة معلمات أو أكثر حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [محول MHTML إلى DOCX](https://products.aspose.app/html/en/conversion/mhtml-to-docx) يقوم بتحويل MHTML إلى DOCX بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك وتحويلها والحصول على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // إنشاء Url بناءً على مسار ملف الإدخال
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // حدد كائن DocSaveOptions الافتراضي
      var options = new DocSaveOptions();

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourceUrl, options, resultPath);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, DocSaveOptions, String) {#convertmhtml_17}

تحويل مصدر MHTML المقدم عبر دفق الإدخال. النتيجة هي ملف docx تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, DocSaveOptions options, 
    String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات الإدخال لتحويل MHTML. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | DocSaveOptions | استخدام كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) يتيح لك ضبط عملية العرض. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| outputPath | سلسلة | المسار الكامل لملف docx كنتيجة تحويل الإخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى DOCX مطلوبة للاستفادة من تنسيق [DOCX](https://docs.fileformat.com/word-processing/docx/) لمهام محددة. DOCX هو تنسيق معروف جيدًا لمستندات Microsoft Word. يمكنه احتواء مجموعة واسعة من البيانات، بما في ذلك النصوص والجداول والرسومات النقطية والمتجهة والفيديو والأصوات والرسوم التخطيطية. هذا التنسيق شائع لأنه يدعم ميزات تنسيق معقدة ويقدم للمستخدمين مجموعة متنوعة من الخيارات لكتابة أي نوع من المستندات.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى DOCX باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق معلمات [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى DOCX

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى DOCX. لتحويل MHTML إلى DOCX، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروف أو المخصص كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة DOCX مع ثلاثة معلمات أو أكثر حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [محول MHTML إلى DOCX](https://products.aspose.app/html/en/conversion/mhtml-to-docx) يقوم بتحويل MHTML إلى DOCX بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك وتحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // حدد كائن DocSaveOptions الافتراضي
      var options = new DocSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, Configuration, DocSaveOptions, String) {#convertmhtml_33}

تحويل مصدر MHTML المقدم عبر مسار الملف الكامل إلى DOCX. النتيجة هي ملف docx تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    DocSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | DocSaveOptions | استخدام كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) يتيح لك ضبط عملية العرض. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| outputPath | سلسلة | المسار الكامل لملف docx كنتيجة تحويل الإخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى DOCX مطلوبة للاستفادة من تنسيق [DOCX](https://docs.fileformat.com/word-processing/docx/) لمهام محددة. DOCX هو تنسيق معروف جيدًا لمستندات Microsoft Word. يمكنه احتواء مجموعة واسعة من البيانات، بما في ذلك النصوص والجداول والرسومات النقطية والمتجهة والفيديو والأصوات والرسوم التخطيطية. هذا التنسيق شائع لأنه يدعم ميزات تنسيق معقدة ويقدم للمستخدمين مجموعة متنوعة من الخيارات لكتابة أي نوع من المستندات.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى DOCX باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق معلمات [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى DOCX

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى DOCX. لتحويل MHTML إلى DOCX، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروف أو المخصص كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة DOCX مع ثلاثة معلمات أو أكثر حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [محول MHTML إلى DOCX](https://products.aspose.app/html/en/conversion/mhtml-to-docx) يقوم بتحويل MHTML إلى DOCX بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك وتحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // حدد كائن DocSaveOptions الافتراضي
      var options = new DocSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, Configuration, DocSaveOptions, String) {#convertmhtml_1}

تحويل مصدر MHTML المقدم عبر [`URL`](../../../com.aspose.html/url/). النتيجة هي ملف docx تم تشكيله بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, DocSaveOptions options, 
    String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | مستند مصدر MHTML [`URL`](../../../com.aspose.html/url/) - يوفر تمثيلًا كائنًا لمعرّف عالمي (URL). |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | DocSaveOptions | استخدام كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) يتيح لك ضبط عملية العرض. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| outputPath | سلسلة | المسار الكامل لملف docx كنتيجة تحويل الإخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى DOCX مطلوبة للاستفادة من تنسيق [DOCX](https://docs.fileformat.com/word-processing/docx/) لمهام محددة. DOCX هو تنسيق معروف جيدًا لمستندات Microsoft Word. يمكنه احتواء مجموعة واسعة من البيانات، بما في ذلك النصوص والجداول والرسومات النقطية والمتجهة والفيديو والأصوات والرسوم التخطيطية. هذا التنسيق شائع لأنه يدعم ميزات تنسيق معقدة ويقدم للمستخدمين مجموعة متنوعة من الخيارات لكتابة أي نوع من المستندات.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى DOCX باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق معلمات [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى DOCX

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى DOCX. لتحويل MHTML إلى DOCX، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروف أو المخصص كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة DOCX مع ثلاثة معلمات أو أكثر حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [محول MHTML إلى DOCX](https://products.aspose.app/html/en/conversion/mhtml-to-docx) يقوم بتحويل MHTML إلى DOCX بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك وتحويلها والحصول على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // إنشاء Url بناءً على مسار ملف الإدخال
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // حدد كائن DocSaveOptions الافتراضي
      var options = new DocSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, DocSaveOptions, ICreateStreamProvider) {#convertmhtml_24}

تحويل مصدر MHTML المقدم عبر تدفق الإدخال. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Stream stream, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات الإدخال لتحويل MHTML. |
| options | DocSaveOptions | استخدام كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) يتيح لك ضبط عملية العرض. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى DOCX مطلوبة للاستفادة من تنسيق [DOCX](https://docs.fileformat.com/word-processing/docx/) لمهام محددة. DOCX هو تنسيق معروف جيدًا لمستندات Microsoft Word. يمكنه احتواء مجموعة واسعة من البيانات، بما في ذلك النصوص والجداول والرسومات النقطية والمتجهة والفيديو والأصوات والرسوم التخطيطية. هذا التنسيق شائع لأنه يدعم ميزات تنسيق معقدة ويقدم للمستخدمين مجموعة متنوعة من الخيارات لكتابة أي نوع من المستندات.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى DOCX باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق معلمات [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى DOCX

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى DOCX. لتحويل MHTML إلى DOCX، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروف أو المخصص كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة DOCX مع ثلاثة معلمات أو أكثر حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [محول MHTML إلى DOCX](https://products.aspose.app/html/en/conversion/mhtml-to-docx) يقوم بتحويل MHTML إلى DOCX بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك وتحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // حدد كائن DocSaveOptions الافتراضي
      var options = new DocSaveOptions();

      // بدء عملية التحويل
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, DocSaveOptions, ICreateStreamProvider) {#convertmhtml_40}

تحويل مصدر MHTML المقدم عبر مسار ملف كامل إلى DOCX. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(String sourcePath, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| options | DocSaveOptions | استخدام كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) يتيح لك ضبط عملية العرض. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى DOCX مطلوبة للاستفادة من تنسيق [DOCX](https://docs.fileformat.com/word-processing/docx/) لمهام محددة. DOCX هو تنسيق معروف جيدًا لمستندات Microsoft Word. يمكنه احتواء مجموعة واسعة من البيانات، بما في ذلك النصوص والجداول والرسومات النقطية والمتجهة والفيديو والأصوات والرسوم التخطيطية. هذا التنسيق شائع لأنه يدعم ميزات تنسيق معقدة ويقدم للمستخدمين مجموعة متنوعة من الخيارات لكتابة أي نوع من المستندات.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى DOCX باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق معلمات [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى DOCX

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى DOCX. لتحويل MHTML إلى DOCX، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروف أو المخصص كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة DOCX مع ثلاثة معلمات أو أكثر حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [محول MHTML إلى DOCX](https://products.aspose.app/html/en/conversion/mhtml-to-docx) يقوم بتحويل MHTML إلى DOCX بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك وتحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // حدد كائن DocSaveOptions الافتراضي
      var options = new DocSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourcePath, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, DocSaveOptions, ICreateStreamProvider) {#convertmhtml_8}

تحويل مصدر MHTML المقدم عبر URL. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Url sourceUrl, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | مستند مصدر MHTML [`URL`](../../../com.aspose.html/url/) - يوفر تمثيلًا كائنًا لمعرّف عالمي (URL). |
| options | DocSaveOptions | استخدام كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) يتيح لك ضبط عملية العرض. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| provider | ICreateStreamProvider | معروف (انظر [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) أو تنفيذ مخصص لواجهة [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى DOCX مطلوبة للاستفادة من تنسيق [DOCX](https://docs.fileformat.com/word-processing/docx/) لمهام محددة. DOCX هو تنسيق معروف جيدًا لمستندات Microsoft Word. يمكنه احتواء مجموعة واسعة من البيانات، بما في ذلك النصوص والجداول والرسومات النقطية والمتجهة والفيديو والأصوات والرسوم التخطيطية. هذا التنسيق شائع لأنه يدعم ميزات تنسيق معقدة ويقدم للمستخدمين مجموعة متنوعة من الخيارات لكتابة أي نوع من المستندات.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى DOCX باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق معلمات [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى DOCX

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى DOCX. لتحويل MHTML إلى DOCX، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروف أو المخصص كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة DOCX مع ثلاثة معلمات أو أكثر حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [محول MHTML إلى DOCX](https://products.aspose.app/html/en/conversion/mhtml-to-docx) يقوم بتحويل MHTML إلى DOCX بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك وتحويلها والحصول على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // إنشاء Url بناءً على مسار ملف الإدخال
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // حدد كائن DocSaveOptions الافتراضي
      var options = new DocSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourceUrl, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, DocSaveOptions, ICreateStreamProvider) {#convertmhtml_16}

تحويل مصدر MHTML المقدم عبر تدفق الإدخال. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات الإدخال لتحويل MHTML. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | DocSaveOptions | استخدام كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) يتيح لك ضبط عملية العرض. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| provider | ICreateStreamProvider | معروف (انظر [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) أو تنفيذ مخصص لواجهة [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى DOCX مطلوبة للاستفادة من تنسيق [DOCX](https://docs.fileformat.com/word-processing/docx/) لمهام محددة. DOCX هو تنسيق معروف جيدًا لمستندات Microsoft Word. يمكنه احتواء مجموعة واسعة من البيانات، بما في ذلك النصوص والجداول والرسومات النقطية والمتجهة والفيديو والأصوات والرسوم التخطيطية. هذا التنسيق شائع لأنه يدعم ميزات تنسيق معقدة ويقدم للمستخدمين مجموعة متنوعة من الخيارات لكتابة أي نوع من المستندات.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى DOCX باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق معلمات [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى DOCX

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى DOCX. لتحويل MHTML إلى DOCX، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروف أو المخصص كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل اختياري. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة DOCX مع ثلاثة معلمات أو أكثر حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [محول MHTML إلى DOCX](https://products.aspose.app/html/en/conversion/mhtml-to-docx) يقوم بتحويل MHTML إلى DOCX بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك وتحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // حدد كائن DocSaveOptions الافتراضي
      var options = new DocSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, Configuration, DocSaveOptions, ICreateStreamProvider) {#convertmhtml_32}

تحويل مصدر MHTML المقدم عبر مسار ملف كامل إلى DOCX. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    DocSaveOptions options, ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | DocSaveOptions | استخدام كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) يتيح لك ضبط عملية العرض. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى DOCX مطلوبة للاستفادة من تنسيق [DOCX](https://docs.fileformat.com/word-processing/docx/) لمهام محددة. DOCX هو تنسيق معروف جيدًا لمستندات Microsoft Word. يمكنه احتواء مجموعة واسعة من البيانات، بما في ذلك النصوص والجداول والرسومات النقطية والمتجهة والفيديو والأصوات والرسوم التخطيطية. هذا التنسيق شائع لأنه يدعم ميزات تنسيق معقدة ويقدم للمستخدمين مجموعة متنوعة من الخيارات لكتابة أي نوع من المستندات.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى DOCX باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق معلمات [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى DOCX

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى DOCX. لتحويل MHTML إلى DOCX، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة لبيانات الإخراج. أنشئ كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) جديد بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كملف DOCX مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [محول MHTML إلى DOCX](https://products.aspose.app/html/en/conversion/mhtml-to-docx) يقوم بتحويل MHTML إلى DOCX بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك وتحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // حدد كائن DocSaveOptions الافتراضي
      var options = new DocSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, Configuration, DocSaveOptions, ICreateStreamProvider) {#convertmhtml}

تحويل مصدر MHTML المقدم عبر [`URL`](../../../com.aspose.html/url/). النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | مستند مصدر MHTML [`URL`](../../../com.aspose.html/url/) - يوفر تمثيلًا كائنًا لمعرّف عالمي (URL). |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | DocSaveOptions | استخدام كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) يتيح لك ضبط عملية العرض. لمزيد من المعلومات راجع [توثيق Aspose](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

غالبًا ما تكون عملية تحويل MHTML إلى DOCX مطلوبة للاستفادة من تنسيق [DOCX](https://docs.fileformat.com/word-processing/docx/) لمهام محددة. DOCX هو تنسيق معروف جيدًا لمستندات Microsoft Word. يمكنه احتواء مجموعة واسعة من البيانات، بما في ذلك النصوص والجداول والرسومات النقطية والمتجهة والفيديو والأصوات والرسوم التخطيطية. هذا التنسيق شائع لأنه يدعم ميزات تنسيق معقدة ويقدم للمستخدمين مجموعة متنوعة من الخيارات لكتابة أي نوع من المستندات.

ارجع إلى [المقال](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) حيث ستجد معلومات حول كيفية تحويل MHTML إلى DOCX باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق معلمات [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى DOCX

تقدم فئة Converter بعض التحويلات الخاصة بـ MHTML إلى DOCX. لتحويل MHTML إلى DOCX، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر للتحويل. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة لبيانات الإخراج. أنشئ كائن [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) جديد بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كملف DOCX مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

تقدم Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [محول MHTML إلى DOCX](https://products.aspose.app/html/en/conversion/mhtml-to-docx) يقوم بتحويل MHTML إلى DOCX بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك وتحويلها والحصول على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // إنشاء Url بناءً على مسار ملف الإدخال
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // حدد كائن DocSaveOptions الافتراضي
      var options = new DocSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, sp);
```

*InputFolder - user source folder path.

*OutputFolder - user output folder path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, PdfSaveOptions, String) {#convertmhtml_29}

تحويل مصدر MHTML المقدم عبر دفق الإدخال. النتيجة هي ملف pdf تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Stream stream, PdfSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات الإدخال لتحويل MHTML. |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) يتيح لك ضبط عملية العرض. للمزيد من المعلومات راجع [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| outputPath | سلسلة | مسار ملف PDF الكامل كناتج تحويل الإخراج. |

## ملاحظات

محول MHTML

غالبًا ما يكون تحويل MHTML إلى PDF مطلوبًا للاستفادة من تنسيق [PDF](https://docs.fileformat.com/pdf/) لمهام محددة. يقدم PDF العديد من الفوائد التي لا تتوفر في الملفات الأخرى. على سبيل المثال، يدعم العديد من البرامج والتطبيقات مستندات PDF؛ ملفات PDF مُحسّنة للطباعة، وهي مثالية لإنشاء نسخ مادية من مستنداتك؛ يمكنك تكوين إعدادات الأمان لملفات PDF - تعطيل الطباعة، التحرير، استخدام التوقيع الإلكتروني، إلخ.

ارجع إلى [article](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/)، حيث ستجد معلومات حول كيفية تحويل MHTML إلى PDF باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) كمعلمات.

تحويل MHTML إلى PDF

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى PDF. لتحويل MHTML إلى PDF، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من بضع خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان Url عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كـ [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج أو استخدم واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة لبيانات الإخراج. أنشئ كائن [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) جديد بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة [`configuration`](../../../com.aspose.html/configuration/) كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كملف PDF مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to PDF Converter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf) يقوم بتحويل MHTML إلى PDF بجودة عالية، وسهولة وسرعة. فقط قم بتحميل ملفاتك، تحويلها واحصل على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // تحديد كائن PdfSaveOptions الافتراضي
      var options = new PdfSaveOptions();

      // بدء عملية التحويل
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, PdfSaveOptions, String) {#convertmhtml_45}

تحويل مصدر MHTML المقدم عبر مسار الملف الكامل إلى PDF. النتيجة هي ملف pdf تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(String sourcePath, PdfSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) يتيح لك ضبط عملية العرض. للمزيد من المعلومات راجع [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| outputPath | سلسلة | مسار ملف PDF الكامل كناتج تحويل الإخراج. |

## ملاحظات

محول MHTML

غالبًا ما يكون تحويل MHTML إلى PDF مطلوبًا للاستفادة من تنسيق [PDF](https://docs.fileformat.com/pdf/) لمهام محددة. يقدم PDF العديد من الفوائد التي لا تتوفر في الملفات الأخرى. على سبيل المثال، يدعم العديد من البرامج والتطبيقات مستندات PDF؛ ملفات PDF مُحسّنة للطباعة، وهي مثالية لإنشاء نسخ مادية من مستنداتك؛ يمكنك تكوين إعدادات الأمان لملفات PDF - تعطيل الطباعة، التحرير، استخدام التوقيع الإلكتروني، إلخ.

ارجع إلى [article](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/)، حيث ستجد معلومات حول كيفية تحويل MHTML إلى PDF باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) كمعلمات.

تحويل MHTML إلى PDF

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى PDF. لتحويل MHTML إلى PDF، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من بضع خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان Url بعيد كمصدر للتحويل. يمكنك أيضًا استخدام [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) قياسي أو مخصص كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة PDF مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to PDF Converter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf) يقوم بتحويل MHTML إلى PDF بجودة عالية، وسهولة وسرعة. فقط قم بتحميل ملفاتك، تحويلها واحصل على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // تحديد كائن PdfSaveOptions الافتراضي
      var options = new PdfSaveOptions();

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, PdfSaveOptions, String) {#convertmhtml_13}

تحويل مصدر MHTML المقدم عبر URL. النتيجة هي ملف pdf تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Url sourceUrl, PdfSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) يتيح لك ضبط عملية العرض. للمزيد من المعلومات راجع [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| outputPath | سلسلة | مسار ملف PDF الكامل كناتج تحويل الإخراج. |

## ملاحظات

محول MHTML

غالبًا ما يكون تحويل MHTML إلى PDF مطلوبًا للاستفادة من تنسيق [PDF](https://docs.fileformat.com/pdf/) لمهام محددة. يقدم PDF العديد من الفوائد التي لا تتوفر في الملفات الأخرى. على سبيل المثال، يدعم العديد من البرامج والتطبيقات مستندات PDF؛ ملفات PDF مُحسّنة للطباعة، وهي مثالية لإنشاء نسخ مادية من مستنداتك؛ يمكنك تكوين إعدادات الأمان لملفات PDF - تعطيل الطباعة، التحرير، استخدام التوقيع الإلكتروني، إلخ.

ارجع إلى [article](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/)، حيث ستجد معلومات حول كيفية تحويل MHTML إلى PDF باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) كمعلمات.

تحويل MHTML إلى PDF

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى PDF. لتحويل MHTML إلى PDF، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من بضع خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان Url بعيد كمصدر للتحويل. يمكنك أيضًا استخدام [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) قياسي أو مخصص كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة PDF مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to PDF Converter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf) يقوم بتحويل MHTML إلى PDF بجودة عالية، وسهولة وسرعة. فقط قم بتحميل ملفاتك، تحويلها واحصل على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // إنشاء Url بناءً على مسار ملف الإدخال
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // تحديد كائن PdfSaveOptions الافتراضي
      var options = new PdfSaveOptions();

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourceUrl, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, PdfSaveOptions, String) {#convertmhtml_21}

تحويل مصدر MHTML المقدم عبر دفق الإدخال. النتيجة هي ملف pdf تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, PdfSaveOptions options, 
    String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات الإدخال لتحويل MHTML. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) يتيح لك ضبط عملية العرض. للمزيد من المعلومات راجع [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| outputPath | سلسلة | مسار ملف PDF الكامل كناتج تحويل الإخراج. |

## ملاحظات

محول MHTML

غالبًا ما يكون تحويل MHTML إلى PDF مطلوبًا للاستفادة من تنسيق [PDF](https://docs.fileformat.com/pdf/) لمهام محددة. يقدم PDF العديد من الفوائد التي لا تتوفر في الملفات الأخرى. على سبيل المثال، يدعم العديد من البرامج والتطبيقات مستندات PDF؛ ملفات PDF مُحسّنة للطباعة، وهي مثالية لإنشاء نسخ مادية من مستنداتك؛ يمكنك تكوين إعدادات الأمان لملفات PDF - تعطيل الطباعة، التحرير، استخدام التوقيع الإلكتروني، إلخ.

ارجع إلى [article](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/)، حيث ستجد معلومات حول كيفية تحويل MHTML إلى PDF باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) كمعلمات.

تحويل MHTML إلى PDF

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى PDF. لتحويل MHTML إلى PDF، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من بضع خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان Url بعيد كمصدر للتحويل. يمكنك أيضًا استخدام [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) قياسي أو مخصص كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة PDF مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to PDF Converter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf) يقوم بتحويل MHTML إلى PDF بجودة عالية، وسهولة وسرعة. فقط قم بتحميل ملفاتك، تحويلها واحصل على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // تحديد كائن PdfSaveOptions الافتراضي
      var options = new PdfSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, Configuration, PdfSaveOptions, String) {#convertmhtml_37}

تحويل مصدر MHTML المقدم عبر مسار الملف الكامل إلى PDF. النتيجة هي ملف pdf تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    PdfSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML. سيتم دمجه مع مسار الدليل الحالي لتكوين URL مطلق. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) يتيح لك ضبط عملية العرض. للمزيد من المعلومات راجع [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| outputPath | سلسلة | مسار ملف PDF الكامل كناتج تحويل الإخراج. |

## ملاحظات

محول MHTML

غالبًا ما يكون تحويل MHTML إلى PDF مطلوبًا للاستفادة من تنسيق [PDF](https://docs.fileformat.com/pdf/) لمهام محددة. يقدم PDF العديد من الفوائد التي لا تتوفر في الملفات الأخرى. على سبيل المثال، يدعم العديد من البرامج والتطبيقات مستندات PDF؛ ملفات PDF مُحسّنة للطباعة، وهي مثالية لإنشاء نسخ مادية من مستنداتك؛ يمكنك تكوين إعدادات الأمان لملفات PDF - تعطيل الطباعة، التحرير، استخدام التوقيع الإلكتروني، إلخ.

ارجع إلى [article](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/)، حيث ستجد معلومات حول كيفية تحويل MHTML إلى PDF باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) كمعلمات.

تحويل MHTML إلى PDF

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى PDF. لتحويل MHTML إلى PDF، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من بضع خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان Url بعيد كمصدر للتحويل. يمكنك أيضًا استخدام [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) قياسي أو مخصص كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة PDF مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to PDF Converter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf) يقوم بتحويل MHTML إلى PDF بجودة عالية، وسهولة وسرعة. فقط قم بتحميل ملفاتك، تحويلها واحصل على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // تحديد كائن PdfSaveOptions الافتراضي
      var options = new PdfSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, Configuration, PdfSaveOptions, String) {#convertmhtml_5}

تحويل مصدر MHTML المقدم عبر URL. النتيجة هي ملف pdf تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, PdfSaveOptions options, 
    String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) يتيح لك ضبط عملية العرض. للمزيد من المعلومات راجع [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| outputPath | سلسلة | مسار ملف PDF الكامل كناتج تحويل الإخراج. |

## ملاحظات

محول MHTML

غالبًا ما يكون تحويل MHTML إلى PDF مطلوبًا للاستفادة من تنسيق [PDF](https://docs.fileformat.com/pdf/) لمهام محددة. يقدم PDF العديد من الفوائد التي لا تتوفر في الملفات الأخرى. على سبيل المثال، يدعم العديد من البرامج والتطبيقات مستندات PDF؛ ملفات PDF مُحسّنة للطباعة، وهي مثالية لإنشاء نسخ مادية من مستنداتك؛ يمكنك تكوين إعدادات الأمان لملفات PDF - تعطيل الطباعة، التحرير، استخدام التوقيع الإلكتروني، إلخ.

ارجع إلى [article](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/)، حيث ستجد معلومات حول كيفية تحويل MHTML إلى PDF باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) كمعلمات.

تحويل MHTML إلى PDF

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى PDF. لتحويل MHTML إلى PDF، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من بضع خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان Url بعيد كمصدر للتحويل. يمكنك أيضًا استخدام [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) قياسي أو مخصص كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة PDF مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to PDF Converter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf) يقوم بتحويل MHTML إلى PDF بجودة عالية، وسهولة وسرعة. فقط قم بتحميل ملفاتك، تحويلها واحصل على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // إنشاء Url بناءً على مسار ملف الإدخال
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // تحديد كائن PdfSaveOptions الافتراضي
      var options = new PdfSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, PdfSaveOptions, ICreateStreamProvider) {#convertmhtml_28}

تحويل مصدر MHTML المقدم عبر تدفق الإدخال. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Stream stream, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات الإدخال لتحويل MHTML. |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) يتيح لك ضبط عملية العرض. للمزيد من المعلومات راجع [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| provider | ICreateStreamProvider | معروف (انظر [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) أو تنفيذ مخصص لواجهة [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## ملاحظات

محول MHTML

غالبًا ما يكون تحويل MHTML إلى PDF مطلوبًا للاستفادة من تنسيق [PDF](https://docs.fileformat.com/pdf/) لمهام محددة. يقدم PDF العديد من الفوائد التي لا تتوفر في الملفات الأخرى. على سبيل المثال، يدعم العديد من البرامج والتطبيقات مستندات PDF؛ ملفات PDF مُحسّنة للطباعة، وهي مثالية لإنشاء نسخ مادية من مستنداتك؛ يمكنك تكوين إعدادات الأمان لملفات PDF - تعطيل الطباعة، التحرير، استخدام التوقيع الإلكتروني، إلخ.

ارجع إلى [article](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/)، حيث ستجد معلومات حول كيفية تحويل MHTML إلى PDF باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) كمعلمات.

تحويل MHTML إلى PDF

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى PDF. لتحويل MHTML إلى PDF، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من بضع خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان Url بعيد كمصدر للتحويل. يمكنك أيضًا استخدام [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) قياسي أو مخصص كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة PDF مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to PDF Converter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf) يقوم بتحويل MHTML إلى PDF بجودة عالية، وسهولة وسرعة. فقط قم بتحميل ملفاتك، تحويلها واحصل على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // تحديد كائن PdfSaveOptions الافتراضي
      var options = new PdfSaveOptions();

      // بدء عملية التحويل
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, PdfSaveOptions, ICreateStreamProvider) {#convertmhtml_44}

حوّل مصدر MHTML المقدم بمسار الملف الكامل إلى PDF. النتيجة هي بيانات الإخراج التي تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(String sourcePath, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML. سيتم دمجه مع مسار الدليل الحالي لتكوين URL مطلق. |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) يتيح لك ضبط عملية العرض. للمزيد من المعلومات راجع [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

غالبًا ما يكون تحويل MHTML إلى PDF مطلوبًا للاستفادة من تنسيق [PDF](https://docs.fileformat.com/pdf/) لمهام محددة. يقدم PDF العديد من الفوائد التي لا تتوفر في الملفات الأخرى. على سبيل المثال، يدعم العديد من البرامج والتطبيقات مستندات PDF؛ ملفات PDF مُحسّنة للطباعة، وهي مثالية لإنشاء نسخ مادية من مستنداتك؛ يمكنك تكوين إعدادات الأمان لملفات PDF - تعطيل الطباعة، التحرير، استخدام التوقيع الإلكتروني، إلخ.

ارجع إلى [article](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/)، حيث ستجد معلومات حول كيفية تحويل MHTML إلى PDF باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) كمعلمات.

تحويل MHTML إلى PDF

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى PDF. لتحويل MHTML إلى PDF، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من بضع خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان Url بعيد كمصدر للتحويل. يمكنك أيضًا استخدام [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) قياسي أو مخصص كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة PDF مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to PDF Converter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf) يقوم بتحويل MHTML إلى PDF بجودة عالية، وسهولة وسرعة. فقط قم بتحميل ملفاتك، تحويلها واحصل على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // تحديد كائن PdfSaveOptions الافتراضي
      var options = new PdfSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourcePath, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, PdfSaveOptions, ICreateStreamProvider) {#convertmhtml_12}

تحويل مصدر MHTML المقدم عبر URL. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Url sourceUrl, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) يتيح لك ضبط عملية العرض. للمزيد من المعلومات راجع [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

غالبًا ما يكون تحويل MHTML إلى PDF مطلوبًا للاستفادة من تنسيق [PDF](https://docs.fileformat.com/pdf/) لمهام محددة. يقدم PDF العديد من الفوائد التي لا تتوفر في الملفات الأخرى. على سبيل المثال، يدعم العديد من البرامج والتطبيقات مستندات PDF؛ ملفات PDF مُحسّنة للطباعة، وهي مثالية لإنشاء نسخ مادية من مستنداتك؛ يمكنك تكوين إعدادات الأمان لملفات PDF - تعطيل الطباعة، التحرير، استخدام التوقيع الإلكتروني، إلخ.

ارجع إلى [article](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/)، حيث ستجد معلومات حول كيفية تحويل MHTML إلى PDF باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) كمعلمات.

تحويل MHTML إلى PDF

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى PDF. لتحويل MHTML إلى PDF، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من بضع خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان Url بعيد كمصدر للتحويل. يمكنك أيضًا استخدام [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) قياسي أو مخصص كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة PDF مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to PDF Converter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf) يقوم بتحويل MHTML إلى PDF بجودة عالية، وسهولة وسرعة. فقط قم بتحميل ملفاتك، تحويلها واحصل على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // إنشاء Url بناءً على مسار ملف الإدخال
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // تحديد كائن PdfSaveOptions الافتراضي
      var options = new PdfSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourceUrl, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, PdfSaveOptions, ICreateStreamProvider) {#convertmhtml_20}

تحويل مصدر MHTML المقدم عبر تدفق الإدخال. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات الإدخال لتحويل MHTML. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) يتيح لك ضبط عملية العرض. للمزيد من المعلومات راجع [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

غالبًا ما يكون تحويل MHTML إلى PDF مطلوبًا للاستفادة من تنسيق [PDF](https://docs.fileformat.com/pdf/) لمهام محددة. يقدم PDF العديد من الفوائد التي لا تتوفر في الملفات الأخرى. على سبيل المثال، يدعم العديد من البرامج والتطبيقات مستندات PDF؛ ملفات PDF مُحسّنة للطباعة، وهي مثالية لإنشاء نسخ مادية من مستنداتك؛ يمكنك تكوين إعدادات الأمان لملفات PDF - تعطيل الطباعة، التحرير، استخدام التوقيع الإلكتروني، إلخ.

ارجع إلى [article](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/)، حيث ستجد معلومات حول كيفية تحويل MHTML إلى PDF باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) كمعلمات.

تحويل MHTML إلى PDF

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى PDF. لتحويل MHTML إلى PDF، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من بضع خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان Url بعيد كمصدر للتحويل. يمكنك أيضًا استخدام [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) قياسي أو مخصص كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة PDF مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to PDF Converter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf) يقوم بتحويل MHTML إلى PDF بجودة عالية، وسهولة وسرعة. فقط قم بتحميل ملفاتك، تحويلها واحصل على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // تحديد كائن PdfSaveOptions الافتراضي
      var options = new PdfSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, Configuration, PdfSaveOptions, ICreateStreamProvider) {#convertmhtml_36}

حوّل مصدر MHTML المقدم بمسار الملف الكامل إلى PDF. النتيجة هي بيانات الإخراج التي تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    PdfSaveOptions options, ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) يتيح لك ضبط عملية العرض. للمزيد من المعلومات راجع [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

غالبًا ما يكون تحويل MHTML إلى PDF مطلوبًا للاستفادة من تنسيق [PDF](https://docs.fileformat.com/pdf/) لمهام محددة. يقدم PDF العديد من الفوائد التي لا تتوفر في الملفات الأخرى. على سبيل المثال، يدعم العديد من البرامج والتطبيقات مستندات PDF؛ ملفات PDF مُحسّنة للطباعة، وهي مثالية لإنشاء نسخ مادية من مستنداتك؛ يمكنك تكوين إعدادات الأمان لملفات PDF - تعطيل الطباعة، التحرير، استخدام التوقيع الإلكتروني، إلخ.

ارجع إلى [article](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/)، حيث ستجد معلومات حول كيفية تحويل MHTML إلى PDF باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) كمعلمات.

تحويل MHTML إلى PDF

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى PDF. لتحويل MHTML إلى PDF، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من بضع خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان Url بعيد كمصدر للتحويل. يمكنك أيضًا استخدام [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) قياسي أو مخصص كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة PDF مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to PDF Converter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf) يقوم بتحويل MHTML إلى PDF بجودة عالية، وسهولة وسرعة. فقط قم بتحميل ملفاتك، تحويلها واحصل على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // تحديد كائن PdfSaveOptions الافتراضي
      var options = new PdfSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, Configuration, PdfSaveOptions, ICreateStreamProvider) {#convertmhtml_4}

تحويل مصدر MHTML المقدم عبر [`URL`](../../../com.aspose.html/url/). النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) يتيح لك ضبط عملية العرض. للمزيد من المعلومات راجع [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

غالبًا ما يكون تحويل MHTML إلى PDF مطلوبًا للاستفادة من تنسيق [PDF](https://docs.fileformat.com/pdf/) لمهام محددة. يقدم PDF العديد من الفوائد التي لا تتوفر في الملفات الأخرى. على سبيل المثال، يدعم العديد من البرامج والتطبيقات مستندات PDF؛ ملفات PDF مُحسّنة للطباعة، وهي مثالية لإنشاء نسخ مادية من مستنداتك؛ يمكنك تكوين إعدادات الأمان لملفات PDF - تعطيل الطباعة، التحرير، استخدام التوقيع الإلكتروني، إلخ.

ارجع إلى [article](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/)، حيث ستجد معلومات حول كيفية تحويل MHTML إلى PDF باستخدام طرق ConvertMHTML() من فئة [`Converter`](../) وكيفية تطبيق [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) كمعلمات.

تحويل MHTML إلى PDF

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى PDF. لتحويل MHTML إلى PDF، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من بضع خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان Url بعيد كمصدر للتحويل. يمكنك أيضًا استخدام [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) قياسي أو مخصص كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) بإعدادات محددة أو افتراضية. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة PDF مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to PDF Converter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf) يقوم بتحويل MHTML إلى PDF بجودة عالية، وسهولة وسرعة. فقط قم بتحميل ملفاتك، تحويلها واحصل على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // إنشاء Url بناءً على مسار ملف الإدخال
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // تحديد كائن PdfSaveOptions الافتراضي
      var options = new PdfSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, ImageSaveOptions, String) {#convertmhtml_27}

تحويل مصدر MHTML المقدم عبر دفق الإدخال إلى صورة. النتيجة هي ملف صورة تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Stream stream, ImageSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات الإدخال لتحويل MHTML. |
| options | ImageSaveOptions | استخدام كائن [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) يتيح لك ضبط عملية التصيير. يمكنك تحديد [حجم الصفحة](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [الهوامش](../../../com.aspose.html.drawing/page/margin/), [نوع وسائط CSS](../../../com.aspose.html.rendering/mediatype/), إلخ. |
| outputPath | سلسلة | مسار ملف الصورة الكامل كناتج التحويل. |

## ملاحظات

محول MHTML

الملفات ذات امتداد [MHTML](https://docs.fileformat.com/web/mhtml/) تمثل صيغة أرشيف صفحة ويب يمكن لعدد من التطبيقات المختلفة إنشاؤها. تُعرف الصيغة بصيغة الأرشيف لأنها تحفظ كود HTML للويب والموارد المرتبطة به في ملف واحد. تشمل هذه الموارد أي شيء مرتبط بصفحة الويب مثل الصور، التطبيقات الصغيرة، الرسوم المتحركة، ملفات الصوت وما إلى ذلك. يمكن فتح ملفات MHTML في مجموعة متنوعة من التطبيقات مثل Internet Explorer وMicrosoft Word. المواصفات الفعلية للصيغة مفصلة في [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557).

ارجع إلى المقالة حيث تجد معلومات حول كيفية تحويل MHTML إلى صور بصيغ مختلفة باستخدام طرق ConvertMHTML() في فئة Converter وكيفية تطبيق معلمات [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى صورة

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى صور. الصيغ المدعومة هي [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) و[TIFF](https://docs.fileformat.com/image/tiff/). لتحويل MHTML إلى صورة، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) بعيد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص كمصدر. نتيجة التحويل. حدد مسار ملف الإخراج للنتيجة أو استخدم تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) المعروفة أو المخصصة كذاكرة مؤقتة للبيانات. أنشئ كائنًا جديدًا من [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) بإعدادات محددة أو افتراضية. الصيغة الافتراضية للصورة هي PNG. يمكنك أيضًا إضافة التكوين كمعامل خيار. استخدم طريقة ConvertMHTML() من فئة Converter لحفظ MHTML كنتيجة صورة مع ثلاثة أو أكثر من المعلمات حسب سيناريو المستخدم. محول MHTML عبر الإنترنت

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to JPEG Converter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) يقوم بتحويل MHTML إلى ملف jpeg بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.jpg");

      // حدد كائن ImageSaveOptions الافتراضي
      var options = new ImageSaveOptions(ImageFormat.Jpeg);

      // بدء عملية التحويل
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, ImageSaveOptions, String) {#convertmhtml_43}

تحويل مصدر MHTML المقدم عبر مسار الملف الكامل. النتيجة هي ملف صورة تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(String sourcePath, ImageSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| options | ImageSaveOptions | استخدام كائن [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) يتيح لك ضبط عملية التصيير. يمكنك تحديد [حجم الصفحة](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [الهوامش](../../../com.aspose.html.drawing/page/margin/), [نوع وسائط CSS](../../../com.aspose.html.rendering/mediatype/), إلخ. |
| outputPath | سلسلة | مسار ملف الصورة الكامل كناتج التحويل. |

## ملاحظات

محول MHTML

الملفات ذات امتداد [MHTML](https://docs.fileformat.com/web/mhtml/) تمثل صيغة أرشيف صفحة ويب يمكن لعدد من التطبيقات المختلفة إنشاؤها. تُعرف الصيغة بصيغة الأرشيف لأنها تحفظ كود HTML للويب والموارد المرتبطة به في ملف واحد. تشمل هذه الموارد أي شيء مرتبط بصفحة الويب مثل الصور، التطبيقات الصغيرة، الرسوم المتحركة، ملفات الصوت وما إلى ذلك. يمكن فتح ملفات MHTML في مجموعة متنوعة من التطبيقات مثل Internet Explorer وMicrosoft Word. المواصفات الفعلية للصيغة مفصلة في [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557).

ارجع إلى المقالة حيث تجد معلومات حول كيفية تحويل MHTML إلى صور بصيغ مختلفة باستخدام طرق ConvertMHTML() في فئة Converter وكيفية تطبيق معلمات [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى صورة

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى صور. الصيغ المدعومة هي [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) و[TIFF](https://docs.fileformat.com/image/tiff/). لتحويل MHTML إلى صورة، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص محدد كمصدر.

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to JPEG Converter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) يقوم بتحويل MHTML إلى ملف jpeg بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.jpg");

      // حدد كائن ImageSaveOptions الافتراضي
      var options = new ImageSaveOptions(ImageFormat.Jpeg);

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, ImageSaveOptions, String) {#convertmhtml_11}

تحويل مصدر MHTML المقدم عبر URL. النتيجة هي ملف صورة تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Url sourceUrl, ImageSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| options | ImageSaveOptions | استخدام كائن [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) يتيح لك ضبط عملية التصيير. يمكنك تحديد [حجم الصفحة](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [الهوامش](../../../com.aspose.html.drawing/page/margin/), [نوع وسائط CSS](../../../com.aspose.html.rendering/mediatype/), إلخ. |
| outputPath | سلسلة | مسار ملف الصورة الكامل كناتج التحويل. |

## ملاحظات

محول MHTML

الملفات ذات امتداد [MHTML](https://docs.fileformat.com/web/mhtml/) تمثل صيغة أرشيف صفحة ويب يمكن لعدد من التطبيقات المختلفة إنشاؤها. تُعرف الصيغة بصيغة الأرشيف لأنها تحفظ كود HTML للويب والموارد المرتبطة به في ملف واحد. تشمل هذه الموارد أي شيء مرتبط بصفحة الويب مثل الصور، التطبيقات الصغيرة، الرسوم المتحركة، ملفات الصوت وما إلى ذلك. يمكن فتح ملفات MHTML في مجموعة متنوعة من التطبيقات مثل Internet Explorer وMicrosoft Word. المواصفات الفعلية للصيغة مفصلة في [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557).

ارجع إلى المقالة حيث تجد معلومات حول كيفية تحويل MHTML إلى صور بصيغ مختلفة باستخدام طرق ConvertMHTML() في فئة Converter وكيفية تطبيق معلمات [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى صورة

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى صور. الصيغ المدعومة هي [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) و[TIFF](https://docs.fileformat.com/image/tiff/). لتحويل MHTML إلى صورة، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص محدد كمصدر.

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to JPEG Converter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) يقوم بتحويل MHTML إلى ملف jpeg بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // إنشاء Url بناءً على مسار ملف الإدخال
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.jpg");

      // حدد كائن ImageSaveOptions الافتراضي
      var options = new ImageSaveOptions(ImageFormat.Jpeg);

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourceUrl, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, ImageSaveOptions, String) {#convertmhtml_19}

تحويل مصدر MHTML المقدم عبر دفق الإدخال إلى صورة. النتيجة هي ملف صورة تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, 
    ImageSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات الإدخال لتحويل MHTML. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | ImageSaveOptions | استخدام كائن [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) يتيح لك ضبط عملية التصيير. يمكنك تحديد [حجم الصفحة](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [الهوامش](../../../com.aspose.html.drawing/page/margin/), [نوع وسائط CSS](../../../com.aspose.html.rendering/mediatype/), إلخ. |
| outputPath | سلسلة | مسار ملف الصورة الكامل كناتج التحويل. |

## ملاحظات

محول MHTML

الملفات ذات امتداد [MHTML](https://docs.fileformat.com/web/mhtml/) تمثل صيغة أرشيف صفحة ويب يمكن لعدد من التطبيقات المختلفة إنشاؤها. تُعرف الصيغة بصيغة الأرشيف لأنها تحفظ كود HTML للويب والموارد المرتبطة به في ملف واحد. تشمل هذه الموارد أي شيء مرتبط بصفحة الويب مثل الصور، التطبيقات الصغيرة، الرسوم المتحركة، ملفات الصوت وما إلى ذلك. يمكن فتح ملفات MHTML في مجموعة متنوعة من التطبيقات مثل Internet Explorer وMicrosoft Word. المواصفات الفعلية للصيغة مفصلة في [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557).

ارجع إلى المقالة حيث تجد معلومات حول كيفية تحويل MHTML إلى صور بصيغ مختلفة باستخدام طرق ConvertMHTML() في فئة Converter وكيفية تطبيق معلمات [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى صورة

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى صور. الصيغ المدعومة هي [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) و[TIFF](https://docs.fileformat.com/image/tiff/). لتحويل MHTML إلى صورة، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص محدد كمصدر.

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to JPEG Converter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) يقوم بتحويل MHTML إلى ملف jpeg بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.png");

      // حدد كائن ImageSaveOptions الافتراضي
      var options = new ImageSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, Configuration, ImageSaveOptions, String) {#convertmhtml_35}

تحويل مصدر MHTML المقدم عبر مسار الملف الكامل. النتيجة هي ملف صورة تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    ImageSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | ImageSaveOptions | استخدام كائن [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) يتيح لك ضبط عملية التصيير. يمكنك تحديد [حجم الصفحة](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [الهوامش](../../../com.aspose.html.drawing/page/margin/), [نوع وسائط CSS](../../../com.aspose.html.rendering/mediatype/), إلخ. |
| outputPath | سلسلة | مسار ملف الصورة الكامل كناتج التحويل. |

## ملاحظات

محول MHTML

الملفات ذات امتداد [MHTML](https://docs.fileformat.com/web/mhtml/) تمثل صيغة أرشيف صفحة ويب يمكن لعدد من التطبيقات المختلفة إنشاؤها. تُعرف الصيغة بصيغة الأرشيف لأنها تحفظ كود HTML للويب والموارد المرتبطة به في ملف واحد. تشمل هذه الموارد أي شيء مرتبط بصفحة الويب مثل الصور، التطبيقات الصغيرة، الرسوم المتحركة، ملفات الصوت وما إلى ذلك. يمكن فتح ملفات MHTML في مجموعة متنوعة من التطبيقات مثل Internet Explorer وMicrosoft Word. المواصفات الفعلية للصيغة مفصلة في [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557).

ارجع إلى المقالة حيث تجد معلومات حول كيفية تحويل MHTML إلى صور بصيغ مختلفة باستخدام طرق ConvertMHTML() في فئة Converter وكيفية تطبيق معلمات [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى صورة

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى صور. الصيغ المدعومة هي [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) و[TIFF](https://docs.fileformat.com/image/tiff/). لتحويل MHTML إلى صورة، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص محدد كمصدر.

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to JPEG Converter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) يقوم بتحويل MHTML إلى ملف jpeg بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.png");

      // حدد كائن ImageSaveOptions الافتراضي
      var options = new ImageSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, Configuration, ImageSaveOptions, String) {#convertmhtml_3}

تحويل مصدر MHTML المقدم عبر URL. النتيجة هي ملف صورة تم إنشاؤه بواسطة مسار ملف الإخراج.

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, 
    ImageSaveOptions options, String outputPath)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | ImageSaveOptions | استخدام كائن [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) يتيح لك ضبط عملية التصيير. يمكنك تحديد [حجم الصفحة](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [الهوامش](../../../com.aspose.html.drawing/page/margin/), [نوع وسائط CSS](../../../com.aspose.html.rendering/mediatype/), إلخ. |
| outputPath | سلسلة | مسار ملف الصورة الكامل كناتج التحويل. |

## ملاحظات

محول MHTML

الملفات ذات امتداد [MHTML](https://docs.fileformat.com/web/mhtml/) تمثل صيغة أرشيف صفحة ويب يمكن لعدد من التطبيقات المختلفة إنشاؤها. تُعرف الصيغة بصيغة الأرشيف لأنها تحفظ كود HTML للويب والموارد المرتبطة به في ملف واحد. تشمل هذه الموارد أي شيء مرتبط بصفحة الويب مثل الصور، التطبيقات الصغيرة، الرسوم المتحركة، ملفات الصوت وما إلى ذلك. يمكن فتح ملفات MHTML في مجموعة متنوعة من التطبيقات مثل Internet Explorer وMicrosoft Word. المواصفات الفعلية للصيغة مفصلة في [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557).

ارجع إلى المقالة حيث تجد معلومات حول كيفية تحويل MHTML إلى صور بصيغ مختلفة باستخدام طرق ConvertMHTML() في فئة Converter وكيفية تطبيق معلمات [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى صورة

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى صور. الصيغ المدعومة هي [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) و[TIFF](https://docs.fileformat.com/image/tiff/). لتحويل MHTML إلى صورة، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص محدد كمصدر.

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to JPEG Converter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) يقوم بتحويل MHTML إلى ملف jpeg بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // إنشاء Url بناءً على مسار ملف الإدخال
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result.png");

      // حدد كائن ImageSaveOptions الافتراضي
      var options = new ImageSaveOptions();

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, ImageSaveOptions, ICreateStreamProvider) {#convertmhtml_26}

تحويل مصدر MHTML المقدم عبر تدفق الإدخال. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Stream stream, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات الإدخال لتحويل MHTML. |
| options | ImageSaveOptions | استخدام كائن [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) يتيح لك ضبط عملية التصيير. يمكنك تحديد [حجم الصفحة](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [الهوامش](../../../com.aspose.html.drawing/page/margin/), [نوع وسائط CSS](../../../com.aspose.html.rendering/mediatype/), إلخ. |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

الملفات ذات امتداد [MHTML](https://docs.fileformat.com/web/mhtml/) تمثل صيغة أرشيف صفحة ويب يمكن لعدد من التطبيقات المختلفة إنشاؤها. تُعرف الصيغة بصيغة الأرشيف لأنها تحفظ كود HTML للويب والموارد المرتبطة به في ملف واحد. تشمل هذه الموارد أي شيء مرتبط بصفحة الويب مثل الصور، التطبيقات الصغيرة، الرسوم المتحركة، ملفات الصوت وما إلى ذلك. يمكن فتح ملفات MHTML في مجموعة متنوعة من التطبيقات مثل Internet Explorer وMicrosoft Word. المواصفات الفعلية للصيغة مفصلة في [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557).

ارجع إلى المقالة حيث تجد معلومات حول كيفية تحويل MHTML إلى صور بصيغ مختلفة باستخدام طرق ConvertMHTML() في فئة Converter وكيفية تطبيق معلمات [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى صورة

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى صور. الصيغ المدعومة هي [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) و[TIFF](https://docs.fileformat.com/image/tiff/). لتحويل MHTML إلى صورة، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص محدد كمصدر.

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to JPEG Converter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) يقوم بتحويل MHTML إلى ملف jpeg بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // حدد كائن ImageSaveOptions الافتراضي
      var options = new ImageSaveOptions();

      // بدء عملية التحويل
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, ImageSaveOptions, ICreateStreamProvider) {#convertmhtml_42}

تحويل مصدر MHTML المقدم بمسار ملف كامل إلى صورة. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(String sourcePath, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| options | ImageSaveOptions | استخدام كائن [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) يتيح لك ضبط عملية التصيير. يمكنك تحديد [حجم الصفحة](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [الهوامش](../../../com.aspose.html.drawing/page/margin/), [نوع وسائط CSS](../../../com.aspose.html.rendering/mediatype/), إلخ. |
| provider | ICreateStreamProvider | معروف (انظر [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) أو تنفيذ مخصص لواجهة [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## ملاحظات

محول MHTML

الملفات ذات امتداد [MHTML](https://docs.fileformat.com/web/mhtml/) تمثل صيغة أرشيف صفحة ويب يمكن لعدد من التطبيقات المختلفة إنشاؤها. تُعرف الصيغة بصيغة الأرشيف لأنها تحفظ كود HTML للويب والموارد المرتبطة به في ملف واحد. تشمل هذه الموارد أي شيء مرتبط بصفحة الويب مثل الصور، التطبيقات الصغيرة، الرسوم المتحركة، ملفات الصوت وما إلى ذلك. يمكن فتح ملفات MHTML في مجموعة متنوعة من التطبيقات مثل Internet Explorer وMicrosoft Word. المواصفات الفعلية للصيغة مفصلة في [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557).

ارجع إلى المقالة حيث تجد معلومات حول كيفية تحويل MHTML إلى صور بصيغ مختلفة باستخدام طرق ConvertMHTML() في فئة Converter وكيفية تطبيق معلمات [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى صورة

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى صور. الصيغ المدعومة هي [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) و[TIFF](https://docs.fileformat.com/image/tiff/). لتحويل MHTML إلى صورة، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص محدد كمصدر.

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to JPEG Converter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) يقوم بتحويل MHTML إلى ملف jpeg بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // حدد كائن ImageSaveOptions الافتراضي
      var options = new ImageSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourcePath, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, ImageSaveOptions, ICreateStreamProvider) {#convertmhtml_10}

تحويل مصدر MHTML المقدم عبر URL. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Url sourceUrl, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| options | ImageSaveOptions | استخدام كائن [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) يتيح لك ضبط عملية التصيير. يمكنك تحديد [حجم الصفحة](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [الهوامش](../../../com.aspose.html.drawing/page/margin/), [نوع وسائط CSS](../../../com.aspose.html.rendering/mediatype/), إلخ. |
| provider | ICreateStreamProvider | معروف (انظر [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) أو تنفيذ مخصص لواجهة [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## ملاحظات

محول MHTML

الملفات ذات امتداد [MHTML](https://docs.fileformat.com/web/mhtml/) تمثل صيغة أرشيف صفحة ويب يمكن لعدد من التطبيقات المختلفة إنشاؤها. تُعرف الصيغة بصيغة الأرشيف لأنها تحفظ كود HTML للويب والموارد المرتبطة به في ملف واحد. تشمل هذه الموارد أي شيء مرتبط بصفحة الويب مثل الصور، التطبيقات الصغيرة، الرسوم المتحركة، ملفات الصوت وما إلى ذلك. يمكن فتح ملفات MHTML في مجموعة متنوعة من التطبيقات مثل Internet Explorer وMicrosoft Word. المواصفات الفعلية للصيغة مفصلة في [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557).

ارجع إلى المقالة حيث تجد معلومات حول كيفية تحويل MHTML إلى صور بصيغ مختلفة باستخدام طرق ConvertMHTML() في فئة Converter وكيفية تطبيق معلمات [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى صورة

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى صور. الصيغ المدعومة هي [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) و[TIFF](https://docs.fileformat.com/image/tiff/). لتحويل MHTML إلى صورة، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص محدد كمصدر.

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to JPEG Converter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) يقوم بتحويل MHTML إلى ملف jpeg بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // إنشاء Url بناءً على مسار ملف الإدخال
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // حدد كائن ImageSaveOptions الافتراضي
      var options = new ImageSaveOptions(ImageFormat.Tiff);

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل
      Converter.ConvertMHTML(sourceUrl, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, ImageSaveOptions, ICreateStreamProvider) {#convertmhtml_18}

تحويل مصدر MHTML المقدم عبر تدفق الإدخال. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, 
    ImageSaveOptions options, ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| التدفق | Stream | تدفق بيانات الإدخال لتحويل MHTML. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | ImageSaveOptions | استخدام كائن [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) يتيح لك ضبط عملية التصيير. يمكنك تحديد [حجم الصفحة](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [الهوامش](../../../com.aspose.html.drawing/page/margin/), [نوع وسائط CSS](../../../com.aspose.html.rendering/mediatype/), إلخ. |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

الملفات ذات امتداد [MHTML](https://docs.fileformat.com/web/mhtml/) تمثل صيغة أرشيف صفحة ويب يمكن لعدد من التطبيقات المختلفة إنشاؤها. تُعرف الصيغة بصيغة الأرشيف لأنها تحفظ كود HTML للويب والموارد المرتبطة به في ملف واحد. تشمل هذه الموارد أي شيء مرتبط بصفحة الويب مثل الصور، التطبيقات الصغيرة، الرسوم المتحركة، ملفات الصوت وما إلى ذلك. يمكن فتح ملفات MHTML في مجموعة متنوعة من التطبيقات مثل Internet Explorer وMicrosoft Word. المواصفات الفعلية للصيغة مفصلة في [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557).

ارجع إلى المقالة حيث تجد معلومات حول كيفية تحويل MHTML إلى صور بصيغ مختلفة باستخدام طرق ConvertMHTML() في فئة Converter وكيفية تطبيق معلمات [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى صورة

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى صور. الصيغ المدعومة هي [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) و[TIFF](https://docs.fileformat.com/image/tiff/). لتحويل MHTML إلى صورة، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص محدد كمصدر.

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to JPEG Converter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) يقوم بتحويل MHTML إلى ملف jpeg بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // حدد كائن ImageSaveOptions الافتراضي
      var options = new ImageSaveOptions();

      // بدء عملية التحويل
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, Configuration, ImageSaveOptions, ICreateStreamProvider) {#convertmhtml_34}

تحويل مصدر MHTML المقدم بمسار ملف كامل إلى صورة. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    ImageSaveOptions options, ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourcePath | سلسلة | مسار ملف مصدر MHTML الكامل. |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | ImageSaveOptions | استخدام كائن [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) يتيح لك ضبط عملية التصيير. يمكنك تحديد [حجم الصفحة](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [الهوامش](../../../com.aspose.html.drawing/page/margin/), [نوع وسائط CSS](../../../com.aspose.html.rendering/mediatype/), إلخ. |
| provider | ICreateStreamProvider | تنفيذ الـ [` interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

الملفات ذات امتداد [MHTML](https://docs.fileformat.com/web/mhtml/) تمثل صيغة أرشيف صفحة ويب يمكن لعدد من التطبيقات المختلفة إنشاؤها. تُعرف الصيغة بصيغة الأرشيف لأنها تحفظ كود HTML للويب والموارد المرتبطة به في ملف واحد. تشمل هذه الموارد أي شيء مرتبط بصفحة الويب مثل الصور، التطبيقات الصغيرة، الرسوم المتحركة، ملفات الصوت وما إلى ذلك. يمكن فتح ملفات MHTML في مجموعة متنوعة من التطبيقات مثل Internet Explorer وMicrosoft Word. المواصفات الفعلية للصيغة مفصلة في [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557).

ارجع إلى المقالة حيث تجد معلومات حول كيفية تحويل MHTML إلى صور بصيغ مختلفة باستخدام طرق ConvertMHTML() في فئة Converter وكيفية تطبيق معلمات [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى صورة

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى صور. الصيغ المدعومة هي [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) و[TIFF](https://docs.fileformat.com/image/tiff/). لتحويل MHTML إلى صورة، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص محدد كمصدر.

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to JPEG Converter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) يقوم بتحويل MHTML إلى ملف jpeg بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج في بضع ثوانٍ!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // حدد كائن ImageSaveOptions الافتراضي
      var options = new ImageSaveOptions();

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, Configuration, ImageSaveOptions, ICreateStreamProvider) {#convertmhtml_2}

تحويل مصدر MHTML المقدم عبر URL. النتيجة هي بيانات إخراج تم تشكيلها بواسطة تنفيذ واجهة [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, 
    ImageSaveOptions options, ICreateStreamProvider provider)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| sourceUrl | Url | URL لمستند مصدر MHTML - يوفر تمثيل كائن لمعرف عالمي (URL). |
| configuration | Configuration | تكوين البيئة. يمثل كائن السياق [`configuration`](../../../com.aspose.html/configuration/) الذي يُستخدم لإعداد إعدادات البيئة للتطبيق. |
| options | ImageSaveOptions | استخدام كائن [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) يتيح لك ضبط عملية التصيير. يمكنك تحديد [حجم الصفحة](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [الهوامش](../../../com.aspose.html.drawing/page/margin/), [نوع وسائط CSS](../../../com.aspose.html.rendering/mediatype/), إلخ. |
| provider | ICreateStreamProvider | تنفيذ الـ [`interface`](../../../com.aspose.html.io/icreatestreamprovider/)، والذي سيُستخدم للحصول على تدفق إخراج. |

## ملاحظات

محول MHTML

الملفات ذات امتداد [MHTML](https://docs.fileformat.com/web/mhtml/) تمثل صيغة أرشيف صفحة ويب يمكن لعدد من التطبيقات المختلفة إنشاؤها. تُعرف الصيغة بصيغة الأرشيف لأنها تحفظ كود HTML للويب والموارد المرتبطة به في ملف واحد. تشمل هذه الموارد أي شيء مرتبط بصفحة الويب مثل الصور، التطبيقات الصغيرة، الرسوم المتحركة، ملفات الصوت وما إلى ذلك. يمكن فتح ملفات MHTML في مجموعة متنوعة من التطبيقات مثل Internet Explorer وMicrosoft Word. المواصفات الفعلية للصيغة مفصلة في [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557).

ارجع إلى المقالة حيث تجد معلومات حول كيفية تحويل MHTML إلى صور بصيغ مختلفة باستخدام طرق ConvertMHTML() في فئة Converter وكيفية تطبيق معلمات [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) و[`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

تحويل MHTML إلى صورة

توفر فئة Converter بعض التحويلات الخاصة بـ MHTML إلى صور. الصيغ المدعومة هي [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) و[TIFF](https://docs.fileformat.com/image/tiff/). لتحويل MHTML إلى صورة، يجب عليك اتباع أحد السيناريوهات البسيطة التي تتكون من عدة خطوات:

مصدر التحويل. اكتشف ملف MHTML (.mht) محلي موجود أو عنوان [`Url`](../../../com.aspose.html/url/) عن بُعد كمصدر للتحويل. يمكنك أيضًا استخدام تدفق قياسي أو مخصص محدد كمصدر.

توفر Aspose.HTML محولًا مجانيًا عبر الإنترنت لـ [MHTML to JPEG Converter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) يقوم بتحويل MHTML إلى ملف jpeg بجودة عالية، بسهولة وسرعة. ما عليك سوى تحميل ملفاتك، تحويلها والحصول على النتائج في بضع ثوانٍ!

الكود المصدري

يمكنك تنزيل الأمثلة الكاملة وملفات البيانات من [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## أمثلة

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // إنشاء Url بناءً على مسار ملف الإدخال
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // إنشاء مسار ملف النتيجة
      var resultPath = Path.Combine(OutputFolder, "result");

      // حدد كائن ImageSaveOptions الافتراضي
      var options = new ImageSaveOptions(ImageFormat.Bmp);

      // استخدام أحد تطبيقات ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // بدء عملية التحويل باستخدام التكوين الافتراضي
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### انظر أيضًا

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)
