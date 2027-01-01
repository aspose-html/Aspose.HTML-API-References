---
title: "Kelas TimeEvent"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "kelas com.aspose.html.dom.svg.events.TimeEvent. Antarmuka TimeEvent menyediakan informasi kontekstual spesifik yang terkait dengan peristiwa Time. Berbagai jenis peristiwa yang dapat terjadi adalah beginEvent, endEvent, dan repeatEvent."
type: docs

url: /id/java/com.aspose.html.dom.svg.events/timeevent/
---
## TimeEvent class

Antarmuka TimeEvent menyediakan informasi kontekstual spesifik yang terkait dengan peristiwa Time. Jenis-jenis peristiwa yang dapat terjadi adalah: beginEvent, endEvent, dan repeatEvent.

```java
public class TimeEvent : Event
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) Digunakan untuk menunjukkan apakah suatu peristiwa adalah peristiwa bubbling atau tidak. Jika peristiwa dapat bubbling, nilai adalah true, jika tidak nilai adalah false. |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) Digunakan untuk menunjukkan apakah suatu peristiwa dapat mencegah aksi defaultnya. Jika aksi default dapat dicegah, nilai adalah true, jika tidak nilai adalah false. |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) Digunakan untuk menunjukkan [`IEventTarget`](../../com.aspose.html.dom.events/ieventtarget/) yang [`IEventListener`](../../com.aspose.html.dom.events/ieventlistener/) sedang diproses. Ini sangat berguna selama penangkapan dan bubbling. |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) Mengembalikan true jika preventDefault() dipanggil sementara nilai atribut cancelable adalah true, dan false jika tidak. |
| [getDetail](../../com.aspose.html.dom.svg.events/timeevent/detail/) Menentukan beberapa informasi detail tentang Event, tergantung pada jenis peristiwa. Untuk jenis peristiwa ini, menunjukkan nomor pengulangan untuk animasi. |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) Digunakan untuk menunjukkan fase alur peristiwa yang sedang dievaluasi. |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) Atribut isTrusted harus mengembalikan nilai yang diinisialisasi. Ketika peristiwa dibuat, atribut ini harus diinisialisasi ke false. |
| [getTarget](../../com.aspose.html.dom.events/event/target/) Digunakan untuk menunjukkan [`IEventTarget`](../../com.aspose.html.dom.events/ieventtarget/) ke mana peristiwa awalnya dikirim. |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) Digunakan untuk menentukan waktu (dalam milidetik relatif terhadap epoch) saat peristiwa dibuat. Karena beberapa sistem mungkin tidak menyediakan informasi ini, nilai timeStamp mungkin tidak tersedia untuk semua peristiwa. Jika tidak tersedia, nilai 0 akan dikembalikan. Contoh waktu epoch adalah waktu saat sistem dimulai atau 0:0:0 UTC 1 Januari 1970. |
| [getType](../../com.aspose.html.dom.events/event/type/) Nama peristiwa (tidak sensitif huruf). Nama harus berupa nama XML. |
| [getView](../../com.aspose.html.dom.svg.events/timeevent/view/) Atribut view mengidentifikasi AbstractView [DOM2VIEWS] dari mana peristiwa dihasilkan. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Metode ini digunakan untuk mengambil objek ECMAScript. |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | Metode [`InitEvent`](../../com.aspose.html.dom.events/event/initevent/) digunakan untuk menginisialisasi nilai sebuah [`Event`](../../com.aspose.html.dom.events/event/) yang dibuat melalui antarmuka [`IDocumentEvent`](../../com.aspose.html.dom.events/idocumentevent/). |
| [initTimeEvent](../../com.aspose.html.dom.svg.events/timeevent/inittimeevent/)(String, IAbstractView, long) | Metode initTimeEvent digunakan untuk menginisialisasi nilai sebuah TimeEvent yang dibuat melalui antarmuka DocumentEvent. Metode ini hanya dapat dipanggil sebelum TimeEvent dikirim melalui metode dispatchEvent, meskipun dapat dipanggil berkali-kali selama fase tersebut jika diperlukan. Jika dipanggil berkali-kali, pemanggilan terakhir yang diutamakan. |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | Jika sebuah peristiwa dapat dibatalkan, metode [`PreventDefault`](../../com.aspose.html.dom.events/event/preventdefault/) digunakan untuk menandakan bahwa peristiwa tersebut harus dibatalkan, artinya setiap aksi default yang biasanya dilakukan oleh implementasi sebagai hasil peristiwa tidak akan terjadi. |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | Memanggil metode ini mencegah peristiwa mencapai pendengar peristiwa yang terdaftar setelah yang saat ini dan ketika dikirim dalam sebuah pohon juga mencegah peristiwa mencapai objek lain. |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | Metode [`StopPropagation`](../../com.aspose.html.dom.events/event/stoppropagation/) digunakan untuk mencegah propagasi lebih lanjut dari sebuah peristiwa selama alur peristiwa. |

### Lihat Juga

* class [Event](../../com.aspose.html.dom.events/event/)
* package [com.aspose.html.dom.svg.events](../../com.aspose.html.dom.svg.events/)
* package [Aspose.HTML](../../)
