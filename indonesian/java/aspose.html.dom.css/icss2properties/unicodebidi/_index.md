---
title: "ICSS2Properties.UnicodeBidi"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "Properti ICSS2Properties. Nilai untuk properti ini memiliki arti berikut"
type: docs

url: /id/java/com.aspose.html.dom.css/icss2properties/unicodebidi/
---
## ICSS2Properties.UnicodeBidi property

Nilai untuk properti ini memiliki arti berikut:

normal - Elemen tidak membuka tingkat embedding tambahan sehubungan dengan algoritma bidirectional. Untuk elemen tingkat inline, penyusunan ulang implisit bekerja melintasi batas elemen. embed - Jika elemen bersifat inline-level, nilai ini membuka tingkat embedding tambahan sehubungan dengan algoritma bidirectional. Arah tingkat embedding ini diberikan oleh properti ['direction'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-direction) . Di dalam elemen, penyusunan ulang dilakukan secara implisit. Ini sesuai dengan menambahkan LRE (U+202A; untuk 'direction: ltr') atau RLE (U+202B; untuk 'direction: rtl') di awal elemen dan PDF (U+202C) di akhir elemen. bidi-override - Jika elemen bersifat inline-level atau blok-level yang hanya berisi elemen inline-level, ini membuat override. Ini berarti bahwa di dalam elemen, penyusunan ulang secara ketat mengikuti urutan sesuai properti ['direction'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-direction); bagian implisit dari algoritma bidirectional diabaikan. Ini sesuai dengan menambahkan LRO (U+202D; untuk 'direction: ltr') atau RLO (U+202E; untuk 'direction: rtl') di awal elemen dan PDF (U+202C) di akhir elemen.

```java
public String UnicodeBidi { get; set; }
```

### Nilai Kembalian

properti unicode-bidi

### Lihat Juga

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
