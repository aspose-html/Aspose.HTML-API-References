---
title: "SVGSVGElement.GetCurrentTime"
second_title: "Aspose.HTML for Java API リファレンス"
description: "SVGSVGElement メソッド。現在の SVG ドキュメントフラグメントの開始時刻に対する相対的な現在時刻（秒）を返します。たとえば、ドキュメントのタイムラインが開始される前に、スクリプト要素内で実行されるスクリプトによって getCurrentTime が呼び出された場合（SVGLoad イベントがディスパッチされる前）、0 が返されます。"
type: docs

url: /ja/java/com.aspose.html.dom.svg/svgsvgelement/getcurrenttime/
---
## SVGSVGElement.GetCurrentTime method

現在の SVG ドキュメントフラグメントの開始時刻に対する相対的な現在時刻（秒）を返します。getCurrentTime がドキュメントのタイムライン開始前に呼び出された場合（例：‘script’ 要素内のスクリプトがドキュメントの SVGLoad イベントがディスパッチされる前に実行される場合）、0 が返されます。

```java
public float GetCurrentTime()
```

### 戻り値

現在の時刻（秒）。ドキュメントのタイムラインがまだ開始されていない場合は 0 です。

### 関連項目

* class [SVGSVGElement](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)
