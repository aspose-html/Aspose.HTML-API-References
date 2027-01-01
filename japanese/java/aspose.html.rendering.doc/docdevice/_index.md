---
title: "DocDevice クラス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.rendering.doc.DocDevice クラス。DOCX ドキュメントへのレンダリングを表します。"
type: docs

url: /ja/java/com.aspose.html.rendering.doc/docdevice/
---
## DocDevice class

DOCX ドキュメントへのレンダリングを表します。

```java
public class DocDevice : Device<DocGraphicContext, DocRenderingOptions>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [DocDevice](docdevice/#constructor)(ICreateStreamProvider) | `DocDevice` クラスの新しいインスタンスを初期化します。 |
| [DocDevice](docdevice/#constructor_4)(Stream) | 出力ストリームを使用して `DocDevice` クラスの新しいインスタンスを初期化します。 |
| [DocDevice](docdevice/#constructor_5)(String) | 出力ファイル名を使用して `DocDevice` クラスの新しいインスタンスを初期化します。 |
| [DocDevice](docdevice/#constructor_1)(DocRenderingOptions, ICreateStreamProvider) | レンダリングオプションとストリームプロバイダーを使用して `DocDevice` クラスの新しいインスタンスを初期化します。 |
| [DocDevice](docdevice/#constructor_2)(DocRenderingOptions, Stream) | レンダリングオプションと出力ストリームを使用して `DocDevice` クラスの新しいインスタンスを初期化します。 |
| [DocDevice](docdevice/#constructor_3)(DocRenderingOptions, String) | レンダリングオプションと出力ファイル名を使用して `DocDevice` クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [getGraphicContext](../../com.aspose.html.rendering/device-2/graphiccontext/) |
| [getOptions](../../com.aspose.html.rendering/device-2/options/) |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [addRect](../../com.aspose.html.rendering.doc/docdevice/addrect/)(RectangleF) | 現在のパスに矩形を完全なサブパスとして追加します。 |
| [beginDocument](../../com.aspose.html.rendering.doc/docdevice/begindocument/)(Document) | ドキュメントのレンダリングを開始します。 |
| [beginElement](../../com.aspose.html.rendering.doc/docdevice/beginelement/)(Element, RectangleF) | html ノードのレンダリングを開始します。 |
| [beginPage](../../com.aspose.html.rendering.doc/docdevice/beginpage/)(SizeF) | 新しいページのレンダリングを開始します。 |
| [clip](../../com.aspose.html.rendering.doc/docdevice/clip/)(FillRule) | 現在のクリッピングパスを現在のパスと交差させ、FillMode ルールを使用して塗りつぶす領域を決定することで変更します。このメソッドは現在のパスを終了させます。 |
| [closePath](../../com.aspose.html.rendering.doc/docdevice/closepath/)() | 現在のサブパスを、現在点からサブパスの開始点へ直線セグメントを追加して閉じます。現在のサブパスがすでに閉じている場合、\"ClosePath\" は何もしません。この演算子は現在のサブパスを終了させます。現在のパスに別のセグメントを追加すると、新しいサブパスが開始されます。たとえ新しいセグメントが \"ClosePath\" メソッドで到達した終点から始まってもです。 |
| [cubicBezierTo](../../com.aspose.html.rendering.doc/docdevice/cubicbezierto/)(PointF, PointF, PointF) | 現在のパスに3次ベジェ曲線を追加します。曲線は現在点から点 pt2 まで伸び、pt1 と pt2 をベジェ制御点として使用します。新しい現在点は pt3 です。 |
| [dispose](../../com.aspose.html.rendering/device-2/dispose/)() |  |
| [drawImage](../../com.aspose.html.rendering.doc/docdevice/drawimage/)(byte[], WebImageFormat, RectangleF) | 指定された画像を描画します。 |
| [endDocument](../../com.aspose.html.rendering/device-2/enddocument/)() |  |
| [endElement](../../com.aspose.html.rendering.doc/docdevice/endelement/)(Element) | html ノードのレンダリングを終了します。 |
| [endPage](../../com.aspose.html.rendering.doc/docdevice/endpage/)() | 現在のページのレンダリングを終了します。 |
| [fill](../../com.aspose.html.rendering.doc/docdevice/fill/)(FillRule) | 現在のパスで囲まれた全領域を塗りつぶします。パスが複数の切り離されたサブパスで構成されている場合、すべてのサブパスの内部をまとめて塗りつぶします。このメソッドは現在のパスを終了させます。 |
| [fillText](../../com.aspose.html.rendering.doc/docdevice/filltext/)(String, PointF) | 指定された位置に指定されたテキスト String を塗りつぶします。 |
| [flush](../../com.aspose.html.rendering.doc/docdevice/flush/)() | すべてのデータを出力ストリームにフラッシュします。 |
| [lineTo](../../com.aspose.html.rendering.doc/docdevice/lineto/)(PointF) | 現在点から点 (pt) へ直線セグメントを追加します。新しい現在点は pt です。 |
| [moveTo](../../com.aspose.html.rendering.doc/docdevice/moveto/)(PointF) | 現在点をパラメータ pt の座標へ移動させ、接続線セグメントを省略することで新しいサブパスを開始します。現在のパス内で以前のパス構築メソッドが \"MoveTo\" でもあった場合、新しい \"MoveTo\" がそれを上書きします。以前の \"MoveTo\" 操作の痕跡はパスに残りません。 |
| [restoreGraphicContext](../../com.aspose.html.rendering/device-2/restoregraphiccontext/)() |  |
| [saveGraphicContext](../../com.aspose.html.rendering/device-2/savegraphiccontext/)() |  |
| [stroke](../../com.aspose.html.rendering.doc/docdevice/stroke/)() | 現在のパスに沿って線をストロークします。ストロークされた線はパス内の各直線または曲線セグメントに沿い、セグメントの中心に位置し、側面はそれに平行です。パスの各サブパスは個別に処理されます。このメソッドは現在のパスを終了させます。 |
| [strokeAndFill](../../com.aspose.html.rendering.doc/docdevice/strokeandfill/)(FillRule) | 現在のパスをストロークおよび塗りつぶしします。このメソッドは現在のパスを終了させます。 |
| [strokeText](../../com.aspose.html.rendering.doc/docdevice/stroketext/)(String, PointF) | 指定された位置に指定されたテキスト String をストロークします。 |

## その他のメンバー

| 名前 | 説明 |
| --- | --- |
| class [DocGraphicContext](../../com.aspose.html.rendering.doc/docdevice.docgraphiccontext) | DocDevice の現在のグラフィック制御パラメータを保持します。これらのパラメータは、グラフィック演算子が実行されるグローバルフレームワークを定義します。 |

### 関連項目

* class [Device&lt;TGraphicContext,TRenderingOptions&gt;](../../com.aspose.html.rendering/device-2/)
* class [DocGraphicContext](../docdevice.docgraphiccontext/)
* class [DocRenderingOptions](../docrenderingoptions/)
* package [com.aspose.html.rendering.doc](../../com.aspose.html.rendering.doc/)
* package [Aspose.HTML](../../)
