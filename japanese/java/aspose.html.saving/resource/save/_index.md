---
title: "Resource.Save"
second_title: "Aspose.HTML for Java API リファレンス"
description: "Resource メソッド。 提供されたストリームにリソースを保存します。"
type: docs

url: /ja/java/com.aspose.html.saving/resource/save/
---
## Resource.Save method

提供されたストリームにリソースを保存します。

```java
public Resource Save(Stream stream, ResourceHandlingContext context)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ストリーム | Stream | リソースが保存されるストリーム。 |
| コンテキスト | ResourceHandlingContext | Resource ハンドリング コンテキスト。 |

### 戻り値

このリソースは、呼び出しをチェーンできるようにします。

### 例外

| 例外 | 条件 |
| --- | --- |
| InvalidOperationException | `[`OutputUrl`](../outputurl/)` が `null` の場合に発生します。リソースを保存する前に [`OutputUrl`](../outputurl/) を指定する必要があります。そうしないと、このリソースを参照するリソースで正しい参照を指定できません。 |

### 関連項目

* class [ResourceHandlingContext](../../resourcehandlingcontext/)
* class [Resource](../)
* package [com.aspose.html.saving](../../../com.aspose.html.saving/)
* package [Aspose.HTML](../../../)
