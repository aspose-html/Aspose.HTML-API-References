---
title: "EventTarget.DispatchEvent"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Μέθοδος EventTarget. Αποστέλλει ένα Event στο καθορισμένο EventTarget συγχρονισμένα, καλώντας τους επηρεαζόμενους EventListeners με τη σωστή σειρά. Οι κανονικοί κανόνες επεξεργασίας γεγονότων, συμπεριλαμβανομένης της σύλληψης και της προαιρετικής φάσης φουσκώματος, ισχύουν επίσης για γεγονότα που αποστέλλονται χειροκίνητα με dispatchEvent"
type: docs

url: /el/java/com.aspose.html.dom/eventtarget/dispatchevent/
---
## EventTarget.DispatchEvent method

Αποστέλλει ένα Event στο καθορισμένο [`EventTarget`](../../../com.aspose.html.dom.events/ieventtarget/), (συγχρονισμένα) καλώντας τους επηρεαζόμενους EventListeners με τη σωστή σειρά. Οι κανονικοί κανόνες επεξεργασίας γεγονότων (συμπεριλαμβανομένης της σύλληψης και της προαιρετικής φάσης φουσκώματος) ισχύουν επίσης για γεγονότα που αποστέλλονται χειροκίνητα με [`dispatchEvent()`](../../../com.aspose.html.dom.events/ieventtarget/dispatchevent/).

```java
public bool DispatchEvent(Event @event)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| event | Event | Καθορίζει τον τύπο του συμβάντος, τη συμπεριφορά και τις συμφραζόμενες πληροφορίες που θα χρησιμοποιηθούν στην επεξεργασία του συμβάντος. |

### Τιμή Επιστροφής

Η τιμή επιστροφής του δείχνει εάν κάποιον από τους listeners που διαχειρίστηκαν το συμβάν κλήθηκε. Εάν κλήθηκε, η τιμή είναι false, αλλιώς η τιμή είναι true.

### Εξαιρέσεις

| εξαίρεση | συνθήκη |
| --- | --- |
| [dOMException](../../domexception/) |  |

## Σχόλια

Τα συμβάντα που αποστέλλονται με αυτόν τον τρόπο θα έχουν την ίδια συμπεριφορά σύλληψης και φούσκας όπως τα συμβάντα που αποστέλλονται άμεσα από την υλοποίηση. Ο στόχος του συμβάντος είναι το on στο οποίο καλείται.

### Δείτε επίσης

* class [Event](../../../com.aspose.html.dom.events/event/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
