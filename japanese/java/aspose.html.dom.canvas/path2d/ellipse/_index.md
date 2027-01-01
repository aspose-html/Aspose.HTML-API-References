---
title: "Path2D.Ellipse"
second_title: "Aspose.HTML for Java API リファレンス"
description: "Path2D メソッド。中心が x, y 位置で半径 radiusX と radiusY の楕円をパスに追加します。開始角度 startAngle から終了角度 endAngle まで、指定された方向（デフォルトは時計回り、反時計回りも可能）で描画します。"
type: docs

url: /ja/java/com.aspose.html.dom.canvas/path2d/ellipse/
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

* class [Path2D](../)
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

* class [Path2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
