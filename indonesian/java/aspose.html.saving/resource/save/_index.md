---
title: "Resource.Save"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "Metode Resource. Menyimpan resource ke aliran yang disediakan"
type: docs

url: /id/java/com.aspose.html.saving/resource/save/
---
## Resource.Save method

Menyimpan sumber daya ke aliran yang disediakan.

```java
public Resource Save(Stream stream, ResourceHandlingContext context)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| aliran | Stream | Aliran tempat resource akan disimpan. |
| konteks | ResourceHandlingContext | Konteks penanganan resource. |

### Nilai Kembalian

Resource ini agar Anda dapat men-chain panggilan.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Dilempar jika [`OutputUrl`](../outputurl/) bernilai `null`. [`OutputUrl`](../outputurl/) harus ditentukan sebelum menyimpan resource karena jika tidak tidak mungkin menentukan referensi yang tepat dalam resource yang merujuk ke resource ini. |

### Lihat Juga

* class [ResourceHandlingContext](../../resourcehandlingcontext/)
* class [Resource](../)
* package [com.aspose.html.saving](../../../com.aspose.html.saving/)
* package [Aspose.HTML](../../../)
