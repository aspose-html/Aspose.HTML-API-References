---
title: "SVGPathSeg klass"
second_title: "Aspose.HTML för Java API-referens"
description: "com.aspose.html.dom.svg.paths.SVGPathSeg klass. Det SVGPathSeg-gränssnittet är ett grundgränssnitt som motsvarar ett enskilt kommando inom en sökvägsdatabeteckning."
type: docs

url: /sv/java/com.aspose.html.dom.svg.paths/svgpathseg/
---
## SVGPathSeg class

SVGPathSeg‑gränssnittet är ett basgränssnitt som motsvarar ett enskilt kommando i en banadata‑specifikation.

```java
public abstract class SVGPathSeg : SVGValueType
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [getPathSegType](../../com.aspose.html.dom.svg.paths/svgpathseg/pathsegtype/) Typen av segmentet enligt en av de konstanter som definierats på detta gränssnitt. |
| [getPathSegTypeAsLetter](../../com.aspose.html.dom.svg.paths/svgpathseg/pathsegtypeasletter/) Typen av segmentet, specificerad av motsvarande enkla teckenkommando. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [dispose](../../com.aspose.html.dom.svg.datatypes/svgvaluetype/dispose/)() | Frigör ohanterade och - valfritt - hanterade resurser. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Denna metod används för att hämta ECMAScript-objektet. |

## Fält

| Namn | Beskrivning |
| --- | --- |
| const [PATHSEG_ARC_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_arc_abs/) | Motsvarar ett "absolut arcto" (A) sökvägsdatakommand. |
| const [PATHSEG_ARC_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_arc_rel/) | Motsvarar ett "relativt arcto" (a) sökvägsdatakommand. |
| const [PATHSEG_CLOSEPATH](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_closepath/) | Motsvarar ett "closepath" (z) sökvägsdatakommand. |
| const [PATHSEG_CURVETO_CUBIC_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_cubic_abs/) | Motsvarar ett "absolut kubiskt Bézier curveto" (C) sökvägsdatakommand. |
| const [PATHSEG_CURVETO_CUBIC_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_cubic_rel/) | Motsvarar ett "relativt kubiskt Bézier curveto" (c) sökvägsdatakommand. |
| const [PATHSEG_CURVETO_CUBIC_SMOOTH_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_cubic_smooth_abs/) | Motsvarar ett "absolut slätt kubiskt curveto" (S) sökvägsdatakommand. |
| const [PATHSEG_CURVETO_CUBIC_SMOOTH_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_cubic_smooth_rel/) | Motsvarar ett "relativt mjukt kubiskt kurveto" (s) sökvägsdatakommandot. |
| const [PATHSEG_CURVETO_QUADRATIC_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_quadratic_abs/) | Motsvarar ett "absolut kvadratiskt Bézier-kurveto" (Q) sökvägsdatakommandot. |
| const [PATHSEG_CURVETO_QUADRATIC_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_quadratic_rel/) | Motsvarar ett "relativt kvadratiskt Bézier-kurveto" (q) sökvägsdatakommandot. |
| const [PATHSEG_CURVETO_QUADRATIC_SMOOTH_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_quadratic_smooth_abs/) | Motsvarar ett "absolut mjukt kvadratiskt kurveto" (T) sökvägsdatakommandot. |
| const [PATHSEG_CURVETO_QUADRATIC_SMOOTH_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_quadratic_smooth_rel/) | Motsvarar ett "relativt mjukt kvadratiskt kurveto" (t) sökvägsdatakommandot. |
| const [PATHSEG_LINETO_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_abs/) | Motsvarar ett "absolut linjeto" (L) sökvägsdatakommandot. |
| const [PATHSEG_LINETO_HORIZONTAL_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_horizontal_abs/) | Motsvarar ett "absolut horisontellt linjeto" (H) sökvägsdatakommandot. |
| const [PATHSEG_LINETO_HORIZONTAL_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_horizontal_rel/) | Motsvarar ett "relativt horisontellt linjeto" (h) sökvägsdatakommandot. |
| const [PATHSEG_LINETO_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_rel/) | Motsvarar ett "relativt linjeto" (l) sökvägsdatakommandot. |
| const [PATHSEG_LINETO_VERTICAL_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_vertical_abs/) | Motsvarar ett "absolut vertikalt linjeto" (V) sökvägsdatakommandot. |
| const [PATHSEG_LINETO_VERTICAL_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_vertical_rel/) | Motsvarar ett "relativt vertikalt linjeto" (v) sökvägsdatakommandot. |
| const [PATHSEG_MOVETO_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_moveto_abs/) | Motsvarar ett "absolut moveto" (M) sökvägsdatakommandot. |
| const [PATHSEG_MOVETO_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_moveto_rel/) | Motsvarar ett "relativt moveto" (m) sökvägsdatakommandot. |
| const [PATHSEG_UNKNOWN](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_unknown/) | Enhetstypen är inte en av de fördefinierade typerna. Det är ogiltigt att försöka definiera ett nytt värde av denna typ eller att försöka byta ett befintligt värde till denna typ. |

### Se även

* class [SVGValueType](../../com.aspose.html.dom.svg.datatypes/svgvaluetype/)
* package [com.aspose.html.dom.svg.paths](../../com.aspose.html.dom.svg.paths/)
* package [Aspose.HTML](../../)
