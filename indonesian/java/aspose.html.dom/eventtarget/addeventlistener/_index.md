---
title: "EventTarget.AddEventListener"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "Metode EventTarget. Metode addEventListener dari antarmuka EventTarget menyiapkan sebuah fungsi yang akan dipanggil setiap kali peristiwa yang ditentukan disampaikan ke target."
type: docs

url: /id/java/com.aspose.html.dom/eventtarget/addeventlistener/
---
## AddEventListener(String, DOMEventHandler, bool) {#addeventlistener}

Metode addEventListener() dari antarmuka [EventTarget ](T:com.aspose.html.dom.EventTarget) menetapkan sebuah fungsi yang akan dipanggil setiap kali peristiwa yang ditentukan dikirim ke target.

Cara kerjanya dengan menambahkan sebuah fungsi, atau sebuah objek yang mengimplementasikan [EventListener](T:com.aspose.html.dom.events.IEventListener), ke dalam daftar pendengar peristiwa untuk tipe peristiwa yang ditentukan pada EventTarget tempat fungsi tersebut dipanggil. Jika fungsi atau objek tersebut sudah ada dalam daftar pendengar peristiwa untuk target ini, mereka tidak akan ditambahkan lagi.

```java
public void AddEventListener(String type, DOMEventHandler handler, bool useCapture)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| type | String | Tipe peristiwa yang didaftarkan oleh pengguna |
| penangkap | DOMEventHandler | Menerima sebuah fungsi yang akan dipanggil ketika peristiwa terjadi. |
| useCapture | Boolean | Jika true, useCapture menunjukkan bahwa pengguna ingin memulai penangkapan. Setelah memulai penangkapan, semua event dengan jenis yang ditentukan akan disebarkan ke listener yang terdaftar sebelum disebarkan ke Event Targets di bawahnya dalam pohon. Event yang menggelembung ke atas melalui pohon tidak akan memicu penetapan yang ditentukan untuk menggunakan penangkapan. |

## Catatan

Jika sebuah Event Listener ditambahkan ke Event Target saat sedang memproses sebuah event, listener tersebut tidak akan dipicu oleh aksi saat ini tetapi dapat dipicu pada tahap alur event berikutnya, seperti fase gelembung. Jika beberapa Event Listener yang identik terdaftar pada target yang sama dengan parameter yang sama, instance duplikat akan dibuang. Mereka tidak menyebabkan listener dipanggil dua kali dan karena dibuang, tidak perlu dihapus dengan metode tersebut.

### Lihat Juga

* delegate [DOMEventHandler](../../../com.aspose.html.dom.events/domeventhandler/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener) {#addeventlistener_1}

Metode addEventListener() dari antarmuka [`EventTarget `](../) menyiapkan sebuah fungsi yang akan dipanggil setiap kali peristiwa yang ditentukan disampaikan ke target.

Cara kerjanya dengan menambahkan sebuah fungsi, atau sebuah objek yang mengimplementasikan [`EventListener`](../../../com.aspose.html.dom.events/ieventlistener/), ke dalam daftar pendengar peristiwa untuk tipe peristiwa yang ditentukan pada EventTarget tempat fungsi tersebut dipanggil. Jika fungsi atau objek sudah berada dalam daftar pendengar peristiwa untuk target ini, mereka tidak akan ditambahkan lagi.

```java
public void AddEventListener(String type, IEventListener listener)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| type | String | Tipe peristiwa yang didaftarkan oleh pengguna |
| pendengar | IEventListener | Menerima sebuah antarmuka yang diimplementasikan oleh pengguna yang berisi metode‑metode yang akan dipanggil ketika event terjadi. |

## Catatan

Jika sebuah Event Listener ditambahkan ke Event Target saat sedang memproses sebuah event, listener tersebut tidak akan dipicu oleh aksi saat ini tetapi dapat dipicu pada tahap alur event berikutnya, seperti fase gelembung. Jika beberapa Event Listener yang identik terdaftar pada target yang sama dengan parameter yang sama, instance duplikat akan dibuang. Mereka tidak menyebabkan listener dipanggil dua kali dan karena dibuang, tidak perlu dihapus dengan metode tersebut.

### Lihat Juga

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener, bool) {#addeventlistener_2}

Metode addEventListener() dari antarmuka [EventTarget ](T:com.aspose.html.dom.EventTarget) menetapkan sebuah fungsi yang akan dipanggil setiap kali peristiwa yang ditentukan dikirim ke target.

Cara kerjanya dengan menambahkan sebuah fungsi, atau sebuah objek yang mengimplementasikan [EventListener](T:com.aspose.html.dom.events.IEventListener), ke dalam daftar pendengar peristiwa untuk tipe peristiwa yang ditentukan pada EventTarget tempat fungsi tersebut dipanggil. Jika fungsi atau objek tersebut sudah ada dalam daftar pendengar peristiwa untuk target ini, mereka tidak akan ditambahkan lagi.

```java
public void AddEventListener(String type, IEventListener listener, bool useCapture)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| type | String | Tipe peristiwa yang didaftarkan oleh pengguna |
| pendengar | IEventListener | Menerima sebuah antarmuka yang diimplementasikan oleh pengguna yang berisi metode‑metode yang akan dipanggil ketika event terjadi. |
| useCapture | Boolean | Jika true, useCapture menunjukkan bahwa pengguna ingin memulai penangkapan. Setelah memulai penangkapan, semua event dengan jenis yang ditentukan akan disebarkan ke listener yang terdaftar sebelum disebarkan ke Event Targets di bawahnya dalam pohon. Event yang menggelembung ke atas melalui pohon tidak akan memicu penetapan yang ditentukan untuk menggunakan penangkapan. |

## Catatan

Jika sebuah Event Listener ditambahkan ke Event Target saat sedang memproses sebuah event, listener tersebut tidak akan dipicu oleh aksi saat ini tetapi dapat dipicu pada tahap alur event berikutnya, seperti fase gelembung. Jika beberapa Event Listener yang identik terdaftar pada target yang sama dengan parameter yang sama, instance duplikat akan dibuang. Mereka tidak menyebabkan listener dipanggil dua kali dan karena dibuang, tidak perlu dihapus dengan metode tersebut.

### Lihat Juga

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
