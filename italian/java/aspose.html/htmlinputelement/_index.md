---
title: "Classe HTMLInputElement"
second_title: "Riferimento API Aspose.HTML per Java"
description: "classe com.aspose.html.HTMLInputElement. Controllo di modulo. A seconda dell'ambiente in cui la pagina viene visualizzata, la proprietà value può essere di sola lettura per il tipo di input di caricamento file. Per il tipo di input password, il valore effettivo restituito può essere mascherato per prevenire usi non autorizzati. Vedi la definizione dell'elemento INPUT in HTML 4.01. Vedi anche la specifica Document Object Model DOM Level 2 HTML."
type: docs

url: /it/java/com.aspose.html/htmlinputelement/
---
## HTMLInputElement class

Controllo del modulo. A seconda dell'ambiente in cui la pagina viene visualizzata, la proprietà value può essere di sola lettura per il tipo di input di caricamento file. Per il tipo di input \"password\", il valore effettivo restituito può essere mascherato per impedire usi non autorizzati. Vedi la definizione dell'elemento INPUT in [[HTML 4.01](http://www.w3.org/TR/1999/REC-html401-19991224)]. Vedi anche la [Document object Model (DOM) Level 2 HTML Specification](http://www.w3.org/TR/2003/REC-DOM-Level-2-HTML-20030109).

```java
public class HTMLInputElement : HTMLElement
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
[getAccept]
[setAccept] A comma-separated list of content types that a server processing this form will handle correctly. See the accept attribute definition in HTML 4.01. |
[getAccessKey]
[setAccessKey] A single character access key to give access to the form control. See the accesskey attribute definition in HTML 4.01. |
[getAlign]
[setAlign] Aligns this object (vertically or horizontally) with respect to its surrounding text. See the align attribute definition in HTML 4.01. This attribute is deprecated in HTML 4.01. |
[getAlt]
[setAlt] Alternate text for user agents not rendering the normal content of this element. See the alt attribute definition in HTML 4.01. |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) Una NamedNodeMap contenente gli attributi di questo nodo (se è un Element) o null altrimenti. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) La proprietà di sola lettura baseURI dell'interfaccia Node restituisce l'URL base assoluto del documento che contiene il nodo. |
[getChecked]
[setChecked] When the `type` attribute of the element has the value "radio" or "checkbox", this represents the current state of the form control, in an interactive user agent. Changes to this attribute change the state of the form control, but do not change the value of the HTML checked attribute of the INPUT element.During the handling of a click event on an input element with a type attribute that has the value "radio" or "checkbox", some implementations may change the value of this property before the event is being dispatched in the document. If the default action of the event is canceled, the value of the property may be changed back to its original value. This means that the value of this property during the handling of click events is implementation dependent. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) Restituisce il numero attuale di nodi elemento che sono figli di questo elemento. 0 se questo elemento non ha nodi figli di tipo nodeType 1. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) La proprietà di sola lettura childNodes dell'interfaccia Node restituisce una [`NodeList`](../../com.aspose.html.collections/nodelist/) attiva dei nodi figlio dell'elemento dato, dove il primo nodo figlio ha indice 0. I nodi figlio includono elementi, testo e commenti. |
| [getChildren](../../com.aspose.html.dom/element/children/) Restituisce gli elementi figlio dell'elemento corrente. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) Restituisce una DOMTokenList attiva che contiene i token ottenuti dall'analisi dell'attributo "class". |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
[getDefaultChecked]
[setDefaultChecked] When `type` has the value "radio" or "checkbox", this represents the HTML checked attribute of the element. The value of this attribute does not change if the state of the corresponding form control, in an interactive user agent, changes. See the checked attribute definition in HTML 4.01. |
[getDefaultValue]
[setDefaultValue] When the `type` attribute of the element has the value "text", "file" or "password", this represents the HTML value attribute of the element. The value of this attribute does not change if the contents of the corresponding form control, in an interactive user agent, changes. See the value attribute definition in HTML 4.01. |
[getDir]
[setDir] Specifies the base direction of directionally neutral text and the directionality of tables. See the dir attribute definition in HTML 4.01. |
[getDisabled]
[setDisabled] The control is unavailable in this context. See the disabled attribute definition in HTML 4.01. |
| [getFiles](../../com.aspose.html/htmlinputelement/files/) L'attributo IDL files consente agli script di accedere ai file selezionati dell'elemento. In lettura, se l'attributo IDL è applicabile, deve restituire un oggetto FileList che rappresenta i file attualmente selezionati. Lo stesso oggetto deve essere restituito finché l'elenco dei file selezionati non cambia. Se l'attributo IDL non è applicabile, deve invece restituire null. [FILEAPI] |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) La proprietà di sola lettura firstChild dell'interfaccia [`Node`](../../com.aspose.html.dom/node/) restituisce il primo figlio del nodo nell'albero, o null se il nodo non ha figli. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) Restituisce il primo nodo elemento figlio di questo elemento. null se questo elemento non ha elementi figli. |
[getForm]
[setForm] Returns the `FORM` element containing this control. Returns `null` if this control is not within the context of a form. |
[getId]
[setId] The element's identifier. See the id attribute definition in HTML 4.01. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
[getLang]
[setLang] Language code defined in RFC 1766. See the lang attribute definition in HTML 4.01. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) La proprietà di sola lettura lastChild dell'interfaccia [`Node`](../../com.aspose.html.dom/node/) restituisce l'ultimo figlio del nodo. Se il suo genitore è un elemento, il figlio è generalmente un nodo elemento, un nodo di testo o un nodo commento. Restituisce null se non ci sono elementi figli |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) Restituisce l'ultimo nodo elemento figlio di questo elemento. null se questo elemento non ha elementi figli. |
[getList]
[setList] The list attribute is used to identify an element that lists predefined options suggested to the user. If present, its value must be the ID of a datalist element in the same document. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) Restituisce la parte locale del nome qualificato di questo nodo. Per i nodi di qualsiasi tipo diverso da ELEMENT_NODE e ATTRIBUTE_NODE e per i nodi creati con un metodo DOM Level 1, come Document.createElement(), questo è sempre null. |
[getMaxLength]
[setMaxLength] Maximum number of characters for text fields, when `type`has the value "text" or "password". See the maxlength attribute definition in HTML 4.01. |
[getName]
[setName] Form control or object name when submitted with a form. See the name attribute definition in HTML 4.01. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) L'URI del pacchetto di questo nodo, o null se non specificato. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) Restituisce il nodo elemento fratello successivo di questo elemento. null se questo elemento non ha nodi fratelli elemento che lo seguono nell'albero del documento. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) La proprietà di sola lettura nextSibling dell'interfaccia [`Node`](../../com.aspose.html.dom/node/) restituisce il nodo immediatamente successivo a quello specificato nel [`childNodes`](../../com.aspose.html.dom/node/childnodes/) del genitore, oppure restituisce null se il nodo specificato è l'ultimo figlio nell'elemento genitore. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) Il nome di questo nodo, a seconda del suo tipo. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) Un codice che rappresenta il tipo dell'oggetto sottostante. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | La proprietà nodeValue dell'interfaccia [`Node `](../../com.aspose.html.dom/node/) restituisce o imposta il valore del nodo corrente. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) La proprietà di sola lettura ownerDocument dell'interfaccia Node restituisce l'oggetto documento di livello superiore del nodo. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) La proprietà di sola lettura parentElement dell'interfaccia [`Node`](../../com.aspose.html.dom/node/) restituisce il genitore [`Element`](../../com.aspose.html.dom/element/) del nodo DOM, oppure null se il nodo non ha genitore o il suo genitore non è un Element DOM. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) La proprietà di sola lettura parentNode dell'interfaccia Node restituisce il genitore del nodo specificato nell'albero DOM. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) Il prefisso di pacchetto di questo nodo, o null se non è specificato. Quando è definito come null, impostarlo non ha alcun effetto. |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) Restituisce il nodo elemento fratello precedente di questo elemento. null se questo elemento non ha nodi elemento fratelli che lo precedono nell'albero del documento. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) La proprietà di sola lettura previousSibling dell'interfaccia [`Node`](../../com.aspose.html.dom/node/) restituisce il nodo immediatamente precedente a quello specificato nella lista [`childNodes`](../../com.aspose.html.dom/node/firstchild/) del genitore, oppure null se il nodo specificato è il primo in quella lista. |
[getReadOnly]
[setReadOnly] This control is read-only. Relevant only when `type` has the value "text" or "password". See the readonly attribute definition in HTML 4.01. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) Restituisce lo shadowRoot memorizzato su questo elemento o null se è chiuso. |
[getSize]
[setSize] Size information. The precise meaning is specific to each type of field. See the size attribute definition in HTML 4.01. @version DOM Level 2 |
[getSrc]
[setSrc] When the `type` attribute has the value "image", this attribute specifies the location of the image to be used to decorate the graphical submit button. See the src attribute definition in HTML 4.01. |
| [getStyle](../../com.aspose.html/htmlelement/style/) Rappresenta un attributo di stile che consente all'autore di applicare direttamente informazioni di stile a un elemento specifico. |
[getTabIndex]
[setTabIndex] Index that represents the element's position in the tabbing order. See the tabindex attribute definition in HTML 4.01. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) Il nome dell'elemento. |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | Questo attributo restituisce il contenuto testuale di questo nodo e dei suoi discendenti. Quando è definito come null, impostarlo non ha alcun effetto. All'impostazione, eventuali figli che il nodo potrebbe avere vengono rimossi e, se la nuova stringa non è vuota o null, viene sostituito da un unico nodo Text contenente la stringa a cui è impostato questo attributo. |
[getTitle]
[setTitle] The element's advisory title. See the title attribute definition in HTML 4.01. |
[getType]
[setType] The type of control created (all lower case). See the type attribute definition in HTML 4.01. @version DOM Level 2 |
[getUseMap]
[setUseMap] Use client-side image map. See the usemap attribute definition in HTML 4.01. |
[getValue]
[setValue] When the `type` attribute of the element has the value "text", "file" or "password", this represents the current contents of the corresponding form control, in an interactive user agent. Changing this attribute changes the contents of the form control, but does not change the value of the HTML value attribute of the element. When the `type` attribute of the element has the value "button", "hidden", "submit", "reset", "image", "checkbox" or "radio", this represents the HTML value attribute of the element. See the value attribute definition in HTML 4.01. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | Il metodo addEventListener() dell'interfaccia [`EventTarget `](../../com.aspose.html.dom/eventtarget/) imposta una funzione che verrà chiamata ogni volta che l'evento specificato viene consegnato al target. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | Il metodo addEventListener() dell'interfaccia [EventTarget ](T:com.aspose.html.dom.EventTarget) imposta una funzione che verrà chiamata ogni volta che l'evento specificato viene consegnato al target. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | Il metodo addEventListener() dell'interfaccia [EventTarget ](T:com.aspose.html.dom.EventTarget) imposta una funzione che verrà chiamata ogni volta che l'evento specificato viene consegnato al target. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Il metodo appendChild() dell'interfaccia Node aggiunge un nodo alla fine dell'elenco dei figli di un nodo genitore specificato. Se il figlio fornito è un riferimento a un nodo esistente nel documento, appendChild() lo sposta dalla sua posizione attuale a quella nuova (non è necessario rimuovere il nodo dal suo nodo genitore prima di aggiungerlo a un altro nodo). |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | Crea un shadow root e lo collega all'elemento corrente. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | Il metodo cloneNode() dell'interfaccia Node restituisce un duplicato del nodo su cui è stato chiamato questo metodo. Il suo parametro controlla se il sottoalbero contenuto in un nodo viene anche clonato o meno. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | Il metodo cloneNode() dell'interfaccia Node restituisce un duplicato del nodo su cui è stato chiamato questo metodo. Il suo parametro controlla se il sottoalbero contenuto in un nodo viene anche clonato o meno. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Dispatcia un Event sul [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (sincronamente) invocando gli EventListeners interessati nell'ordine appropriato. Le regole normali di elaborazione degli eventi (inclusa la fase di cattura e quella di bubbling opzionale) si applicano anche agli eventi inviati manualmente con [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Esegue attività definite dall'applicazione associate al rilascio, alla liberazione o al reset delle risorse non gestite. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | Recupera il valore di un attributo per nome. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | Restituisce i nomi degli attributi dell'elemento come un Array di Stringhe. Se l'elemento non ha attributi, restituisce un array vuoto. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | Recupera un nodo attributo per nome. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | Recupera un nodo Attr per nome locale e URI del package. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | Recupera il valore di un attributo per nome locale e URI del package. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | Restituisce un oggetto [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) contenente tutti gli elementi all'interno di [`element`](../../com.aspose.html.dom/element/) che possiedono tutte le classi specificate nell'argomento. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | Restituisce un oggetto [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) contenente tutti gli [`elements`](../../com.aspose.html.dom/element/) con un determinato nome di tag, in ordine di documento. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | Restituisce un oggetto [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) contenente tutti gli [`elements`](../../com.aspose.html.dom/element/) con un determinato nome locale e stringa URI del package, in ordine di documento. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Questo metodo è usato per recuperare l'oggetto ECMAScript. |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | Restituisce true quando un attributo con un determinato nome è specificato su questo elemento o ha un valore predefinito, false altrimenti. |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | Restituisce true quando un attributo con un determinato nome locale e URI del package è specificato su questo elemento o ha un valore predefinito, false altrimenti. |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | Restituisce se questo nodo (se è un elemento) ha attributi |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Il metodo hasChildNodes() dell'interfaccia Node restituisce un valore booleano che indica se il dato [`Node`](../../com.aspose.html.dom/node/) ha nodi figli o meno. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Il metodo insertBefore() dell'interfaccia Node inserisce un nodo prima di un nodo di riferimento come figlio di un nodo genitore specificato. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Il metodo isDefaultNamespace() dell'interfaccia Node accetta un URI del package come argomento. Restituisce un valore booleano che è true se il package è quello predefinito sul nodo dato e false altrimenti. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | Il metodo isEqualNode() dell'interfaccia [`Node`](../../com.aspose.html.dom/node/) verifica se due nodi sono uguali. Due nodi sono uguali quando hanno lo stesso tipo, caratteristiche definenti (per gli elementi, ad esempio il loro ID, il numero di figli, ecc.), i loro attributi corrispondono, e così via. L'insieme specifico di dati che devono corrispondere varia a seconda dei tipi di nodo. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Il metodo isSameNode() dell'interfaccia Node è un alias legacy per l'operatore di uguaglianza stretta ===. Cioè, verifica se due nodi sono gli stessi (in altre parole, se fanno riferimento allo stesso oggetto). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Il metodo lookupNamespaceURI() dell'interfaccia Node prende un prefisso come parametro e restituisce l'URI del package associato su quel nodo, se trovato (e null se non lo è). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Il metodo lookupPrefix() dell'interfaccia Node restituisce una String contenente il prefisso per un determinato URI di pacchetto, se presente, e null se non lo è. Quando sono possibili più prefissi, viene restituito il primo prefisso. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Posiziona tutti i nodi [`Text`](../../com.aspose.html.dom/text/) nella profondità completa del sotto-albero sotto questo Nodo, inclusi i nodi attributo, in una forma \"normale\" in cui solo la struttura (ad esempio, [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), e [`entity references`](../../com.aspose.html.dom/entityreference/)) separa i nodi [`Text`](../../com.aspose.html.dom/text/), cioè non ci sono né nodi Text adiacenti né nodi Text vuoti. Questo può essere usato per garantire che la vista DOM di un documento sia la stessa di quella che si otterrebbe salvando e ricaricando il documento, ed è utile quando operazioni (come le ricerche XPointer [XPointer]) che dipendono da una particolare struttura dell'albero del documento devono essere utilizzate. Se il parametro \"normalize-characters\" dell'oggetto [`DOMConfiguration`](../configuration/) collegato al [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) è true, questo metodo normalizzerà anche completamente i caratteri dei nodi Text. |
| [querySelector](../../com.aspose.html.dom/element/queryselector/)(String) | Restituisce il primo Element nel documento che corrisponde al selettore |
| [querySelectorAll](../../com.aspose.html.dom/element/queryselectorall/)(String) | Restituisce un NodeList di tutti gli Element nel documento che corrispondono al selettore |
| [remove](../../com.aspose.html.dom/element/remove/)() | Rimuove questa istanza. |
| [removeAttribute](../../com.aspose.html.dom/element/removeattribute/)(String) | Rimuove un attributo per nome. |
| [removeAttributeNode](../../com.aspose.html.dom/element/removeattributenode/)(Attr) | Rimuove il nodo attributo specificato. |
| [removeAttributeNS](../../com.aspose.html.dom/element/removeattributens/)(String, String) | Rimuove un attributo per nome locale e URI del pacchetto. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Il metodo removeChild() dell'interfaccia Node rimuove un nodo figlio dal DOM e restituisce il nodo rimosso. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Questo metodo consente la rimozione di listener di eventi dal target dell'evento. Se un listener viene rimosso da un target mentre sta elaborando un evento, non verrà attivato dalle azioni correnti. I listener di eventi non possono mai essere invocati dopo essere stati rimossi. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Questo metodo consente la rimozione di listener di eventi dal target dell'evento. Se un listener viene rimosso da un target mentre sta elaborando un evento, non verrà attivato dalle azioni correnti. I listener di eventi non possono mai essere invocati dopo essere stati rimossi. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Questo metodo consente la rimozione di listener di eventi dal target dell'evento. Se un listener viene rimosso da un target mentre sta elaborando un evento, non verrà attivato dalle azioni correnti. I listener di eventi non possono mai essere invocati dopo essere stati rimossi. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Sostituisce il nodo figlio oldChild con newChild nell'elenco dei figli e restituisce il nodo oldChild. Se newChild è un oggetto [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/), oldChild viene sostituito da tutti i figli del [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) che vengono inseriti nello stesso ordine. Se newChild è già nell'albero, viene prima rimosso. |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | Aggiunge un nuovo attributo. Se un attributo con quel nome è già presente nell'elemento, il suo valore viene cambiato in quello del parametro value. |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | Aggiunge un nuovo nodo attributo. Se un attributo con quel nome (nodeName) è già presente nell'elemento, viene sostituito da quello nuovo. |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | Aggiunge un nuovo attributo. Se un attributo con quel nome locale e quell'URI del pacchetto è già presente nell'elemento, viene sostituito da quello nuovo. |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | Aggiunge un nuovo attributo. Se un attributo con lo stesso nome locale e URI del pacchetto è già presente sull'elemento, il suo prefisso viene cambiato nella parte prefisso del qualifiedName e il suo valore viene modificato in quello del parametro value. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | Se force non è fornito, "attiva/disattiva" qualifiedName, rimuovendolo se è presente e aggiungendolo se non lo è. Se force è true, aggiunge qualifiedName. Se force è false, rimuove qualifiedName. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | Se force non è fornito, "attiva/disattiva" qualifiedName, rimuovendolo se è presente e aggiungendolo se non lo è. Se force è true, aggiunge qualifiedName. Se force è false, rimuove qualifiedName. |
| [toString](../../com.aspose.html.dom/node/toString/)() | Restituisce una Stringa che rappresenta questa istanza. |

## Eventi

| Nome | Descrizione |
| --- | --- |
| event [OnAbort](../../com.aspose.html/htmlelement/onabort/) | Ottiene o imposta il gestore dell'evento per l'evento OnAbort. |
| event [OnBlur](../../com.aspose.html/htmlelement/onblur/) | Ottiene o imposta il gestore dell'evento per l'evento OnBlur. |
| event [OnCancel](../../com.aspose.html/htmlelement/oncancel/) | Ottiene o imposta il gestore dell'evento per l'evento OnCancel. |
| event [OnCanplay](../../com.aspose.html/htmlelement/oncanplay/) | Ottiene o imposta il gestore dell'evento per l'evento OnCanplay. |
| event [OnCanPlayThrough](../../com.aspose.html/htmlelement/oncanplaythrough/) | Ottiene o imposta il gestore dell'evento per l'evento OnCanPlayThrough. |
| event [OnChange](../../com.aspose.html/htmlelement/onchange/) | Ottiene o imposta il gestore dell'evento per l'evento OnChange. |
| event [OnClick](../../com.aspose.html/htmlelement/onclick/) | Ottiene o imposta il gestore dell'evento per l'evento OnClick. |
| event [OnCueChange](../../com.aspose.html/htmlelement/oncuechange/) | Ottiene o imposta il gestore dell'evento per l'evento OnCueChange. |
| event [OnDblClick](../../com.aspose.html/htmlelement/ondblclick/) | Ottiene o imposta il gestore dell'evento per l'evento OnDblClick. |
| event [OnDurationChange](../../com.aspose.html/htmlelement/ondurationchange/) | Ottiene o imposta il gestore dell'evento per l'evento OnDurationChange. |
| event [OnEmptied](../../com.aspose.html/htmlelement/onemptied/) | Ottiene o imposta il gestore dell'evento per l'evento OnEmptied. |
| event [OnEnded](../../com.aspose.html/htmlelement/onended/) | Ottiene o imposta il gestore dell'evento per l'evento OnEnded. |
| event [OnError](../../com.aspose.html/htmlelement/onerror/) | Ottiene o imposta il gestore dell'evento per l'evento OnError. |
| event [OnFocus](../../com.aspose.html/htmlelement/onfocus/) | Ottiene o imposta il gestore dell'evento per l'evento OnFocus. |
| event [OnInput](../../com.aspose.html/htmlelement/oninput/) | Ottiene o imposta il gestore dell'evento per l'evento OnInput. |
| event [OnInvalid](../../com.aspose.html/htmlelement/oninvalid/) | Ottiene o imposta il gestore dell'evento per l'evento OnInvalid. |
| event [OnKeyDown](../../com.aspose.html/htmlelement/onkeydown/) | Ottiene o imposta il gestore dell'evento per l'evento OnKeyDown. |
| event [OnKeyPress](../../com.aspose.html/htmlelement/onkeypress/) | Ottiene o imposta il gestore dell'evento per l'evento OnKeyPress. |
| event [OnKeyUp](../../com.aspose.html/htmlelement/onkeyup/) | Ottiene o imposta il gestore dell'evento per l'evento OnKeyUp. |
| event [OnLoad](../../com.aspose.html/htmlelement/onload/) | Ottiene o imposta il gestore dell'evento per l'evento OnLoad. |
| event [OnLoadedData](../../com.aspose.html/htmlelement/onloadeddata/) | Ottiene o imposta il gestore dell'evento per l'evento OnLoadedData. |
| event [OnLoadedMetadata](../../com.aspose.html/htmlelement/onloadedmetadata/) | Ottiene o imposta il gestore dell'evento per l'evento OnLoadedMetadata. |
| event [OnLoadStart](../../com.aspose.html/htmlelement/onloadstart/) | Ottiene o imposta il gestore dell'evento per l'evento OnLoadStart. |
| event [OnMouseDown](../../com.aspose.html/htmlelement/onmousedown/) | Ottiene o imposta il gestore dell'evento per l'evento OnMouseDown. |
| event [OnMouseEnter](../../com.aspose.html/htmlelement/onmouseenter/) | Ottiene o imposta il gestore dell'evento per l'evento OnMouseEnter. |
| event [OnMouseLeave](../../com.aspose.html/htmlelement/onmouseleave/) | Ottiene o imposta il gestore dell'evento per l'evento OnMouseLeave. |
| event [OnMouseMove](../../com.aspose.html/htmlelement/onmousemove/) | Ottiene o imposta il gestore dell'evento per l'evento OnMouseMove. |
| event [OnMouseOut](../../com.aspose.html/htmlelement/onmouseout/) | Ottiene o imposta il gestore di eventi per l'evento OnMouseOut. |
| event [OnMouseOver](../../com.aspose.html/htmlelement/onmouseover/) | Ottiene o imposta il gestore di eventi per l'evento OnMouseOver. |
| event [OnMouseUp](../../com.aspose.html/htmlelement/onmouseup/) | Ottiene o imposta il gestore di eventi per l'evento OnMouseUp. |
| event [OnMouseWheel](../../com.aspose.html/htmlelement/onmousewheel/) | Ottiene o imposta il gestore di eventi per l'evento OnMouseWheel. |
| event [OnPause](../../com.aspose.html/htmlelement/onpause/) | Ottiene o imposta il gestore di eventi per l'evento OnPause. |
| event [OnPlay](../../com.aspose.html/htmlelement/onplay/) | Ottiene o imposta il gestore di eventi per l'evento OnPlay. |
| event [OnPlaying](../../com.aspose.html/htmlelement/onplaying/) | Ottiene o imposta il gestore di eventi per l'evento OnPlaying. |
| event [OnProgress](../../com.aspose.html/htmlelement/onprogress/) | Ottiene o imposta il gestore di eventi per l'evento OnProgress. |
| event [OnRateChange](../../com.aspose.html/htmlelement/onratechange/) | Ottiene o imposta il gestore di eventi per l'evento OnRateChange. |
| event [OnReset](../../com.aspose.html/htmlelement/onreset/) | Ottiene o imposta il gestore di eventi per l'evento OnReset. |
| event [OnResize](../../com.aspose.html/htmlelement/onresize/) | Ottiene o imposta il gestore di eventi per l'evento OnResize. |
| event [OnScroll](../../com.aspose.html/htmlelement/onscroll/) | Ottiene o imposta il gestore di eventi per l'evento OnScroll. |
| event [OnSeeked](../../com.aspose.html/htmlelement/onseeked/) | Ottiene o imposta il gestore di eventi per l'evento OnSeeked. |
| event [OnSeeking](../../com.aspose.html/htmlelement/onseeking/) | Ottiene o imposta il gestore di eventi per l'evento OnSeeking. |
| event [OnSelect](../../com.aspose.html/htmlelement/onselect/) | Ottiene o imposta il gestore di eventi per l'evento OnSelect. |
| event [OnShow](../../com.aspose.html/htmlelement/onshow/) | Ottiene o imposta il gestore di eventi per l'evento OnShow. |
| event [OnStalled](../../com.aspose.html/htmlelement/onstalled/) | Ottiene o imposta il gestore di eventi per l'evento OnStalled. |
| event [OnSubmit](../../com.aspose.html/htmlelement/onsubmit/) | Ottiene o imposta il gestore di eventi per l'evento OnSubmit. |
| event [OnSuspend](../../com.aspose.html/htmlelement/onsuspend/) | Ottiene o imposta il gestore di eventi per l'evento OnSuspend. |
| event [OnTimeUpdate](../../com.aspose.html/htmlelement/ontimeupdate/) | Ottiene o imposta il gestore di eventi per l'evento OnTimeUpdate. |
| event [OnToggle](../../com.aspose.html/htmlelement/ontoggle/) | Ottiene o imposta il gestore di eventi per l'evento OnToggle. |
| event [OnVolumeChange](../../com.aspose.html/htmlelement/onvolumechange/) | Ottiene o imposta il gestore di eventi per l'evento OnVolumeChange. |
| event [OnWaiting](../../com.aspose.html/htmlelement/onwaiting/) | Ottiene o imposta il gestore di eventi per l'evento OnWaiting. |

## Esempi

```java
import System;
import System.IO;
import Aspose.Html;
import com.aspose.html.forms;
...
import (var document = new HTMLDocument(inputHtmlPath))
{
	HTMLFormElement formElement = (HTMLFormElement) document.CreateElement("form");
	// Elemento etichetta - Nome
	// <label for=\"fname\">Nome:</label><br>
	HTMLLabelElement labelFirstName = (HTMLLabelElement)document.CreateElement("label");
	labelFirstName.For = "fname";
	labelFirstName.InnerHTML = "First name:";
	formElement.AppendChild(labelFirstName);
	formElement.AppendChild(document.CreateElement("br"));

	// Elemento di input per Nome
	// <input type=\"text\" id=\"fname\" name=\"fname\"><br>
	HTMLInputElement inputFirstName = (HTMLInputElement)document.CreateElement("input");
	inputFirstName.Type = InputElementType.Text.ToString(); // "text";
	inputFirstName.Id = "fname";
	inputFirstName.Name = "fname";
	formElement.AppendChild(inputFirstName);
	formElement.AppendChild(document.CreateElement("br"));

	// Elemento etichetta - Cognome
	// <label for=\"lname\">Cognome:</label><br>
	HTMLLabelElement labelLastName = (HTMLLabelElement)document.CreateElement("label");
	labelLastName.For = "lname";
	labelLastName.InnerHTML = "Last name:";
	formElement.AppendChild(labelLastName);
	formElement.AppendChild(document.CreateElement("br"));

	// Elemento di input per Cognome
	// <input type="text" id="lname" name="lname"><br><br>
	HTMLInputElement inputLastName = (HTMLInputElement)document.CreateElement("input");
	inputLastName.Type = InputElementType.Text.ToString(); // "text";
	inputLastName.Id = "lname";
	inputLastName.Name = "lname";
	formElement.AppendChild(inputLastName);
	formElement.AppendChild(document.CreateElement("br"));
	formElement.AppendChild(document.CreateElement("br"));

	// Elemento di input - Invia
	HTMLInputElement inputSubmit = (HTMLInputElement)document.CreateElement("input");
	inputSubmit.Type = InputElementType.Submit.ToString(); // "submit";
	inputSubmit.Value = "Submit";
	formElement.AppendChild(inputSubmit);
         
	document.Body.AppendChild(formElement);
         
	var outputFilePath = Path.Combine(outputHtmlPath, "result.html");
	document.Save(outputFilePath);
}
```

*inputHtmlPath - user input html file path.

*outputHtmlPath - user output folder path.

### Vedi anche

* class [HTMLElement](../htmlelement/)
* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
