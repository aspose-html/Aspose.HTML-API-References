---
title: "ICanvasPathMethods.Ellipse"
second_title: "Aspose.HTML for Java API 参考"
description: "ICanvasPathMethods 方法。向路径添加一个椭圆，该椭圆以 x y 位置为中心，半径为 radiusX 和 radiusY，从 startAngle 开始，在 endAngle 结束，按照给定方向绘制，默认逆时针为 anticlockwise，顺时针为 clockwise。"
type: docs

url: /zh/java/com.aspose.html.dom.canvas/icanvaspathmethods/ellipse/
---
## Ellipse(double, double, double, double, double, double, double) {#ellipse}

在路径中添加一个椭圆，该椭圆以 (x, y) 为中心，半径为 radiusX 和 radiusY，从 startAngle 开始到 endAngle 结束，按给定方向（逆时针，默认顺时针）绘制。

```java
public void Ellipse(double x, double y, double radiusX, double radiusY, double rotation, 
    double startAngle, double endAngle)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | Double | 椭圆中心坐标的 x 轴。 |
| y | Double | 椭圆中心坐标的 y 轴。 |
| radiusX | Double | 椭圆的长轴半径。 |
| radiusY | Double | 椭圆的短轴半径。 |
| rotation | Double | 此椭圆的旋转角度，以弧度表示。 |
| startAngle | Double | 起始点，以 x 轴为基准测量，以弧度表示。 |
| endAngle | Double | 椭圆的结束角度，以弧度表示。 |

### 另请参见

* interface [ICanvasPathMethods](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Ellipse(double, double, double, double, double, double, double, bool) {#ellipse_1}

在路径中添加一个椭圆，该椭圆以 (x, y) 为中心，半径为 radiusX 和 radiusY，从 startAngle 开始到 endAngle 结束，按给定方向（逆时针，默认顺时针）绘制。

```java
public void Ellipse(double x, double y, double radiusX, double radiusY, double rotation, 
    double startAngle, double endAngle, bool anticlockwise)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | Double | 椭圆中心坐标的 x 轴。 |
| y | Double | 椭圆中心坐标的 y 轴。 |
| radiusX | Double | 椭圆的长轴半径。 |
| radiusY | Double | 椭圆的短轴半径。 |
| rotation | Double | 此椭圆的旋转角度，以弧度表示。 |
| startAngle | Double | 起始点，以 x 轴为基准测量，以弧度表示。 |
| endAngle | Double | 椭圆的结束角度，以弧度表示。 |
| anticlockwise | Boolean | 一个可选的布尔值，如果为 true，则逆时针绘制椭圆（逆时针），否则顺时针绘制。 |

### 另请参见

* interface [ICanvasPathMethods](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
