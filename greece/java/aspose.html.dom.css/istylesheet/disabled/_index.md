---
title: "IStyleSheet.Disabled"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "IStyleSheet property. Η ιδιότητα disabled του interface StyleSheet καθορίζει εάν το φύλλο στυλ αποτρέπεται από την εφαρμογή στο έγγραφο"
type: docs

url: /el/java/com.aspose.html.dom.css/istylesheet/disabled/
---
## IStyleSheet.Disabled property

Η ιδιότητα disabled του interface [`StyleSheet`](../) καθορίζει εάν το φύλλο στυλ αποτρέπεται από την εφαρμογή στο έγγραφο.

Ένα φύλλο στυλ μπορεί να απενεργοποιηθεί ορίζοντας χειροκίνητα αυτήν την ιδιότητα σε true ή εάν είναι ένα ανενεργό εναλλακτικό φύλλο στυλ. Σημειώστε ότι disabled == false δεν εγγυάται ότι το φύλλο στυλ θα εφαρμοστεί (μπορεί, για παράδειγμα, να αφαιρεθεί από το έγγραφο).

Η τροποποίηση αυτού του χαρακτηριστικού μπορεί να προκαλέσει μια νέα ανάλυση στυλ για το έγγραφο. Ένα φύλλο στυλ εφαρμόζεται μόνο εάν υπάρχει τόσο ένας κατάλληλος ορισμός μέσου όσο και η ιδιότητα disabled είναι false. Έτσι, εάν το media δεν εφαρμόζεται στον τρέχοντα user agent, η ιδιότητα disabled αγνοείται.

```java
public bool Disabled { get; set; }
```

### Τιμή Επιστροφής

Η ιδιότητα disabled, κατά την ανάγνωση, πρέπει να επιστρέφει true εάν το flag disabled είναι ορισμένο, ή false διαφορετικά. Κατά τη ρύθμιση, η ιδιότητα disabled πρέπει να θέτει το flag disabled εάν η νέα τιμή είναι true, ή να το ακυρώνει διαφορετικά.

### Property Value

Η ιδιότητα disabled, κατά την ανάγνωση, πρέπει να επιστρέφει true εάν το flag disabled είναι ορισμένο, ή false διαφορετικά. Κατά τη ρύθμιση, η ιδιότητα disabled πρέπει να θέτει το flag disabled εάν η νέα τιμή είναι true, ή να το ακυρώνει διαφορετικά.

## Σχόλια

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

Αναφορά

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-stylesheet-disabled](https://drafts.csswg.org/cssom/#dom-stylesheet-disabled) – The CSSOM definition.

### Δείτε επίσης

* interface [IStyleSheet](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
