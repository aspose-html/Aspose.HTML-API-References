---
title: "ICSSValueList.Item"
second_title: "Aspose.HTML för Java API-referens"
description: "ICSSValueList‑egenskapen. Denna metod används för att hämta ett CSSValue med ett ordinalt index. Ordningen i denna samling representerar ordningen på värdena i CSS‑stilegenskapen. Om index är större än eller lika med antalet värden i listan returneras null."
type: docs

url: /sv/java/com.aspose.html.dom.css/icssvaluelist/item/
---
## ICSSValueList indexer

Denna metod används för att hämta ett CSSValue med ett ordinalt index. Ordningen i denna samling representerar ordningen på värdena i CSS‑stilegenskapen. Om index är större än eller lika med antalet värden i listan returneras null.

Se även [CSSOM](https://www.w3.org/TR/2000/REC-DOM-Level-2-Style-20001113/css.html#CSS-CSSValueList)[#CSSValueList](https://www.w3.org/TR/2000/REC-DOM-Level-2-Style-20001113/css.html#CSS-CSSValueList).

```java
public CSSValue this[int index] { get; }
```

### Returvärde

Det [`CSSValue`](../../cssvalue/) på indexpositionen i [`CSSValueList`](../../cssvaluelist/), eller null om det inte är ett giltigt index.

### Property Value

Indexet i samlingen.

## Anmärkningar

Denna funktion definierades ursprungligen i specifikationen [DOM Style Level 2](https://www.w3.org/TR/DOM-Level-2-Style), men har sedan dess tagits bort från alla standardiseringsinsatser.

Den har ersatts av ett modernt, men inkompatibelt, [CSS Typed Object Model API](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Typed_OM_API) som nu är på den standardiserade vägen.

### Se även

* class [CSSValue](../../cssvalue/)
* interface [ICSSValueList](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
