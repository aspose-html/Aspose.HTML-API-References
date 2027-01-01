---
title: "Sandbox 列挙型"
second_title: "Aspose.HTML for Java API リファレンス"
description: "com.aspose.html.Sandbox 列挙型。サンドボックスフラグセットは、潜在的に信頼できないリソースの機能を制限するために使用される、以下のフラグの 0 個以上の集合です"
type: docs

url: /ja/java/com.aspose.html/sandbox/
---
## Sandbox enumeration

サンドボックスフラグセットは、以下のフラグの 0 個以上の組み合わせで、潜在的に信頼できないリソースの機能を制限するために使用されます。

```java
[Flags]
public enum Sandbox
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| None | `0` | フラグは設定されていません。すべてのサンドボックス機能が許可されます |
| Navigation | `1` | このフラグは、サンドボックス化されたブラウジングコンテキスト自体（またはその内部にさらにネストされたコンテキスト）以外のブラウジングコンテキスト、補助ブラウジングコンテキスト（次に定義される sandboxed auxiliary navigation browsing context フラグで保護されます）、およびトップレベルのブラウジングコンテキスト（以下で定義される sandboxed top-level navigation browsing context フラグで保護されます）へのナビゲーションをコンテンツが行うことを防止します。sandboxed auxiliary navigation browsing context フラグが設定されていない場合、特定のケースでは制限にもかかわらずポップアップ（新しいトップレベルのブラウジングコンテキスト）の開放が許可されます。これらのブラウジングコンテキストは、作成時に設定される許可されたサンドボックスナビゲータを常に1つ持ち、作成したブラウジングコンテキストが実際にそれらをナビゲートできるようにします。（それ以外の場合、sandboxed navigation browsing context フラグにより、たとえ開かれたとしてもナビゲートが防止されます。） |
| AuxiliaryNavigation | `2` | このフラグは、target 属性の使用や window.open() メソッドなどにより、コンテンツが新しい補助ブラウジングコンテキストを作成することを防止します。 |
| TopLevelNavigation | `4` | このフラグは、コンテンツが自身のトップレベルブラウジングコンテキストをナビゲートしたり閉じたりすることを防止します。sandboxed top-level navigation browsing context フラグが設定されていない場合、コンテンツは自身のトップレベルブラウジングコンテキストをナビゲートできますが、他のブラウジングコンテキストは引き続き sandboxed navigation browsing context フラグおよび場合によっては sandboxed auxiliary navigation browsing context フラグによって保護されます。 |
| Plugins | `8` | このフラグは、embed 要素、object 要素、applet 要素の使用や、ネストされたブラウジングコンテキストへのナビゲーションによってプラグインをインスタンス化することを防止します（ただし、プラグインが安全に保護できる場合は除きます）。 |
| Origin | `10` | このフラグはコンテンツを一意のオリジンに強制し、同一オリジンの他のコンテンツへのアクセスを防止します。 |
| Forms | `20` | このフラグはフォーム送信をブロックします。 |
| PointerLock | `40` | このフラグは Pointer Lock API を無効にします。 |
| Scripts | `80` | このフラグはスクリプトの実行をブロックします。 |
| AutomaticFeatures | `100` | このフラグは、動画の自動再生やフォームコントロールの自動フォーカスなど、自動的にトリガーされる機能をブロックします。 |
| Fullscreen | `200` | このフラグはコンテンツが requestFullscreen() メソッドを使用することを防止します。 |
| DocumentDomain | `400` | このフラグはコンテンツが document.domain 機能を使用して実効スクリプトのオリジンを変更することを防止します。 |
| Images | `800` | このフラグは画像の読み込みを無効にします。 |

### 関連項目

* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
