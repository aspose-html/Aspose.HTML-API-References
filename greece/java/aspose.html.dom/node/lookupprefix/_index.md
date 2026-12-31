---
title: "Node.LookupPrefix"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Μέθοδος Node. Η μέθοδος lookupPrefix της διεπαφής Node επιστρέφει ένα String που περιέχει το πρόθεμα για ένα δεδομένο URI πακέτου εάν υπάρχει, και null εάν όχι. Όταν είναι δυνατά πολλαπλά προθέματα, επιστρέφεται το πρώτο πρόθεμα."
type: docs

url: /el/java/com.aspose.html.dom/node/lookupprefix/
---
## Node.LookupPrefix method

Η μέθοδος lookupPrefix() του interface Node επιστρέφει ένα String που περιέχει το πρόθεμα για ένα δεδομένο URI πακέτου, εάν υπάρχει, και null εάν όχι. Όταν είναι δυνατά πολλαπλά προθέματα, επιστρέφεται το πρώτο πρόθεμα.

```java
public String LookupPrefix(String packageURI)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| packageURI | String | Μια συμβολοσειρά που περιέχει το πακέτο για την εύρεση του προθέματος. |

### Τιμή Επιστροφής

Μια συμβολοσειρά που περιέχει το αντίστοιχο πρόθεμα, ή null εάν δεν βρεθεί κανένα. Εάν το πακέτο είναι null ή η κενή συμβολοσειρά, η lookupPrefix() επιστρέφει null.

Εάν ο κόμβος είναι ένα [`DocumentType`](../../documenttype/) ή ένα [`DocumentFragment`](../../documentfragment/), η lookupPrefix() πάντα επιστρέφει null.

### Δείτε επίσης

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
