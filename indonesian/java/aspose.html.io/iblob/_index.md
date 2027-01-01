---
title: "Antarmuka IBlob"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "Antarmuka com.aspose.html.io.IBlob. Sebuah objek Blob mengacu pada urutan byte dan memiliki atribut size yang merupakan total jumlah byte dalam urutan tersebut serta atribut type yang merupakan String ber-encoding ASCII dalam huruf kecil yang mewakili tipe media dari urutan byte."
type: docs

url: /id/java/com.aspose.html.io/iblob/
---
## IBlob interface

Objek Blob mengacu pada urutan byte, dan memiliki atribut ukuran yang merupakan total jumlah byte dalam urutan byte, serta atribut tipe, yang merupakan String berkode ASCII dalam huruf kecil yang mewakili tipe media dari urutan byte.

```java
public interface IBlob
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [getSize](../../com.aspose.html.io/iblob/size/) Mengembalikan ukuran urutan byte dalam jumlah byte. Saat diakses, agen pengguna yang sesuai harus mengembalikan total jumlah byte yang dapat dibaca oleh objek FileReader atau FileReaderSync, atau 0 jika Blob tidak memiliki byte yang dapat dibaca. |
| [getType](../../com.aspose.html.io/iblob/type/) String ber-encoding ASCII dalam huruf kecil yang mewakili tipe media Blob. Saat diakses, agen pengguna harus mengembalikan tipe Blob sebagai String ber-encoding ASCII dalam huruf kecil, sehingga ketika dikonversi ke urutan byte, menjadi tipe MIME yang dapat diparse, atau String kosong – 0 byte – jika tipe tidak dapat ditentukan. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [slice](../../com.aspose.html.io/iblob/slice/)(ulong, ulong, String) | Mengembalikan objek Blob baru dengan byte mulai dari parameter opsional start hingga sebelum parameter opsional end, serta dengan atribut type yang bernilai parameter opsional contentType. |

### Lihat Juga

* package [com.aspose.html.io](../../com.aspose.html.io/)
* package [Aspose.HTML](../../)
