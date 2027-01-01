---
title: "ICSS2Properties.Position"
second_title: "Aspose.HTML for Java API リファレンス"
description: "ICSS2Properties プロパティ。このプロパティの値は以下の意味を持ちます"
type: docs

url: /ja/java/com.aspose.html.dom.css/icss2properties/position/
---
## ICSS2Properties.Position property

このプロパティの値は以下の意味を持ちます：

static - ボックスは通常のボックスで、[normal flow](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#normal-flow) に従って配置されます。['left'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-left) と ['top'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-top) プロパティは適用されません。relative - ボックスの位置は [normal flow](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#normal-flow) に基づいて計算されます（これを normal flow の位置と呼びます）。その後、ボックスは [relative](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#relative-positioning) にオフセットされ、通常位置からずれます。ボックス B が相対位置指定されている場合、次のボックスの位置は B がオフセットされていないかのように計算されます。absolute - ボックスの位置（および場合によってはサイズ）は ['left'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-left)、['right'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-right)、['top'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-top)、['bottom'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-bottom) プロパティで指定されます。これらのプロパティはボックスの [containing block](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#containing-block) に対するオフセットを指定します。絶対位置指定されたボックスは normal flow から除外されます。これは、後続の兄弟要素のレイアウトに影響しないことを意味します。また、[absolutely positioned](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#absolutely-positioned) ボックスはマージンを持ちますが、他のマージンとは [collapse](https://www.w3.org/TR/1998/REC-CSS2-19980512/box.html#collapsing-margins) しません。fixed - ボックスの位置は 'absolute' モデルに従って計算されますが、加えてボックスはある参照に対して [fixed](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#fixed-positioning) されます。[continuous media](https://www.w3.org/TR/1998/REC-CSS2-19980512/media.html#continuous-media-group) の場合、ボックスは [viewport](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#viewport) に対して固定され（スクロールしても動きません）、[paged media](https://www.w3.org/TR/1998/REC-CSS2-19980512/media.html#paged-media-group) の場合、ページに対して固定されます。たとえそのページが [viewport](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#viewport) を通して表示されている場合でも（たとえば印刷プレビューの場合）。著者はメディア依存的に 'fixed' を指定したい場合があります。

```java
public String Position { get; set; }
```

### 戻り値

position プロパティ

### 関連項目

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
