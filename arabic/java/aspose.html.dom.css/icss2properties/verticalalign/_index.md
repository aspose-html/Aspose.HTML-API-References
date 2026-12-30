---
title: "ICSS2Properties.VerticalAlign"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "خاصية ICSS2Properties. تؤثر هذه الخاصية على التموضع الرأسي داخل صندوق السطر للصناديق التي يولدها عنصر من المستوى الداخلي. القيم التالية لا معنى لها إلا بالنسبة لعنصر أب من المستوى الداخلي أو لعنصر أب من المستوى الكتلي إذا كان ذلك العنصر يولد صناديق داخلية مجهولة؛ ولا يكون لها أي تأثير إذا لم يوجد مثل هذا العنصر الأب."
type: docs

url: /ar/java/com.aspose.html.dom.css/icss2properties/verticalalign/
---
## ICSS2Properties.VerticalAlign property

تؤثر هذه الخاصية على التموضع الرأسي داخل صندوق السطر للصناديق التي يولدها عنصر من المستوى الداخلي. القيم التالية لا معنى لها إلا بالنسبة لعنصر أب من المستوى الداخلي أو لعنصر أب من المستوى الكتلي إذا كان ذلك العنصر يولد [anonymous inline boxes](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#anonymous)؛ ولا يكون لها أي تأثير إذا لم يوجد مثل هذا العنصر الأب.

ملاحظة. قيم هذه الخاصية لها معانٍ مختلفة قليلاً في سياق الجداول. يرجى الرجوع إلى القسم المتعلق بـ [table height algorithms](https://www.w3.org/TR/1998/REC-CSS2-19980512/tables.html#height-layout) للحصول على التفاصيل. baseline - محاذاة خط الأساس للصندوق مع خط أساس الصندوق الأب. إذا لم يكن للصندوق خط أساس، يتم محاذاة أسفل الصندوق مع خط أساس الأب. middle - محاذاة منتصف الصندوق العمودي مع خط أساس الصندوق الأب زائد نصف ارتفاع الحرف الأب. sub - خفض خط أساس الصندوق إلى الموضع المناسب للكتابة السفلية في صندوق الأب. (هذه القيمة لا تؤثر على حجم الخط لنص العنصر.) super - رفع خط أساس الصندوق إلى الموضع المناسب للكتابة العلوية في صندوق الأب. (هذه القيمة لا تؤثر على حجم الخط لنص العنصر.) text-top - محاذاة أعلى الصندوق مع أعلى خط الخط الخاص بالعنصر الأب. text-bottom - محاذاة أسفل الصندوق مع أسفل خط الخط الخاص بالعنصر الأب. [percentage](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-percentage) - رفع (قيمة موجبة) أو خفض (قيمة سالبة) الصندوق بهذه المسافة (نسبة مئوية من قيمة ['line-height'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visudet.html#propdef-line-height)). القيمة '0%' تعني نفس 'baseline'. [length](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-length) - رفع (قيمة موجبة) أو خفض (قيمة سالبة) الصندوق بهذه المسافة. القيمة '0cm' تعني نفس 'baseline'. top - محاذاة أعلى الصندوق مع أعلى صندوق السطر. bottom - محاذاة أسفل الصندوق مع أسفل صندوق السطر.

```java
public String VerticalAlign { get; set; }
```

### قيمة الإرجاع

خاصية vertical-align

### انظر أيضًا

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
