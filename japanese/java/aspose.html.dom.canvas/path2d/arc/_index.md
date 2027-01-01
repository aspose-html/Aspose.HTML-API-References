---
title: "Path2D.Arc"
second_title: "Aspose.HTML for Java API リファレンス"
description: "Path2D メソッド。中心が x, y 位置で半径 r の弧をパスに追加します。開始角度 startAngle から終了角度 endAngle まで、指定された方向（デフォルトは時計回り、反時計回りも可能）で描画します。"
type: docs

url: /ja/java/com.aspose.html.dom.canvas/path2d/arc/
---
## Arc(double, double, double, double, double) {#arc}

パスに弧を追加します。弧は (x, y) 位置を中心とし、半径 r、開始角 startAngle から終了角 endAngle まで、指定された方向（デフォルトは時計回り、反時計回り）で描かれます。

```java
public void Arc(double x, double y, double radius, double startAngle, double endAngle)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| x | Double | 弧の中心の x 座標です。 |
| y | Double | 弧の中心の y 座標です。 |
| radius | Double | 円弧の半径。 |
| startAngle | Double | 弧が開始する角度で、正の x 軸から時計回りに測定され、ラジアンで表されます。 |
| endAngle | Double | 弧が終了する角度で、正の x 軸から時計回りに測定され、ラジアンで表されます。 |

### 関連項目

* class [Path2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Arc(double, double, double, double, double, bool) {#arc_1}

パスに弧を追加します。弧は (x, y) 位置を中心とし、半径 r、開始角 startAngle から終了角 endAngle まで、指定された方向（デフォルトは時計回り、反時計回り）で描かれます。

```java
public void Arc(double x, double y, double radius, double startAngle, double endAngle, 
    bool counterclockwise)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| x | Double | 弧の中心の x 座標です。 |
| y | Double | 弧の中心の y 座標です。 |
| radius | Double | 円弧の半径。 |
| startAngle | Double | 弧が開始する角度で、正の x 軸から時計回りに測定され、ラジアンで表されます。 |
| endAngle | Double | 弧が終了する角度で、正の x 軸から時計回りに測定され、ラジアンで表されます。 |
| 反時計回り | Boolean | 2 つの角度間で弧が反時計回りに描かれます。デフォルトでは時計回りに描かれます。 |

### 関連項目

* class [Path2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
