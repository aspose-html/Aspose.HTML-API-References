---
title: "ICSS2Properties.Display"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "خاصية ICSS2Properties. قيم هذه الخاصية لها المعاني التالية"
type: docs

url: /ar/java/com.aspose.html.dom.css/icss2properties/display/
---
## ICSS2Properties.Display property

قيم هذه الخاصية لها المعاني التالية:

block - هذه القيمة تجعل العنصر يولد صندوق كتلة رئيسي. inline - هذه القيمة تجعل العنصر يولد صندوقًا أو أكثر من نوع inline. list-item - هذه القيمة تجعل العنصر (مثل LI في HTML) يولد صندوق كتلة رئيسي وصندوق قائمة-inline. للحصول على معلومات حول القوائم وأمثلة على تنسيق القوائم، يرجى الرجوع إلى القسم المتعلق بـ [القوائم](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#lists). marker - هذه القيمة تعلن عن [المحتوى المُولد](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html) قبل أو بعد الصندوق كعلامة. يجب استخدام هذه القيمة فقط مع [:before و :after pseudo-elements](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#before-after-content) المرتبطة بعناصر مستوى الكتلة. في الحالات الأخرى، تُفسَّر هذه القيمة كـ 'inline'. يرجى الرجوع إلى القسم المتعلق بـ [العلامات](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#markers) لمزيد من المعلومات. none - هذه القيمة تجعل العنصر لا يولد أي صناديق في [هيكل التنسيق](https://www.w3.org/TR/1998/REC-CSS2-19980512/intro.html#formatting-structure) (أي أن العنصر لا يؤثر على التخطيط). العناصر التابعة لا تولد أي صناديق أيضًا؛ لا يمكن تجاوز هذا السلوك عن طريق ضبط خاصية ['display'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-display) على العناصر التابعة. يرجى ملاحظة أن قيمة display 'none' لا تنشئ صندوقًا غير مرئي؛ بل لا تنشئ أي صندوق على الإطلاق. تتضمن CSS آليات تسمح للعنصر بتوليد صناديق في هيكل التنسيق التي تؤثر على التنسيق لكنها غير مرئية نفسها. يرجى الرجوع إلى القسم المتعلق بـ [الرؤية](https://www.w3.org/TR/1998/REC-CSS2-19980512/visufx.html#visibility) للتفاصيل. run-in and compact - هذه القيم تنشئ إما صناديق كتلة أو صناديق inline، حسب السياق. تُطبق الخصائص على صناديق run-in و compact بناءً على وضعها النهائي (inline-level أو block-level). على سبيل المثال، خاصية ['white-space'](https://www.w3.org/TR/1998/REC-CSS2-19980512/text.html#propdef-white-space) تُطبق فقط إذا أصبح الصندوق صندوق كتلة. table, inline-table, table-row-group, [عمود-الجدول](https://www.w3.org/TR/1998/REC-CSS2-19980512/tables.html#value-def-table-column), table-column-group, table-header-group, table-footer-group, table-row, table-cell, and table-caption - هذه القيم تجعل العنصر يتصرف كعنصر جدول (مع مراعاة القيود الموضحة في الفصل المتعلق بـ [الجداول](https://www.w3.org/TR/1998/REC-CSS2-19980512/tables.html)).

```java
public String Display { get; set; }
```

### قيمة الإرجاع

خاصية display

### انظر أيضًا

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
