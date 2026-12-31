---
title: "ICSSRule.ParentRule"
second_title: "Aspose.HTML für Java API-Referenz"
description: "ICSSRule‑Eigenschaft. Wenn diese Regel innerhalb einer anderen Regel enthalten ist, z. B. eine style rule in einem media block, ist dies die übergeordnete Regel. Wenn diese Regel nicht in einer anderen Regel verschachtelt ist, wird null zurückgegeben."
type: docs

url: /de/java/com.aspose.html.dom.css/icssrule/parentrule/
---
## ICSSRule.ParentRule property

Wenn diese Regel innerhalb einer anderen Regel enthalten ist (z. B. eine style rule in einem @media block), ist dies die übergeordnete Regel. Wenn diese Regel nicht in einer anderen Regel verschachtelt ist, wird null zurückgegeben.

```java
public ICSSRule ParentRule { get; }
```

### Property Value

Ein [`CSSRule`](../), das den Typ der übergeordneten Regeln darstellt. Wenn die aktuelle Regel innerhalb einer media query ist, würde dies [`CSSMediaRule`](../../icssmediarule/) zurückgeben. Andernfalls wird null zurückgegeben.

### Siehe auch

* interface [ICSSRule](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
