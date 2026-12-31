---
title: "SVGListBase-1.Item"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Ιδιότητα SVGListBase. Επιστρέφει το στοιχείο στη θέση δείκτη της λίστας."
type: docs

url: /el/java/com.aspose.html.dom.svg.collections/svglistbase-1/item/
---
## SVGListBase&lt;T&gt; indexer

Επιστρέφει το στοιχείο στη θέση δείκτη της λίστας.

```java
public T this[ulong index] { get; set; }
```

| Παράμετρος | Περιγραφή |
| --- | --- |
| index | Δείκτης στη λίστα. |

### Τιμή Επιστροφής

Το αποθηκευμένο αντικείμενο στη θέση δείκτη της λίστας.

### Property Value

Ο τύπος του στοιχείου που αποθηκεύεται στη λίστα.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | Κώδικας [`NO_MODIFICATION_ALLOWED_ERR`](../../../com.aspose.html.dom/domexception/no_modification_allowed_err/). Εγείρεται όταν δεν μπορεί να τροποποιηθεί η λίστα. |
| [dOMException](../../../com.aspose.html.dom/domexception/) | Κώδικας [`INDEX_SIZE_ERR`](../../../com.aspose.html.dom/domexception/index_size_err/). Εγείρεται εάν ο αριθμός δείκτη είναι μεγαλύτερος ή ίσος με numberOfItems. |

### Δείτε επίσης

* class [SVGListBase&lt;T&gt;](../)
* package [com.aspose.html.dom.svg.collections](../../../com.aspose.html.dom.svg.collections/)
* package [Aspose.HTML](../../../)
