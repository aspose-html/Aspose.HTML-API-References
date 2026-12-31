---
title: "NodeFilter.AcceptNode"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "NodeFilter μέθοδος. Ελέγξτε εάν ένας καθορισμένος κόμβος είναι ορατός στην λογική προβολή ενός TreeWalker ή NodeIterator. Αυτή η λειτουργία θα κληθεί από την υλοποίηση του TreeWalker και του NodeIterator· δεν καλείται συνήθως απευθείας από τον κώδικα του χρήστη. Ωστόσο, μπορείτε να το κάνετε αν θέλετε να χρησιμοποιήσετε το ίδιο φίλτρο για να καθοδηγήσετε τη δική σας λογική εφαρμογής"
type: docs

url: /el/java/com.aspose.html.dom.traversal.filters/nodefilter/acceptnode/
---
## NodeFilter.AcceptNode method

Δοκιμάστε αν ένας συγκεκριμένος κόμβος είναι ορατός στην λογική προβολή ενός TreeWalker ή NodeIterator. Αυτή η λειτουργία θα κληθεί από την υλοποίηση του TreeWalker και του NodeIterator· δεν καλείται κανονικά απευθείας από κώδικα χρήστη. (Ωστόσο, μπορείτε να το κάνετε εάν θέλετε να χρησιμοποιήσετε το ίδιο φίλτρο για να καθοδηγήσετε τη λογική της δικής σας εφαρμογής.)

```java
public abstract short AcceptNode(Node n)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| n | Node | κόμβος για να ελεγχθεί αν περνά το φίλτρο ή όχι. |

### Τιμή Επιστροφής

μια σταθερά για τον καθορισμό του αν ο κόμβος είναι αποδεκτός, απορριφθεί ή παραληφθεί, όπως ορίζεται παραπάνω.

### Δείτε επίσης

* class [Node](../../../com.aspose.html.dom/node/)
* class [NodeFilter](../)
* package [com.aspose.html.dom.traversal.filters](../../../com.aspose.html.dom.traversal.filters/)
* package [Aspose.HTML](../../../)
