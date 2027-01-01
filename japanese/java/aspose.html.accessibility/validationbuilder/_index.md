---
title: "ValidationBuilder クラス"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.accessibility.ValidationBuilder クラス。ValidationBuilder クラスは構成手順の具体的実装を提供します。クラス ValidationSettings のメソッドと設定を定義します。"
type: docs

url: /ja/java/com.aspose.html.accessibility/validationbuilder/
---
## ValidationBuilder class

ValidationBuilder クラスは構成手順の具体的実装を提供します。クラス ValidationSettings のメソッドと設定を定義します。

```java
public class ValidationBuilder
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| static [getAll](../../com.aspose.html.accessibility/validationbuilder/all/) すべてのレベルとすべてのテクノロジー設定を含みます |
| static [getDefault](../../com.aspose.html.accessibility/validationbuilder/default/) デフォルト設定：General テクノロジーのみが使用され、最低基準レベルが適用されます |
| static [getNone](../../com.aspose.html.accessibility/validationbuilder/none/) 設定なし - パラメータは指定されていません。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [allLevels](../../com.aspose.html.accessibility/validationbuilder/alllevels/)() | すべての基準レベルを設定するメソッドです。また、ドキュメントが3つのレベルすべての基準に従ってチェックされることを示します。 |
| [allTechnologies](../../com.aspose.html.accessibility/validationbuilder/alltechnologies/)() | すべてのテクノロジーをテスト基準に設定するメソッドです。 |
| [setHTMLTags](../../com.aspose.html.accessibility/validationbuilder/sethtmltags/)(params String[]) | チェック対象の HTML タグのリスト。タグが明示的に指定されていない場合、タグ配列は空となり、すべてのタグがチェック対象になります。 |
| [useCSS](../../com.aspose.html.accessibility/validationbuilder/usecss/)() | CSS テクノロジーをルールセットに含めるメソッドです。 |
| [useFailures](../../com.aspose.html.accessibility/validationbuilder/usefailures/)() | 失敗項目をルールセットに含めるメソッドです。 |
| [useGeneral](../../com.aspose.html.accessibility/validationbuilder/usegeneral/)() | General テクノロジーをルールセットに含めるメソッドです。 |
| [useHighestLevel](../../com.aspose.html.accessibility/validationbuilder/usehighestlevel/)() | ルールで基準の最高レベル AAA を使用します。 |
| [useHTML](../../com.aspose.html.accessibility/validationbuilder/usehtml/)() | HTML テクノロジーをルールセットに含めるメソッドです。 |
| [useLowestLevel](../../com.aspose.html.accessibility/validationbuilder/uselowestlevel/)() | ルールの基準で最低レベル A を使用する |
| [useMiddleLevel](../../com.aspose.html.accessibility/validationbuilder/usemiddlelevel/)() | ルールの基準で中間レベル AA を使用する |
| [useScript](../../com.aspose.html.accessibility/validationbuilder/usescript/)() | ルールのセットに ClientSideScript テクノロジーを含むメソッド |

### 関連項目

* package [com.aspose.html.accessibility](../../com.aspose.html.accessibility/)
* package [Aspose.HTML](../../)
