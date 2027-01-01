---
title: "ICanvasPathMethods.Ellipse"
second_title: "Aspose.HTML for Java API リファレンス"
description: "ICanvasPathMethods メソッド。パスに楕円を追加します。楕円は x y の位置を中心とし、半径 radiusX と radiusY を持ち、startAngle から始まり endAngle で終わります。指定された方向が反時計回りの場合はその方向で描かれ、デフォルトは時計回りです。"
type: docs

url: /ja/java/com.aspose.html.dom.canvas/icanvaspathmethods/ellipse/
---
## Ellipse(double, double, double, double, double, double, double) {#ellipse}

パスに楕円を追加します。楕円は (x, y) 位置を中心とし、半径 radiusX と radiusY、開始角 startAngle から終了角 endAngle まで、指定された方向（デフォルトは時計回り、反時計回り）で描かれます。

```java
public void Ellipse(double x, double y, double radiusX, double radiusY, double rotation, 
    double startAngle, double endAngle)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| x | Double | 楕円の中心の座標の x 軸です。 |
| y | Double | 楕円の中心の座標の y 軸です。 |
| radiusX | Double | 楕円の長軸半径です。 |
| radiusY | Double | 楕円の短軸半径です。 |
| 回転 | Double | この楕円の回転角で、ラジアンで表されます。 |
| startAngle | Double | 描画開始点で、x 軸から測定され、ラジアンで表されます。 |
| endAngle | Double | 描画終了角度で、ラジアンで表されます。 |

### 関連項目

* interface [ICanvasPathMethods](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Ellipse(double, double, double, double, double, double, double, bool) {#ellipse_1}

パスに楕円を追加します。楕円は (x, y) 位置を中心とし、半径 radiusX と radiusY、開始角 startAngle から終了角 endAngle まで、指定された方向（デフォルトは時計回り、反時計回り）で描かれます。

```java
public void Ellipse(double x, double y, double radiusX, double radiusY, double rotation, 
    double startAngle, double endAngle, bool anticlockwise)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| x | Double | 楕円の中心の座標の x 軸です。 |
| y | Double | 楕円の中心の座標の y 軸です。 |
| radiusX | Double | 楕円の長軸半径です。 |
| radiusY | Double | 楕円の短軸半径です。 |
| 回転 | Double | この楕円の回転角で、ラジアンで表されます。 |
| startAngle | Double | 描画開始点で、x 軸から測定され、ラジアンで表されます。 |
| endAngle | Double | 描画終了角度で、ラジアンで表されます。 |
| 反時計回り | Boolean | true の場合は楕円を反時計回り（逆方向）に描画し、false の場合は時計回りに描画するオプションのブール値です。 |

### 関連項目

* interface [ICanvasPathMethods](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
