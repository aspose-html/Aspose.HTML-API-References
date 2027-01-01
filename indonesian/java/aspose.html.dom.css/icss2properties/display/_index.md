---
title: "ICSS2Properties.Display"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "Properti ICSS2Properties. Nilai-nilai properti ini memiliki arti berikut"
type: docs

url: /id/java/com.aspose.html.dom.css/icss2properties/display/
---
## ICSS2Properties.Display property

Nilai-nilai properti ini memiliki arti berikut:

block - Nilai ini menyebabkan elemen menghasilkan kotak blok utama. inline - Nilai ini menyebabkan elemen menghasilkan satu atau beberapa kotak inline. list-item - Nilai ini menyebabkan elemen (mis., LI dalam HTML) menghasilkan kotak blok utama dan kotak inline list-item. Untuk informasi tentang daftar dan contoh pemformatan daftar, silakan lihat bagian tentang [lists](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#lists). marker - Nilai ini mendeklarasikan [generated content](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html) sebelum atau sesudah sebuah kotak sebagai penanda. Nilai ini hanya boleh digunakan dengan [:before and :after pseudo-elements](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#before-after-content) yang melekat pada elemen level blok. Dalam kasus lain, nilai ini diinterpretasikan sebagai 'inline'. Silakan lihat bagian tentang [markers](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#markers) untuk informasi lebih lanjut. none - Nilai ini menyebabkan elemen tidak menghasilkan kotak apa pun dalam [formatting structure](https://www.w3.org/TR/1998/REC-CSS2-19980512/intro.html#formatting-structure) (yaitu, elemen tidak berpengaruh pada tata letak). Elemen turunannya juga tidak menghasilkan kotak apa pun; perilaku ini tidak dapat diubah dengan mengatur properti ['display'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-display) pada turunannya. Perlu dicatat bahwa display 'none' tidak membuat kotak tak terlihat; ia tidak membuat kotak sama sekali. CSS menyediakan mekanisme yang memungkinkan elemen menghasilkan kotak dalam struktur pemformatan yang memengaruhi pemformatan tetapi tidak terlihat sendiri. Silakan lihat bagian tentang [visibility](https://www.w3.org/TR/1998/REC-CSS2-19980512/visufx.html#visibility) untuk detail.

```java
public String Display { get; set; }
```

### Nilai Kembalian

properti display

### Lihat Juga

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
