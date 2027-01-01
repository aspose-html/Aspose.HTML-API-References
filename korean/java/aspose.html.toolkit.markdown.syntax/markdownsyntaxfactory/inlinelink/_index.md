---
title: "MarkdownSyntaxFactory.InlineLink"
second_title: "Aspose.HTML for Java API 참조"
description: "MarkdownSyntaxFactory 메서드. InlineLinkSyntaxNode를 생성합니다"
type: docs

url: /ko/java/com.aspose.html.toolkit.markdown.syntax/markdownsyntaxfactory/inlinelink/
---
## InlineLink(MarkdownSyntaxToken, MarkdownSyntaxToken, MarkdownSyntaxToken, LinkDestinationSyntaxNode, LinkTitleSyntaxNode, MarkdownSyntaxToken) {#inlinelink}

생성합니다 [`InlineLinkSyntaxNode`](../../inlinelinksyntaxnode/).

```java
public InlineLinkSyntaxNode InlineLink(MarkdownSyntaxToken contentOpening, 
    MarkdownSyntaxToken contentClosing, MarkdownSyntaxToken declarationOpening, 
    LinkDestinationSyntaxNode destination, LinkTitleSyntaxNode title, 
    MarkdownSyntaxToken declarationClosing)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| contentOpening | MarkdownSyntaxToken | contentOpening입니다. |
| contentClosing | MarkdownSyntaxToken | contentClosing입니다. |
| declarationOpening | MarkdownSyntaxToken | declarationOpening입니다. |
| destination | LinkDestinationSyntaxNode | 목적지. |
| title | LinkTitleSyntaxNode | 제목. |
| declarationClosing | MarkdownSyntaxToken | 선언 마감. |

### 반환 값

해당 InlineLinkSyntax.

### 또 보기

* class [InlineLinkSyntaxNode](../../inlinelinksyntaxnode/)
* class [MarkdownSyntaxToken](../../markdownsyntaxtoken/)
* class [LinkDestinationSyntaxNode](../../linkdestinationsyntaxnode/)
* class [LinkTitleSyntaxNode](../../linktitlesyntaxnode/)
* class [MarkdownSyntaxFactory](../)
* package [com.aspose.html.toolkit.markdown.syntax](../../../com.aspose.html.toolkit.markdown.syntax/)
* package [Aspose.HTML](../../../)

---

## InlineLink(String, String, String) {#inlinelink_1}

InlineLink를 생성합니다.

```java
public InlineLinkSyntaxNode InlineLink(String text, String destination, String title)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 텍스트 | 문자열 | 링크 텍스트. |
| destination | 문자열 | String 대상. |
| title | 문자열 | String 제목. |

### 반환 값

LinkReferenceDefinitionSyntax.

### 또 보기

* class [InlineLinkSyntaxNode](../../inlinelinksyntaxnode/)
* class [MarkdownSyntaxFactory](../)
* package [com.aspose.html.toolkit.markdown.syntax](../../../com.aspose.html.toolkit.markdown.syntax/)
* package [Aspose.HTML](../../../)
