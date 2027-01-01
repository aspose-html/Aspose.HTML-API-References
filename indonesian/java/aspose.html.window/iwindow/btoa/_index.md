---
title: "IWindow.Btoa"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "Metode IWindow. Menerima data masukan dalam bentuk Unicode String yang hanya berisi karakter dalam rentang U0000 hingga U00FF, masing-masing mewakili byte biner dengan nilai 0x00 hingga 0xFF, dan mengubahnya menjadi representasi base64 yang dikembalikan."
type: docs

url: /id/java/com.aspose.html.window/iwindow/btoa/
---
## IWindow.Btoa method

Mengambil data input, dalam bentuk Unicode String yang hanya berisi karakter dalam rentang U+0000 hingga U+00FF, masing-masing mewakili byte biner dengan nilai 0x00 hingga 0xFF, dan mengonversinya ke representasi base64, yang kemudian dikembalikan.

```java
public String Btoa(String data)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| data | String | Unicode String yang hanya berisi karakter dalam rentang U+0000 hingga U+00FF. |

### Nilai Kembalian

String base64.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | Melemparkan pengecualian DOMException "InvalidCharacterError" jika String masukan berisi karakter di luar rentang. |

### Lihat Juga

* interface [IWindow](../)
* package [com.aspose.html.window](../../../com.aspose.html.window/)
* package [Aspose.HTML](../../../)
