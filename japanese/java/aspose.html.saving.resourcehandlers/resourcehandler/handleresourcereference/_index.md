---
title: "ResourceHandler.HandleResourceReference"
second_title: "Aspose.HTML for Java API リファレンス"
description: "ResourceHandler メソッド。このメソッドはリソース参照の処理を担当します。このメソッドでは、処理中のリソースへの参照がどのようになるかを設定できます。"
type: docs

url: /ja/java/com.aspose.html.saving.resourcehandlers/resourcehandler/handleresourcereference/
---
## ResourceHandler.HandleResourceReference method

このメソッドはリソース参照の処理を担当します。このメソッドでは、処理対象のリソースへの参照がどのようになるかを設定できます。

```java
public String HandleResourceReference(Resource resource, ResourceHandlingContext context)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| resource | Resource | 処理される [`Resource`](../../../com.aspose.html.saving/resource/) です。 |
| コンテキスト | ResourceHandlingContext | Resource ハンドリング コンテキスト。 |

### 戻り値

現在処理中のリソースへの参照を表す文字列で、親リソースに書き込まれます。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | [`OutputUrl`](../../../com.aspose.html.saving/resource/outputurl/) が `null` で、[`Status`](../../../com.aspose.html.saving/resource/status/) が Saved の場合に発生します。保存されたリソースには [`OutputUrl`](../../../com.aspose.html.saving/resource/outputurl/) を指定する必要があります。指定しないと、このリソースを参照するリソースで正しい参照を指定できなくなります。 |

### 関連項目

* class [Resource](../../../com.aspose.html.saving/resource/)
* class [ResourceHandlingContext](../../../com.aspose.html.saving/resourcehandlingcontext/)
* class [ResourceHandler](../)
* package [com.aspose.html.saving.ResourceHandlers](../../../com.aspose.html.saving.resourcehandlers/)
* package [Aspose.HTML](../../../)
