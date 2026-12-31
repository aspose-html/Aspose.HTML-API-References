---
title: "IStyleSheetList‑Schnittstelle"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.dom.css.IStyleSheetList‑Interface. Das StyleSheetList‑Interface stellt eine Liste von CSSStyleSheet‑Objekten dar. Eine Instanz dieses Objekts kann über Document.styleSheets zurückgegeben werden."
type: docs

url: /de/java/com.aspose.html.dom.css/istylesheetlist/
---
## IStyleSheetList interface

Das StyleSheetList‑Interface stellt eine Liste von [`CSSStyleSheet`](../icssstylesheet/)‑Objekten dar. Eine Instanz dieses Objekts kann über [`Document.styleSheets`](../../com.aspose.html.dom/document/stylesheets/) zurückgegeben werden.

Die vom Objekt unterstützten Eigenschaftsindizes sind die Zahlen im Bereich null bis eins weniger als die Anzahl der von der Sammlung dargestellten CSS-Stylesheets. Wenn es keine solchen CSS-Stylesheets gibt, gibt es keine unterstützten Eigenschaftsindizes.

```java
public interface IStyleSheetList : IEnumerable<ICSSStyleSheet>
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [getItem](../../com.aspose.html.dom.css/istylesheetlist/item/) Die item(index)-Methode muss das index‑te [`CSS style sheet`](../icssstylesheet/) in der Sammlung zurückgeben. Wenn es kein index‑tes Objekt in der Sammlung gibt, muss die Methode null zurückgeben. |
| [getLength](../../com.aspose.html.dom.css/istylesheetlist/length/) Das length-Attribut muss die Anzahl der von der Sammlung dargestellten CSS-Stylesheets zurückgeben. Der Bereich gültiger Kind‑Stylesheet‑Indizes ist 0 bis length‑1 inklusive. |

## Hinweise

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

Referenz

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # stylesheetlist](https://drafts.csswg.org/cssom/#stylesheetlist) – The CSSOM definition.

### Siehe auch

* interface [ICSSStyleSheet](../icssstylesheet/)
* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
