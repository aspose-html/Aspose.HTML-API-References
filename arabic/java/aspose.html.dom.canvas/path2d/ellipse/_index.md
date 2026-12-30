---
title: "Path2D.Ellipse"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة Path2D. تضيف إهليلجًا إلى المسار يكون مركزه في الموضع x y بنصفَي القطر radiusX و radiusY يبدأ عند الزاوية startAngle وينتهي عند الزاوية endAngle ويتحرك في الاتجاه عكس اتجاه عقارب الساعة مع الافتراضية إلى اتجاه عقارب الساعة"
type: docs

url: /ar/java/com.aspose.html.dom.canvas/path2d/ellipse/
---
## Ellipse(double, double, double, double, double, double, double) {#ellipse}

يضيف إهليلجًا إلى المسار يكون مركزه عند الموضع (x, y) بنصفَي القطر radiusX و radiusY يبدأ عند الزاوية startAngle وينتهي عند الزاوية endAngle ويتجه في الاتجاه المحدد عكس عقارب الساعة (الافتراضي باتجاه عقارب الساعة).

```java
public void Ellipse(double x, double y, double radiusX, double radiusY, double rotation, 
    double startAngle, double endAngle)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| x | Double | محور x للإحداثيات لمركز الإهليلج. |
| y | Double | محور y للإحداثيات لمركز الإهليلج. |
| radiusX | Double | نصف قطر المحور الرئيسي للإهليلج. |
| radiusY | Double | نصف قطر المحور الصغير للبيضاوي. |
| دوران | Double | الدوران لهذا البيضاوي، معبرًا عنه بالراديان. |
| startAngle | Double | نقطة البدء، مقاسة من محور x، التي سيتم رسمها منها، معبرًا عنها بالراديان. |
| endAngle | Double | زاوية نهاية البيضاوي التي سيتم رسمها، معبرًا عنها بالراديان. |

### انظر أيضًا

* class [Path2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Ellipse(double, double, double, double, double, double, double, bool) {#ellipse_1}

يضيف إهليلجًا إلى المسار يكون مركزه عند الموضع (x, y) بنصفَي القطر radiusX و radiusY يبدأ عند الزاوية startAngle وينتهي عند الزاوية endAngle ويتجه في الاتجاه المحدد عكس عقارب الساعة (الافتراضي باتجاه عقارب الساعة).

```java
public void Ellipse(double x, double y, double radiusX, double radiusY, double rotation, 
    double startAngle, double endAngle, bool anticlockwise)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| x | Double | محور x للإحداثيات لمركز الإهليلج. |
| y | Double | محور y للإحداثيات لمركز الإهليلج. |
| radiusX | Double | نصف قطر المحور الرئيسي للإهليلج. |
| radiusY | Double | نصف قطر المحور الصغير للبيضاوي. |
| دوران | Double | الدوران لهذا البيضاوي، معبرًا عنه بالراديان. |
| startAngle | Double | نقطة البدء، مقاسة من محور x، التي سيتم رسمها منها، معبرًا عنها بالراديان. |
| endAngle | Double | زاوية نهاية البيضاوي التي سيتم رسمها، معبرًا عنها بالراديان. |
| عكس اتجاه عقارب الساعة | Boolean | قيمة منطقية اختيارية، إذا كانت true، ترسم البيضاوي عكس اتجاه عقارب الساعة (عكس عقارب الساعة)، وإلا في اتجاه عقارب الساعة. |

### انظر أيضًا

* class [Path2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
