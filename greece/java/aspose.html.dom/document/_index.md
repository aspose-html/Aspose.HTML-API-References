---
title: "Κλάση Document"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Κλάση com.aspose.html.dom.Document. Το Document αντιπροσωπεύει ολόκληρο το έγγραφο HTML, XML ή SVG. Συγκεκριμένα, είναι η ρίζα του δέντρου του εγγράφου και παρέχει την κύρια πρόσβαση στα δεδομένα του εγγράφου"
type: docs

url: /el/java/com.aspose.html.dom/document/
---
## Document class

Το Document αντιπροσωπεύει ολόκληρο το έγγραφο HTML, XML ή SVG. Συγκεκριμένα, είναι η ρίζα του δέντρου εγγράφου και παρέχει την κύρια πρόσβαση στα δεδομένα του εγγράφου.

```java
public class Document : Node, IDocumentEvent, IDocumentStyle, IDocumentTraversal, 
    IGlobalEventHandlers, INonElementParentNode, IParentNode, IXPathEvaluator
```

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [getBaseURI](../../com.aspose.html.dom/document/baseuri/) Το απόλυτο βασικό URI αυτού του κόμβου ή null εάν η υλοποίηση δεν μπόρεσε να αποκτήσει ένα απόλυτο URI. |
| [getCharacterSet](../../com.aspose.html.dom/document/characterset/) Λαμβάνει την κωδικοποίηση του εγγράφου. |
| [getCharset](../../com.aspose.html.dom/document/charset/) Λαμβάνει την κωδικοποίηση του εγγράφου. |
| [getChildElementCount](../../com.aspose.html.dom/document/childelementcount/) Επιστρέφει τον τρέχοντα αριθμό των κόμβων στοιχείων που είναι παιδιά αυτού του στοιχείου. 0 εάν αυτό το στοιχείο δεν έχει κόμβους παιδιών τύπου nodeType 1. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Η μόνο για ανάγνωση ιδιότητα childNodes της διεπαφής Node επιστρέφει μια ζωντανή λίστα [`NodeList`](../../com.aspose.html.collections/nodelist/) των κόμβων-παιδιών του δεδομένου στοιχείου, όπου ο πρώτος κόμβος παιδί έχει δείκτη 0. Οι κόμβοι-παιδιά περιλαμβάνουν στοιχεία, κείμενο και σχόλια. |
| [getChildren](../../com.aspose.html.dom/document/children/) Επιστρέφει τα παιδικά στοιχεία. |
| [getContentType](../../com.aspose.html.dom/document/contenttype/) Λαμβάνει τον τύπο περιεχομένου του εγγράφου. |
| [getContext](../../com.aspose.html.dom/document/context/) Λαμβάνει το τρέχον περιβάλλον περιήγησης. |
| [getDefaultView](../../com.aspose.html.dom/document/defaultview/) Η ιδιότητα defaultView IDL της διεπαφής Document, κατά την ανάκτηση, πρέπει να επιστρέφει το αντικείμενο WindowProxy του περιβάλλοντος περιήγησης του Document, εάν το Document έχει συσχετισμένο περιβάλλον περιήγησης, ή null διαφορετικά. |
| [getDoctype](../../com.aspose.html.dom/document/doctype/) Η Δήλωση Τύπου Εγγράφου (Document Type Declaration) που σχετίζεται με αυτό το έγγραφο. |
| [getDocumentElement](../../com.aspose.html.dom/document/documentelement/) Αυτό είναι ένα χαρακτηριστικό ευκολίας που επιτρέπει άμεση πρόσβαση στον κόμβο παιδί που είναι το στοιχείο εγγράφου του εγγράφου. |
| [getDocumentURI](../../com.aspose.html.dom/document/documenturi/) Η τοποθεσία του εγγράφου ή null εάν είναι ακαθόριστη ή εάν το Έγγραφο δημιουργήθηκε χρησιμοποιώντας το DOMImplementation.createDocument. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) Η ιδιότητα μόνο για ανάγνωση firstChild του διεπαφής [`Node`](../node/) επιστρέφει το πρώτο παιδί του κόμβου στο δέντρο, ή null εάν ο κόμβος δεν έχει παιδιά. |
| [getFirstElementChild](../../com.aspose.html.dom/document/firstelementchild/) Επιστρέφει τον πρώτο κόμβο στοιχείου παιδί αυτού του στοιχείου. null εάν αυτό το στοιχείο δεν έχει παιδικά στοιχεία. |
| [getImplementation](../../com.aspose.html.dom/document/implementation/) Το αντικείμενο DOMImplementation που διαχειρίζεται αυτό το έγγραφο. |
| [getInputEncoding](../../com.aspose.html.dom/document/inputencoding/) Λαμβάνει την κωδικοποίηση του εγγράφου. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) Η ιδιότητα μόνο για ανάγνωση lastChild του διεπαφής [`Node`](../node/) επιστρέφει το τελευταίο παιδί του κόμβου. Εάν ο γονέας του είναι ένα στοιχείο, τότε το παιδί είναι γενικά ένας κόμβος στοιχείου, ένας κόμβος κειμένου ή ένας κόμβος σχολίου. Επιστρέφει null εάν δεν υπάρχουν παιδικά στοιχεία. |
| [getLastElementChild](../../com.aspose.html.dom/document/lastelementchild/) Επιστρέφει τον τελευταίο κόμβο στοιχείου παιδί αυτού του στοιχείου. null εάν αυτό το στοιχείο δεν έχει παιδικά στοιχεία. |
| [getLocalName](../../com.aspose.html.dom/node/localname/) Επιστρέφει το τοπικό μέρος του πλήρους ονόματος αυτού του κόμβου. Για κόμβους οποιουδήποτε τύπου εκτός από [`ELEMENT_NODE`](../node/element_node/) και [`ATTRIBUTE_NODE`](../node/attribute_node/) και κόμβους που δημιουργήθηκαν με μέθοδο DOM Level 1, όπως [`Document.createElement()`](./createelement/), αυτό είναι πάντα null. |
| [getLocation](../../com.aspose.html.dom/document/location/) Η τοποθεσία του εγγράφου. |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) Η ιδιότητα μόνο για ανάγνωση Element.packageURI επιστρέφει το URI του πακέτου του στοιχείου, ή null εάν το στοιχείο δεν βρίσκεται σε πακέτο. |
| [getNextElementSibling](../../com.aspose.html.dom/document/nextelementsibling/) Επιστρέφει τον επόμενο αδερφό κόμβο στοιχείου αυτού του στοιχείου. null εάν αυτό το στοιχείο δεν έχει αδερφούς κόμβους στοιχείων που έρχονται μετά από αυτό στο δέντρο του εγγράφου. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) Η ιδιότητα μόνο για ανάγνωση nextSibling του διεπαφής [`Node`](../node/) επιστρέφει τον κόμβο που ακολουθεί αμέσως τον καθορισμένο στον γονέα του [`childNodes`](../node/childnodes/), ή επιστρέφει null εάν ο καθορισμένος κόμβος είναι το τελευταίο παιδί στο γονικό στοιχείο. |
| [getNodeName](../../com.aspose.html.dom/document/nodename/) Το όνομα αυτού του κόμβου, ανάλογα με τον τύπο του. |
| [getNodeType](../../com.aspose.html.dom/document/nodetype/) Ένας κώδικας που αντιπροσωπεύει τον τύπο του υποκείμενου αντικειμένου. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | Η ιδιότητα nodeValue της διεπαφής [`Node `](../node/) επιστρέφει ή ορίζει την τιμή του τρέχοντος κόμβου. |
| [getOrigin](../../com.aspose.html.dom/document/origin/) Λαμβάνει την προέλευση του εγγράφου. |
| [getOwnerDocument](../../com.aspose.html.dom/document/ownerdocument/) Λαμβάνει το έγγραφο ιδιοκτήτη. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) Η ιδιότητα μόνο για ανάγνωση parentElement του διεπαφής [`Node`](../node/) επιστρέφει τον γονικό [`Element`](../element/) του κόμβου DOM, ή null εάν ο κόμβος είτε δεν έχει γονέα, είτε ο γονέας του δεν είναι στοιχείο DOM. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Η ιδιότητα μόνο για ανάγνωση parentNode της διεπαφής Node επιστρέφει τον γονέα του καθορισμένου κόμβου στο δέντρο DOM. |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | The prefix read-only property returns the package prefix of the specified element, or null if no prefix is specified. |
| [getPreviousElementSibling](../../com.aspose.html.dom/document/previouselementsibling/) Επιστρέφει τον προηγούμενο αδερφό κόμβο στοιχείου αυτού του στοιχείου. null εάν αυτό το στοιχείο δεν έχει αδερφούς κόμβους στοιχείων που έρχονται πριν από αυτό στο δέντρο του εγγράφου. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) Η ιδιότητα μόνο για ανάγνωση previousSibling του διεπαφής [`Node`](../node/) επιστρέφει τον κόμβο που προηγείται αμέσως του καθορισμένου στη λίστα των [`childNodes`](../node/firstchild/) του γονέα του, ή null εάν ο καθορισμένος κόμβος είναι ο πρώτος σε αυτή τη λίστα. |
| [getReadyState](../../com.aspose.html.dom/document/readystate/) Επιστρέφει την κατάσταση ετοιμότητας του εγγράφου. "loading" ενώ το Έγγραφο φορτώνεται, "interactive" όταν ολοκληρωθεί η ανάλυση αλλά εξακολουθούν να φορτώνονται υποπόροι, και "complete" όταν έχει φορτωθεί πλήρως. |
[getStrictErrorChecking]
[setStrictErrorChecking] An attribute specifying whether error checking is enforced or not. When set to false, the implementation is free to not test every possible error case normally defined on DOM operations, and not raise any DOMException on DOM operations or report errors while using Document.normalizeDocument(). In case of error, the behavior is undefined. This attribute is true by default. |
| [getStyleSheets](../../com.aspose.html.dom/document/stylesheets/) Μια λίστα που περιέχει όλα τα φύλλα στυλ που συνδέονται ρητά ή ενσωματώνονται σε ένα έγγραφο. Για έγγραφα HTML, αυτό περιλαμβάνει εξωτερικά φύλλα στυλ, που περιλαμβάνονται μέσω του στοιχείου HTML LINK, και ενσωματωμένα στοιχεία STYLE. |
| [textContent](../../com.aspose.html.dom/node/textcontent/) { get; set; } | Η ιδιότητα textContent της διεπαφής [`Node`](../node/) αντιπροσωπεύει το κειμενικό περιεχόμενο του κόμβου και των απογόνων του. |
[getXmlStandalone]
[setXmlStandalone] An attribute specifying, as part of the XML declaration, whether this document is standalone. This is false when unspecified. |
[getXmlVersion]
[setXmlVersion] An attribute specifying, as part of the XML declaration, the version number of this document. If there is no declaration and if this document supports the "XML" feature, the value is "1.0". If this document does not support the "XML" feature, the value is always null. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | Η μέθοδος addEventListener() του διεπαφής [`EventTarget `](../eventtarget/) ρυθμίζει μια λειτουργία που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον στόχο. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | Η μέθοδος addEventListener() του [EventTarget ](T:com.aspose.html.dom.EventTarget)interface δημιουργεί μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον στόχο. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | Η μέθοδος addEventListener() του [EventTarget ](T:com.aspose.html.dom.EventTarget)interface δημιουργεί μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον στόχο. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Η μέθοδος appendChild() του interface Node προσθέτει έναν κόμβο στο τέλος της λίστας παιδιών ενός καθορισμένου γονικού κόμβου. Εάν το δοθέν παιδί είναι αναφορά σε έναν υπάρχοντα κόμβο στο έγγραφο, η appendChild() τον μετακινεί από την τρέχουσα θέση του στη νέα θέση (δεν απαιτείται η αφαίρεση του κόμβου από τον γονικό του πριν προσαρτηθεί σε κάποιον άλλο κόμβο). |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | Η μέθοδος cloneNode() του interface Node επιστρέφει ένα αντίγραφο του κόμβου στον οποίο κλήθηκε αυτή η μέθοδος. Η παράμετρος της ελέγχει αν το υποδέντρο που περιέχεται σε έναν κόμβο κλωνοποιείται επίσης ή όχι. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | Η μέθοδος cloneNode() του interface Node επιστρέφει ένα αντίγραφο του κόμβου στον οποίο κλήθηκε αυτή η μέθοδος. Η παράμετρος της ελέγχει αν το υποδέντρο που περιέχεται σε έναν κόμβο κλωνοποιείται επίσης ή όχι. |
| [createAttribute](../../com.aspose.html.dom/document/createattribute/)(String) | Η μέθοδος Document.createAttribute() δημιουργεί έναν νέο κόμβο χαρακτηριστικού και τον επιστρέφει. Το αντικείμενο δημιούργησε έναν κόμβο που υλοποιεί τη διεπαφή [`Attr`](../attr/). Το DOM δεν επιβάλλει τι είδους χαρακτηριστικά μπορούν να προστεθούν σε ένα συγκεκριμένο στοιχείο με αυτόν τον τρόπο. |
| [createAttributeNS](../../com.aspose.html.dom/document/createattributens/)(String, String) | The Document.createAttribute() method creates a new attribute node, and returns it. The object created a node implementing the [Attr](T:com.aspose.html.dom.Attr) interface. The DOM does not enforce what sort of attributes can be added to a particular element in this manner. |
| [createCDATASection](../../com.aspose.html.dom/document/createcdatasection/)(String) | Δημιουργεί έναν κόμβο [`CDATASection`](../cdatasection/) του οποίου η τιμή είναι η καθορισμένη συμβολοσειρά. |
| [createComment](../../com.aspose.html.dom/document/createcomment/)(String) | Δημιουργεί έναν κόμβο [`Comment`](../comment/) με την καθορισμένη συμβολοσειρά. |
| [createDocumentFragment](../../com.aspose.html.dom/document/createdocumentfragment/)() | Δημιουργεί ένα νέο κενό [`DocumentFragment`](../documentfragment/) στο οποίο μπορούν να προστεθούν κόμβοι DOM για την κατασκευή ενός δέντρου DOM εκτός οθόνης. |
| [createDocumentType](../../com.aspose.html.dom/document/createdocumenttype/)(String, String, String, String) | Η μέθοδος επιστρέφει ένα αντικείμενο [`DocumentType`](../documenttype/) το οποίο μπορεί είτε να χρησιμοποιηθεί με τη DOMImplementation.createDocument κατά τη δημιουργία του εγγράφου είτε να τοποθετηθεί στο έγγραφο μέσω μεθόδων όπως Node.insertBefore() ή Node.replaceChild(). |
| [createElement](../../com.aspose.html.dom/document/createelement/)(String) | In an HTML document, the document.createElement() method creates the HTML element specified by tagName, or an [`HTMLUnknownElement`](../../com.aspose.html/htmlunknownelement/) if tagName isn't recognized. |
| [createElementNS](../../com.aspose.html.dom/document/createelementns/)(String, String) | Creates an element of the given qualified name and package URI. |
| [createEntityReference](../../com.aspose.html.dom/document/createentityreference/)(String) | Δημιουργεί ένα αντικείμενο EntityReference. Επιπλέον, εάν η αναφερόμενη οντότητα είναι γνωστή, η λίστα παιδιών του κόμβου EntityReference γίνεται ίδια με αυτή του αντίστοιχου κόμβου Entity. |
| [createEvent](../../com.aspose.html.dom/document/createevent/)(String) | Δημιουργεί ένα [`Event`](../../com.aspose.html.dom.events/event/) τύπου που υποστηρίζεται από την υλοποίηση. |
| [createExpression](../../com.aspose.html.dom/document/createexpression/)(String, IXPathNSResolver) | Δημιουργεί μια αναλυμένη έκφραση XPath με επιλυμένα πακέτα. Αυτό είναι χρήσιμο όταν μια έκφραση θα επαναχρησιμοποιηθεί σε μια εφαρμογή, καθώς επιτρέπει τη μεταγλώττιση της συμβολοσειράς έκφρασης σε πιο αποδοτική εσωτερική μορφή και την προεπίλυση όλων των προθεμάτων πακέτων που εμφανίζονται στην έκφραση. |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/#createnodeiterator)(Node) | Δημιουργήστε έναν νέο NodeIterator πάνω στο υποδέντρο που ριζώνει στον καθορισμένο κόμβο. |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/#createnodeiterator_1)(Node, long) | Δημιουργήστε έναν νέο NodeIterator πάνω στο υποδέντρο που ριζώνει στον καθορισμένο κόμβο. |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/#createnodeiterator_2)(Node, long, INodeFilter) | Δημιουργήστε έναν νέο NodeIterator πάνω στο υποδέντρο που ριζώνει στον καθορισμένο κόμβο. |
| [createNSResolver](../../com.aspose.html.dom/document/creatensresolver/)(Node) | Προσαρμόζει οποιονδήποτε κόμβο DOM για την επίλυση πακέτων ώστε μια έκφραση XPath να μπορεί να αξιολογηθεί εύκολα σε σχέση με το πλαίσιο του κόμβου όπου εμφανίστηκε στο έγγραφο. Αυτός ο προσαρμογέας λειτουργεί όπως η μέθοδος DOM Level 3 `lookupNamespaceURI` στους κόμβους, επιλύοντας το packageURI από ένα δεδομένο πρόθεμα χρησιμοποιώντας τις τρέχουσες πληροφορίες που είναι διαθέσιμες στην ιεραρχία του κόμβου τη στιγμή που κλήθηκε η `lookupNamespaceURI`, καθώς επίσης επιλύει σωστά το έμμεσο πρόθεμα xml. |
| [createProcessingInstruction](../../com.aspose.html.dom/document/createprocessinginstruction/)(String, String) | Δημιουργεί έναν κόμβο ProcessingInstruction με το καθορισμένο όνομα και τις συμβολοσειρές δεδομένων. |
| [createTextNode](../../com.aspose.html.dom/document/createtextnode/)(String) | Δημιουργεί έναν κόμβο Text με τη συγκεκριμένη συμβολοσειρά. |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/#createtreewalker)(Node) | Δημιουργήστε έναν νέο TreeWalker πάνω στο υποδέντρο που ριζώνει στον καθορισμένο κόμβο. |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/#createtreewalker_1)(Node, long) | Δημιουργήστε έναν νέο TreeWalker πάνω στο υποδέντρο που ριζώνει στον καθορισμένο κόμβο. |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/#createtreewalker_2)(Node, long, INodeFilter) | Δημιουργήστε έναν νέο TreeWalker πάνω στο υποδέντρο που ριζώνει στον καθορισμένο κόμβο. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Αποστέλλει ένα Event στο καθορισμένο [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (συγχρονισμένα) ενεργοποιώντας τους επηρεαζόμενους EventListeners με τη σωστή σειρά. Οι κανονικοί κανόνες επεξεργασίας γεγονότων (συμπεριλαμβανομένου του πλαισίου σύλληψης και της προαιρετικής φάσης φουσκώματος) ισχύουν επίσης για γεγονότα που αποστέλλονται χειροκίνητα με το [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Εκτελεί εργασίες που ορίζονται από την εφαρμογή και σχετίζονται με την απελευθέρωση, την αποδέσμευση ή την επαναφορά μη διαχειριζόμενων πόρων. |
| [evaluate](../../com.aspose.html.dom/document/evaluate/)(String, Node, IXPathNSResolver, XPathResultType, object) | Αξιολογεί μια συμβολοσειρά έκφρασης XPath και επιστρέφει ένα αποτέλεσμα του καθορισμένου τύπου, εάν είναι δυνατόν. |
| [getElementById](../../com.aspose.html.dom/document/getelementbyid/)(String) | Η μέθοδος Document getElementById() επιστρέφει ένα αντικείμενο [`Element`](../element/) που αντιπροσωπεύει το στοιχείο του οποίου η ιδιότητα id ταιριάζει με την καθορισμένη συμβολοσειρά. Δεδομένου ότι τα IDs των στοιχείων πρέπει να είναι μοναδικά εάν καθοριστούν, αποτελούν έναν χρήσιμο τρόπο γρήγορης πρόσβασης σε ένα συγκεκριμένο στοιχείο. |
| [getElementsByClassName](../../com.aspose.html.dom/document/getelementsbyclassname/)(String) | Η μέθοδος getElementsByClassName του διεπαφής `Document` επιστρέφει ένα αντικείμενο παρόμοιο με πίνακα όλων των θυγατρικών στοιχείων που έχουν όλα τα δοθέντα ονόματα κλάσεων. |
| [getElementsByTagName](../../com.aspose.html.dom/document/getelementsbytagname/)(String) | Η μέθοδος getElementsByTagName του διεπαφής `Document` επιστρέφει μια [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) στοιχείων με το δοθέν όνομα ετικέτας. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/document/getelementsbytagnamens/)(String, String) | Επιστρέφει μια λίστα στοιχείων με το δοσμένο όνομα ετικέτας που ανήκουν στο δοσμένο πακέτο. Αναζητείται ολόκληρο το έγγραφο, συμπεριλαμβανομένου του ριζικού κόμβου. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Αυτή η μέθοδος χρησιμοποιείται για την ανάκτηση του αντικειμένου ECMAScript. |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Η μέθοδος hasChildNodes() του διεπαφής Node επιστρέφει μια boolean τιμή που υποδεικνύει εάν ο δεδομένος [`Node`](../node/) έχει παιδικούς κόμβους ή όχι. |
| [importNode](../../com.aspose.html.dom/document/importnode/)(Node, bool) | Εισάγει έναν κόμβο από ένα άλλο έγγραφο σε αυτό το έγγραφο, χωρίς να τροποποιήσει ή να αφαιρέσει τον κόμβο προέλευσης από το αρχικό έγγραφο· αυτή η μέθοδος δημιουργεί ένα νέο αντίγραφο του κόμβου προέλευσης. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Η μέθοδος insertBefore() του interface Node εισάγει έναν κόμβο πριν από έναν κόμβο αναφοράς ως παιδί ενός καθορισμένου γονικού κόμβου. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Η μέθοδος isDefaultNamespace() του interface Node δέχεται ένα URI πακέτου ως όρισμα. Επιστρέφει μια λογική τιμή που είναι true εάν το πακέτο είναι το προεπιλεγμένο πακέτο στον δεδομένο κόμβο και false εάν όχι. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | Η μέθοδος isEqualNode() του διεπαφής [`Node`](../node/) ελέγχει εάν δύο κόμβοι είναι ίσοι. Δύο κόμβοι είναι ίσοι όταν έχουν τον ίδιο τύπο, χαρακτηριστικά (για στοιχεία, αυτό θα ήταν το ID τους, ο αριθμός των παιδιών κ.λπ.), τα χαρακτηριστικά τους ταιριάζουν, κ.λπ. Το συγκεκριμένο σύνολο δεδομένων που πρέπει να ταιριάζει διαφέρει ανάλογα με τους τύπους των κόμβων. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Η μέθοδος isSameNode() του interface Node είναι ένας παλαιός ψευδώνυμος για τον τελεστή αυστηρής ισότητας ===. Δηλαδή, ελέγχει αν δύο κόμβοι είναι οι ίδιοι (δηλαδή, αν αναφέρονται στο ίδιο αντικείμενο). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Η μέθοδος lookupNamespaceURI() του interface Node λαμβάνει ένα πρόθεμα ως παράμετρο και επιστρέφει το URI πακέτου που σχετίζεται με αυτό στον δεδομένο κόμβο, εάν βρεθεί (και null εάν όχι). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Η μέθοδος lookupPrefix() του interface Node επιστρέφει ένα String που περιέχει το πρόθεμα για ένα δεδομένο URI πακέτου, εάν υπάρχει, και null εάν όχι. Όταν είναι δυνατά πολλαπλά προθέματα, επιστρέφεται το πρώτο πρόθεμα. |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate)(RequestMessage) | Φορτώνει το έγγραφο με βάση το καθορισμένο αντικείμενο αίτησης, αντικαθιστώντας το προηγούμενο περιεχόμενο. |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate_4)(String) | Φορτώνει το έγγραφο στη συγκεκριμένη Uniform Resource Locator (URL) στην τρέχουσα παρουσία, αντικαθιστώντας το προηγούμενο περιεχόμενο. |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate_1)(Url) | Φορτώνει το έγγραφο στη συγκεκριμένη Uniform Resource Locator (URL) στην τρέχουσα παρουσία, αντικαθιστώντας το προηγούμενο περιεχόμενο. |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate_3)(Stream, String) | Φορτώνει το έγγραφο από το καθορισμένο περιεχόμενο και χρησιμοποιώντας το baseUri για την επίλυση σχετικών πόρων, αντικαθιστώντας το προηγούμενο περιεχόμενο. Η φόρτωση του εγγράφου ξεκινά από την τρέχουσα θέση στη ροή. |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate_2)(Stream, Url) | Φορτώνει το έγγραφο από το καθορισμένο περιεχόμενο και χρησιμοποιώντας το baseUri για την επίλυση σχετικών πόρων, αντικαθιστώντας το προηγούμενο περιεχόμενο. Η φόρτωση του εγγράφου ξεκινά από την τρέχουσα θέση στη ροή. |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate_6)(String, String) | Φορτώνει το έγγραφο από το καθορισμένο περιεχόμενο και χρησιμοποιώντας το baseUri για την επίλυση σχετικών πόρων, αντικαθιστώντας το προηγούμενο περιεχόμενο. |
| [navigate](../../com.aspose.html.dom/document/navigate/#navigate_5)(String, Url) | Φορτώνει το έγγραφο από το καθορισμένο περιεχόμενο και χρησιμοποιώντας το baseUri για την επίλυση σχετικών πόρων, αντικαθιστώντας το προηγούμενο περιεχόμενο. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Τοποθετεί όλους τους κόμβους [`Text`](../text/) σε όλο το βάθος του υποδέντρου κάτω από αυτόν τον Κόμβο, συμπεριλαμβανομένων των κόμβων χαρακτηριστικών, σε μια «κανονική» μορφή όπου μόνο η δομή (π.χ., [`elements`](../element/), [`comments`](../comment/), [`processing instructions`](../processinginstruction/), [`CDATA sections`](../cdatasection/), και [`entity references`](../entityreference/)) χωρίζει τους κόμβους [`Text`](../text/), δηλαδή δεν υπάρχουν ούτε γειτονικοί κόμβοι κειμένου ούτε κενά κόμβοι κειμένου. Αυτό μπορεί να χρησιμοποιηθεί για να διασφαλιστεί ότι η προβολή DOM ενός εγγράφου είναι η ίδια όπως αν αποθηκευτεί και ξαναφορτωθεί, και είναι χρήσιμο όταν εκτελούνται λειτουργίες (όπως αναζητήσεις XPointer [XPointer]) που εξαρτώνται από μια συγκεκριμένη δομή δέντρου εγγράφου. Εάν η παράμετρος "normalize-characters" του αντικειμένου [`DOMConfiguration`](../../com.aspose.html/configuration/) που είναι συνδεδεμένο με το [`Node.ownerDocument`](../node/ownerdocument/) είναι αληθής, αυτή η μέθοδος θα κανονικοποιήσει επίσης πλήρως τους χαρακτήρες των κόμβων Text. |
| [querySelector](../../com.aspose.html.dom/document/queryselector/)(String) | Επιστρέφει το πρώτο Element στο έγγραφο, που ταιριάζει με τον selector. |
| [querySelectorAll](../../com.aspose.html.dom/document/queryselectorall/)(String) | Επιστρέφει ένα NodeList όλων των Elements στο έγγραφο, που ταιριάζουν με τον selector. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Η μέθοδος removeChild() του interface Node αφαιρεί έναν κόμβο-παιδί από το DOM και επιστρέφει τον αφαιρεθέντα κόμβο. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |
| [renderTo](../../com.aspose.html.dom/document/renderto/)(IDevice) | Αυτή η μέθοδος χρησιμοποιείται για την απόδοση του περιεχομένου του τρέχοντος εγγράφου σε μια καθορισμένη γραφική συσκευή. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Αντικαθιστά τον υποκόμβο child oldChild με το newChild στη λίστα των παιδιών και επιστρέφει τον κόμβο oldChild. Εάν το newChild είναι ένα αντικείμενο [`DocumentFragment`](../documentfragment/), ο oldChild αντικαθίσταται από όλα τα παιδιά του [`DocumentFragment`](../documentfragment/), τα οποία εισάγονται με την ίδια σειρά. Εάν το newChild βρίσκεται ήδη στο δέντρο, αφαιρείται πρώτα. |
| [toString](../../com.aspose.html.dom/node/toString/)() | Επιστρέφει ένα String που αντιπροσωπεύει αυτήν την παρουσία. |
| [write](../../com.aspose.html.dom/document/write/)(params String[]) | Γράψτε μια συμβολοσειρά κειμένου σε ροή εγγράφου που ανοίχτηκε με την open(). Σημειώστε ότι η λειτουργία θα δημιουργήσει ένα έγγραφο που δεν καθοδηγείται απαραίτητα από DTD και επομένως μπορεί να παράγει ένα μη έγκυρο αποτέλεσμα στο πλαίσιο του εγγράφου. |
| [writeLn](../../com.aspose.html.dom/document/writeln/)(params String[]) | Γράψτε μια συμβολοσειρά κειμένου ακολουθούμενη από χαρακτήρα νέας γραμμής σε ροή εγγράφου που ανοίχτηκε με την open(). Σημειώστε ότι η λειτουργία θα δημιουργήσει ένα έγγραφο που δεν καθοδηγείται απαραίτητα από DTD και επομένως μπορεί να παράγει ένα μη έγκυρο αποτέλεσμα στο πλαίσιο του εγγράφου. |

## Συμβάντα

| Όνομα | Περιγραφή |
| --- | --- |
| event [OnAbort](../../com.aspose.html.dom/document/onabort/) | Λαμβάνει ή ορίζει τον διαχειριστή συμβάντος για το συμβάν OnAbort. |
| event [OnBlur](../../com.aspose.html.dom/document/onblur/) | Λαμβάνει ή ορίζει τον διαχειριστή συμβάντος για το συμβάν OnBlur. |
| event [OnCancel](../../com.aspose.html.dom/document/oncancel/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnCancel. |
| event [OnCanplay](../../com.aspose.html.dom/document/oncanplay/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnCanplay. |
| event [OnCanPlayThrough](../../com.aspose.html.dom/document/oncanplaythrough/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnCanPlayThrough. |
| event [OnChange](../../com.aspose.html.dom/document/onchange/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnChange. |
| event [OnClick](../../com.aspose.html.dom/document/onclick/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnClick. |
| event [OnCueChange](../../com.aspose.html.dom/document/oncuechange/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnCueChange. |
| event [OnDblClick](../../com.aspose.html.dom/document/ondblclick/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnDblClick. |
| event [OnDurationChange](../../com.aspose.html.dom/document/ondurationchange/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnDurationChange. |
| event [OnEmptied](../../com.aspose.html.dom/document/onemptied/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnEmptied. |
| event [OnEnded](../../com.aspose.html.dom/document/onended/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnEnded. |
| event [OnError](../../com.aspose.html.dom/document/onerror/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnError. |
| event [OnFocus](../../com.aspose.html.dom/document/onfocus/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnFocus. |
| event [OnInput](../../com.aspose.html.dom/document/oninput/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnInput. |
| event [OnInvalid](../../com.aspose.html.dom/document/oninvalid/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnInvalid. |
| event [OnKeyDown](../../com.aspose.html.dom/document/onkeydown/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnKeyDown. |
| event [OnKeyPress](../../com.aspose.html.dom/document/onkeypress/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnKeyPress. |
| event [OnKeyUp](../../com.aspose.html.dom/document/onkeyup/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnKeyUp. |
| event [OnLoad](../../com.aspose.html.dom/document/onload/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnLoad. |
| event [OnLoadedData](../../com.aspose.html.dom/document/onloadeddata/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnLoadedData. |
| event [OnLoadedMetadata](../../com.aspose.html.dom/document/onloadedmetadata/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnLoadedMetadata. |
| event [OnLoadStart](../../com.aspose.html.dom/document/onloadstart/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnLoadStart. |
| event [OnMouseDown](../../com.aspose.html.dom/document/onmousedown/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnMouseDown. |
| event [OnMouseEnter](../../com.aspose.html.dom/document/onmouseenter/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnMouseEnter. |
| event [OnMouseLeave](../../com.aspose.html.dom/document/onmouseleave/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnMouseLeave. |
| event [OnMouseMove](../../com.aspose.html.dom/document/onmousemove/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnMouseMove. |
| event [OnMouseOut](../../com.aspose.html.dom/document/onmouseout/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnMouseOut. |
| event [OnMouseOver](../../com.aspose.html.dom/document/onmouseover/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnMouseOver. |
| event [OnMouseUp](../../com.aspose.html.dom/document/onmouseup/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnMouseUp. |
| event [OnMouseWheel](../../com.aspose.html.dom/document/onmousewheel/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnMouseWheel. |
| event [OnPause](../../com.aspose.html.dom/document/onpause/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnPause. |
| event [OnPlay](../../com.aspose.html.dom/document/onplay/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnPlay. |
| event [OnPlaying](../../com.aspose.html.dom/document/onplaying/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnPlaying. |
| event [OnProgress](../../com.aspose.html.dom/document/onprogress/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnProgress. |
| event [OnRateChange](../../com.aspose.html.dom/document/onratechange/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnRateChange. |
| event [OnReadyStateChange](../../com.aspose.html.dom/document/onreadystatechange/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnReadyStateChange. |
| event [OnReset](../../com.aspose.html.dom/document/onreset/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnReset. |
| event [OnResize](../../com.aspose.html.dom/document/onresize/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnResize. |
| event [OnScroll](../../com.aspose.html.dom/document/onscroll/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnScroll. |
| event [OnSeeked](../../com.aspose.html.dom/document/onseeked/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnSeeked. |
| event [OnSeeking](../../com.aspose.html.dom/document/onseeking/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnSeeking. |
| event [OnSelect](../../com.aspose.html.dom/document/onselect/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnSelect. |
| event [OnShow](../../com.aspose.html.dom/document/onshow/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnShow. |
| event [OnStalled](../../com.aspose.html.dom/document/onstalled/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnStalled. |
| event [OnSubmit](../../com.aspose.html.dom/document/onsubmit/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnSubmit. |
| event [OnSuspend](../../com.aspose.html.dom/document/onsuspend/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnSuspend. |
| event [OnTimeUpdate](../../com.aspose.html.dom/document/ontimeupdate/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnTimeUpdate. |
| event [OnToggle](../../com.aspose.html.dom/document/ontoggle/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnToggle. |
| event [OnVolumeChange](../../com.aspose.html.dom/document/onvolumechange/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnVolumeChange. |
| event [OnWaiting](../../com.aspose.html.dom/document/onwaiting/) | Λαμβάνει ή ορίζει τον χειριστή συμβάντος για το συμβάν OnWaiting. |

### Δείτε επίσης

* class [Node](../node/)
* interface [IDocumentEvent](../../com.aspose.html.dom.events/idocumentevent/)
* interface [IDocumentStyle](../../com.aspose.html.dom.css/idocumentstyle/)
* interface [IDocumentTraversal](../../com.aspose.html.dom.traversal/idocumenttraversal/)
* interface [IGlobalEventHandlers](../iglobaleventhandlers/)
* interface [INonElementParentNode](../inonelementparentnode/)
* interface [IParentNode](../iparentnode/)
* interface [IXPathEvaluator](../../com.aspose.html.dom.xpath/ixpathevaluator/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
