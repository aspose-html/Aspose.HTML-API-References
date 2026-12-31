---
title: "com.aspose.html.accessibility"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Το πακέτο com.aspose.html.accessibility προορίζεται για όλες τις σχετικές με την προσβασιμότητα στο Web επεμβάσεις. Συμμορφώνεται με τα διεθνή πρότυπα W3C Web Accessibility Initiative."
type: docs

url: /el/java/com.aspose.html.accessibility/
---
Το πακέτο **com.aspose.html.accessibility** προορίζεται για όλες τις σχετικές με την προσβασιμότητα ιστού χειρισμούς. Συμμορφώνεται με τα διεθνή πρότυπα W3C Web Accessibility Initiative

## Κλάσεις

| Κλάση | Περιγραφή |
| --- | --- |
| [AccessibilityRules](./accessibilityrules/) | Γρήγορη αναφορά στις Απαιτήσεις (κριτήρια επιτυχίας) και τεχνικές των Οδηγιών Προσβασιμότητας Περιεχομένου Ιστού (WCAG) 2. Περιέχει μια λίστα Αρχών. https://www.w3.org/WAI/WCAG21/quickref/ |
| [AccessibilityValidator](./accessibilityvalidator/) | Η κλάση validator διαχειρίζεται τους κανόνες γρήγορης αναφοράς. Περιέχει μια μέθοδο Validate για τον έλεγχο της προσβασιμότητας. |
| [Criterion](./criterion/) | Παρέχονται επαληθεύσιμα κριτήρια επιτυχίας για κάθε σύσταση, ώστε το WCAG 2.0 να μπορεί να εφαρμοστεί σε περιοχές όπου απαιτείται δοκιμή συμμόρφωσης. https://www.w3.org/WAI/WCAG21/Understanding/understanding-techniques |
| [Guideline](./guideline/) | Οδηγίες - το επόμενο επίπεδο μετά τις αρχές. Δεν είναι δοκιμαστικές, αλλά περιγράφουν πλαίσια και γενικούς στόχους που βοηθούν τους συγγραφείς να κατανοήσουν τα κριτήρια επιτυχίας και να εφαρμόσουν καλύτερα τις τεχνικές. Οι Οδηγίες είναι μια λίστα κριτηρίων αποδοχής με τύπο RuleDirectory{Criterion}. |
| [Principle](./principle/) | Αρχή Προσβασιμότητας - Τα υψηλότερα επίπεδα που παρέχουν τη βάση της προσβασιμότητας στο web, περιέχουν μια λίστα Οδηγιών με τύπο RuleCollection{Guideline}. Δεν επιτρέπεται η δημιουργία του αντικειμένου εκτός του assembly. https://www.w3.org/WAI/fundamentals/accessibility-principles/ |
| [Rule](./rule/) | Μια αφηρημένη κλάση που ορίζει τα χαρακτηριστικά ενός Rule και υλοποιεί τη διεπαφή IRule |
| [Target](./target/) | Η κλάση περιέχει στοιχείο του html ή css στοιχείου όπου βρέθηκε το σφάλμα. |
| [ValidationBuilder](./validationbuilder/) | Η κλάση ValidationBuilder παρέχει συγκεκριμένες υλοποιήσεις των βημάτων διαμόρφωσης. Ορίζει μεθόδους και ρυθμίσεις για την κλάση ValidationSettings. |
| [WebAccessibility](./webaccessibility/) | Αντικείμενο προς τις απαιτήσεις (κριτήρια επιτυχίας) και τεχνικές των Οδηγιών Προσβασιμότητας Περιεχομένου Ιστού (WCAG) 2. https://www.w3.org/WAI/WCAG21/quickref/ |
## Διεπαφές

| Διεπαφή | Περιγραφή |
| --- | --- |
| [IError](./ierror/) | Η διεπαφή περιγράφει το σφάλμα της επικύρωσης. |
| [IRule](./irule/) | Διεπαφή που περιγράφει τις κύριες ιδιότητες των κανόνων. |
| [ITechniqueResult](./itechniqueresult/) | Περιγράφει το αποτέλεσμα της επικύρωσης της τεχνικής. |
## Απαρίθμηση

| Απαρίθμηση | Περιγραφή |
| --- | --- |
| [TargetTypes](./targettypes/) | Απαρίθμηση τύπων του αντικειμένου που προκύπτει από το έγγραφο html που περιέχει το σφάλμα. |
