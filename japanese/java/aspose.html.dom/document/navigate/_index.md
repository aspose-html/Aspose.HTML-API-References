---
title: "Document.Navigate"
second_title: "Aspose.HTML for Java API リファレンス"
description: "Document メソッド。指定された Uniform Resource Locator URL のドキュメントを現在のインスタンスに読み込み、以前のコンテンツを置き換えます。"
type: docs

url: /ja/java/com.aspose.html.dom/document/navigate/
---
## Navigate(String) {#navigate_4}

指定された Uniform Resource Locator (URL) から文書を現在のインスタンスにロードし、以前の内容を置き換えます。

```java
public void Navigate(String address)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| アドレス | 文字列 | ドキュメントのアドレスです。現在のディレクトリパスと結合され、絶対 URL が形成されます。 |

### 関連項目

* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## Navigate(Url) {#navigate_1}

指定された Uniform Resource Locator (URL) から文書を現在のインスタンスにロードし、以前の内容を置き換えます。

```java
public void Navigate(Url url)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| url | Url | ドキュメント URL。 |

### 関連項目

* class [Url](../../../com.aspose.html/url/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## Navigate(String, String) {#navigate_6}

指定されたコンテンツから文書をロードし、baseUri を使用して相対リソースを解決し、以前の内容を置き換えます。

```java
public void Navigate(String content, String baseUri)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| コンテンツ | 文字列 | ドキュメントの内容です。 |
| baseUri | 文字列 | 相対リソースを解決するためのベース URI。現在のディレクトリパスと組み合わせて絶対 URL を形成します。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | `baseUri` は `null` です。 |

### 関連項目

* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## Navigate(String, Url) {#navigate_5}

指定されたコンテンツから文書をロードし、baseUri を使用して相対リソースを解決し、以前の内容を置き換えます。

```java
public void Navigate(String content, Url baseUri)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| コンテンツ | 文字列 | ドキュメントの内容です。 |
| baseUri | Url | 相対リソースを解決するためのベース URI。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | `baseUri` は `null` です。 |

### 関連項目

* class [Url](../../../com.aspose.html/url/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## Navigate(Stream, String) {#navigate_3}

指定されたコンテンツから文書をロードし、baseUri を使用して相対リソースを解決し、以前の内容を置き換えます。文書のロードはストリームの現在位置から開始されます。

```java
public void Navigate(Stream content, String baseUri)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| コンテンツ | Stream | ドキュメントの内容です。 |
| baseUri | 文字列 | 相対リソースを解決するためのベース URI。現在のディレクトリパスと組み合わせて絶対 URL を形成します。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | `baseUri` は `null` です。 |

### 関連項目

* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## Navigate(Stream, Url) {#navigate_2}

指定されたコンテンツから文書をロードし、baseUri を使用して相対リソースを解決し、以前の内容を置き換えます。文書のロードはストリームの現在位置から開始されます。

```java
public void Navigate(Stream content, Url baseUri)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| コンテンツ | Stream | ドキュメントの内容です。 |
| baseUri | Url | 相対リソースを解決するためのベース URI。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | `baseUri` は `null` です。 |

### 関連項目

* class [Url](../../../com.aspose.html/url/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## Navigate(RequestMessage) {#navigate}

指定されたリクエストオブジェクトに基づいて文書をロードし、以前の内容を置き換えます。

```java
public void Navigate(RequestMessage request)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| リクエスト | RequestMessage | ドキュメントコンテンツの読み込みに使用されるリクエストオブジェクト。 |

### 関連項目

* class [RequestMessage](../../../com.aspose.html.net/requestmessage/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
