---
title: "IWindow.Btoa"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "IWindow method. Λαμβάνει τα δεδομένα εισόδου με τη μορφή μιας Unicode String που περιέχει μόνο χαρακτήρες στο εύρος U0000 έως U00FF, ο καθένας αντιπροσωπεύει ένα δυαδικό byte με τιμές 0x00 έως 0xFF αντίστοιχα, και τα μετατρέπει στην αναπαράσταση base64 που επιστρέφει."
type: docs

url: /el/java/com.aspose.html.window/iwindow/btoa/
---
## IWindow.Btoa method

Λαμβάνει τα δεδομένα εισόδου, με τη μορφή μιας συμβολοσειράς Unicode που περιέχει μόνο χαρακτήρες στο εύρος U+0000 έως U+00FF, ο καθένας αντιπροσωπεύει ένα δυαδικό byte με τιμές 0x00 έως 0xFF αντίστοιχα, και τα μετατρέπει στην αναπαράσταση base64, την οποία επιστρέφει.

```java
public String Btoa(String data)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| δεδομένα | String | Η Unicode String που περιέχει μόνο χαρακτήρες στο εύρος U+0000 έως U+00FF. |

### Τιμή Επιστροφής

Η base64 String.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | Εκβάλλει μια εξαίρεση DOMException "InvalidCharacterError" εάν η είσοδος String περιέχει οποιουσδήποτε χαρακτήρες εκτός του επιτρεπτού εύρους. |

### Δείτε επίσης

* interface [IWindow](../)
* package [com.aspose.html.window](../../../com.aspose.html.window/)
* package [Aspose.HTML](../../../)
