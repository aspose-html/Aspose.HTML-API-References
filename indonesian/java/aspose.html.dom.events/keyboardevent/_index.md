---
title: "Kelas KeyboardEvent"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "kelas com.aspose.html.dom.events.KeyboardEvent. Antarmuka KeyboardEvent menyediakan informasi kontekstual spesifik yang terkait dengan perangkat keyboard. Setiap peristiwa keyboard merujuk pada sebuah tombol menggunakan nilai. Peristiwa keyboard biasanya diarahkan ke elemen yang memiliki fokus."
type: docs

url: /id/java/com.aspose.html.dom.events/keyboardevent/
---
## KeyboardEvent class

Antarmuka KeyboardEvent menyediakan informasi kontekstual spesifik yang terkait dengan perangkat keyboard. Setiap peristiwa keyboard merujuk pada sebuah tombol menggunakan nilai. Peristiwa keyboard biasanya diarahkan ke elemen yang memiliki fokus.

```java
public class KeyboardEvent : UIEvent
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [KeyboardEvent](keyboardevent/#constructor)(String) | Menginisialisasi sebuah instance baru dari kelas `KeyboardEvent`. |
| [KeyboardEvent](keyboardevent/#constructor_1)(String, IDictionary&lt;String, object&gt;) |  |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [getAltKey](../../com.aspose.html.dom.events/keyboardevent/altkey/) true jika modifier tombol Alt (alternatif) (atau "Option") aktif. Nilai yang belum diinisialisasi untuk atribut ini HARUS false. |
| [getBubbles](../../com.aspose.html.dom.events/event/bubbles/) Digunakan untuk menunjukkan apakah suatu peristiwa adalah peristiwa bubbling atau tidak. Jika peristiwa dapat bubbling, nilai adalah true, jika tidak nilai adalah false. |
| [getCancelable](../../com.aspose.html.dom.events/event/cancelable/) Digunakan untuk menunjukkan apakah suatu peristiwa dapat mencegah aksi defaultnya. Jika aksi default dapat dicegah, nilai adalah true, jika tidak nilai adalah false. |
| [getCode](../../com.aspose.html.dom.events/keyboardevent/code/) Kode menyimpan sebuah String yang mengidentifikasi tombol fisik yang ditekan. Nilainya tidak dipengaruhi oleh tata letak keyboard saat ini atau keadaan modifier, sehingga tombol tertentu akan selalu mengembalikan nilai yang sama. |
| [getCtrlKey](../../com.aspose.html.dom.events/keyboardevent/ctrlkey/) true jika modifier tombol Control (kontrol) aktif. Nilai yang belum diinisialisasi untuk atribut ini HARUS false. |
| [getCurrentTarget](../../com.aspose.html.dom.events/event/currenttarget/) Digunakan untuk menunjukkan [`IEventTarget`](../ieventtarget/) yang [`IEventListener`](../ieventlistener/)nya sedang diproses. Ini sangat berguna selama proses capturing dan bubbling. |
| [getDefaultPrevented](../../com.aspose.html.dom.events/event/defaultprevented/) Mengembalikan true jika preventDefault() dipanggil sementara nilai atribut cancelable adalah true, dan false jika tidak. |
| [getDetail](../../com.aspose.html.dom.events/uievent/detail/) Menentukan beberapa informasi detail tentang Event, tergantung pada jenis peristiwa. |
| [getEventPhase](../../com.aspose.html.dom.events/event/eventphase/) Digunakan untuk menunjukkan fase alur peristiwa yang sedang dievaluasi. |
| [getIsComposing](../../com.aspose.html.dom.events/keyboardevent/iscomposing/) true jika peristiwa tombol terjadi sebagai bagian dari sesi komposisi, yaitu setelah peristiwa compositionstart dan sebelum peristiwa compositionend yang bersesuaian. Nilai yang belum diinisialisasi untuk atribut ini HARUS false. |
| [getIsTrusted](../../com.aspose.html.dom.events/event/istrusted/) Atribut isTrusted harus mengembalikan nilai yang diinisialisasi. Ketika peristiwa dibuat, atribut ini harus diinisialisasi ke false. |
| [getKey](../../com.aspose.html.dom.events/keyboardevent/key/) Kunci menyimpan nilai tombol yang ditekan. Jika nilai memiliki representasi tercetak, itu HARUS berupa String karakter Unicode yang tidak kosong, sesuai dengan algoritma penentuan nilai tombol yang didefinisikan dalam spesifikasi ini. Jika nilai adalah tombol kontrol yang tidak memiliki representasi tercetak, itu HARUS menjadi salah satu nilai tombol yang didefinisikan dalam set nilai tombol, sebagaimana ditentukan oleh algoritma penentuan nilai tombol. Implementasi yang tidak dapat mengidentifikasi sebuah tombol HARUS menggunakan nilai tombol Unidentified. |
| [getLocation](../../com.aspose.html.dom.events/keyboardevent/location/) Atribut location berisi indikasi lokasi logis tombol pada perangkat. |
| [getMetaKey](../../com.aspose.html.dom.events/keyboardevent/metakey/) true jika modifier tombol meta (Meta) aktif. |
| [getRepeat](../../com.aspose.html.dom.events/keyboardevent/repeat/) true jika tombol ditekan secara berkelanjutan. Menahan tombol HARUS menghasilkan pengulangan peristiwa keydown, beforeinput, input dalam urutan ini, dengan kecepatan yang ditentukan oleh konfigurasi sistem. Untuk perangkat seluler yang memiliki perilaku tekan-tombol lama, peristiwa tombol pertama dengan nilai atribut repeat true HARUS menjadi indikasi tekan-tombol lama. Durasi waktu yang harus tombol ditekan agar mulai mengulang tergantung pada konfigurasi. |
| [getShiftKey](../../com.aspose.html.dom.events/keyboardevent/shiftkey/) true jika modifier tombol shift (Shift) aktif. |
| [getTarget](../../com.aspose.html.dom.events/event/target/) Digunakan untuk menunjukkan [`IEventTarget`](../ieventtarget/) ke mana peristiwa awalnya dikirim. |
| [getTimeStamp](../../com.aspose.html.dom.events/event/timestamp/) Digunakan untuk menentukan waktu (dalam milidetik relatif terhadap epoch) saat peristiwa dibuat. Karena beberapa sistem mungkin tidak menyediakan informasi ini, nilai timeStamp mungkin tidak tersedia untuk semua peristiwa. Jika tidak tersedia, nilai 0 akan dikembalikan. Contoh waktu epoch adalah waktu saat sistem dimulai atau 0:0:0 UTC 1 Januari 1970. |
| [getType](../../com.aspose.html.dom.events/event/type/) Nama peristiwa (tidak sensitif huruf). Nama harus berupa nama XML. |
| [getView](../../com.aspose.html.dom.events/uievent/view/) Atribut view mengidentifikasi Window tempat peristiwa dihasilkan. Nilai belum diinisialisasi dari atribut ini HARUS bernilai null. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Metode ini digunakan untuk mengambil objek ECMAScript. |
| [initEvent](../../com.aspose.html.dom.events/event/initevent/)(String, bool, bool) | Metode [`InitEvent`](../event/initevent/) digunakan untuk menginisialisasi nilai sebuah [`Event`](../event/) yang dibuat melalui antarmuka [`IDocumentEvent`](../idocumentevent/). |
| [preventDefault](../../com.aspose.html.dom.events/event/preventdefault/)() | Jika sebuah peristiwa dapat dibatalkan, metode [`PreventDefault`](../event/preventdefault/) digunakan untuk menandakan bahwa peristiwa tersebut harus dibatalkan, artinya tindakan default apa pun yang biasanya dilakukan oleh implementasi sebagai hasil peristiwa tidak akan terjadi. |
| [stopImmediatePropagation](../../com.aspose.html.dom.events/event/stopimmediatepropagation/)() | Memanggil metode ini mencegah peristiwa mencapai pendengar peristiwa yang terdaftar setelah yang saat ini dan ketika dikirim dalam sebuah pohon juga mencegah peristiwa mencapai objek lain. |
| [stopPropagation](../../com.aspose.html.dom.events/event/stoppropagation/)() | Metode [`StopPropagation`](../event/stoppropagation/) digunakan untuk mencegah propagasi lebih lanjut dari sebuah peristiwa selama alur peristiwa. |

## Bidang

| Nama | Deskripsi |
| --- | --- |
| const [DOM_KEY_LOCATION_LEFT](../../com.aspose.html.dom.events/keyboardevent/dom_key_location_left/) | Tombol yang diaktifkan berasal dari lokasi tombol kiri (ketika ada lebih dari satu lokasi yang mungkin untuk tombol ini). |
| const [DOM_KEY_LOCATION_NUMPAD](../../com.aspose.html.dom.events/keyboardevent/dom_key_location_numpad/) | Aktivasi tombol berasal dari keypad numerik atau dengan tombol virtual yang sesuai dengan keypad numerik (ketika ada lebih dari satu lokasi yang mungkin untuk tombol ini). Perhatikan bahwa tombol NumLock harus selalu dikodekan dengan lokasi DOM_KEY_LOCATION_STANDARD. |
| const [DOM_KEY_LOCATION_RIGHT](../../com.aspose.html.dom.events/keyboardevent/dom_key_location_right/) | Aktivasi tombol berasal dari lokasi tombol kanan (ketika ada lebih dari satu lokasi yang mungkin untuk tombol ini). |
| const [DOM_KEY_LOCATION_STANDARD](../../com.aspose.html.dom.events/keyboardevent/dom_key_location_standard/) | Aktivasi tombol TIDAK BOLEH dibedakan sebagai versi kiri atau kanan dari tombol, dan (selain tombol NumLock) tidak berasal dari keypad numerik (atau tidak berasal dari tombol virtual yang sesuai dengan keypad numerik). |

### Lihat Juga

* class [UIEvent](../uievent/)
* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
