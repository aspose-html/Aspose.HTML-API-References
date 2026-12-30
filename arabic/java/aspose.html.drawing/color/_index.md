---
title: "فئة Color"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "com.aspose.html.drawing.Color فئة. تتيح لك فئة Color تحديد الألوان كقيم Red-Green-Blue RGB، قيم Hue-Saturation-Luminosity HSL، قيم Hue-Saturation-Value HSV، قيم Hue-Whiteness-Blackness HWB، قيم lightness-A-B LAB، قيم Luminance-Chroma-Hue LCH، قيم Cyan-Magenta-Yellow-Key CMYK، قيم Natural colors NCOL أو باسم اللون. كما يتوفر قناة Alpha للإشارة إلى الشفافية."
type: docs

url: /ar/java/com.aspose.html.drawing/color/
---
## Color class

تتيح لك فئة Color تحديد الألوان كقيم الأحمر-الأخضر-الأزرق (RGB)، قيم الصبغة-الإشباع-الإضاءة (HSL)، قيم الصبغة-الإشباع-القيمة (HSV)، قيم الصبغة-البياض-السواد (HWB)، قيم الإضاءة-A-B (LAB)، قيم الإضاءة-اللون-السطوع (LCH)، قيم السيان-ماجنتا-أصفر-المفتاح (CMYK)، قيم الألوان الطبيعية (NCOL)، أو باسم اللون. كما يتوفر قناة ألفا لتحديد الشفافية.

```java
public class Color
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [Color](color/#constructor)() | ينشئ مثيلاً جديداً من فئة `Color`. اللون الافتراضي هو الأسود. |
| [Color](color/#constructor_1)(byte, byte, byte) | ينشئ مثيلاً جديداً من فئة `Color`. يجب أن تكون جميع مكوّنات اللون في النطاق 0-255. |
| [Color](color/#constructor_5)(float, float, float) | ينشئ مثيلاً جديداً من فئة `Color`. يجب أن تكون جميع مكوّنات اللون في النطاق 0-1. |
| [Color](color/#constructor_3)(int, int, int) | ينشئ مثيلاً جديداً من فئة `Color`. يجب أن تكون جميع مكوّنات اللون في النطاق 0-255. |
| [Color](color/#constructor_2)(byte, byte, byte, byte) | ينشئ مثيلاً جديداً من فئة `Color`. يجب أن تكون جميع مكوّنات اللون في النطاق 0-255. |
| [Color](color/#constructor_6)(float, float, float, float) | ينشئ مثيلاً جديداً من فئة `Color`. يجب أن تكون جميع مكوّنات اللون في النطاق 0-1. |
| [Color](color/#constructor_4)(int, int, int, int) | ينشئ مثيلاً جديداً من فئة `Color`. يجب أن تكون جميع مكوّنات اللون في النطاق 0-255. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [getAlpha](../../com.aspose.html.drawing/color/alpha/) يمثل مكوّن ألفا للون. |
| [getBlue](../../com.aspose.html.drawing/color/blue/) يمثل مكوّن أزرق للون. |
| [getGreen](../../com.aspose.html.drawing/color/green/) يمثل مكوّن أخضر للون. |
| [getRed](../../com.aspose.html.drawing/color/red/) يمثل مكوّن أحمر للون |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [FromCmyk](../../com.aspose.html.drawing/color/fromcmyk/)(float, float, float, float) | يرجع Color جديدًا بالقيم المطلوبة للسيان، الماجنتا، الأصفر، المفتاح (الأسود). |
| static [FromCmyka](../../com.aspose.html.drawing/color/fromcmyka/)(float, float, float, float, float) | يرجع Color جديدًا بالقيم المطلوبة للسيان، الماجنتا، الأصفر، المفتاح (الأسود)، ألفا. |
| static [FromGray](../../com.aspose.html.drawing/color/fromgray/)(float) | يرجع Color جديدًا بالقيمة المطلوبة للرمادي. |
| static [FromHsl](../../com.aspose.html.drawing/color/fromhsl/)(float, float, float) | يرجع Color جديدًا بالقيم المطلوبة للدرجة، التشبع، التشبع. |
| static [FromHsla](../../com.aspose.html.drawing/color/fromhsla/)(float, float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ hue، saturation، saturation، alpha. |
| static [FromHsv](../../com.aspose.html.drawing/color/fromhsv/)(float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ hue، saturation، value. |
| static [FromHsva](../../com.aspose.html.drawing/color/fromhsva/)(float, float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ hue، saturation، value، alpha. |
| static [FromHwb](../../com.aspose.html.drawing/color/fromhwb/)(float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ hue، whiteness، blackness. |
| static [FromHwba](../../com.aspose.html.drawing/color/fromhwba/)(float, float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ hue، whiteness، blackness. |
| static [FromInt](../../com.aspose.html.drawing/color/fromint/)(int) | إرجاع Color جديد مع القيمة المطلوبة للـ ARGB. |
| static [FromLab](../../com.aspose.html.drawing/color/fromlab/)(float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ lightness، A، B. |
| static [FromLaba](../../com.aspose.html.drawing/color/fromlaba/)(float, float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ lightness، A، B، alpha. |
| static [FromLch](../../com.aspose.html.drawing/color/fromlch/)(float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ luminance، chroma، hue. |
| static [FromLcha](../../com.aspose.html.drawing/color/fromlcha/)(float, float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ luminance، chroma، hue، alpha. |
| static [FromOklab](../../com.aspose.html.drawing/color/fromoklab/)(float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ lightness، A، B لنموذج OKLAB. |
| static [FromOklaba](../../com.aspose.html.drawing/color/fromoklaba/)(float, float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ lightness، A، B، alpha لنموذج OKLAB. |
| static [FromOklch](../../com.aspose.html.drawing/color/fromoklch/)(float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ luminance، chroma، hue لنموذج OKLAB. |
| static [FromOklcha](../../com.aspose.html.drawing/color/fromoklcha/)(float, float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ luminance، chroma، hue، alpha لنموذج OKLAB. |
| static [FromRgb](../../com.aspose.html.drawing/color/fromrgb/#fromrgb)(byte, byte, byte) | إرجاع Color جديد مع القيم المطلوبة للـ ged، green، blue. يجب أن تكون جميع مكونات اللون ضمن النطاق 0-255. |
| static [FromRgb](../../com.aspose.html.drawing/color/fromrgb/#fromrgb_2)(float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ ged، green، blue. يجب أن تكون جميع مكونات اللون ضمن النطاق 0-1. |
| static [FromRgb](../../com.aspose.html.drawing/color/fromrgb/#fromrgb_1)(int, int, int) | إرجاع Color جديد مع القيم المطلوبة للـ ged، green، blue. يجب أن تكون جميع مكونات اللون ضمن النطاق 0-255. |
| static [FromRgba](../../com.aspose.html.drawing/color/fromrgba/#fromrgba)(byte, byte, byte, byte) | إرجاع Color جديد مع القيم المطلوبة للـ ged، green، blue، alpha. يجب أن تكون جميع مكونات اللون ضمن النطاق 0-255. |
| static [FromRgba](../../com.aspose.html.drawing/color/fromrgba/#fromrgba_2)(float, float, float, float) | إرجاع Color جديد مع القيم المطلوبة للـ ged، green، blue، alpha. يجب أن تكون جميع مكونات اللون ضمن النطاق 0-1. |
| static [FromRgba](../../com.aspose.html.drawing/color/fromrgba/#fromrgba_1)(int, int, int, int) | إرجاع Color جديد مع القيم المطلوبة للـ ged، green، blue، alpha. يجب أن تكون جميع مكونات اللون ضمن النطاق 0-255. |
| static [FromString](../../com.aspose.html.drawing/color/fromString/)(String) | يحلل String الذي يحتوي على لون CSS ويُرجع Color جديد. |
| static [FromUint](../../com.aspose.html.drawing/color/fromuint/)(uint) | إرجاع Color جديد مع القيمة المطلوبة للـ ARGB. |
| [addLuminosity](../../com.aspose.html.drawing/color/addluminosity/)(float) | ينشئ نسخة من Color بمجموع إضاءةه (luminosity) وقيمة delta. |
| [convert](../../com.aspose.html.drawing/color/convert/)(ColorModel) | إرجاع مكونات اللون بالتنسيق الخاص بـ color model المحدد. |
| [equals](../../com.aspose.html.drawing/color/equals/)(object) | يحدد ما إذا كان `Color` المحدد مساويًا لهذه الحالة. |
| [getComplementary](../../com.aspose.html.drawing/color/getcomplementary/)() | إرجاع لون جديد يقع على الجانب المقابل لعجلة الألوان من الأصل. |
| [getHashCode](../../com.aspose.html.drawing/color/gethashcode/)() | إرجاع رمز تجزئة (hash code). |
| [getHue](../../com.aspose.html.drawing/color/gethue/)() | إرجاع Hue للـ Color. |
| [getLuminosity](../../com.aspose.html.drawing/color/getluminosity/)() | إرجاع luminosity للـ Color. |
| [getSaturation](../../com.aspose.html.drawing/color/getsaturation/)() | يعيد قيمة التشبع للون. |
| [toInt](../../com.aspose.html.drawing/color/toint/)() | يقوم بترميز مكونات ARGB للون إلى int. |
| [toName](../../com.aspose.html.drawing/color/toname/)() | يعيد اسم اللون إذا كان يطابق لونًا في قائمة ألوان CSS المسماة، أو سلسلة فارغة. |
| [toNaturalColorString](../../com.aspose.html.drawing/color/tonaturalcolorString/)(int) | يعيد لونًا محددًا باستخدام Natural colors (NCol) عبر حرف اللون مع رقم لتحديد المسافة (بالنسبة المئوية) من اللون. |
| [toRgbaHexString](../../com.aspose.html.drawing/color/torgbahexString/)() | يعيد لونًا سداسيًا عشريًا يُحدد بـ: #RRGGBBAA. |
| [toRgbaString](../../com.aspose.html.drawing/color/torgbaString/)() | يعيد سلسلة تحتوي على لون RGBA المحدد بـ: rgba(R, G, B, A). |
| [toRgbHexString](../../com.aspose.html.drawing/color/torgbhexString/)() | يعيد لونًا سداسيًا عشريًا يُحدد بـ: #RRGGBB. |
| [toRgbString](../../com.aspose.html.drawing/color/torgbString/)() | يعيد سلسلة تحتوي على لون RGB المحدد بـ: rgb(R, G, B). |
| [toString](../../com.aspose.html.drawing/color/toString/)() | يعيد سلسلة تتكون من قيم مكونات RGBA. |
| [toUint](../../com.aspose.html.drawing/color/touint/)() | يقوم بترميز مكونات ARGB للون إلى unsigned int. |
| [withAlpha](../../com.aspose.html.drawing/color/withalpha/)(float) | ينشئ نسخة من اللون مع مكون ألفا المحدد. |
| [withHue](../../com.aspose.html.drawing/color/withhue/)(float) | ينشئ نسخة من اللون مع درجة اللون المحددة. |
| [withLuminosity](../../com.aspose.html.drawing/color/withluminosity/)(float) | ينشئ نسخة من اللون مع الإضاءة المحددة. |
| [withSaturation](../../com.aspose.html.drawing/color/withsaturation/)(float) | ينشئ نسخة من اللون مع التشبع المحدد. |

### انظر أيضًا

* package [com.aspose.html.drawing](../../com.aspose.html.drawing/)
* package [Aspose.HTML](../../)
