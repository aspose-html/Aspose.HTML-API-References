---
title: "واجهة ICSSRule"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "واجهة com.aspose.html.dom.css.ICSSRule. واجهة CSSRule هي الواجهة الأساسية المجردة لأي نوع من عبارات CSS. وهذا يشمل كل من مجموعات القواعد والقواعد-at. من المتوقع أن تحافظ التنفيذية على جميع القواعد المحددة في ورقة أنماط CSS حتى إذا لم يتم التعرف على القاعدة من قبل المحلل. القواعد غير المعروفة تم تمثيلها باستخدام الواجهة"
type: docs

url: /ar/java/com.aspose.html.dom.css/icssrule/
---
## ICSSRule interface

واجهة CSSRule هي الواجهة الأساسية المجردة لأي نوع من بيانات CSS. يشمل ذلك مجموعات القواعد والقواعد الخاصة. من المتوقع أن تحتفظ أي تنفيذ بجميع القواعد المحددة في ورقة أنماط CSS، حتى إذا لم يتعرف المحلل على القاعدة. القواعد غير المعروفة تم تمثيلها باستخدام الواجهة.

```java
public interface ICSSRule
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
[getCSSText]
[setCSSText] The cssText property of the `CSSRule` interface returns the actual text of a [`CSSStyleSheet`](../icssstylesheet/) style-rule. |
| [getParentRule](../../com.aspose.html.dom.css/icssrule/parentrule/) إذا كانت هذه القاعدة موجودة داخل قاعدة أخرى (مثل قاعدة نمط داخل كتلة @media)، فهذه هي القاعدة الحاوية. إذا لم تكن هذه القاعدة متداخلة داخل أي قواعد أخرى، فإنها تُعيد null. |
| [getParentStyleSheet](../../com.aspose.html.dom.css/icssrule/parentstylesheet/) خاصية parentStyleSheet لواجهة `CSSRule` تُعيد كائن [`StyleSheet`](../istylesheet/) الذي تم تعريف القاعدة الحالية فيه. |
| [getType](../../com.aspose.html.dom.css/icssrule/type/) نوع القاعدة، كما هو معرف في [CSSOM # dom-cssrule-type](https://drafts.csswg.org/cssom/#dom-cssrule-type). من المتوقع أن تُستخدم طرق التحويل الخاصة بالربط للانتقال من واجهة CSSRule إلى الواجهة المشتقة المحددة حسب النوع. |

### انظر أيضًا

* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
