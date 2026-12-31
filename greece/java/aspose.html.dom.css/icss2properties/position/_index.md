---
title: "ICSS2Properties.Position"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "ICSS2Properties property. Οι τιμές αυτής της ιδιότητας έχουν τις ακόλουθες σημασίες"
type: docs

url: /el/java/com.aspose.html.dom.css/icss2properties/position/
---
## ICSS2Properties.Position property

Οι τιμές αυτής της ιδιότητας έχουν τις ακόλουθες σημασίες:

static - Το κουτί είναι ένα κανονικό κουτί, τοποθετημένο σύμφωνα με τη [normal flow](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#normal-flow). Οι ιδιότητες ['left'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-left) και ['top'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-top) δεν εφαρμόζονται.relative - Η θέση του κουτιού υπολογίζεται σύμφωνα με τη [normal flow](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#normal-flow) (αυτό ονομάζεται θέση στη φυσική ροή). Στη συνέχεια το κουτί μετατοπίζεται [relative](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#relative-positioning) από τη φυσική του θέση. Όταν ένα κουτί B είναι σχετικώς τοποθετημένο, η θέση του επόμενου κουτιού υπολογίζεται σαν να μην είχε μετατοπιστεί.absolute - Η θέση (και ενδεχομένως το μέγεθος) του κουτιού καθορίζεται με τις ιδιότητες ['left'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-left), ['right'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-right), ['top'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-top) και ['bottom'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-bottom). Αυτές οι ιδιότητες ορίζουν μετατοπίσεις σε σχέση με το [containing block](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#containing-block) του κουτιού. Τα απόλυτα τοποθετημένα κουτιά αφαιρούνται από τη φυσική ροή. Αυτό σημαίνει ότι δεν επηρεάζουν τη διάταξη των επόμενων αδερφών. Επίσης, παρόλο που τα [absolutely positioned](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#absolutely-positioned) κουτιά έχουν περιθώρια, δεν [collapse](https://www.w3.org/TR/1998/REC-CSS2-19980512/box.html#collapsing-margins) με άλλα περιθώρια.fixed - Η θέση του κουτιού υπολογίζεται σύμφωνα με το μοντέλο 'absolute', αλλά επιπλέον, το κουτί είναι [fixed](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#fixed-positioning) σε σχέση με κάποια αναφορά. Στην περίπτωση των [continuous media](https://www.w3.org/TR/1998/REC-CSS2-19980512/media.html#continuous-media-group), το κουτί είναι σταθερό σε σχέση με το [viewport](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#viewport) (και δεν κινείται όταν γίνεται κύλιση). Στην περίπτωση των [paged media](https://www.w3.org/TR/1998/REC-CSS2-19980512/media.html#paged-media-group), το κουτί είναι σταθερό σε σχέση με τη σελίδα, ακόμη και αν η σελίδα προβάλλεται μέσω ενός [viewport](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#viewport) (π.χ. σε προεπισκόπηση εκτύπωσης). Οι συγγραφείς μπορεί να θέλουν να καθορίσουν το 'fixed' με τρόπο εξαρτώμενο από τα μέσα.

```java
public String Position { get; set; }
```

### Τιμή Επιστροφής

ιδιότητα position

### Δείτε επίσης

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
