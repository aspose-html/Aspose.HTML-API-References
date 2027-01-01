---
title: "SVGSVGElement.SetCurrentTime"
second_title: "Aspose.HTML for Java API リファレンス"
description: "SVGSVGElement メソッド。この SVG ドキュメントフラグメントの時計を調整し、新しい現在時刻を設定します。たとえば、ドキュメントのタイムラインが開始される前（script 要素内のスクリプトが実行され、ドキュメントの SVGLoad イベントがディスパッチされる前）に setCurrentTime が呼び出された場合、メソッドの最後の呼び出しで渡された秒数が、ドキュメントのタイムラインが開始されたときにシークされる時刻となります。"
type: docs

url: /ja/java/com.aspose.html.dom.svg/svgsvgelement/setcurrenttime/
---
## SVGSVGElement.SetCurrentTime method

この SVG ドキュメントフラグメントの時計を調整し、新しい現在時刻を設定します。setCurrentTime がドキュメントのタイムライン開始前に呼び出された場合（例：‘script’ 要素内のスクリプトがドキュメントの SVGLoad イベントがディスパッチされる前に実行される場合）、メソッドの最後の呼び出しで指定された秒数が、タイムライン開始後にドキュメントがシークする時刻となります。

```java
public void SetCurrentTime(float seconds)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| 秒 | 単精度 | 現在の SVG ドキュメントフラグメントの開始時刻に対する相対的な新しい現在時刻（秒）です。 |

### 関連項目

* class [SVGSVGElement](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)
