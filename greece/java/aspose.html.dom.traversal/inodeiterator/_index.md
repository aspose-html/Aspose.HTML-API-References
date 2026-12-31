---
title: "INodeIterator Διεπαφή"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "com.aspose.html.dom.traversal.INodeIterator interface. Οι επαναλήπτες χρησιμοποιούνται για να διασχίζουν ένα σύνολο κόμβων, π.χ. το σύνολο των κόμβων σε μια NodeList, το υποδέντρο του εγγράφου που διέπεται από έναν συγκεκριμένο Node, τα αποτελέσματα ενός ερωτήματος ή οποιοδήποτε άλλο σύνολο κόμβων. Το σύνολο των κόμβων που θα επαναληφθεί καθορίζεται από την υλοποίηση του NodeIterator. Το DOM Level 2 ορίζει μια μοναδική υλοποίηση NodeIterator για περιήγηση με σειρά εγγράφου ενός υποδέντρου εγγράφου. Αντίγραφα αυτών των επαναληπτών δημιουργούνται με την κλήση του DocumentTraversal .createNodeIterator"
type: docs

url: /el/java/com.aspose.html.dom.traversal/inodeiterator/
---
## INodeIterator interface

Οι επαναλήπτες χρησιμοποιούνται για να προχωρούν μέσα από ένα σύνολο κόμβων, π.χ. το σύνολο κόμβων σε ένα NodeList, το υποδέντρο εγγράφου που διέπεται από έναν συγκεκριμένο Node, τα αποτελέσματα ενός ερωτήματος ή οποιοδήποτε άλλο σύνολο κόμβων. Το σύνολο των κόμβων που θα επαναληφθούν καθορίζεται από την υλοποίηση του NodeIterator. Το DOM Level 2 καθορίζει μια μοναδική υλοποίηση NodeIterator για διάσχιση με τη σειρά του εγγράφου ενός υποδέντρου εγγράφου. Οι εμφανίσεις αυτών των επαναληπτών δημιουργούνται με την κλήση του DocumentTraversal .createNodeIterator().

Δείτε επίσης το [Document object Model (DOM) Level 2 Traversal and Range Specification](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113). @since DOM Level 2

```java
public interface INodeIterator : ITraversal
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [getPointerBeforeReferenceNode](../../com.aspose.html.dom.traversal/inodeiterator/pointerbeforereferencenode/) Η τιμή αυτού του σημαδίου καθορίζει εάν τα παιδιά των κόμβων αναφοράς οντοτήτων είναι ορατά στον επαναλήπτη. Εάν είναι false, αυτά και οι απογόνους τους θα απορριφθούν. Σημειώστε ότι αυτή η απόρριψη έχει προτεραιότητα έναντι του whatToShow και του φίλτρου. Επίσης, σημειώστε ότι αυτή είναι επί του παρόντος η μοναδική κατάσταση όπου οι NodeIterators μπορούν να απορρίψουν ολόκληρο υποδέντρο αντί να παραλείπουν μεμονωμένους κόμβους. Για να παραχθεί μια προβολή του εγγράφου με επεκταμένες αναφορές οντοτήτων και χωρίς να εκτίθεται ο ίδιος ο κόμβος αναφοράς οντοτήτων, χρησιμοποιήστε τις σημαίες whatToShow για να κρύψετε τον κόμβο αναφοράς οντοτήτων και ορίστε expandEntityReferences σε true κατά τη δημιουργία του επαναλήπτη. Για να παραχθεί μια προβολή του εγγράφου που περιέχει κόμβους αναφοράς οντοτήτων αλλά χωρίς επέκταση οντοτήτων, χρησιμοποιήστε τις σημαίες whatToShow για να εμφανίσετε τον κόμβο αναφοράς οντοτήτων και ορίστε expandEntityReferences σε false. |
| [getReferenceNode](../../com.aspose.html.dom.traversal/inodeiterator/referencenode/) Ο τρέχων κόμβος αναφοράς. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [detach](../../com.aspose.html.dom.traversal/inodeiterator/detach/)() | Αποσυνδέει τον NodeIterator από το σύνολο που διέσχισε, απελευθερώνοντας τυχόν υπολογιστικούς πόρους και τοποθετώντας τον επαναλήπτη στην κατάσταση INVALID. Μετά την κλήση του detach, οι κλήσεις σε nextNode ή previousNode θα προκαλέσουν την εξαίρεση INVALID_STATE_ERR. |
| [nextNode](../../com.aspose.html.dom.traversal/inodeiterator/nextnode/)() | Επιστρέφει τον επόμενο κόμβο στο σύνολο και προχωρά τη θέση του επαναλήπτη στο σύνολο. Μετά τη δημιουργία ενός NodeIterator, η πρώτη κλήση στο nextNode() επιστρέφει τον πρώτο κόμβο στο σύνολο. |
| [previousNode](../../com.aspose.html.dom.traversal/inodeiterator/previousnode/)() | Επιστρέφει τον προηγούμενο κόμβο στο σύνολο και μετακινεί τη θέση του NodeIterator προς τα πίσω στο σύνολο. |

### Δείτε επίσης

* interface [ITraversal](../itraversal/)
* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
