---
title: "ICanvasPathMethods.Arc"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة ICanvasPathMethods. تضيف قوسًا إلى المسار يكون مركزه عند إحداثيات x y بنصف القطر r يبدأ عند startAngle وينتهي عند endAngle ويتحرك في الاتجاه المحدد عكس عقارب الساعة بشكل افتراضي إلى اتجاه عقارب الساعة"
type: docs

url: /ar/java/com.aspose.html.dom.canvas/icanvaspathmethods/arc/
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

* interface [ICanvasPathMethods](../)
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

* interface [ICanvasPathMethods](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
