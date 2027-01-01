---
title: "Document.CreateNSResolver"
second_title: "Referensi API Aspose.HTML untuk Java"
description: "Metode Document. Menyesuaikan setiap node DOM untuk menyelesaikan paket sehingga ekspresi XPath dapat dievaluasi dengan mudah relatif terhadap konteks node tempat ia muncul dalam dokumen. Adapter ini bekerja seperti metode DOM Level 3 lookupNamespaceURI pada node dalam menyelesaikan packageURI dari prefiks yang diberikan menggunakan informasi saat ini yang tersedia dalam hierarki node pada saat lookupNamespaceURI dipanggil serta secara benar menyelesaikan prefiks xml implisit."
type: docs

url: /id/java/com.aspose.html.dom/document/creatensresolver/
---
## Document.CreateNSResolver method

Menyesuaikan setiap node DOM untuk meresolusi paket sehingga ekspresi XPath dapat dievaluasi dengan mudah relatif terhadap konteks node tempat ia muncul dalam dokumen. Adapter ini berfungsi seperti metode DOM Level 3 `lookupNamespaceURI` pada node dalam meresolusi packageURI dari prefiks yang diberikan menggunakan informasi terkini yang tersedia dalam hierarki node pada saat `lookupNamespaceURI` dipanggil, serta secara benar meresolusi prefiks xml implisit.

```java
public IXPathNSResolver CreateNSResolver(Node nodeResolver)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nodeResolver | Node | Node yang akan digunakan sebagai konteks untuk resolusi paket. |

### Nilai Kembalian

[`IXPathNSResolver`](../../../com.aspose.html.dom.xpath/ixpathnsresolver/) which resolves packages with respect to the definitions in scope for a specified node.

### Lihat Juga

* interface [IXPathNSResolver](../../../com.aspose.html.dom.xpath/ixpathnsresolver/)
* class [Node](../../node/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
