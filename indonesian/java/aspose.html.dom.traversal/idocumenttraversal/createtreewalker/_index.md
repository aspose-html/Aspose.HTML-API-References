---
title: "IDocumentTraversal.CreateTreeWalker"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "metode IDocumentTraversal. Membuat TreeWalker baru pada subtree yang berakar pada node yang ditentukan."
type: docs

url: /id/java/com.aspose.html.dom.traversal/idocumenttraversal/createtreewalker/
---
## CreateTreeWalker(Node) {#createtreewalker}

Membuat TreeWalker baru atas subtree yang berakar pada node yang ditentukan.

```java
public ITreeWalker CreateTreeWalker(Node root)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| akar | Node | node yang akan berfungsi sebagai akar untuk TreeWalker. Flag whatToShow dan NodeFilter tidak dipertimbangkan saat mengatur nilai ini; semua tipe node akan diterima sebagai akar. currentNode dari TreeWalker diinisialisasi ke node ini, terlepas apakah node tersebut terlihat atau tidak. Akar berfungsi sebagai titik berhenti bagi metode traversal yang melihat ke atas dalam struktur dokumen, seperti parentNode dan nextNode. Akar tidak boleh bernilai null. |

### Nilai Kembalian

TreeWalker yang baru dibuat.

### Lihat Juga

* interface [ITreeWalker](../../itreewalker/)
* class [Node](../../../com.aspose.html.dom/node/)
* interface [IDocumentTraversal](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)

---

## CreateTreeWalker(Node, long) {#createtreewalker_1}

Membuat TreeWalker baru atas subtree yang berakar pada node yang ditentukan.

```java
public ITreeWalker CreateTreeWalker(Node root, long whatToShow)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| akar | Node | node yang akan berfungsi sebagai akar untuk TreeWalker. Flag whatToShow dan NodeFilter tidak dipertimbangkan saat mengatur nilai ini; semua tipe node akan diterima sebagai akar. currentNode dari TreeWalker diinisialisasi ke node ini, terlepas apakah node tersebut terlihat atau tidak. Akar berfungsi sebagai titik berhenti bagi metode traversal yang melihat ke atas dalam struktur dokumen, seperti parentNode dan nextNode. Akar tidak boleh bernilai null. |
| whatToShow | Int64 | flag menentukan tipe node mana yang dapat muncul dalam tampilan logis pohon yang disajikan oleh tree-walker. Lihat deskripsi NodeFilter untuk kumpulan nilai SHOW_ yang mungkin. Flag ini dapat digabungkan menggunakan OR. |

### Nilai Kembalian

TreeWalker yang baru dibuat.

### Lihat Juga

* interface [ITreeWalker](../../itreewalker/)
* class [Node](../../../com.aspose.html.dom/node/)
* interface [IDocumentTraversal](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)

---

## CreateTreeWalker(Node, long, INodeFilter) {#createtreewalker_2}

Membuat TreeWalker baru atas subtree yang berakar pada node yang ditentukan.

```java
public ITreeWalker CreateTreeWalker(Node root, long whatToShow, INodeFilter filter)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| akar | Node | node yang akan berfungsi sebagai akar untuk TreeWalker. Flag whatToShow dan NodeFilter tidak dipertimbangkan saat mengatur nilai ini; semua tipe node akan diterima sebagai akar. currentNode dari TreeWalker diinisialisasi ke node ini, terlepas apakah node tersebut terlihat atau tidak. Akar berfungsi sebagai titik berhenti bagi metode traversal yang melihat ke atas dalam struktur dokumen, seperti parentNode dan nextNode. Akar tidak boleh bernilai null. |
| whatToShow | Int64 | flag menentukan tipe node mana yang dapat muncul dalam tampilan logis pohon yang disajikan oleh tree-walker. Lihat deskripsi NodeFilter untuk kumpulan nilai SHOW_ yang mungkin. Flag ini dapat digabungkan menggunakan OR. |
| filter | INodeFilter | NodeFilter yang akan digunakan dengan TreeWalker ini, atau null untuk menunjukkan tidak ada filter. |

### Nilai Kembalian

TreeWalker yang baru dibuat.

### Lihat Juga

* interface [ITreeWalker](../../itreewalker/)
* class [Node](../../../com.aspose.html.dom/node/)
* interface [INodeFilter](../../inodefilter/)
* interface [IDocumentTraversal](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)
