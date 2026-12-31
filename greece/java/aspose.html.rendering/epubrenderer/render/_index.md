---
title: "EpubRenderer.Render"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Μέθοδος EpubRenderer. Ορίζει τη μέθοδο για την απόδοση πολλαπλών EPub Streams σε συγκεκριμένο IDevice. Η απόδοση θα εκτελεστεί όταν δεν υπάρχουν δικτυακές λειτουργίες για τη φόρτωση πόρων, ενεργά χρονόμετρα, εργασίες animation ή όταν έχει λήξει το καθορισμένο χρονικό όριο"
type: docs

url: /el/java/com.aspose.html.rendering/epubrenderer/render/
---
## Render(IDevice, TimeSpan, params Stream[]) {#render_10}

Ορίζει τη μέθοδο για την απόδοση πολλαπλών EPub Streams σε συγκεκριμένο [`IDevice`](../../idevice/). Η απόδοση θα εκτελεστεί όταν δεν υπάρχουν δικτυακές λειτουργίες για τη φόρτωση πόρων, ενεργά χρονόμετρα, εργασίες animation ή όταν έχει λήξει το καθορισμένο χρονικό όριο.

```java
public void Render(IDevice device, TimeSpan timeout, params Stream[] sources)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| συσκευή | IDevice | Η συσκευή εξόδου. |
| timeout | TimeSpan | Ένα TimeSpan που αντιπροσωπεύει τον αριθμό των χιλιοστών του δευτερολέπτου για αναμονή, ή ένα TimeSpan που αντιπροσωπεύει -1 χιλιοστέ του δευτερολέπτου για απεριόριστη αναμονή. |
| έγγραφα | Stream[] | Τα έγγραφα για απόδοση. |

### Δείτε επίσης

* interface [IDevice](../../idevice/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, CancellationToken, params Stream[]) {#render_9}

Ορίζει μια μέθοδο για την απόδοση πολλαπλών EPub εγγράφων σε συγκεκριμένο [`IDevice`](../../idevice/), χρησιμοποιώντας ένα token ακύρωσης για να ζητήσει την ακύρωση της λειτουργίας.

```java
public void Render(IDevice device, CancellationToken cancellationToken, 
    params Stream[] sources)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| συσκευή | IDevice | Η συσκευή εξόδου. |
| cancellationToken | CancellationToken | Ένα CancellationToken για παρακολούθηση ενώ περιμένετε να ολοκληρωθεί η εργασία. |
| sources | Stream[] | Τα έγγραφα EPub προς απόδοση. |

### Δείτε επίσης

* interface [IDevice](../../idevice/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, Stream, Configuration) {#render_4}

Αποδίδει το έγγραφο EPub στην καθορισμένη [`IDevice`](../../idevice/).

```java
public void Render(IDevice device, Stream source, Configuration configuration)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| συσκευή | IDevice | Η συσκευή. |
| έγγραφο | Stream | Το έγγραφο. |
| διαμόρφωση | Διαμόρφωση | Η διαμόρφωση. |

### Δείτε επίσης

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, Stream, Configuration, TimeSpan) {#render_5}

Αποδίδει το έγγραφο EPub στην καθορισμένη [`IDevice`](../../idevice/). Η απόδοση θα εκτελεστεί μόλις δεν υπάρχουν καμία δικτυακή λειτουργία για τη φόρτωση πόρων, ενεργά χρονόμετρα, animation tasks ή όταν ο καθορισμένος χρονικός περιορισμός έχει λήξει.

```java
public void Render(IDevice device, Stream source, Configuration configuration, TimeSpan timeout)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| συσκευή | IDevice | Η συσκευή. |
| έγγραφο | Stream | Το έγγραφο. |
| διαμόρφωση | Διαμόρφωση | Η διαμόρφωση. |
| timeout | TimeSpan | Ένα TimeSpan που αντιπροσωπεύει τον αριθμό των χιλιοστών του δευτερολέπτου για αναμονή, ή ένα TimeSpan που αντιπροσωπεύει -1 χιλιοστέ του δευτερολέπτου για απεριόριστη αναμονή. |

### Δείτε επίσης

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, IList&lt;Stream&gt;, Configuration) {#render_1}

Αποδίδει πολλαπλά έγγραφα EPub στην καθορισμένη [`IDevice`](../../idevice/).

```java
public void Render(IDevice device, IList<Stream> sources, Configuration configuration)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| συσκευή | IDevice | Η συσκευή. |
| έγγραφα | IList`1 | Η IList των εγγράφων για απόδοση. |
| διαμόρφωση | Διαμόρφωση | Η διαμόρφωση. |

### Δείτε επίσης

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, IList&lt;Stream&gt;, Configuration, TimeSpan) {#render_2}

Αποδίδει πολλαπλά έγγραφα EPub στην καθορισμένη [`IDevice`](../../idevice/). Η απόδοση θα εκτελεστεί μόλις δεν υπάρχουν καμία δικτυακή λειτουργία για τη φόρτωση πόρων, ενεργά χρονόμετρα, animation tasks ή όταν ο καθορισμένος χρονικός περιορισμός έχει λήξει.

```java
public void Render(IDevice device, IList<Stream> sources, Configuration configuration, 
    TimeSpan timeout)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| συσκευή | IDevice | Η συσκευή. |
| έγγραφα | IList`1 | Η IList των εγγράφων για απόδοση. |
| διαμόρφωση | Διαμόρφωση | Η διαμόρφωση. |
| timeout | TimeSpan | Ένα TimeSpan που αντιπροσωπεύει τον αριθμό των χιλιοστών του δευτερολέπτου για αναμονή, ή ένα TimeSpan που αντιπροσωπεύει -1 χιλιοστέ του δευτερολέπτου για απεριόριστη αναμονή. |

### Δείτε επίσης

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [EpubRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)
