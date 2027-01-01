---
title: "SVGTransform.Matrix"
second_title: "Aspose.HTML for Java API リファレンス"
description: "SVGTransform プロパティ。この変換を表す行列です。行列オブジェクトはライブであり、SVGTransform オブジェクトに加えられた変更はすぐに行列オブジェクトに反映され、逆も同様です。行列オブジェクトが直接変更された場合（つまり、SVGTransform インターフェイスのメソッドを使用せずに変更された場合）、SVGTransform のタイプは SVG_TRANSFORM_MATRIX に変わります。SVG_TRANSFORM_MATRIX の場合、行列はユーザーが指定した a、b、c、d、e、f の値を含みます。SVG_TRANSFORM_TRANSLATE の場合、e と f は平行移動量を表します（a=1、b=0、c=0、d=1）。SVG_TRANSFORM_SCALE の場合、a と d はスケール量を表します（b=0、c=0、e=0、f=0）。SVG_TRANSFORM_SKEWX および SVG_TRANSFORM_SKEWY の場合、a、b、c、d は指定されたスキューを生み出す行列を表します（e=0、f=0）。SVG_TRANSFORM_ROTATE の場合、a、b、c、d、e、f が合わせて指定された回転を生み出す行列を表します。回転が中心点 (0, 0) 周りの場合、e と f はゼロになります。"
type: docs

url: /ja/java/com.aspose.html.dom.svg.datatypes/svgtransform/matrix/
---
## SVGTransform.Matrix property

この変換を表す行列です。行列オブジェクトはライブであり、SVGTransform オブジェクトに加えられた変更はすぐに行列オブジェクトに反映され、逆も同様です。行列オブジェクトが直接変更された場合（つまり、SVGTransform インターフェイスのメソッドを使用せずに変更された場合）、SVGTransform のタイプは SVG_TRANSFORM_MATRIX に変わります。SVG_TRANSFORM_MATRIX の場合、行列はユーザーが指定した a、b、c、d、e、f の値を含みます。SVG_TRANSFORM_TRANSLATE の場合、e と f は平行移動量を表します（a=1、b=0、c=0、d=1）。SVG_TRANSFORM_SCALE の場合、a と d はスケール量を表します（b=0、c=0、e=0、f=0）。SVG_TRANSFORM_SKEWX および SVG_TRANSFORM_SKEWY の場合、a、b、c、d は指定されたスキューを生み出す行列を表します（e=0、f=0）。SVG_TRANSFORM_ROTATE の場合、a、b、c、d、e、f が合わせて指定された回転を生み出す行列を表します。

```java
public SVGMatrix Matrix { get; }
```

### Property Value

この変換を表す行列です。

### 関連項目

* class [SVGMatrix](../../svgmatrix/)
* class [SVGTransform](../)
* package [com.aspose.html.dom.svg.datatypes](../../../com.aspose.html.dom.svg.datatypes/)
* package [Aspose.HTML](../../../)
