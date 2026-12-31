---
title: "EventTarget.AddEventListener"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Μέθοδος EventTarget. Η μέθοδος addEventListener του interface EventTarget δημιουργεί μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στο στόχο"
type: docs

url: /el/java/com.aspose.html.dom/eventtarget/addeventlistener/
---
## AddEventListener(String, DOMEventHandler, bool) {#addeventlistener}

Η μέθοδος addEventListener() του [EventTarget ](T:com.aspose.html.dom.EventTarget)interface δημιουργεί μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον στόχο.

Λειτουργεί προσθέτοντας μια συνάρτηση ή ένα αντικείμενο που υλοποιεί το [EventListener](T:com.aspose.html.dom.events.IEventListener) στη λίστα των listeners γεγονότων για τον καθορισμένο τύπο γεγονότος στο EventTarget στο οποίο καλείται. Εάν η συνάρτηση ή το αντικείμενο βρίσκεται ήδη στη λίστα των listeners για αυτόν τον στόχο, δεν προστίθενται δεύτερη φορά.

```java
public void AddEventListener(String type, DOMEventHandler handler, bool useCapture)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| type | String | Ο τύπος γεγονότος για τον οποίο ο χρήστης εγγράφεται |
| χειριστής | DOMEventHandler | Δέχεται ένα όρισμα που θα κληθεί όταν συμβεί το γεγονός. |
| useCapture | Boolean | Εάν είναι true, το useCapture υποδεικνύει ότι ο χρήστης επιθυμεί να ξεκινήσει τη σύλληψη. Μετά την έναρξη της σύλληψης, όλα τα συμβάντα του καθορισμένου τύπου θα αποστέλλονται στους καταχωρημένους before πριν αποσταλούν σε οποιονδήποτε Event Targets κάτω από αυτούς στο δέντρο. Τα συμβάντα που φουσκώνουν προς τα πάνω μέσω του δέντρου δεν θα ενεργοποιήσουν ένα designated to use capture. |

## Σχόλια

Εάν ένα is προστίθεται σε ένα while ενώ επεξεργάζεται ένα συμβάν, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες αλλά μπορεί να ενεργοποιηθεί σε μεταγενέστερο στάδιο της ροής του συμβάντος, όπως η φάση φούσκας. Εάν πολλαπλοί ταυτόσημοι Event Listeners καταχωρηθούν στο ίδιο with με τις ίδιες παραμέτρους, τα διπλότυπα παραδείγματα απορρίπτονται. Δεν προκαλούν το to να κληθεί δύο φορές και επειδή απορρίπτονται δεν χρειάζεται να αφαιρεθούν με τη μέθοδο.

### Δείτε επίσης

* delegate [DOMEventHandler](../../../com.aspose.html.dom.events/domeventhandler/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener) {#addeventlistener_1}

Η μέθοδος addEventListener() του interface [`EventTarget `](../) δημιουργεί μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στο στόχο.

Λειτουργεί προσθέτοντας μια συνάρτηση ή ένα αντικείμενο που υλοποιεί το [`EventListener`](../../../com.aspose.html.dom.events/ieventlistener/) στη λίστα των listeners γεγονότων για τον καθορισμένο τύπο γεγονότος στο EventTarget στο οποίο καλείται. Εάν η συνάρτηση ή το αντικείμενο βρίσκεται ήδη στη λίδα των listeners για αυτόν τον στόχο, δεν προστίθενται δεύτερη φορά.

```java
public void AddEventListener(String type, IEventListener listener)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| type | String | Ο τύπος γεγονότος για τον οποίο ο χρήστης εγγράφεται |
| ακροατής | IEventListener | Δέχεται μια διεπαφή που υλοποιείται από τον χρήστη και περιέχει τις μεθόδους που θα κληθούν όταν συμβεί το συμβάν. |

## Σχόλια

Εάν ένα is προστίθεται σε ένα while ενώ επεξεργάζεται ένα συμβάν, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες αλλά μπορεί να ενεργοποιηθεί σε μεταγενέστερο στάδιο της ροής του συμβάντος, όπως η φάση φούσκας. Εάν πολλαπλοί ταυτόσημοι Event Listeners καταχωρηθούν στο ίδιο with με τις ίδιες παραμέτρους, τα διπλότυπα παραδείγματα απορρίπτονται. Δεν προκαλούν το to να κληθεί δύο φορές και επειδή απορρίπτονται δεν χρειάζεται να αφαιρεθούν με τη μέθοδο.

### Δείτε επίσης

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener, bool) {#addeventlistener_2}

Η μέθοδος addEventListener() του [EventTarget ](T:com.aspose.html.dom.EventTarget)interface δημιουργεί μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον στόχο.

Λειτουργεί προσθέτοντας μια συνάρτηση ή ένα αντικείμενο που υλοποιεί το [EventListener](T:com.aspose.html.dom.events.IEventListener) στη λίστα των listeners γεγονότων για τον καθορισμένο τύπο γεγονότος στο EventTarget στο οποίο καλείται. Εάν η συνάρτηση ή το αντικείμενο βρίσκεται ήδη στη λίστα των listeners για αυτόν τον στόχο, δεν προστίθενται δεύτερη φορά.

```java
public void AddEventListener(String type, IEventListener listener, bool useCapture)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| type | String | Ο τύπος γεγονότος για τον οποίο ο χρήστης εγγράφεται |
| ακροατής | IEventListener | Δέχεται μια διεπαφή που υλοποιείται από τον χρήστη και περιέχει τις μεθόδους που θα κληθούν όταν συμβεί το συμβάν. |
| useCapture | Boolean | Εάν είναι true, το useCapture υποδεικνύει ότι ο χρήστης επιθυμεί να ξεκινήσει τη σύλληψη. Μετά την έναρξη της σύλληψης, όλα τα συμβάντα του καθορισμένου τύπου θα αποστέλλονται στους καταχωρημένους before πριν αποσταλούν σε οποιονδήποτε Event Targets κάτω από αυτούς στο δέντρο. Τα συμβάντα που φουσκώνουν προς τα πάνω μέσω του δέντρου δεν θα ενεργοποιήσουν ένα designated to use capture. |

## Σχόλια

Εάν ένα is προστίθεται σε ένα while ενώ επεξεργάζεται ένα συμβάν, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες αλλά μπορεί να ενεργοποιηθεί σε μεταγενέστερο στάδιο της ροής του συμβάντος, όπως η φάση φούσκας. Εάν πολλαπλοί ταυτόσημοι Event Listeners καταχωρηθούν στο ίδιο with με τις ίδιες παραμέτρους, τα διπλότυπα παραδείγματα απορρίπτονται. Δεν προκαλούν το to να κληθεί δύο φορές και επειδή απορρίπτονται δεν χρειάζεται να αφαιρεθούν με τη μέθοδο.

### Δείτε επίσης

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
