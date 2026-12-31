---
title: "ICSSRule Schnittstelle"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.dom.css.ICSSRule Schnittstelle. Die CSSRule Schnittstelle ist die abstrakte Basisschnittstelle für jede Art von CSS-Anweisung. Dies umfasst sowohl Regelsets als auch At‑Rules. Von einer Implementierung wird erwartet, dass sie alle in einem CSS-Stylesheet angegebenen Regeln beibehält, selbst wenn die Regel vom Parser nicht erkannt wird. Nicht erkannte Regeln werden über die Schnittstelle dargestellt."
type: docs

url: /de/java/com.aspose.html.dom.css/icssrule/
---
## ICSSRule interface

Die CSSRule-Schnittstelle ist die abstrakte Basisschnittstelle für jede Art von CSS-Anweisung. Dies umfasst sowohl Regelsets als auch At‑Regeln. Von einer Implementierung wird erwartet, dass sie alle in einem CSS‑Stylesheet angegebenen Regeln beibehält, selbst wenn die Regel vom Parser nicht erkannt wird. Nicht erkannte Regeln werden mithilfe der Schnittstelle dargestellt.

```java
public interface ICSSRule
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
[getCSSText]
[setCSSText] The cssText property of the `CSSRule` interface returns the actual text of a [`CSSStyleSheet`](../icssstylesheet/) style-rule. |
| [getParentRule](../../com.aspose.html.dom.css/icssrule/parentrule/) Wenn diese Regel innerhalb einer anderen Regel enthalten ist (z. B. eine Stilregel innerhalb eines @media‑Blocks), ist dies die enthaltende Regel. Wenn diese Regel nicht in einer anderen Regel verschachtelt ist, gibt sie null zurück. |
| [getParentStyleSheet](../../com.aspose.html.dom.css/icssrule/parentstylesheet/) Die parentStyleSheet‑Eigenschaft der `CSSRule` Schnittstelle gibt das [`StyleSheet`](../istylesheet/) Objekt zurück, in dem die aktuelle Regel definiert ist. |
| [getType](../../com.aspose.html.dom.css/icssrule/type/) Der Typ der Regel, wie definiert [CSSOM # dom-cssrule-type](https://drafts.csswg.org/cssom/#dom-cssrule-type). Die Erwartung ist, dass bindungsspezifische Cast-Methoden verwendet werden können, um von einer Instanz des CSSRule-Interfaces auf das spezifische abgeleitete Interface, das durch den Typ impliziert wird, herunterzucasten. |

### Siehe auch

* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
