---
title: "SVGSVGElement.CurrentScale"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Ιδιότητα SVGSVGElement. Σε ένα εξωτερικό στοιχείο svg, αυτό το χαρακτηριστικό υποδεικνύει τον τρέχοντα συντελεστή κλίμακας σε σχέση με την αρχική προβολή, λαμβάνοντας υπόψη τη μεγέθυνση και τις λειτουργίες μετακίνησης του χρήστη, όπως περιγράφεται στην ενότητα Μεγέθυνση και μετακίνηση. Τα χαρακτηριστικά DOM currentScale και currentTranslate είναι ισοδύναμα με τον πίνακα 2x3 a b c d e f  currentScale 0 0 currentScale currentTranslate.x currentTranslate.y. Εάν η μεγέθυνση είναι ενεργοποιημένη, π.χ. zoomAndPan=magnify, τότε το αποτέλεσμα είναι σαν να τοποθετείται μια επιπλέον μετασχηματισμός στο εξωτερικό επίπεδο του τμήματος εγγράφου SVG, δηλαδή εκτός του εξωτερικού στοιχείου svg. Όταν προσπελαστεί σε στοιχείο svg που δεν είναι εξωτερικό, η συμπεριφορά αυτού του χαρακτηριστικού είναι ακαθόριστη."
type: docs

url: /el/java/com.aspose.html.dom.svg/svgsvgelement/currentscale/
---
## SVGSVGElement.CurrentScale property

Σε ένα εξωτερικό στοιχείο svg, αυτό το χαρακτηριστικό υποδεικνύει τον τρέχοντα συντελεστή κλίμακας σε σχέση με την αρχική προβολή, λαμβάνοντας υπόψη τη μεγέθυνση και τις λειτουργίες μετακίνησης του χρήστη, όπως περιγράφεται στην ενότητα Μεγέθυνση και μετακίνηση. Τα χαρακτηριστικά DOM currentScale και currentTranslate είναι ισοδύναμα με τον πίνακα 2x3 [a b c d e f] = [currentScale 0 0 currentScale currentTranslate.x currentTranslate.y]. Εάν η «μεγέθυνση» είναι ενεργοποιημένη (π.χ., zoomAndPan=\"magnify\"), τότε το αποτέλεσμα είναι σαν να τοποθετείται ένας επιπλέον μετασχηματισμός στο εξωτερικό επίπεδο του τμήματος εγγράφου SVG (δηλαδή εκτός του εξωτερικού στοιχείου svg). Όταν προσπελαστεί σε στοιχείο ‘svg’ που δεν είναι εξωτερικό, η συμπεριφορά αυτού του χαρακτηριστικού είναι ακαθόριστη.

```java
public float CurrentScale { get; set; }
```

### Property Value

Η τρέχουσα κλίμακα.

### Δείτε επίσης

* class [SVGSVGElement](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)
