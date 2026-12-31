---
title: "PdfPermissions Απαρίθμηση"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "com.aspose.html.rendering.pdf.encryption.PdfPermissions enum. Αυτή η απαρίθμηση αντιπροσωπεύει τα δικαιώματα των χρηστών για ένα pdf"
type: docs

url: /el/java/com.aspose.html.rendering.pdf.encryption/pdfpermissions/
---
## PdfPermissions enumeration

Αυτή η enum αντιπροσωπεύει τα δικαιώματα του χρήστη για ένα PDF.

```java
[Flags]
public enum PdfPermissions
```

### Τιμές

| Όνομα | Τιμή | Περιγραφή |
| --- | --- | --- |
| PrintDocument | `4` | (Security handlers of revision 2) Εκτύπωση του εγγράφου. (Security handlers of revision 3 or greater) Εκτύπωση του εγγράφου (ενδεχομένως όχι στο υψηλότερο επίπεδο ποιότητας, ανάλογα με το αν έχει οριστεί επίσης το PrintingQuality). |
| ModifyContent | `8` | Τροποποίηση του περιεχομένου του εγγράφου με λειτουργίες εκτός αυτών που ελέγχονται από τις ModifyTextAnnotations, FillForm και 11. |
| ExtractContent | `10` | Security handlers of revision 2) Αντιγραφή ή άλλος τρόπος εξαγωγής κειμένου και γραφικών από το έγγραφο, συμπεριλαμβανομένης της εξαγωγής κειμένου και γραφικών (υποστηρίζοντας την προσβασιμότητα για χρήστες με αναπηρίες ή για άλλους σκοπούς). (Security handlers of revision 3 or greater) Αντιγραφή ή άλλος τρόπος εξαγωγής κειμένου και γραφικών από το έγγραφο με λειτουργίες εκτός αυτών που ελέγχονται από το ExtractContentWithDisabilities. |
| ModifyTextAnnotations | `20` | Προσθήκη ή τροποποίηση σχολίων κειμένου, συμπλήρωση διαδραστικών πεδίων φόρμας, και, εάν έχει οριστεί επίσης το ModifyContent, δημιουργία ή τροποποίηση διαδραστικών πεδίων φόρμας (συμπεριλαμβανομένων των πεδίων υπογραφής). |
| FillForm | `100` | (Security handlers of revision 3 or greater) Συμπλήρωση υπαρχόντων διαδραστικών πεδίων φόρμας (συμπεριλαμβανομένων των πεδίων υπογραφής), ακόμη και αν το ModifyTextAnnotations είναι καθαρό. |
| ExtractContentWithDisabilities | `200` | (Security handlers of revision 3 or greater) Εξαγωγή κειμένου και γραφικών (υποστηρίζοντας την προσβασιμότητα για χρήστες με αναπηρίες ή για άλλους σκοπούς). |
| AssembleDocument | `400` | (Security handlers of revision 3 or greater) Συναρμολόγηση του εγγράφου (εισαγωγή, περιστροφή ή διαγραφή σελίδων και δημιουργία σελιδοδεικτών ή μικρογραφιών), ακόμη και αν το ModifyContent είναι καθαρό. |
| PrintingQuality | `800` | (Security handlers of revision 3 or greater) Εκτυπώστε το έγγραφο σε μια αναπαράσταση από την οποία μπορεί να δημιουργηθεί μια πιστή ψηφιακή αντίγραφο του περιεχομένου PDF. Όταν αυτό το bit είναι καθαρό (και το bit 3 είναι ορισμένο), η εκτύπωση περιορίζεται σε μια χαμηλού επιπέδου αναπαράσταση της εμφάνισης, πιθανώς με μειωμένη ποιότητα. |

### Δείτε επίσης

* package [com.aspose.html.rendering.pdf.encryption](../../com.aspose.html.rendering.pdf.encryption/)
* package [Aspose.HTML](../../)
