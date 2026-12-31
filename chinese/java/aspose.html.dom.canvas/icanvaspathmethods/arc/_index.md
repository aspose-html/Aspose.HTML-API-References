---
title: "ICanvasPathMethods.Arc"
second_title: "Aspose.HTML for Java API 参考"
description: "ICanvasPathMethods 方法。向路径添加一个弧，该弧以 x y 位置为中心，半径为 r，从 startAngle 开始，在 endAngle 结束，按照给定方向绘制，默认逆时针为 anticlockwise，顺时针为 clockwise。"
type: docs

url: /zh/java/com.aspose.html.dom.canvas/icanvaspathmethods/arc/
---
## Arc(double, double, double, double, double) {#arc}

在路径中添加一个弧，该弧以 (x, y) 为中心，半径为 r，从 startAngle 开始到 endAngle 结束，按给定方向（逆时针，默认顺时针）绘制。

```java
public void Arc(double x, double y, double radius, double startAngle, double endAngle)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | Double | 弧中心的 x 坐标。 |
| y | Double | 弧中心的 y 坐标。 |
| radius | Double | 弧线的半径。 |
| startAngle | Double | 弧开始的角度，以正 x 轴为基准顺时针测量，并以弧度表示。 |
| endAngle | Double | 弧结束的角度，以正 x 轴为基准顺时针测量，并以弧度表示。 |

### 另请参见

* interface [ICanvasPathMethods](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Arc(double, double, double, double, double, bool) {#arc_1}

在路径中添加一个弧，该弧以 (x, y) 为中心，半径为 r，从 startAngle 开始到 endAngle 结束，按给定方向（逆时针，默认顺时针）绘制。

```java
public void Arc(double x, double y, double radius, double startAngle, double endAngle, 
    bool counterclockwise)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | Double | 弧中心的 x 坐标。 |
| y | Double | 弧中心的 y 坐标。 |
| radius | Double | 弧线的半径。 |
| startAngle | Double | 弧开始的角度，以正 x 轴为基准顺时针测量，并以弧度表示。 |
| endAngle | Double | 弧结束的角度，以正 x 轴为基准顺时针测量，并以弧度表示。 |
| counterclockwise | Boolean | 使弧在两个角度之间以逆时针方向绘制。默认情况下它以顺时针方向绘制。 |

### 另请参见

* interface [ICanvasPathMethods](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
