---
title: "com.aspose.html.dom.events"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "Paket com.aspose.html.dom.events menyediakan objek untuk setiap peristiwa yang terkait dengan pembaruan DOM. Ini mencakup langganan untuk pengamatan informasi kontekstual spesifik yang terkait dengan peristiwa serta konstruksi peristiwa kustom."
type: docs

url: /id/java/com.aspose.html.dom.events/
---
Paket **com.aspose.html.dom.events** menyediakan objek untuk segala peristiwa yang terkait dengan pembaruan DOM. Paket ini mencakup langganan terhadap pengamatan informasi kontekstual spesifik yang terkait dengan peristiwa serta pembuatan peristiwa kustom.

## Kelas

| Kelas | Deskripsi |
| --- | --- |
| [CustomEvent](./customevent/) | Peristiwa yang menggunakan antarmuka CustomEvent dapat digunakan untuk membawa data kustom. |
| [DocumentLoadErrorEvent](./documentloaderrorevent/) | DocumentLoadErrorEvent terjadi ketika sumber daya yang diminta tidak tersedia. |
| [DOMEventHandler](./domeventhandler/) | Mewakili delegasi panggilan balik generik untuk penanganan peristiwa Document Object Model (DOM). |
| [ErrorEvent](./errorevent/) | ErrorEvent menyediakan informasi kontekstual tentang kesalahan yang terjadi selama runtime. |
| [Event](./event/) | The digunakan untuk menyediakan informasi kontekstual tentang sebuah peristiwa kepada penangan yang memproses peristiwa tersebut. |
| [FocusEvent](./focusevent/) | Antarmuka FocusEvent menyediakan informasi kontekstual spesifik yang terkait dengan peristiwa Fokus. |
| [InputEvent](./inputevent/) | Peristiwa input dikirim sebagai notifikasi setiap kali DOM diperbarui. |
| [KeyboardEvent](./keyboardevent/) | Antarmuka KeyboardEvent menyediakan informasi kontekstual spesifik yang terkait dengan perangkat keyboard. Setiap peristiwa keyboard merujuk pada sebuah tombol menggunakan nilai. Peristiwa keyboard biasanya diarahkan ke elemen yang memiliki fokus. |
| [MouseEvent](./mouseevent/) | Antarmuka MouseEvent menyediakan informasi kontekstual spesifik yang terkait dengan peristiwa Mouse. |
| [UIEvent](./uievent/) | Antarmuka UIEvent menyediakan informasi kontekstual spesifik yang terkait dengan peristiwa Antarmuka Pengguna. |
| [WheelEvent](./wheelevent/) | Antarmuka WheelEvent menyediakan informasi kontekstual spesifik yang terkait dengan peristiwa roda. Untuk membuat sebuah instance dari antarmuka WheelEvent, gunakan konstruktor WheelEvent, dengan memberikan kamus opsional WheelEventInit. |
## Antarmuka

| Antarmuka | Deskripsi |
| --- | --- |
| [IDocumentEvent](./idocumentevent/) | Antarmuka DocumentEvent menyediakan mekanisme bagi pengguna untuk membuat sebuah Event dengan tipe yang didukung oleh implementasi. Diharapkan bahwa antarmuka DocumentEvent akan diimplementasikan pada objek yang sama yang mengimplementasikan antarmuka Document dalam sebuah implementasi yang mendukung model Event. |
| [IEventListener](./ieventlistener/) | Antarmuka ini adalah metode utama untuk menangani peristiwa. Pengguna mengimplementasikan antarmuka dan mendaftarkan pendengar mereka pada sebuah menggunakan metode tersebut. Pengguna juga harus menghapus pendengar mereka dari itu setelah mereka selesai menggunakan pendengar. |
| [IEventTarget](./ieventtarget/) | Antarmuka EventTarget diimplementasikan oleh semua Node dalam sebuah implementasi yang mendukung Model Peristiwa DOM. Oleh karena itu, antarmuka ini dapat diperoleh dengan menggunakan metode casting khusus binding pada sebuah instance dari antarmuka Node. Antarmuka ini memungkinkan pendaftaran dan penghapusan Event Listener pada sebuah dan pengiriman peristiwa ke sana. |
