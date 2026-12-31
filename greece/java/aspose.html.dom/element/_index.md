---
title: "Κλάση Element"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Η κλάση com.aspose.html.dom.Element. Η διεπαφή Element αντιπροσωπεύει ένα στοιχείο σε ένα έγγραφο HTML ή XML."
type: docs

url: /el/java/com.aspose.html.dom/element/
---
## Element class

Η διεπαφή Element αντιπροσωπεύει ένα στοιχείο σε ένα έγγραφο HTML ή XML.

```java
public class Element : Node, IChildNode, IParentNode
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Element](element/)(QualifiedName, Document) | Αρχικοποιεί μια νέα παρουσία της κλάσης `Element`. Μην καλέσετε αυτόν τον κατασκευαστή άμεσα, χρησιμοποιήστε το [`CreateElement`](../document/createelement/) ή το [`CreateElementNS`](../document/createelementns/). |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) Ένα NamedNodeMap που περιέχει τα χαρακτηριστικά αυτού του κόμβου (εάν είναι Element) ή null διαφορετικά. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Η μόνο για ανάγνωση ιδιότητα baseURI της διεπαφής Node επιστρέφει το απόλυτο βασικό URL του εγγράφου που περιέχει τον κόμβο. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) Επιστρέφει τον τρέχοντα αριθμό των κόμβων στοιχείων που είναι παιδιά αυτού του στοιχείου. 0 εάν αυτό το στοιχείο δεν έχει κόμβους παιδία τύπου nodeType 1. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Η μόνο για ανάγνωση ιδιότητα childNodes της διεπαφής Node επιστρέφει μια ζωντανή λίστα [`NodeList`](../../com.aspose.html.collections/nodelist/) των κόμβων-παιδιών του δεδομένου στοιχείου, όπου ο πρώτος κόμβος παιδί έχει δείκτη 0. Οι κόμβοι-παιδιά περιλαμβάνουν στοιχεία, κείμενο και σχόλια. |
| [getChildren](../../com.aspose.html.dom/element/children/) Επιστρέφει τα στοιχεία-παιδιά του τρέχοντος στοιχείου. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) Επιστρέφει μια ζωντανή DOMTokenList που περιέχει τα διακριτικά που προέρχονται από την ανάλυση του χαρακτηριστικού "class". |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) Η ιδιότητα μόνο για ανάγνωση firstChild του διεπαφής [`Node`](../node/) επιστρέφει το πρώτο παιδί του κόμβου στο δέντρο, ή null εάν ο κόμβος δεν έχει παιδιά. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) Επιστρέφει τον πρώτο κόμβο-στοιχείο παιδί αυτού του στοιχείου. null εάν αυτό το στοιχείο δεν έχει στοιχεία-παιδιά. |
[getId]
[setId] The element's identifier. See the id attribute definition in HTML 4.01. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) Η ιδιότητα μόνο για ανάγνωση lastChild του διεπαφής [`Node`](../node/) επιστρέφει το τελευταίο παιδί του κόμβου. Εάν ο γονέας του είναι ένα στοιχείο, τότε το παιδί είναι γενικά ένας κόμβος στοιχείου, ένας κόμβος κειμένου ή ένας κόμβος σχολίου. Επιστρέφει null εάν δεν υπάρχουν παιδικά στοιχεία. |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) Επιστρέφει τον τελευταίο κόμβο-στοιχείο παιδί αυτού του στοιχείου. null εάν αυτό το στοιχείο δεν έχει στοιχεία-παιδιά. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) Επιστρέφει το τοπικό μέρος του πλήρους ονόματος αυτού του κόμβου. Για κόμβους οποιουδήποτε τύπου εκτός από ELEMENT_NODE και ATTRIBUTE_NODE και κόμβους που δημιουργήθηκαν με μέθοδο DOM Level 1, όπως Document.createElement(), αυτό είναι πάντα null. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) Το URI του πακέτου αυτού του κόμβου, ή null εάν δεν έχει οριστεί. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) Επιστρέφει τον επόμενο αδερφό κόμβο στοιχείου αυτού του στοιχείου. null εάν αυτό το στοιχείο δεν έχει αδερφούς κόμβους στοιχείου που έρχονται μετά από αυτό στο δέντρο του εγγράφου. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) Η ιδιότητα μόνο για ανάγνωση nextSibling του διεπαφής [`Node`](../node/) επιστρέφει τον κόμβο που ακολουθεί αμέσως τον καθορισμένο στον γονέα του [`childNodes`](../node/childnodes/), ή επιστρέφει null εάν ο καθορισμένος κόμβος είναι το τελευταίο παιδί στο γονικό στοιχείο. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) Το όνομα αυτού του κόμβου, ανάλογα με τον τύπο του. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) Ένας κώδικας που αντιπροσωπεύει τον τύπο του υποκείμενου αντικειμένου. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | Η ιδιότητα nodeValue της διεπαφής [`Node `](../node/) επιστρέφει ή ορίζει την τιμή του τρέχοντος κόμβου. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) Η ιδιότητα μόνο για ανάγνωση ownerDocument της διεπαφής Node επιστρέφει το αντικείμενο εγγράφου υψηλότερου επιπέδου του κόμβου. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) Η ιδιότητα μόνο για ανάγνωση parentElement της διεπαφής [`Node`](../node/) επιστρέφει το γονικό `Element` του κόμβου DOM, ή null εάν ο κόμβος είτε δεν έχει γονέα, είτε ο γονέας του δεν είναι στοιχείο DOM. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Η ιδιότητα μόνο για ανάγνωση parentNode της διεπαφής Node επιστρέφει τον γονέα του καθορισμένου κόμβου στο δέντρο DOM. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) Το πρόθεμα πακέτου αυτού του κόμβου, ή null εάν δεν έχει οριστεί. Όταν ορίζεται σε null, η ρύθμιση του δεν έχει καμία επίδραση |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) Επιστρέφει τον προηγούμενο αδερφό στοιχείο του στοιχείου αυτού. null εάν αυτό το στοιχείο δεν έχει αδερφούς στοιχεία που προηγούνται του στο δέντρο εγγράφου. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) Η ιδιότητα μόνο για ανάγνωση previousSibling του διεπαφής [`Node`](../node/) επιστρέφει τον κόμβο που προηγείται αμέσως του καθορισμένου στη λίστα των [`childNodes`](../node/firstchild/) του γονέα του, ή null εάν ο καθορισμένος κόμβος είναι ο πρώτος σε αυτή τη λίστα. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) Επιστρέφει το shadowRoot που αποθηκεύεται σε αυτό το στοιχείο ή null εάν είναι κλειστό. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) Το όνομα του στοιχείου. |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | Αυτό το χαρακτηριστικό επιστρέφει το κείμενο περιεχομένου αυτού του κόμβου και των απογόνων του. Όταν ορίζεται σε null, η ρύθμιση του δεν έχει καμία επίδραση. Κατά τη ρύθμιση, όλα τα πιθανά παιδιά που μπορεί να έχει ο κόμβος αφαιρούνται και, εάν η νέα συμβολοσειρά δεν είναι κενή ή null, αντικαθίστανται από έναν μοναδικό κόμβο Text που περιέχει τη συμβολοσειρά στην οποία ορίζεται το χαρακτηριστικό. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | Η μέθοδος addEventListener() του διεπαφής [`EventTarget `](../eventtarget/) ρυθμίζει μια λειτουργία που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον στόχο. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | Η μέθοδος addEventListener() του [EventTarget ](T:com.aspose.html.dom.EventTarget)interface δημιουργεί μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον στόχο. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | Η μέθοδος addEventListener() του [EventTarget ](T:com.aspose.html.dom.EventTarget)interface δημιουργεί μια συνάρτηση που θα κληθεί όποτε το καθορισμένο γεγονός παραδοθεί στον στόχο. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Η μέθοδος appendChild() του interface Node προσθέτει έναν κόμβο στο τέλος της λίστας παιδιών ενός καθορισμένου γονικού κόμβου. Εάν το δοθέν παιδί είναι αναφορά σε έναν υπάρχοντα κόμβο στο έγγραφο, η appendChild() τον μετακινεί από την τρέχουσα θέση του στη νέα θέση (δεν απαιτείται η αφαίρεση του κόμβου από τον γονικό του πριν προσαρτηθεί σε κάποιον άλλο κόμβο). |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | Δημιουργεί σκιώδη ρίζα και την επισυνάπτει στο τρέχον στοιχείο. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | Η μέθοδος cloneNode() του interface Node επιστρέφει ένα αντίγραφο του κόμβου στον οποίο κλήθηκε αυτή η μέθοδος. Η παράμετρος της ελέγχει αν το υποδέντρο που περιέχεται σε έναν κόμβο κλωνοποιείται επίσης ή όχι. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | Η μέθοδος cloneNode() του interface Node επιστρέφει ένα αντίγραφο του κόμβου στον οποίο κλήθηκε αυτή η μέθοδος. Η παράμετρος της ελέγχει αν το υποδέντρο που περιέχεται σε έναν κόμβο κλωνοποιείται επίσης ή όχι. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Αποστέλλει ένα Event στο καθορισμένο [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (συγχρονισμένα) ενεργοποιώντας τους επηρεαζόμενους EventListeners με τη σωστή σειρά. Οι κανονικοί κανόνες επεξεργασίας γεγονότων (συμπεριλαμβανομένου του πλαισίου σύλληψης και της προαιρετικής φάσης φουσκώματος) ισχύουν επίσης για γεγονότα που αποστέλλονται χειροκίνητα με το [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Εκτελεί εργασίες που ορίζονται από την εφαρμογή και σχετίζονται με την απελευθέρωση, την αποδέσμευση ή την επαναφορά μη διαχειριζόμενων πόρων. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | Ανακτά την τιμή ενός χαρακτηριστικού με βάση το όνομα. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | Επιστρέφει τα ονόματα των χαρακτηριστικών του στοιχείου ως έναν Πίνακα Συμβολοσειρών. Εάν το στοιχείο δεν έχει χαρακτηριστικά, επιστρέφει έναν κενό πίνακα. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | Ανακτά έναν κόμβο χαρακτηριστικού με βάση το όνομα. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | Ανακτά έναν κόμβο Attr με τοπικό όνομα και URI πακέτου. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | Ανακτά την τιμή ενός χαρακτηριστικού με τοπικό όνομα και URI πακέτου. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | Επιστρέφει ένα αντικείμενο [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) που περιέχει όλα τα στοιχεία μέσα στο `element` που έχουν όλες τις κλάσεις που καθορίζονται ως όρισμα. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | Επιστρέφει ένα αντικείμενο [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) που περιέχει όλα τα `elements` με ένα δεδομένο όνομα ετικέτας, με τη σειρά του εγγράφου. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | Επιστρέφει ένα αντικείμενο [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) που περιέχει όλα τα `elements` με ένα δεδομένο τοπικό όνομα και συμβολοσειρά URI πακέτου, με τη σειρά του εγγράφου. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Αυτή η μέθοδος χρησιμοποιείται για την ανάκτηση του αντικειμένου ECMAScript. |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | Επιστρέφει true όταν ένα χαρακτηριστικό με το δοσμένο όνομα έχει καθοριστεί σε αυτό το στοιχείο ή έχει προεπιλεγμένη τιμή, αλλιώς false. |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | Επιστρέφει true όταν ένα χαρακτηριστικό με το δοσμένο τοπικό όνομα και URI πακέτου έχει καθοριστεί σε αυτό το στοιχείο ή έχει προεπιλεγμένη τιμή, αλλιώς false. |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | Επιστρέφει αν αυτός ο κόμβος (εάν είναι στοιχείο) έχει οποιαδήποτε χαρακτηριστικά |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Η μέθοδος hasChildNodes() του διεπαφής Node επιστρέφει μια boolean τιμή που υποδεικνύει εάν ο δεδομένος [`Node`](../node/) έχει παιδικούς κόμβους ή όχι. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Η μέθοδος insertBefore() του interface Node εισάγει έναν κόμβο πριν από έναν κόμβο αναφοράς ως παιδί ενός καθορισμένου γονικού κόμβου. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Η μέθοδος isDefaultNamespace() του interface Node δέχεται ένα URI πακέτου ως όρισμα. Επιστρέφει μια λογική τιμή που είναι true εάν το πακέτο είναι το προεπιλεγμένο πακέτο στον δεδομένο κόμβο και false εάν όχι. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | Η μέθοδος isEqualNode() του διεπαφής [`Node`](../node/) ελέγχει εάν δύο κόμβοι είναι ίσοι. Δύο κόμβοι είναι ίσοι όταν έχουν τον ίδιο τύπο, χαρακτηριστικά (για στοιχεία, αυτό θα ήταν το ID τους, ο αριθμός των παιδιών κ.λπ.), τα χαρακτηριστικά τους ταιριάζουν, κ.λπ. Το συγκεκριμένο σύνολο δεδομένων που πρέπει να ταιριάζει διαφέρει ανάλογα με τους τύπους των κόμβων. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Η μέθοδος isSameNode() του interface Node είναι ένας παλαιός ψευδώνυμος για τον τελεστή αυστηρής ισότητας ===. Δηλαδή, ελέγχει αν δύο κόμβοι είναι οι ίδιοι (δηλαδή, αν αναφέρονται στο ίδιο αντικείμενο). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Η μέθοδος lookupNamespaceURI() του interface Node λαμβάνει ένα πρόθεμα ως παράμετρο και επιστρέφει το URI πακέτου που σχετίζεται με αυτό στον δεδομένο κόμβο, εάν βρεθεί (και null εάν όχι). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Η μέθοδος lookupPrefix() του interface Node επιστρέφει ένα String που περιέχει το πρόθεμα για ένα δεδομένο URI πακέτου, εάν υπάρχει, και null εάν όχι. Όταν είναι δυνατά πολλαπλά προθέματα, επιστρέφεται το πρώτο πρόθεμα. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Τοποθετεί όλα τα κόμβους [`Text`](../text/) σε όλο το βάθος του υποδέντρου κάτω από αυτόν τον Node, συμπεριλαμβανομένων των κόμβων χαρακτηριστικών, σε μια "κανονική" μορφή όπου μόνο η δομή (π.χ., `elements`, [`comments`](../comment/), [`processing instructions`](../processinginstruction/), [`CDATA sections`](../cdatasection/), και [`entity references`](../entityreference/)) διαχωρίζει τους κόμβους [`Text`](../text/), δηλαδή δεν υπάρχουν ούτε γειτονικοί Text κόμβοι ούτε κενά Text κόμβοι. Αυτό μπορεί να χρησιμοποιηθεί για να διασφαλιστεί ότι η προβολή DOM ενός εγγράφου είναι η ίδια όπως θα ήταν αν αποθηκευτεί και ξαναφορτωθεί, και είναι χρήσιμο όταν λειτουργίες (όπως αναζητήσεις XPointer [XPointer]) που εξαρτώνται από μια συγκεκριμένη δομή του δέντρου εγγράφου πρέπει να χρησιμοποιηθούν. Εάν η παράμετρος "normalize-characters" του αντικειμένου [`DOMConfiguration`](../../com.aspose.html/configuration/) που είναι προσαρτημένο στο [`Node.ownerDocument`](../node/ownerdocument/) είναι true, αυτή η μέθοδος θα κανονικοποιήσει επίσης πλήρως τους χαρακτήρες των Text κόμβων. |
| [querySelector](../../com.aspose.html.dom/element/queryselector/)(String) | Επιστρέφει το πρώτο Element στο έγγραφο, που ταιριάζει με τον selector. |
| [querySelectorAll](../../com.aspose.html.dom/element/queryselectorall/)(String) | Επιστρέφει ένα NodeList όλων των Elements στο έγγραφο, που ταιριάζουν με τον selector. |
| [remove](../../com.aspose.html.dom/element/remove/)() | Αφαιρεί αυτήν την παρουσία. |
| [removeAttribute](../../com.aspose.html.dom/element/removeattribute/)(String) | Αφαιρεί ένα χαρακτηριστικό με όνομα. |
| [removeAttributeNode](../../com.aspose.html.dom/element/removeattributenode/)(Attr) | Αφαιρεί τον καθορισμένο κόμβο χαρακτηριστικού. |
| [removeAttributeNS](../../com.aspose.html.dom/element/removeattributens/)(String, String) | Αφαιρεί ένα χαρακτηριστικό με τοπικό όνομα και URI πακέτου. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Η μέθοδος removeChild() του interface Node αφαιρεί έναν κόμβο-παιδί από το DOM και επιστρέφει τον αφαιρεθέντα κόμβο. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Αυτή η μέθοδος επιτρέπει την αφαίρεση των listeners γεγονότων από τον στόχο του γεγονότος. Εάν ένας listener αφαιρεθεί ενώ επεξεργάζεται ένα γεγονός, δεν θα ενεργοποιηθεί από τις τρέχουσες ενέργειες. Οι listeners γεγονότων δεν μπορούν ποτέ να κληθούν μετά την αφαίρεσή τους. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Αντικαθιστά τον υποκόμβο child oldChild με το newChild στη λίστα των παιδιών και επιστρέφει τον κόμβο oldChild. Εάν το newChild είναι ένα αντικείμενο [`DocumentFragment`](../documentfragment/), ο oldChild αντικαθίσταται από όλα τα παιδιά του [`DocumentFragment`](../documentfragment/), τα οποία εισάγονται με την ίδια σειρά. Εάν το newChild βρίσκεται ήδη στο δέντρο, αφαιρείται πρώτα. |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | Προσθέτει ένα νέο χαρακτηριστικό. Εάν υπάρχει ήδη χαρακτηριστικό με αυτό το όνομα στο στοιχείο, η τιμή του αλλάζει ώστε να είναι η τιμή της παραμέτρου value. |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | Προσθέτει έναν νέο κόμβο χαρακτηριστικού. Εάν υπάρχει ήδη χαρακτηριστικό με αυτό το όνομα (nodeName) στο στοιχείο, αντικαθίσταται από το νέο. |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | Προσθέτει ένα νέο χαρακτηριστικό. Εάν υπάρχει ήδη χαρακτηριστικό με αυτό το τοπικό όνομα και το URI πακέτου στο στοιχείο, αντικαθίσταται από το νέο. |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | Προσθέτει ένα νέο χαρακτηριστικό. Εάν υπάρχει ήδη χαρακτηριστικό με το ίδιο τοπικό όνομα και URI πακέτου στο στοιχείο, το πρόθεμά του αλλάζει ώστε να είναι το πρόθεμα του qualifiedName, και η τιμή του αλλάζει ώστε να είναι η τιμή της παραμέτρου value. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/#toggleattribute)(String) | Εάν δεν δοθεί το force, "toggles" το qualifiedName, αφαιρώντας το εάν υπάρχει και προσθέτοντάς το εάν δεν υπάρχει. Εάν το force είναι true, προσθέτει το qualifiedName. Εάν το force είναι false, αφαιρεί το qualifiedName. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/#toggleattribute_1)(String, bool) | Εάν δεν δοθεί το force, "toggles" το qualifiedName, αφαιρώντας το εάν υπάρχει και προσθέτοντάς το εάν δεν υπάρχει. Εάν το force είναι true, προσθέτει το qualifiedName. Εάν το force είναι false, αφαιρεί το qualifiedName. |
| [toString](../../com.aspose.html.dom/node/toString/)() | Επιστρέφει ένα String που αντιπροσωπεύει αυτήν την παρουσία. |

### Δείτε επίσης

* class [Node](../node/)
* interface [IChildNode](../ichildnode/)
* interface [IParentNode](../iparentnode/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
