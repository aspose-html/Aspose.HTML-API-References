---
title: "License.SetLicense"
second_title: "Aspose.HTML for Java API リファレンス"
description: "License メソッド。コンポーネントにライセンスを適用します。"
type: docs

url: /ja/java/com.aspose.html/license/setlicense/
---
## SetLicense(String) {#setlicense_1}

コンポーネントにライセンスを付与します。

```java
public void SetLicense(String licenseName)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| licenseName | 文字列 | 完全なファイル名または短いファイル名、あるいは埋め込みリソースの名前を指定できます。空の文字列を使用して評価モードに切り替えます。 |

## Remarks

次の場所でライセンスを検索します:

1. 明示的なパス。

2. Aspose コンポーネント アセンブリを含むフォルダー。

3. クライアントの呼び出しアセンブリを含むフォルダーです。

4. エントリ（スタートアップ）アセンブリを含むフォルダーです。

5. クライアントの呼び出しアセンブリ内の埋め込みリソースです。

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. 明示的なパス。

2. クライアントの呼び出しアセンブリ内の埋め込みリソースです。

2. Aspose コンポーネントの JAR ファイルを含むフォルダーです。

3. クライアントの呼び出し JAR ファイルを含むフォルダーです。

## 例

この例では、コンポーネントが含まれるフォルダー、呼び出し側アセンブリが含まれるフォルダー、エントリ アセンブリのフォルダー、そして呼び出し側アセンブリの埋め込みリソース内で、MyLicense.lic という名前のライセンス ファイルを検索しようとします。

```java
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");
```

コンポーネント JAR ファイル:

```java
License license = new License();
license.setLicense("MyLicense.lic");
```

### 関連項目

* class [License](../)
* package [com.aspose.html](../../../com.aspose.html/)
* package [Aspose.HTML](../../../)

---

## SetLicense(Stream) {#setlicense}

コンポーネントにライセンスを付与します。

```java
public void SetLicense(Stream stream)
```

| パラメータ | 型 | 説明 |
| --- | --- | --- |
| ストリーム | Stream | ライセンスを含むストリームです。 |

## Remarks

このメソッドを使用して、ストリームからライセンスをロードします。

## 例

```java
[C#]

License license = new License();
license.SetLicense(myStream);
```

### 関連項目

* class [License](../)
* package [com.aspose.html](../../../com.aspose.html/)
* package [Aspose.HTML](../../../)
