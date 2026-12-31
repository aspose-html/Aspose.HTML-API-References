---
title: "ICSSRule.ParentRule"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Ιδιότητα ICSSRule. Εάν αυτός ο κανόνας βρίσκεται μέσα σε άλλο κανόνα, π.χ. ένας κανόνας στυλ μέσα σε μπλοκ media, αυτός είναι ο περιέχων κανόνας. Εάν αυτός ο κανόνας δεν είναι ενσωματωμένος σε κανέναν άλλο κανόνα, επιστρέφει null."
type: docs

url: /el/java/com.aspose.html.dom.css/icssrule/parentrule/
---
## ICSSRule.ParentRule property

Εάν αυτός ο κανόνας βρίσκεται μέσα σε άλλο κανόνα (π.χ. ένας κανόνας στυλ μέσα σε μπλοκ @media), αυτός είναι ο περιέχων κανόνας. Εάν αυτός ο κανόνας δεν είναι ενσωματωμένος σε κανέναν άλλο κανόνα, επιστρέφει null.

```java
public ICSSRule ParentRule { get; }
```

### Property Value

Ένα [`CSSRule`](../) που είναι ο τύπος των περιέχοντων κανόνων. Εάν ο τρέχων κανόνας βρίσκεται μέσα σε ερώτημα media, αυτό θα επέστρεφε το [`CSSMediaRule`](../../icssmediarule/). Διαφορετικά επιστρέφει null.

### Δείτε επίσης

* interface [ICSSRule](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
