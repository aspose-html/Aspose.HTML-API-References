---
title: "SvgRenderer クラス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.rendering.SvgRenderer クラス。SVG ドキュメントのレンダラを表します。"
type: docs

url: /ja/java/com.aspose.html.rendering/svgrenderer/
---
## SvgRenderer class

SVG ドキュメントレンダラーを表します。

```java
public class SvgRenderer : Renderer<SVGDocument>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [SvgRenderer](svgrenderer/)() | デフォルトコンストラクタです。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [dispose](../../com.aspose.html.rendering/renderer/dispose/)() | アンマネージドリソースと、オプションでマネージドリソースを解放します。 |
| [render](../../com.aspose.html.rendering/renderer-1/render/)(IDevice, SVGDocument) |  |
| [render](../../com.aspose.html.rendering/renderer-1/render/)(IDevice, params SVGDocument[]) |  |
| [render](../../com.aspose.html.rendering/svgrenderer/render/#render_5)(IDevice, CancellationToken, params SVGDocument[]) | 複数の[`SVGDocument`](../../com.aspose.html.dom.svg/svgdocument/) を特定の [`IDevice`](../idevice/) にレンダリングするメソッドを定義し、キャンセルトークンを使用して操作のキャンセルを要求します。 |
| [render](../../com.aspose.html.rendering/renderer-1/render/)(IDevice, int, params SVGDocument[]) |  |
| [render](../../com.aspose.html.rendering/renderer-1/render/)(IDevice, SVGDocument, int) |  |
| [render](../../com.aspose.html.rendering/renderer-1/render/)(IDevice, SVGDocument, TimeSpan) |  |
| [render](../../com.aspose.html.rendering/svgrenderer/render/#render_6)(IDevice, TimeSpan, params SVGDocument[]) | 特定の [`IDevice`](../idevice/) に複数の[`SVGDocument`](../../com.aspose.html.dom.svg/svgdocument/) をレンダリングするメソッドを定義します。リソースのロード、アクティブなタイマー、アニメーションタスク、または指定されたタイムアウトが経過するまでネットワーク操作が存在しない場合に、レンダリングが実行されます。 |

### 関連項目

* class [SVGDocument](../../com.aspose.html.dom.svg/svgdocument/)
* class [Renderer&lt;TSource&gt;](../renderer-1/)
* package [com.aspose.html.rendering](../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../)
