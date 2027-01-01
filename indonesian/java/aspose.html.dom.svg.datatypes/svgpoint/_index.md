---
title: "SVGPoint Kelas"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "kelas com.aspose.html.dom.svg.datatypes.SVGPoint. Banyak antarmuka SVG DOM merujuk pada objek kelas SVGPoint. SVGPoint adalah pasangan koordinat x y. Ketika digunakan dalam operasi matriks, SVGPoint diperlakukan sebagai vektor berbentuk x y 1. Jika objek SVGRect ditetapkan sebagai hanya-baca, maka mencoba menetapkan salah satu atributnya akan menghasilkan pengecualian yang dilemparkan"
type: docs

url: /id/java/com.aspose.html.dom.svg.datatypes/svgpoint/
---
## SVGPoint class

Banyak antarmuka SVG DOM merujuk pada objek kelas SVGPoint. Sebuah SVGPoint adalah pasangan koordinat (x, y). Ketika digunakan dalam operasi matriks, SVGPoint diperlakukan sebagai vektor dengan bentuk: [x] [y] [1] Jika sebuah objek SVGRect ditetapkan sebagai read only, maka upaya untuk menetapkan salah satu atributnya akan menghasilkan pengecualian yang dilemparkan.

```java
public class SVGPoint : SVGValueType
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [X](../../com.aspose.html.dom.svg.datatypes/svgpoint/x/) { get; set; } | Koordinat X. |
| [Y](../../com.aspose.html.dom.svg.datatypes/svgpoint/y/) { get; set; } | Koordinat Y. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [dispose](../../com.aspose.html.dom.svg.datatypes/svgvaluetype/dispose/)() | Melepaskan sumber daya yang tidak terkelola dan - secara opsional - terkelola. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Metode ini digunakan untuk mengambil objek ECMAScript. |
| [matrixTransform](../../com.aspose.html.dom.svg.datatypes/svgpoint/matrixtransform/)(SVGMatrix) | Menerapkan transformasi matriks 2x3 pada objek SVGPoint ini dan mengembalikan objek SVGPoint baru yang telah ditransformasi: newpoint = matrix* thispoint |
| [toString](../../com.aspose.html.dom.svg.datatypes/svgpoint/toString/)() | Mengembalikan String yang merepresentasikan instance ini. |

### Lihat Juga

* class [SVGValueType](../svgvaluetype/)
* package [com.aspose.html.dom.svg.datatypes](../../com.aspose.html.dom.svg.datatypes/)
* package [Aspose.HTML](../../)
