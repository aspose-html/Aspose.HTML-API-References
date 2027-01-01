---
title: "Kelas SVGPathSeg"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "kelas com.aspose.html.dom.svg.paths.SVGPathSeg. Antarmuka SVGPathSeg adalah antarmuka dasar yang sesuai dengan satu perintah dalam spesifikasi data jalur"
type: docs

url: /id/java/com.aspose.html.dom.svg.paths/svgpathseg/
---
## SVGPathSeg class

Antarmuka SVGPathSeg adalah antarmuka dasar yang sesuai dengan satu perintah dalam spesifikasi data path.

```java
public abstract class SVGPathSeg : SVGValueType
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [getPathSegType](../../com.aspose.html.dom.svg.paths/svgpathseg/pathsegtype/) Tipe segmen jalur sebagaimana ditentukan oleh salah satu konstanta yang didefinisikan pada antarmuka ini. |
| [getPathSegTypeAsLetter](../../com.aspose.html.dom.svg.paths/svgpathseg/pathsegtypeasletter/) Jenis segmen jalur, ditentukan oleh nama perintah satu karakter yang sesuai. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [dispose](../../com.aspose.html.dom.svg.datatypes/svgvaluetype/dispose/)() | Melepaskan sumber daya yang tidak terkelola dan - secara opsional - terkelola. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Metode ini digunakan untuk mengambil objek ECMAScript. |

## Bidang

| Nama | Deskripsi |
| --- | --- |
| const [PATHSEG_ARC_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_arc_abs/) | Mewakili perintah data jalur "arcto absolut" (A). |
| const [PATHSEG_ARC_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_arc_rel/) | Mewakili perintah data jalur "arcto relatif" (a). |
| const [PATHSEG_CLOSEPATH](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_closepath/) | Mewakili perintah data jalur "closepath" (z). |
| const [PATHSEG_CURVETO_CUBIC_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_cubic_abs/) | Mewakili perintah data jalur "cubic Bézier curveto absolut" (C). |
| const [PATHSEG_CURVETO_CUBIC_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_cubic_rel/) | Mengacu pada "relative cubic Bézier curveto" (c) perintah data path. |
| const [PATHSEG_CURVETO_CUBIC_SMOOTH_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_cubic_smooth_abs/) | Mengacu pada "absolute smooth cubic curveto" (S) perintah data path. |
| const [PATHSEG_CURVETO_CUBIC_SMOOTH_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_cubic_smooth_rel/) | Mengacu pada "relative smooth cubic curveto" (s) perintah data path. |
| const [PATHSEG_CURVETO_QUADRATIC_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_quadratic_abs/) | Mengacu pada "absolute quadratic Bézier curveto" (Q) perintah data path. |
| const [PATHSEG_CURVETO_QUADRATIC_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_quadratic_rel/) | Mengacu pada "relative quadratic Bézier curveto" (q) perintah data path. |
| const [PATHSEG_CURVETO_QUADRATIC_SMOOTH_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_quadratic_smooth_abs/) | Mengacu pada "absolute smooth quadratic curveto" (T) perintah data path. |
| const [PATHSEG_CURVETO_QUADRATIC_SMOOTH_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_curveto_quadratic_smooth_rel/) | Mengacu pada "relative smooth quadratic curveto" (t) perintah data path. |
| const [PATHSEG_LINETO_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_abs/) | Mengacu pada "absolute lineto" (L) perintah data path. |
| const [PATHSEG_LINETO_HORIZONTAL_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_horizontal_abs/) | Mengacu pada " absolute horizontal lineto" (H) perintah data path. |
| const [PATHSEG_LINETO_HORIZONTAL_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_horizontal_rel/) | Mengacu pada "relative horizontal lineto" (h) perintah data path. |
| const [PATHSEG_LINETO_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_rel/) | Mengacu pada "relative lineto" (l) perintah data path. |
| const [PATHSEG_LINETO_VERTICAL_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_vertical_abs/) | Mengacu pada "absolute vertical lineto" (V) perintah data path. |
| const [PATHSEG_LINETO_VERTICAL_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_lineto_vertical_rel/) | Mengacu pada "relative vertical lineto" (v) perintah data path. |
| const [PATHSEG_MOVETO_ABS](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_moveto_abs/) | Mengacu pada "absolute moveto" (M) perintah data path. |
| const [PATHSEG_MOVETO_REL](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_moveto_rel/) | Mengacu pada "relative moveto" (m) perintah data path. |
| const [PATHSEG_UNKNOWN](../../com.aspose.html.dom.svg.paths/svgpathseg/pathseg_unknown/) | Tipe unit bukan salah satu tipe yang telah ditentukan. Tidak valid mencoba mendefinisikan nilai baru dengan tipe ini atau mencoba mengubah nilai yang ada menjadi tipe ini. |

### Lihat Juga

* class [SVGValueType](../../com.aspose.html.dom.svg.datatypes/svgvaluetype/)
* package [com.aspose.html.dom.svg.paths](../../com.aspose.html.dom.svg.paths/)
* package [Aspose.HTML](../../)
