---
title: "MediaQueryList Κλάση"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "com.aspose.html.window.MediaQueryList class. Ένα αντικείμενο MediaQueryList αποθηκεύει πληροφορίες σχετικά με ένα ερώτημα μέσων που εφαρμόζεται σε ένα έγγραφο με υποστήριξη τόσο άμεσης όσο και συμβάν-οδηγούμενης αντιστοίχισης με την κατάσταση του εγγράφου. Δείτε την προδιαγραφή CSSOM View Module https//www.w3.org/TR/cssom-view/the-mediaquerylist-interface"
type: docs

url: /el/java/com.aspose.html.window/mediaquerylist/
---
## MediaQueryList class

Ένα αντικείμενο MediaQueryList αποθηκεύει πληροφορίες σχετικά με ένα ερώτημα μέσου που εφαρμόζεται σε ένα έγγραφο, με υποστήριξη τόσο άμεσης όσο και συμβάν-οδηγούμενης αντιστοίχισης με την κατάσταση του εγγράφου. Δείτε την προδιαγραφή του CSSOM View Module: [https://www.w3.org/TR/cssom-view/#the-mediaquerylist-interface](https://www.w3.org/TR/cssom-view/#the-mediaquerylist-interface)

```java
public class MediaQueryList : EventTarget
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [getDocument](../../com.aspose.html.window/mediaquerylist/document/) Το έγγραφο που σχετίζεται με το αντικείμενο Context. |
| [getMatches](../../com.aspose.html.window/mediaquerylist/matches/) Μια λογική τιμή που επιστρέφει true εάν το έγγραφο ταιριάζει αυτή τη στιγμή με τη λίστα ερωτημάτων μέσων, ή false εάν όχι. |
| [getMedia](../../com.aspose.html.window/mediaquerylist/media/) Μια συμβολοσειρά που αντιπροσωπεύει ένα σειριοποιημένο ερώτημα μέσων. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | Η μέθοδος addEventListener() της διεπαφής [`EventTarget`](../../com.aspose.html.dom/eventtarget/) ρυθμίζει μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στο στόχο. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | Η μέθοδος addEventListener() του [EventTarget ](T:com.aspose.html.dom.EventTarget)interface δημιουργεί μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον στόχο. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | Η μέθοδος addEventListener() του [EventTarget ](T:com.aspose.html.dom.EventTarget)interface δημιουργεί μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον στόχο. |
| [addListener](../../com.aspose.html.window/mediaquerylist/addlistener/)(IEventListener) | Προσθέτει ακροατή συμβάντος αλλαγής κατάστασης αντιστοιχίας του MediaQueryList. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Αποστέλλει ένα Event στο καθορισμένο [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (συγχρονισμένα) ενεργοποιώντας τους επηρεαζόμενους EventListeners με τη σωστή σειρά. Οι κανονικοί κανόνες επεξεργασίας γεγονότων (συμπεριλαμβανομένου του πλαισίου σύλληψης και της προαιρετικής φάσης φουσκώματος) ισχύουν επίσης για γεγονότα που αποστέλλονται χειροκίνητα με το [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Εκτελεί εργασίες που ορίζονται από την εφαρμογή και σχετίζονται με την απελευθέρωση, την αποδέσμευση ή την επαναφορά μη διαχειριζόμενων πόρων. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Αυτή η μέθοδος χρησιμοποιείται για την ανάκτηση του αντικειμένου ECMAScript. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |
| [removeListener](../../com.aspose.html.window/mediaquerylist/removelistener/)(IEventListener) | Αφαιρεί ακροατή συμβάντος αλλαγής κατάστασης αντιστοιχίας του MediaQueryList. |

## Συμβάντα

| Όνομα | Περιγραφή |
| --- | --- |
| event [OnChange](../../com.aspose.html.window/mediaquerylist/onchange/) | Συμβάν που ενεργοποιείται στο MediaQueryList όταν η κατάσταση αντιστοιχίας αλλάζει. |

### Δείτε επίσης

* class [EventTarget](../../com.aspose.html.dom/eventtarget/)
* package [com.aspose.html.window](../../com.aspose.html.window/)
* package [Aspose.HTML](../../)
