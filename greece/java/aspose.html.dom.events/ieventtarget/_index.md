---
title: "Διεπαφή IEventTarget"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Διεπαφή com.aspose.html.dom.events.IEventTarget. Η διεπαφή EventTarget υλοποιείται από όλους τους Nodes σε μια υλοποίηση που υποστηρίζει το μοντέλο γεγονότων DOM. Συνεπώς, αυτή η διεπαφή μπορεί να ληφθεί χρησιμοποιώντας μεθόδους μετατροπής ειδικές για το binding σε μια παρουσία της διεπαφής Node. Η διεπαφή επιτρέπει την εγγραφή και κατάργηση των Event Listeners σε ένα και την αποστολή γεγονότων σε αυτό."
type: docs

url: /el/java/com.aspose.html.dom.events/ieventtarget/
---
## IEventTarget interface

Το interface EventTarget υλοποιείται από όλους τους Nodes σε μια υλοποίηση που υποστηρίζει το μοντέλο DOM Event. Συνεπώς, αυτό το interface μπορεί να προκύψει χρησιμοποιώντας μεθόδους μετατροπής ειδικές για binding σε μια παρουσία του interface Node. Το interface επιτρέπει την καταχώριση και αφαίρεση Event Listeners σε ένα αντικείμενο και την αποστολή γεγονότων σε αυτό.

```java
public interface IEventTarget
```

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom.events/ieventtarget/addeventlistener/#addeventlistener)(String, IEventListener) | Η μέθοδος addEventListener() της EventTarget ορίζει μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον προορισμό. |
| [addEventListener](../../com.aspose.html.dom.events/ieventtarget/addeventlistener/#addeventlistener_1)(String, IEventListener, bool) | Η μέθοδος addEventListener() της EventTarget ορίζει μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον προορισμό. |
| [dispatchEvent](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/)(Event) | Αποστέλλει ένα Event στο καθορισμένο EventTarget, (συγχρονικά) ενεργοποιώντας τους επηρεαζόμενους EventListeners με τη σωστή σειρά. Οι κανονικοί κανόνες επεξεργασίας γεγονότων (συμπεριλαμβανομένου του φάσματος σύλληψης και της προαιρετικής φάσης φούσκας) ισχύουν επίσης για γεγονότα που αποστέλλονται χειροκίνητα με τη μέθοδο dispatchEvent(). |
| [removeEventListener](../../com.aspose.html.dom.events/ieventtarget/removeeventlistener/#removeeventlistener)(String, IEventListener) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |
| [removeEventListener](../../com.aspose.html.dom.events/ieventtarget/removeeventlistener/#removeeventlistener_1)(String, IEventListener, bool) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |

### Δείτε επίσης

* package [com.aspose.html.dom.events](../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../)
