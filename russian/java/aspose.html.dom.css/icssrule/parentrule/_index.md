---
title: "ICSSRule.ParentRule"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Свойство ICSSRule. Если это правило находится внутри другого правила, например правило стиля внутри блока media, это будет содержащее правило. Если это правило не вложено ни в одно другое правило, возвращается null."
type: docs

url: /ru/java/com.aspose.html.dom.css/icssrule/parentrule/
---
## ICSSRule.ParentRule property

Если это правило находится внутри другого правила (например правило стиля внутри блока @media), это будет содержащее правило. Если это правило не вложено ни в одно другое правило, возвращается null.

```java
public ICSSRule ParentRule { get; }
```

### Property Value

Объект [`CSSRule`](../), представляющий тип содержащих правил. Если текущее правило находится внутри медиазапроса, будет возвращён [`CSSMediaRule`](../../icssmediarule/). В противном случае возвращается null.

### См. также

* interface [ICSSRule](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
