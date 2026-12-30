---
title: "com.aspose.html.dom.css"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "يوفر واجهات لـ DOM Level 2 Style Specification. Cascading Style Sheets CSS هي لغة أوراق الأنماط التي تسمح للمؤلفين والمستخدمين بإرفاق الأنماط مثل الخطوط والمسافات إلى المستندات المهيكلة مثل مستندات HTML وتطبيقات XML. تدعم أوراق الأنماط الخاصة بالوسائط بحيث يمكن للمؤلفين تخصيص عرض مستنداتهم للمتصفحات البصرية، الأجهزة السمعية، الطابعات، أجهزة برايل، الأجهزة المحمولة، إلخ. كما تدعم تموضع المحتوى وميزات تخطيط الجداول للتعريب وبعض الخصائص المتعلقة بواجهة المستخدم. من خلال فصل نمط العرض للمستندات عن محتواها، يبسط CSS إنشاء الويب وصيانة المواقع."
type: docs

url: /ar/java/com.aspose.html.dom.css/
---
توفر واجهات لمواصفات نمط المستوى 2 من DOM. تُعد أوراق الأنماط المتتالية (CSS) لغة أوراق أنماط تسمح للمؤلفين والمستخدمين بإرفاق الأنماط (مثل الخطوط والمسافات) بالمستندات المهيكلة (مثل مستندات HTML وتطبيقات XML). تدعم أوراق الأنماط المتخصصة للوسائط بحيث يمكن للمؤلفين تخصيص عرض مستنداتهم للمتصفحات البصرية، الأجهزة السمعية، الطابعات، أجهزة برايل، الأجهزة المحمولة، إلخ. كما تدعم تموضع المحتوى، تخطيط الجداول، ميزات للتعريب وبعض الخصائص المتعلقة بواجهة المستخدم. من خلال فصل نمط عرض المستندات عن محتواها، تُبسّط CSS عملية إنشاء الويب وصيانة المواقع.

## الفئات

| فئة | الوصف |
| --- | --- |
| [Counter](./counter/) | تُستخدم واجهة Counter لتمثيل أي قيمة عدّاد أو قيمة دالة العدّادات. تعكس هذه الواجهة القيم في خاصية النمط الأساسية. |
| [CSSPrimitiveValue](./cssprimitivevalue/) | تستمد واجهة CSSPrimitiveValue من واجهة CSSValue وتمثل القيمة المحسوبة الحالية لخاصية CSS. |
| [CSSValue](./cssvalue/) | يمثل قيمة بسيطة أو مركبة. كائن CSSValue يظهر فقط في سياق خاصية CSS. |
| [CSSValueList](./cssvaluelist/) | توفر واجهة CSSValueList تجريد مجموعة مرتبة من قيم CSS. |
| [Rect](./rect/) | تُستخدم واجهة Rect لتمثيل أي قيمة مستطيلة. تعكس هذه الواجهة القيم في خاصية النمط الأساسية. وبالتالي، التعديلات التي تُجرى على كائنات [`CSSPrimitiveValue`](../com.aspose.html.dom.css/cssprimitivevalue/) تُعدِّل خاصية النمط. |
| [RGBColor](./rgbcolor/) | تُستخدم واجهة RGBColor لتمثيل أي قيمة لون RGB. تعكس هذه الواجهة القيم في خاصية النمط الأساسية. وبالتالي، التعديلات التي تُجرى على كائنات CSSPrimitiveValue تُعدِّل خاصية النمط. |
## الواجهات

| واجهة | الوصف |
| --- | --- |
| [ICSS2Properties](./icss2properties/) | تمثل واجهة CSS2Properties آلية مريحة لاسترجاع وتعيين الخصائص داخل [`CSSStyleDeclaration`](../com.aspose.html.dom.css/icssstyledeclaration/). تتطابق سمات هذه الواجهة مع جميع الخصائص المحددة في CSS2. الحصول على سمة من هذه الواجهة يعادل استدعاء طريقة getPropertyValue لواجهة [`CSSStyleDeclaration`](../com.aspose.html.dom.css/icssstyledeclaration/). تعيين سمة في هذه الواجهة يعادل استدعاء طريقة setProperty لواجهة [`CSSStyleDeclaration`](../com.aspose.html.dom.css/icssstyledeclaration/). |
| [ICSSCharsetRule](./icsscharsetrule/) | تمثل واجهة CSSCharsetRule قاعدة @charset في ورقة أنماط CSS. قيمة خاصية الترميز لا تؤثر على ترميز بيانات النص في كائنات DOM؛ هذا الترميز دائمًا UTF-16. بعد تحميل ورقة الأنماط، تكون قيمة خاصية الترميز هي القيمة الموجودة في قاعدة @charset. إذا لم توجد قاعدة @charset في المستند الأصلي، فلن يتم إنشاء CSSCharsetRule. قد تُستخدم قيمة خاصية الترميز أيضًا كإشارة للترميز المستخدم عند تسلسل ورقة الأنماط. |
| [ICSSCounterStyleRule](./icsscounterstylerule/) | واجهة CSSCounterStyleRule تمثل قاعدة @counter-style التي تسمح للمؤلفين بتعريف نمط عدّ مخصص. |
| [ICSSFontFaceRule](./icssfontfacerule/) | واجهة CSSFontFaceRule تمثل قاعدة @font-face في ورقة أنماط CSS. تُستخدم قاعدة @font-face للاحتفاظ بمجموعة من أوصاف الخطوط. |
| [ICSSImportRule](./icssimportrule/) | واجهة CSSImportRule تمثل قاعدة @import داخل ورقة أنماط CSS. تُستخدم قاعدة @import لاستيراد قواعد الأنماط من أوراق أنماط أخرى. |
| [ICSSKeyframeRule](./icsskeyframerule/) | واجهة [`CSSKeyframeRule`](../com.aspose.html.dom.css/icsskeyframerule/) تصف كائنًا يمثل مجموعة من الأنماط لإطار مفتاح معين. يتطابق مع محتويات إطار مفتاح واحد لقاعدة @keyframes. |
| [ICSSKeyframesRule](./icsskeyframesrule/) | خاصية name في واجهة CSSKeyframeRule تحصل على اسم الرسوم المتحركة وتضبطه كما يُستخدم في خاصية animation-name. |
| [ICSSMarginRule](./icssmarginrule/) | واجهة CSSMarginRule تمثل قاعدة هامش (مثل @top-left) في قاعدة @page. |
| [ICSSMediaRule](./icssmediarule/) | واجهة CSSMediaRule تمثل قاعدة @media في ورقة أنماط CSS. يمكن استخدام قاعدة @media لتحديد قواعد الأنماط لأنواع وسائط معينة. |
| [ICSSPageRule](./icsspagerule/) | واجهة CSSPageRule تمثل قاعدة @page داخل ورقة أنماط CSS. تُستخدم قاعدة @page لتحديد أبعاد، اتجاه، هوامش، إلخ لصندوق الصفحة للوسائط المرقّمة. |
| [ICSSRule](./icssrule/) | واجهة CSSRule هي الواجهة الأساسية المجردة لأي نوع من بيانات CSS. يشمل ذلك مجموعات القواعد والقواعد الخاصة. من المتوقع أن تحتفظ أي تنفيذ بجميع القواعد المحددة في ورقة أنماط CSS، حتى إذا لم يتعرف المحلل على القاعدة. القواعد غير المعروفة تم تمثيلها باستخدام الواجهة. |
| [ICSSRuleList](./icssrulelist/) | قائمة CSSRuleList تمثل مجموعة مرتبة من كائنات [`CSSRule`](../com.aspose.html.dom.css/icssrule/) للقراءة فقط. |
| [ICSSStyleDeclaration](./icssstyledeclaration/) | واجهة CSSStyleDeclaration تمثل كائنًا هو كتلة إعلان CSS، وتكشف عن معلومات الأنماط ومجموعة متنوعة من الأساليب والخصائص المتعلقة بالأنماط. |
| [ICSSStyleRule](./icssstylerule/) | واجهة CSSStyleRule تمثل قاعدة نمط CSS واحدة. يجب أن تُعيد خاصية selectorText عند القراءة نتيجة تسلسل مجموعة المحددات المرتبطة. |
| [ICSSStyleSheet](./icssstylesheet/) | واجهة CSSStyleSheet تمثل ورقة أنماط CSS واحدة، وتتيح لك فحص وتعديل قائمة القواعد الموجودة في الورقة. ترث الخصائص والأساليب من والدها، [`IStyleSheet`](../com.aspose.html.dom.css/istylesheet/). |
| [ICSSUnknownRule](./icssunknownrule/) | واجهة CSSUnknownRule تمثل قاعدة خاصة غير مدعومة من قبل هذا المتصفح. |
| [ICSSValueList](./icssvaluelist/) | واجهة CSSValueList مشتقة من واجهة [`CSSValue`](../com.aspose.html.dom.css/cssvalue/) وتوفر تجريدًا لمجموعة مرتبة من قيم CSS. |
| [IDocumentCSS](./idocumentcss/) | هذه الواجهة تمثل مستندًا مع عرض CSS. |
| [IDocumentStyle](./idocumentstyle/) | واجهة DocumentStyle توفر آلية لاسترجاع أوراق الأنماط المدمجة في مستند. من المتوقع أن يتم الحصول على نسخة من واجهة DocumentStyle باستخدام طرق التحويل الخاصة بالربط على نسخة من واجهة Document. |
| [IElementCSSInlineStyle](./ielementcssinlinestyle/) | معلومات النمط المضمنة المرفقة بالعناصر تُعرض عبر خاصية style. تمثل محتويات خاصية STYLE لعناصر HTML (أو العناصر في مخططات أو DTDs أخرى التي تستخدم خاصية STYLE بنفس الطريقة). من المتوقع أن يتم الحصول على نسخة من واجهة ElementCSSInlineStyle باستخدام طرق التحويل الخاصة بالربط على نسخة من واجهة Element عندما يدعم العنصر معلومات نمط CSS المضمنة. |
| [ILinkStyle](./ilinkstyle/) | واجهة LinkStyle توفر آلية لاسترجاع ورقة الأنماط من العقدة المسؤولة عن ربطها بمستند. يمكن الحصول على نسخة من واجهة LinkStyle باستخدام طرق التحويل الخاصة بالربط على نسخة من عقدة الربط (HTMLLinkElement، |
| [IMediaList](./imedialist/) | واجهة MediaList توفر تجريدًا لمجموعة مرتبة من الوسائط، دون تحديد أو تقييد طريقة تنفيذ هذه المجموعة. القائمة الفارغة تعادل قائمة تحتوي على الوسيط \"all\". |
| [IStyleSheet](./istylesheet/) | واجهة StyleSheet هي الواجهة الأساسية المجردة لأي نوع من أوراق الأنماط. تمثل ورقة نمط واحدة مرتبطة بمستند منظم. في HTML، تمثل واجهة StyleSheet إما ورقة نمط خارجية، يتم تضمينها عبر عنصر HTML LINK، أو عنصر STYLE مضمّن. في XML، تمثل هذه الواجهة ورقة نمط خارجية، يتم تضمينها عبر تعليمات معالجة ورقة النمط. ستقوم أوراق الأنماط CSS بتنفيذ الواجهة المتخصصة أكثر [`CSSStyleSheet`](../com.aspose.html.dom.css/icssstylesheet/) interface. |
| [IStyleSheetList](./istylesheetlist/) | تمثل واجهة StyleSheetList قائمة من كائنات [`CSSStyleSheet`](../com.aspose.html.dom.css/icssstylesheet/). يمكن إرجاع نسخة من هذا الكائن عبر [`Document.styleSheets`](../com.aspose.html.dom/document/stylesheets/). |
| [IViewCSS](./iviewcss/) | تمثل واجهة IViewCSS امتدادًا لكائن Window يتيح الوصول إلى قيم جميع خصائص CSS لعنصر. |
## تعداد

| تعداد | الوصف |
| --- | --- |
| [CSSEngineMode](./cssenginemode/) | يحدد وضع CSSEngine. القيم لها المعاني التالية: |
