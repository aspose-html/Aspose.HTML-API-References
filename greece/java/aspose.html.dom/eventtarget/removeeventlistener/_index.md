---
title: "EventTarget.RemoveEventListener"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Μέθοδος EventTarget. Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από το event target. Εάν ένας αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους"
type: docs

url: /el/java/com.aspose.html.dom/eventtarget/removeeventlistener/
---
## RemoveEventListener(String, DOMEventHandler, bool) {#removeeventlistener}

Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους.

```java
public void RemoveEventListener(String type, DOMEventHandler handler, bool useCapture)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| type | String | Καθορίζει τον τύπο του συμβάντος που αφαιρείται. |
| χειριστής | DOMEventHandler | Η παράμετρος υποδεικνύει το αντικείμενο που θα αφαιρεθεί. |
| useCapture | Boolean | Καθορίζει εάν ο EventListener που αφαιρείται είχε καταχωρηθεί ως listener σύλληψης ή όχι. Εάν ένας listener είχε καταχωρηθεί δύο φορές, μία με σύλληψη και μία χωρίς, πρέπει να αφαιρεθεί ξεχωριστά. Η αφαίρεση ενός listener σύλληψης δεν επηρεάζει μια μη-συλλεγμένη έκδοση του ίδιου listener, και αντίστροφα. |

### Δείτε επίσης

* delegate [DOMEventHandler](../../../com.aspose.html.dom.events/domeventhandler/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## RemoveEventListener(String, IEventListener) {#removeeventlistener_1}

Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους.

```java
public void RemoveEventListener(String type, IEventListener listener)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| type | String | Καθορίζει τον τύπο του συμβάντος που αφαιρείται. |
| ακροατής | IEventListener | Η παράμετρος υποδεικνύει το αντικείμενο που θα αφαιρεθεί. |

### Δείτε επίσης

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## RemoveEventListener(String, IEventListener, bool) {#removeeventlistener_2}

Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους.

```java
public void RemoveEventListener(String type, IEventListener listener, bool useCapture)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| type | String | Καθορίζει τον τύπο του συμβάντος που αφαιρείται. |
| ακροατής | IEventListener | Η παράμετρος υποδεικνύει το αντικείμενο που θα αφαιρεθεί. |
| useCapture | Boolean | Καθορίζει εάν ο EventListener που αφαιρείται είχε καταχωρηθεί ως listener σύλληψης ή όχι. Εάν ένας listener είχε καταχωρηθεί δύο φορές, μία με σύλληψη και μία χωρίς, πρέπει να αφαιρεθεί ξεχωριστά. Η αφαίρεση ενός listener σύλληψης δεν επηρεάζει μια μη-συλλεγμένη έκδοση του ίδιου listener, και αντίστροφα. |

### Δείτε επίσης

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
