---
title: "SVGPathSeg класс"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "com.aspose.html.dom.svg.paths.SVGPathSeg класс. Интерфейс SVGPathSeg является базовым интерфейсом, который соответствует отдельной команде в спецификации данных пути."
type: docs

url: /ru/java/com.aspose.html.dom.svg.paths/svgpathseg/
---
## SVGPathSeg class

Интерфейс SVGPathSeg является базовым интерфейсом, соответствующим одной команде в спецификации данных пути.

```java
public abstract class SVGPathSeg : SVGValueType
```

## Свойства

| Имя | Описание |
| --- | --- |
| [getPathSegType](../../com.aspose.html.dom.svg.paths/svgpathseg/pathsegtype/) Тип сегмента пути, указанный одной из констант, определённых в этом интерфейсе. |
| [getPathSegTypeAsLetter](../../com.aspose.html.dom.svg.paths/svgpathseg/pathsegtypeasletter/) Тип сегмента пути, указанный соответствующей односимвольной командой. |

## Методы

| Имя | Описание |
| --- | --- |
| [dispose](../../com.aspose.html.dom.svg.datatypes/svgvaluetype/dispose/)() | Освобождает неуправляемые и — при необходимости — управляемые ресурсы. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Этот метод используется для получения объекта ECMAScript. |

## Поля

| Имя | Описание |
| --- | --- |
| const [PATHSEG_ARC_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_arc_abs/) | Соответствует абсолютной командой "arcto" (A) в данных пути. |
| const [PATHSEG_ARC_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_arc_rel/) | Соответствует относительной командой "arcto" (a) в данных пути. |
| const [PATHSEG_CLOSEPATH](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_closepath/) | Соответствует командой "closepath" (z) в данных пути. |
| const [PATHSEG_CURVETO_CUBIC_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_cubic_abs/) | Соответствует абсолютной кубической командой Bézier curveto (C) в данных пути. |
| const [PATHSEG_CURVETO_CUBIC_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_cubic_rel/) | Соответствует "relative cubic Bézier curveto" (c) команде данных пути. |
| const [PATHSEG_CURVETO_CUBIC_SMOOTH_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_cubic_smooth_abs/) | Соответствует "absolute smooth cubic curveto" (S) команде данных пути. |
| const [PATHSEG_CURVETO_CUBIC_SMOOTH_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_cubic_smooth_rel/) | Соответствует "relative smooth cubic curveto" (s) команде данных пути. |
| const [PATHSEG_CURVETO_QUADRATIC_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_quadratic_abs/) | Соответствует "absolute quadratic Bézier curveto" (Q) команде данных пути. |
| const [PATHSEG_CURVETO_QUADRATIC_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_quadratic_rel/) | Соответствует "relative quadratic Bézier curveto" (q) команде данных пути. |
| const [PATHSEG_CURVETO_QUADRATIC_SMOOTH_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_quadratic_smooth_abs/) | Соответствует "absolute smooth quadratic curveto" (T) команде данных пути. |
| const [PATHSEG_CURVETO_QUADRATIC_SMOOTH_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_quadratic_smooth_rel/) | Соответствует "relative smooth quadratic curveto" (t) команде данных пути. |
| const [PATHSEG_LINETO_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_abs/) | Соответствует "absolute lineto" (L) команде данных пути. |
| const [PATHSEG_LINETO_HORIZONTAL_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_horizontal_abs/) | Соответствует " absolute horizontal lineto" (H) команде данных пути. |
| const [PATHSEG_LINETO_HORIZONTAL_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_horizontal_rel/) | Соответствует "relative horizontal lineto" (h) команде данных пути. |
| const [PATHSEG_LINETO_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_rel/) | Соответствует "relative lineto" (l) команде данных пути. |
| const [PATHSEG_LINETO_VERTICAL_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_vertical_abs/) | Соответствует "absolute vertical lineto" (V) команде данных пути. |
| const [PATHSEG_LINETO_VERTICAL_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_vertical_rel/) | Соответствует "relative vertical lineto" (v) команде данных пути. |
| const [PATHSEG_MOVETO_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_moveto_abs/) | Соответствует "absolute moveto" (M) команде данных пути. |
| const [PATHSEG_MOVETO_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_moveto_rel/) | Соответствует "relative moveto" (m) команде данных пути. |
| const [PATHSEG_UNKNOWN](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_unknown/) | Тип единицы не является одним из предопределённых типов. Недопустимо пытаться определить новое значение этого типа или переключать существующее значение на этот тип. |

### См. также

* class [SVGValueType](../../com.aspose.html.dom.svg.datatypes/svgvaluetype/)
* package [com.aspose.html.dom.svg.paths](../../com.aspose.html.dom.svg.paths/)
* package [Aspose.HTML](../../)
