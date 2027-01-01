---
title: "MarkdownSyntaxFactory.InlineImage"
second_title: "Aspose.HTML for Java API リファレンス"
description: "MarkdownSyntaxFactory メソッド。InlineImageSyntaxNode を作成します"
type: docs

url: /ja/java/com.aspose.html.toolkit.markdown.syntax/markdownsyntaxfactory/inlineimage/
---
## InlineImage(String, String, String) {#inlineimage_1}

[`InlineImageSyntaxNode`](../../inlineimagesyntaxnode/) を作成します。

```java
public InlineImageSyntaxNode InlineImage(String altText, String href, String title)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| altText | 文字列 | 代替テキスト。 |
| href | 文字列 | 画像の URL。 |
| タイトル | 文字列 | タイトル。 |

### 戻り値

InlineImageSyntax。

### 関連項目

* class [InlineImageSyntaxNode](../../inlineimagesyntaxnode/)
* class [MarkdownSyntaxFactory](../)
* package [com.aspose.html.toolkit.markdown.syntax](../../../com.aspose.html.toolkit.markdown.syntax/)
* package [Aspose.HTML](../../../)

---

## InlineImage(MarkdownSyntaxToken, MarkdownSyntaxToken, MarkdownSyntaxToken, LinkDestinationSyntaxNode, LinkTitleSyntaxNode, MarkdownSyntaxToken) {#inlineimage}

[`InlineImageSyntaxNode`](../../inlineimagesyntaxnode/) を作成します。

```java
public InlineImageSyntaxNode InlineImage(MarkdownSyntaxToken contentOpening, 
    MarkdownSyntaxToken contentClosing, MarkdownSyntaxToken declarationOpening, 
    LinkDestinationSyntaxNode destination, LinkTitleSyntaxNode title, 
    MarkdownSyntaxToken declarationClosing)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| contentOpening | MarkdownSyntaxToken | contentOpening。 |
| contentClosing | MarkdownSyntaxToken | contentClosing。 |
| declarationOpening | MarkdownSyntaxToken | declarationOpening。 |
| destination | LinkDestinationSyntaxNode | 目的地。 |
| タイトル | LinkTitleSyntaxNode | タイトル。 |
| declarationClosing | MarkdownSyntaxToken | この declarationClosing。 |

### 戻り値

InlineImageSyntax。

### 関連項目

* class [InlineImageSyntaxNode](../../inlineimagesyntaxnode/)
* class [MarkdownSyntaxToken](../../markdownsyntaxtoken/)
* class [LinkDestinationSyntaxNode](../../linkdestinationsyntaxnode/)
* class [LinkTitleSyntaxNode](../../linktitlesyntaxnode/)
* class [MarkdownSyntaxFactory](../)
* package [com.aspose.html.toolkit.markdown.syntax](../../../com.aspose.html.toolkit.markdown.syntax/)
* package [Aspose.HTML](../../../)
