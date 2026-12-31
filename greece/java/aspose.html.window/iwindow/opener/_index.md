---
title: "IWindow.Opener"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Ιδιότητα IWindow. Η IDL ιδιότητα opener στο αντικείμενο Window κατά την ανάγνωση πρέπει να επιστρέφει το αντικείμενο WindowProxy του browsing context από το οποίο δημιουργήθηκε το τρέχον browsing context, το opener browsing context εάν υπάρχει, εάν είναι ακόμη διαθέσιμο και εάν το τρέχον browsing context δεν έχει αποποιηθεί το opener του, διαφορετικά πρέπει να επιστρέφει null. Κατά τη ρύθμιση, εάν η νέα τιμή είναι null, τότε το τρέχον browsing context πρέπει να αποποιηθεί το opener του· εάν η νέα τιμή είναι κάτι άλλο, τότε ο user agent πρέπει να καλέσει τη εσωτερική μέθοδο DefineOwnProperty του αντικειμένου Window, περνώντας το όνομα ιδιότητας opener ως κλειδί ιδιότητας και τον Property Descriptor  Value value Writable true Enumerable true Configurable true ως περιγραφέα ιδιότητας, όπου value είναι η νέα τιμή."
type: docs

url: /el/java/com.aspose.html.window/iwindow/opener/
---
## IWindow.Opener property

Το χαρακτηριστικό IDL opener στο αντικείμενο Window, κατά την ανάγνωση, πρέπει να επιστρέφει το αντικείμενο WindowProxy του περιβάλλοντος περιήγησης από το οποίο δημιουργήθηκε το τρέχον περιβάλλον περιήγησης (το περιβάλλον περιήγησης opener), εάν υπάρχει, εάν είναι ακόμη διαθέσιμο, και εάν το τρέχον περιβάλλον περιήγησης δεν έχει αποχωρήσει από τον opener του· διαφορετικά, πρέπει να επιστρέφει null. Κατά τη ρύθμιση, εάν η νέα τιμή είναι null, τότε το τρέχον περιβάλλον περιήγησης πρέπει να αποχωρήσει από τον opener του· εάν η νέα τιμή είναι οτιδήποτε άλλο, τότε ο πράκτορας χρήστη πρέπει να καλέσει τη εσωτερική μέθοδο [[DefineOwnProperty]] του αντικειμένου Window, περνώντας το όνομα ιδιότητας "opener" ως κλειδί ιδιότητας, και τον Περιγραφέα Ιδιότητας { [[Value]]: value, [[Writable]]: true, [[Enumerable]]: true, [[Configurable]]: true } ως περιγραφέα ιδιότητας, όπου value είναι η νέα τιμή.

```java
public IWindow Opener { get; }
```

### Property Value

Ο opener.

### Δείτε επίσης

* interface [IWindow](../)
* package [com.aspose.html.window](../../../com.aspose.html.window/)
* package [Aspose.HTML](../../../)
