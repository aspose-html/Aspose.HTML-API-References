---
title: "ICSS2Properties.Display"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "ICSS2Properties property. Οι τιμές αυτής της ιδιότητας έχουν τις ακόλουθες σημασίες"
type: docs

url: /el/java/com.aspose.html.dom.css/icss2properties/display/
---
## ICSS2Properties.Display property

Οι τιμές αυτής της ιδιότητας έχουν τις ακόλουθες σημασίες:

block - Αυτή η τιμή προκαλεί ένα στοιχείο να δημιουργήσει ένα κύριο μπλοκ κουτί. inline - Αυτή η τιμή προκαλεί ένα στοιχείο να δημιουργήσει ένα ή περισσότερα ενσωματωμένα κουτιά. list-item - Αυτή η τιμή προκαλεί ένα στοιχείο (π.χ., LI σε HTML) να δημιουργήσει ένα κύριο μπλοκ κουτί και ένα ενσωματωμένο κουτί λίστας. Για πληροφορίες σχετικά με τις λίστες και παραδείγματα μορφοποίησης λιστών, παρακαλούμε συμβουλευτείτε την ενότητα για [lists](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#lists). marker - Αυτή η τιμή δηλώνει [generated content](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html) πριν ή μετά από ένα κουτί ως δείκτη. Αυτή η τιμή πρέπει να χρησιμοποιείται μόνο με τα ψευδο-στοιχεία [:before and :after pseudo-elements](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#before-after-content) που συνδέονται με στοιχεία επιπέδου μπλοκ. Σε άλλες περιπτώσεις, αυτή η τιμή ερμηνεύεται ως 'inline'. Παρακαλούμε συμβουλευτείτε την ενότητα για [markers](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#markers) για περισσότερες πληροφορίες. none - Αυτή η τιμή προκαλεί ένα στοιχείο να μην δημιουργήσει κουτιά στη [formatting structure](https://www.w3.org/TR/1998/REC-CSS2-19980512/intro.html#formatting-structure) (δηλαδή, το στοιχείο δεν επηρεάζει τη διάταξη). Τα απογόνους στοιχεία επίσης δεν δημιουργούν κουτιά· αυτή η συμπεριφορά δεν μπορεί να παρακαμφθεί ορίζοντας την ιδιότητα ['display'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-display) στα απογόνους. Σημειώστε ότι ένα display 'none' δεν δημιουργεί αόρατο κουτί· δεν δημιουργεί καθόλου κουτί. Το CSS περιλαμβάνει μηχανισμούς που επιτρέπουν σε ένα στοιχείο να δημιουργήσει κουτιά στη δομή μορφοποίησης που επηρεάζουν τη μορφοποίηση αλλά δεν είναι ορατά. Παρακαλούμε συμβουλευτείτε την ενότητα για [visibility](https://www.w3.org/TR/1998/REC-CSS2-19980512/visufx.html#visibility) για λεπτομέρειες. run-in and compact - Αυτές οι τιμές δημιουργούν είτε μπλοκ είτε ενσωματωμένα κουτιά, ανάλογα με το πλαίσιο. Οι ιδιότητες εφαρμόζονται σε κουτιά run‑in και compact βάσει της τελικής τους κατάστασης (επίπεδο ενσωμάτωσης ή μπλοκ). Για παράδειγμα, η ιδιότητα ['white-space'](https://www.w3.org/TR/1998/REC-CSS2-19980512/text.html#propdef-white-space) εφαρμόζεται μόνο εάν το κουτί γίνεται μπλοκ κουτί. table, inline-table, table-row-group, [table-column](https://www.w3.org/TR/1998/REC-CSS2-19980512/tables.html#value-def-table-column), table-column-group, table-header-group, table-footer-group, table-row, table-cell, και table-caption - Αυτές οι τιμές κάνουν ένα στοιχείο να συμπεριφέρεται όπως ένα στοιχείο πίνακα (υπόκειται σε περιορισμούς που περιγράφονται στο κεφάλαιο για [tables](https://www.w3.org/TR/1998/REC-CSS2-19980512/tables.html)).

```java
public String Display { get; set; }
```

### Τιμή Επιστροφής

ιδιότητα display

### Δείτε επίσης

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
