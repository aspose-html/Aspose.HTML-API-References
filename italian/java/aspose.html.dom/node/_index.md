---
title: "Classe Node"
second_title: "Riferimento API Aspose.HTML per Java"
description: "classe com.aspose.html.dom.Node. L'interfaccia Node è il tipo di dato principale per l'intero Document Object Model. Rappresenta un singolo nodo nell'albero del documento. Sebbene tutti gli oggetti che implementano l'interfaccia Node espongano metodi per gestire i figli, non tutti gli oggetti che implementano l'interfaccia Node possono avere figli. Ad esempio, i nodi Text potrebbero non avere figli e l'aggiunta di figli a tali nodi genera un'eccezione DOMException."
type: docs

url: /it/java/com.aspose.html.dom/node/
---
## Node class

L'interfaccia Node è il tipo di dato principale per l'intero Document Object Model. Rappresenta un singolo nodo nell'albero del documento. Sebbene tutti gli oggetti che implementano l'interfaccia Node espongano metodi per gestire i figli, non tutti gli oggetti che implementano l'interfaccia Node possono avere figli. Ad esempio, i nodi [`Text`](../text/) potrebbero non avere figli, e l'aggiunta di figli a tali nodi genera una [`DOMException`](../domexception/) sollevata.

Gli attributi [`nodeName`](./nodename/), [`nodeValue`](./nodevalue/) e gli attributi sono inclusi come meccanismo per accedere alle informazioni del nodo senza effettuare il cast all'interfaccia derivata specifica. Nei casi in cui non esista una mappatura evidente di questi attributi per un determinato [`nodeType`](./nodetype/) (ad esempio, nodeValue per un [`Element`](../element/) o attributi per un [`Comment`](../comment/)), questo restituisce null. Si noti che le interfacce specializzate possono contenere meccanismi aggiuntivi e più comodi per ottenere e impostare le informazioni rilevanti.

```java
public abstract class Node : EventTarget, IXPathNSResolver
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) La proprietà di sola lettura baseURI dell'interfaccia Node restituisce l'URL base assoluto del documento che contiene il nodo. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) La proprietà di sola lettura childNodes dell'interfaccia Node restituisce una [`NodeList`](../../com.aspose.html.collections/nodelist/) attiva dei nodi figlio dell'elemento dato, dove il primo nodo figlio ha indice 0. I nodi figlio includono elementi, testo e commenti. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) La proprietà di sola lettura firstChild dell'interfaccia `Node` restituisce il primo figlio del nodo nell'albero, o null se il nodo non ha figli. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) La proprietà di sola lettura lastChild dell'interfaccia `Node` restituisce l'ultimo figlio del nodo. Se il suo genitore è un elemento, il figlio è generalmente un nodo elemento, un nodo di testo o un nodo commento. Restituisce null se non ci sono elementi figli. |
| [getLocalName](../../com.aspose.html.dom/node/localname/) Restituisce la parte locale del nome qualificato di questo nodo. Per i nodi di qualsiasi tipo diverso da [`ELEMENT_NODE`](./element_node/) e [`ATTRIBUTE_NODE`](./attribute_node/) e per i nodi creati con un metodo DOM Level 1, come [`Document.createElement()`](../document/createelement/), questo è sempre null. |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) La proprietà di sola lettura Element.packageURI restituisce l'URI del pacchetto dell'elemento, o null se l'elemento non è in un pacchetto. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) La proprietà di sola lettura nextSibling dell'interfaccia `Node` restituisce il nodo immediatamente successivo a quello specificato nel [`childNodes`](./childnodes/) del loro genitore, oppure restituisce null se il nodo specificato è l'ultimo figlio nell'elemento genitore. |
| abstract [getNodeName](../../com.aspose.html.dom/node/nodename/) La proprietà di sola lettura nodeName di Node restituisce il nome del nodo corrente come String. |
| abstract [getNodeType](../../com.aspose.html.dom/node/nodetype/) Un codice che rappresenta il tipo dell'oggetto sottostante. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | La proprietà nodeValue dell'interfaccia `Node ` restituisce o imposta il valore del nodo corrente. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) La proprietà di sola lettura ownerDocument dell'interfaccia Node restituisce l'oggetto documento di livello superiore del nodo. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) La proprietà di sola lettura parentElement dell'interfaccia `Node` restituisce il [`Element`](../element/) genitore del nodo DOM, oppure null se il nodo non ha genitore o se il suo genitore non è un Element DOM. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) La proprietà di sola lettura parentNode dell'interfaccia Node restituisce il genitore del nodo specificato nell'albero DOM. |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | La proprietà di sola lettura prefix restituisce il prefisso del pacchetto dell'elemento specificato, o null se non è specificato alcun prefisso. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) La proprietà di sola lettura previousSibling dell'interfaccia `Node` restituisce il nodo immediatamente precedente a quello specificato nella lista dei [`childNodes`](./firstchild/) del suo genitore, oppure null se il nodo specificato è il primo nella lista. |
| [textContent](../../com.aspose.html.dom/node/textcontent/) { get; set; } | La proprietà textContent dell'interfaccia `Node` rappresenta il contenuto testuale del nodo e dei suoi discendenti. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | Il metodo addEventListener() dell'interfaccia [`EventTarget `](../eventtarget/) imposta una funzione che verrà chiamata ogni volta che l'evento specificato viene consegnato al target. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | Il metodo addEventListener() dell'interfaccia [EventTarget ](T:com.aspose.html.dom.EventTarget) imposta una funzione che verrà chiamata ogni volta che l'evento specificato viene consegnato al target. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | Il metodo addEventListener() dell'interfaccia [EventTarget ](T:com.aspose.html.dom.EventTarget) imposta una funzione che verrà chiamata ogni volta che l'evento specificato viene consegnato al target. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Il metodo appendChild() dell'interfaccia Node aggiunge un nodo alla fine dell'elenco dei figli di un nodo genitore specificato. Se il figlio fornito è un riferimento a un nodo esistente nel documento, appendChild() lo sposta dalla sua posizione attuale a quella nuova (non è necessario rimuovere il nodo dal suo nodo genitore prima di aggiungerlo a un altro nodo). |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/#clonenode)() | Il metodo cloneNode() dell'interfaccia Node restituisce un duplicato del nodo su cui è stato chiamato questo metodo. Il suo parametro controlla se il sottoalbero contenuto in un nodo viene anche clonato o meno. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/#clonenode_1)(bool) | Il metodo cloneNode() dell'interfaccia Node restituisce un duplicato del nodo su cui è stato chiamato questo metodo. Il suo parametro controlla se il sottoalbero contenuto in un nodo viene anche clonato o meno. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Dispatcia un Event sul [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (sincronamente) invocando gli EventListeners interessati nell'ordine appropriato. Le regole normali di elaborazione degli eventi (inclusa la fase di cattura e quella di bubbling opzionale) si applicano anche agli eventi inviati manualmente con [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Esegue attività definite dall'applicazione associate al rilascio, alla liberazione o al reset delle risorse non gestite. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Questo metodo è usato per recuperare l'oggetto ECMAScript. |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Il metodo hasChildNodes() dell'interfaccia Node restituisce un valore booleano che indica se il `Node` fornito ha nodi figli o meno. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Il metodo insertBefore() dell'interfaccia Node inserisce un nodo prima di un nodo di riferimento come figlio di un nodo genitore specificato. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Il metodo isDefaultNamespace() dell'interfaccia Node accetta un URI del package come argomento. Restituisce un valore booleano che è true se il package è quello predefinito sul nodo dato e false altrimenti. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | Il metodo isEqualNode() dell'interfaccia `Node` verifica se due nodi sono uguali. Due nodi sono uguali quando hanno lo stesso tipo, caratteristiche distintive (per gli elementi, ad esempio ID, numero di figli, ecc.), i loro attributi corrispondono, e così via. L'insieme specifico di dati che devono corrispondere varia a seconda del tipo dei nodi. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Il metodo isSameNode() dell'interfaccia Node è un alias legacy per l'operatore di uguaglianza stretta ===. Cioè, verifica se due nodi sono gli stessi (in altre parole, se fanno riferimento allo stesso oggetto). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Il metodo lookupNamespaceURI() dell'interfaccia Node prende un prefisso come parametro e restituisce l'URI del package associato su quel nodo, se trovato (e null se non lo è). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Il metodo lookupPrefix() dell'interfaccia Node restituisce una String contenente il prefisso per un determinato URI di pacchetto, se presente, e null se non lo è. Quando sono possibili più prefissi, viene restituito il primo prefisso. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Posiziona tutti i nodi [`Text`](../text/) a tutta profondità del sotto-albero sotto questo Node, inclusi i nodi attributo, in una forma \"normale\" in cui solo la struttura (ad es., [`elements`](../element/), [`comments`](../comment/), [`processing instructions`](../processinginstruction/), [`CDATA sections`](../cdatasection/), e [`entity references`](../entityreference/)) separa i nodi [`Text`](../text/), cioè non ci sono né nodi Text adiacenti né nodi Text vuoti. Questo può essere usato per garantire che la vista DOM di un documento sia la stessa di quella che si otterrebbe salvando e ricaricando il documento, ed è utile quando operazioni (come le ricerche XPointer [XPointer]) che dipendono da una particolare struttura dell'albero del documento devono essere utilizzate. Se il parametro \"normalize-characters\" dell'oggetto [`DOMConfiguration`](../../com.aspose.html/configuration/) collegato al [`Node.ownerDocument`](./ownerdocument/) è true, questo metodo normalizzerà anche completamente i caratteri dei nodi Text. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Il metodo removeChild() dell'interfaccia Node rimuove un nodo figlio dal DOM e restituisce il nodo rimosso. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Questo metodo consente la rimozione di listener di eventi dal target dell'evento. Se un listener viene rimosso da un target mentre sta elaborando un evento, non verrà attivato dalle azioni correnti. I listener di eventi non possono mai essere invocati dopo essere stati rimossi. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Questo metodo consente la rimozione di listener di eventi dal target dell'evento. Se un listener viene rimosso da un target mentre sta elaborando un evento, non verrà attivato dalle azioni correnti. I listener di eventi non possono mai essere invocati dopo essere stati rimossi. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Questo metodo consente la rimozione di listener di eventi dal target dell'evento. Se un listener viene rimosso da un target mentre sta elaborando un evento, non verrà attivato dalle azioni correnti. I listener di eventi non possono mai essere invocati dopo essere stati rimossi. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Sostituisce il nodo figlio oldChild con newChild nell'elenco dei figli e restituisce il nodo oldChild. Se newChild è un oggetto [`DocumentFragment`](../documentfragment/), oldChild viene sostituito da tutti i figli del [`DocumentFragment`](../documentfragment/) che vengono inseriti nello stesso ordine. Se newChild è già nell'albero, viene prima rimosso. |
| [toString](../../com.aspose.html.dom/node/toString/)() | Restituisce una Stringa che rappresenta questa istanza. |

## Campi

| Nome | Descrizione |
| --- | --- |
| const [ATTRIBUTE_NODE](../../com.aspose.html.dom/node/attribute_node/) | Un [`Attribute`](../attr/) di un [`Element`](../element/). |
| const [CDATA_SECTION_NODE](../../com.aspose.html.dom/node/cdata_section_node/) | Una [`CDATASection`](../cdatasection/), come &lt;!CDATA[[ … ]]&gt;. |
| const [COMMENT_NODE](../../com.aspose.html.dom/node/comment_node/) | Un nodo [`Comment`](../comment/), come &lt;!-- … --&gt;. |
| const [DOCUMENT_FRAGMENT_NODE](../../com.aspose.html.dom/node/document_fragment_node/) | Un nodo [`DocumentFragment`](../documentfragment/). |
| const [DOCUMENT_NODE](../../com.aspose.html.dom/node/document_node/) | Un nodo [`Document`](../document/). |
| const [DOCUMENT_TYPE_NODE](../../com.aspose.html.dom/node/document_type_node/) | Un nodo [`DocumentType`](../documenttype/), come &lt;!DOCTYPE html&gt;. |
| const [ELEMENT_NODE](../../com.aspose.html.dom/node/element_node/) | Un nodo [`Element`](../element/) come &lt;p&gt; o &lt;div&gt;. |
| const [ENTITY_NODE](../../com.aspose.html.dom/node/entity_node/) | Un nodo [`Entity`](../entity/). |
| const [ENTITY_REFERENCE_NODE](../../com.aspose.html.dom/node/entity_reference_node/) | Un nodo [`EntityReference`](../entityreference/). |
| const [NOTATION_NODE](../../com.aspose.html.dom/node/notation_node/) | Un nodo [`Notation`](../notation/) |
| const [PROCESSING_INSTRUCTION_NODE](../../com.aspose.html.dom/node/processing_instruction_node/) | Una [`ProcessingInstruction`](../processinginstruction/) di un documento XML, come &lt;?xml-stylesheet … ?&gt;. |
| const [TEXT_NODE](../../com.aspose.html.dom/node/text_node/) | Il reale [`Text`](../text/) all'interno di un [`Element`](../element/) o [`Attr`](../attr/). |

## Osservazioni

Riferimento:

[DOM Standard](https://dom.spec.whatwg.org/) - defines a platform-neutral model for events, aborting activities, and node trees.[DOM Standard (DOM) # interface-node](https://dom.spec.whatwg.org/#interface-node).[GitHub](https://github.com/whatwg/dom) - repository hosts the DOM Standard.

### Vedi anche

* class [EventTarget](../eventtarget/)
* interface [IXPathNSResolver](../../com.aspose.html.dom.xpath/ixpathnsresolver/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
