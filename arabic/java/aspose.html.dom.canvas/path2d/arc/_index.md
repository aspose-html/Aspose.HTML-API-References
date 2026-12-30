---
title: "Path2D.Arc"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة Path2D. تضيف قوسًا إلى المسار يكون مركزه في الموضع x y بنصف قطر r يبدأ عند الزاوية startAngle وينتهي عند الزاوية endAngle ويتحرك في الاتجاه عكس اتجاه عقارب الساعة مع الافتراضية إلى اتجاه عقارب الساعة"
type: docs

url: /ar/java/com.aspose.html.dom.canvas/path2d/arc/
---
## Arc(double, double, double, double, double) {#arc}

يضيف قوسًا إلى المسار يكون مركزه عند الموضع (x, y) بنصف قطر r يبدأ عند الزاوية startAngle وينتهي عند الزاوية endAngle ويتجه في الاتجاه المحدد عكس عقارب الساعة (الافتراضي باتجاه عقارب الساعة).

```java
public void Arc(double x, double y, double radius, double startAngle, double endAngle)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| x | Double | الإحداثي x لمركز القوس. |
| y | Double | الإحداثي y لمركز القوس. |
| نصف القطر | Double | نصف قطر القوس. |
| startAngle | Double | الزاوية التي يبدأ عندها القوس، تُقاس باتجاه عقارب الساعة من المحور x الموجب وتُعبّر عنها بالراديان. |
| endAngle | Double | الزاوية التي ينتهي عندها القوس، تُقاس باتجاه عقارب الساعة من المحور x الموجب وتُعبّر عنها بالراديان. |

### انظر أيضًا

* class [Path2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Arc(double, double, double, double, double, bool) {#arc_1}

يضيف قوسًا إلى المسار يكون مركزه عند الموضع (x, y) بنصف قطر r يبدأ عند الزاوية startAngle وينتهي عند الزاوية endAngle ويتجه في الاتجاه المحدد عكس عقارب الساعة (الافتراضي باتجاه عقارب الساعة).

```java
public void Arc(double x, double y, double radius, double startAngle, double endAngle, 
    bool counterclockwise)
```

| معامل | النوع | الوصف |
| --- | --- | --- |
| x | Double | الإحداثي x لمركز القوس. |
| y | Double | الإحداثي y لمركز القوس. |
| نصف القطر | Double | نصف قطر القوس. |
| startAngle | Double | الزاوية التي يبدأ عندها القوس، تُقاس باتجاه عقارب الساعة من المحور x الموجب وتُعبّر عنها بالراديان. |
| endAngle | Double | الزاوية التي ينتهي عندها القوس، تُقاس باتجاه عقارب الساعة من المحور x الموجب وتُعبّر عنها بالراديان. |
| عكس عقارب الساعة | Boolean | تجعل القوس يُرسم عكس عقارب الساعة بين الزاويتين. بشكل افتراضي يُرسم باتجاه عقارب الساعة. |

### انظر أيضًا

* class [Path2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
