---
title: "IEventTarget.AddEventListener"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Μέθοδος IEventTarget. Η μέθοδος addEventListener του EventTarget ορίζει μια συνάρτηση που θα κληθεί όποτε το καθορισμένο συμβάν παραδοθεί στον στόχο."
type: docs

url: /el/java/com.aspose.html.dom.events/ieventtarget/addeventlistener/
---
## AddEventListener(String, IEventListener) {#addeventlistener}

Η μέθοδος addEventListener() της EventTarget ορίζει μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον προορισμό.

Κοινά στόχοι είναι το Element, το Document και το Window, αλλά ο στόχος μπορεί να είναι οποιοδήποτε αντικείμενο που υποστηρίζει συμβάντα (όπως το XMLHttpRequest).

```java
public void AddEventListener(String type, IEventListener listener)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| type | String | Μια ευαίσθητη σε πεζά-κεφαλαία String που αντιπροσωπεύει τον τύπο του συμβάντος για το οποίο ακούτε. |
| ακροατής | IEventListener | Δέχεται μια διεπαφή που υλοποιείται από τον χρήστη και περιέχει τις μεθόδους που θα κληθούν όταν συμβεί το συμβάν. |

## Σχόλια

Εάν ένα is προστίθεται σε ένα while ενώ επεξεργάζεται ένα συμβάν, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες αλλά μπορεί να ενεργοποιηθεί σε μεταγενέστερο στάδιο της ροής του συμβάντος, όπως η φάση φούσκας. Εάν πολλαπλοί ταυτόσημοι Event Listeners καταχωρηθούν στο ίδιο with με τις ίδιες παραμέτρους, τα διπλότυπα παραδείγματα απορρίπτονται. Δεν προκαλούν το to να κληθεί δύο φορές και επειδή απορρίπτονται δεν χρειάζεται να αφαιρεθούν με τη μέθοδο.

### Δείτε επίσης

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener, bool) {#addeventlistener_1}

Η μέθοδος addEventListener() της EventTarget ορίζει μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον προορισμό.

Κοινά στόχοι είναι το Element, το Document και το Window, αλλά ο στόχος μπορεί να είναι οποιοδήποτε αντικείμενο που υποστηρίζει συμβάντα (όπως το XMLHttpRequest).

```java
public void AddEventListener(String type, IEventListener listener, bool useCapture)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| type | String | Μια ευαίσθητη σε πεζά-κεφαλαία String που αντιπροσωπεύει τον τύπο του συμβάντος για το οποίο ακούτε. |
| ακροατής | IEventListener | Δέχεται μια διεπαφή που υλοποιείται από τον χρήστη και περιέχει τις μεθόδους που θα κληθούν όταν συμβεί το συμβάν. |
| useCapture | Boolean | Εάν είναι true, το useCapture υποδεικνύει ότι ο χρήστης επιθυμεί να ξεκινήσει τη σύλληψη. Μετά την έναρξη της σύλληψης, όλα τα συμβάντα του καθορισμένου τύπου θα αποστέλλονται στους καταχωρημένους before πριν αποσταλούν σε οποιονδήποτε Event Targets κάτω από αυτούς στο δέντρο. Τα συμβάντα που φουσκώνουν προς τα πάνω μέσω του δέντρου δεν θα ενεργοποιήσουν ένα designated to use capture. |

## Σχόλια

Εάν ένα is προστίθεται σε ένα while ενώ επεξεργάζεται ένα συμβάν, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες αλλά μπορεί να ενεργοποιηθεί σε μεταγενέστερο στάδιο της ροής του συμβάντος, όπως η φάση φούσκας. Εάν πολλαπλοί ταυτόσημοι Event Listeners καταχωρηθούν στο ίδιο with με τις ίδιες παραμέτρους, τα διπλότυπα παραδείγματα απορρίπτονται. Δεν προκαλούν το to να κληθεί δύο φορές και επειδή απορρίπτονται δεν χρειάζεται να αφαιρεθούν με τη μέθοδο.

### Δείτε επίσης

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
