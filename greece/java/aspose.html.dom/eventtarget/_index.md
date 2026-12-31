---
title: "Κλάση EventTarget"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Κλάση com.aspose.html.dom.EventTarget. Η διεπαφή EventTarget υλοποιείται από αντικείμενα που μπορούν να λαμβάνουν συμβάντα και μπορεί να έχουν ακροατές για αυτά. Με άλλα λόγια, οποιοσδήποτε στόχος συμβάντων υλοποιεί τις τρεις μεθόδους που σχετίζονται με αυτή τη διεπαφή."
type: docs

url: /el/java/com.aspose.html.dom/eventtarget/
---
## EventTarget class

Η διεπαφή EventTarget υλοποιείται από αντικείμενα που μπορούν να λαμβάνουν γεγονότα και μπορεί να έχουν ακροατές για αυτά. Με άλλα λόγια, κάθε στόχος γεγονότων υλοποιεί τις τρεις μεθόδους που σχετίζονται με αυτή τη διεπαφή.

[`Element`](../element/), and its children, as well as [`Document`](../document/) and Window, are the most common event targets, but other objects can be event targets, too.

```java
public class EventTarget : DOMObject, IDisposable, IEventTarget
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [EventTarget](eventtarget/)() | Αρχικοποιεί ένα νέο στιγμιότυπο του αντικειμένου EventTarget. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/#addeventlistener_1)(String, IEventListener) | Η μέθοδος addEventListener() της διεπαφής `EventTarget `ρυθμίζει μια συνάρτηση που θα κληθεί όποτε το καθορισμένο συμβάν παραδοθεί στον στόχο. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/#addeventlistener)(String, DOMEventHandler, bool) | Η μέθοδος addEventListener() του [EventTarget ](T:com.aspose.html.dom.EventTarget)interface δημιουργεί μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον στόχο. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/#addeventlistener_2)(String, IEventListener, bool) | Η μέθοδος addEventListener() του [EventTarget ](T:com.aspose.html.dom.EventTarget)interface δημιουργεί μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον στόχο. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Αποστέλλει ένα Event στο καθορισμένο [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (συγχρονισμένα) ενεργοποιώντας τους επηρεαζόμενους EventListeners με τη σωστή σειρά. Οι κανονικοί κανόνες επεξεργασίας γεγονότων (συμπεριλαμβανομένου του πλαισίου σύλληψης και της προαιρετικής φάσης φουσκώματος) ισχύουν επίσης για γεγονότα που αποστέλλονται χειροκίνητα με το [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Εκτελεί εργασίες που ορίζονται από την εφαρμογή και σχετίζονται με την απελευθέρωση, την αποδέσμευση ή την επαναφορά μη διαχειριζόμενων πόρων. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Αυτή η μέθοδος χρησιμοποιείται για την ανάκτηση του αντικειμένου ECMAScript. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/#removeeventlistener_1)(String, IEventListener) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/#removeeventlistener)(String, DOMEventHandler, bool) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/#removeeventlistener_2)(String, IEventListener, bool) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |

### Δείτε επίσης

* class [DOMObject](../domobject/)
* interface [IEventTarget](../../com.aspose.html.dom.events/ieventtarget/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
