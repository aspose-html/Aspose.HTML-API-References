---
title: "HTMLDocument Klasse"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.HTMLDocument Klasse. Stellt ein HTML-Dokument dar. Alle HTML-Objekte der obersten Ebene werden zu diesem Objekt hinzugefügt. Diese Klasse repräsentiert die HTML-Seite so, wie wir sie im Browser sehen. Alle Formulare, Tabellen, Skripte … werden über die Schnittstellen dieser Klasse zur HTML-Seite hinzugefügt. HTMLDocument ist die HTML-Implementierung des allgemeinsten Document-Interfaces und beide bilden den Kern bzw. den Ausgangspunkt des DOM – Document Object Model. Diese Konzepte entsprechen vollständig den offiziellen Grundlagen bzw. Standards der Webentwicklung. Für Webentwicklungszwecke kann man HTMLDocument im Allgemeinen als Alias für Document betrachten, auf dem HTMLDocument basiert."
type: docs

url: /de/java/com.aspose.html/htmldocument/
---
## HTMLDocument class

Stellt ein HTML‑Dokument dar. Alle HTML‑Objekte der obersten Ebene werden zu diesem Objekt hinzugefügt. Diese Klasse repräsentiert die HTML‑Seite so, wie wir sie im Browser sehen. Alle Formulare, Tabellen, Skripte, … werden über die Schnittstellen dieser Klasse zur HTML‑Seite hinzugefügt. [HTMLDocument](https://dom.spec.whatwg.org/#ref-for-dom-domimplementation-createhtmldocument) ist die HTML‑Implementierung des allgemeinsten [Document](https://dom.spec.whatwg.org/#document)-Interfaces und beide bilden den Kern bzw. den Ausgangspunkt des [DOM](https://dom.spec.whatwg.org/) – Document Object Model. Diese Konzepte entsprechen vollständig den offiziellen Grundlagen bzw. Standards der Webentwicklung. Für Webentwicklungszwecke kann man HTMLDocument im Allgemeinen als Alias für Document betrachten, auf dem HTMLDocument basiert.

```java
public class HTMLDocument : Document, IDocumentCSS
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [HTMLDocument](htmldocument/#constructor)() | Der HTMLDocument‑Konstruktor erstellt ein neues HTML‑Document‑Objekt, das eine im Browser geladene Webseite ist und als Einstiegspunkt in den Seiteninhalt dient. |
| [HTMLDocument](htmldocument/#constructor_1)(Configuration) | Der HTMLDocument‑Konstruktor erstellt ein neues HTML‑Document‑Objekt, das eine im Browser geladene Webseite ist und als Einstiegspunkt in den Seiteninhalt dient. |
| [HTMLDocument](htmldocument/#constructor_2)(RequestMessage) | Erstellt ein HTML-Dokument aus dem [`RequestMessage`](../../com.aspose.html.net/requestmessage/)‑Objekt. |
| [HTMLDocument](htmldocument/#constructor_10)(String) | Lädt das HTML-Dokument von einer Adresse. |
| [HTMLDocument](htmldocument/#constructor_4)(Url) | Lädt das HTML-Dokument von einer URL. |
| [HTMLDocument](htmldocument/#constructor_3)(RequestMessage, Configuration) | Erstellt ein HTML-Dokument aus dem [RequestMessage](T:com.aspose.html.net.RequestMessage)‑Objekt. |
| [HTMLDocument](htmldocument/#constructor_8)(Stream, String) | Erstellt ein HTML-Dokument aus einem [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)‑Inhalt mit angegebenem base‑uri, das zur Auflösung des Pfads relativer Ressourcen verwendet wird. |
| [HTMLDocument](htmldocument/#constructor_6)(Stream, Url) | Erstellt ein HTML-Dokument aus einem [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)‑Inhalt mit angegebenem base‑uri, das zur Auflösung des Pfads relativer Ressourcen verwendet wird. |
| [HTMLDocument](htmldocument/#constructor_11)(String, Configuration) | Lädt das HTML-Dokument von einer Adresse mit angegebenen Umgebungskonfigurationseinstellungen. |
| [HTMLDocument](htmldocument/#constructor_14)(String, String) | Erstellt ein HTML-Dokument aus einem String‑Inhalt mit angegebenem base‑uri. |
| [HTMLDocument](htmldocument/#constructor_12)(String, Url) | Erstellt ein HTML-Dokument aus einem String‑Inhalt mit angegebenem base‑uri. |
| [HTMLDocument](htmldocument/#constructor_5)(Url, Configuration) | Lädt das HTML-Dokument von einer URL mit angegebenen Umgebungskonfigurationseinstellungen. |
| [HTMLDocument](htmldocument/#constructor_9)(Stream, String, Configuration) | Erstellt ein HTML-Dokument aus einem [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)‑Inhalt mit angegebenem base‑uri und Umgebungskonfigurationseinstellungen. |
| [HTMLDocument](htmldocument/#constructor_7)(Stream, Url, Configuration) | Erstellt ein HTML-Dokument aus einem [Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream)‑Inhalt mit angegebenem base‑uri und Umgebungskonfigurationseinstellungen. |
| [HTMLDocument](htmldocument/#constructor_15)(String, String, Configuration) | Erstellt ein HTML-Dokument aus einem String‑Inhalt mit angegebenem base‑uri und Umgebungskonfigurationseinstellungen. |
| [HTMLDocument](htmldocument/#constructor_13)(String, Url, Configuration) | Erstellt ein HTML-Dokument aus einem String‑Inhalt mit angegebenem base‑uri und Umgebungskonfigurationseinstellungen. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [getAnchors](../../com.aspose.html/htmldocument/anchors/) Eine Sammlung aller Anker‑Elemente (`A`) in einem Dokument, die einen Wert für das Attribut `name` besitzen. Aus Gründen der Abwärtskompatibilität enthält die zurückgegebene Menge von Ankern nur jene, die mit dem Attribut `name` erstellt wurden, nicht jene, die mit dem Attribut `id` erstellt wurden. Beachten Sie, dass im [[XHTML 1.0](http://www.w3.org/TR/2002/REC-xhtml1-20020801)] das Attribut `name` (siehe Abschnitt 4.10) keine Semantik hat und nur für veraltete Benutzeragenten vorhanden ist: Stattdessen wird das Attribut `id` verwendet. Benutzer sollten stattdessen die von [[DOM Level 2 Traversal](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113)] bereitgestellten Iterator‑Mechanismen bevorzugen. |
| [getApplets](../../com.aspose.html/htmldocument/applets/) Eine Sammlung aller `OBJECT`-Elemente, die Applets und `APPLET`-Elemente (veraltet) in einem Dokument enthalten. |
| [getBaseURI](../../com.aspose.html.dom/document/baseuri/) Der absolute Basis‑URI dieses Knotens oder null, wenn die Implementierung keinen absoluten URI ermitteln konnte. |
[getBody]
[setBody] The element that contains the content for the document. In documents with `BODY` contents, returns the `BODY`element. In frameset documents, this returns the outermost `FRAMESET` element. |
| [getCharacterSet](../../com.aspose.html.dom/document/characterset/) Gibt die Kodierung des Dokuments zurück. |
| [getCharset](../../com.aspose.html.dom/document/charset/) Gibt die Kodierung des Dokuments zurück. |
| [getChildElementCount](../../com.aspose.html.dom/document/childelementcount/) Gibt die aktuelle Anzahl von Elementknoten zurück, die Kindknoten dieses Elements sind. 0, wenn dieses Element keine Kindknoten vom Typ nodeType 1 hat. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Die schreibgeschützte childNodes-Eigenschaft der Node-Schnittstelle gibt eine Live-[`NodeList`](../../com.aspose.html.collections/nodelist/) von Kindknoten des angegebenen Elements zurück, wobei dem ersten Kindknoten der Index 0 zugewiesen wird. Kindknoten umfassen Elemente, Text und Kommentare. |
| [getChildren](../../com.aspose.html.dom/document/children/) Gibt die Kind-Elemente zurück. |
| [getContentType](../../com.aspose.html.dom/document/contenttype/) Ruft den Dokumentinhaltstyp ab. |
| [getContext](../../com.aspose.html.dom/document/context/) Ruft den aktuellen Browsing‑Kontext ab. |
| [getDefaultView](../../com.aspose.html.dom/document/defaultview/) Das defaultView‑IDL‑Attribut des Document‑Interfaces muss beim Abrufen das WindowProxy‑Objekt des Browsing‑Kontexts dieses Dokuments zurückgeben, falls das Dokument einen zugehörigen Browsing‑Kontext hat, andernfalls null. |
| [getDoctype](../../com.aspose.html.dom/document/doctype/) Die mit diesem Dokument verbundene Document Type Declaration. |
| [getDocumentElement](../../com.aspose.html.dom/document/documentelement/) Dies ist ein Komfortattribut, das direkten Zugriff auf den Kindknoten ermöglicht, der das Dokument-Element des Dokuments ist. |
| [getDocumentURI](../../com.aspose.html.dom/document/documenturi/) Der Speicherort des Dokuments oder null, falls undefiniert oder wenn das Dokument mit DOMImplementation.createDocument erstellt wurde. |
| [getDomain](../../com.aspose.html/htmldocument/domain/) Der Domänenname des Servers, der das Dokument bereitgestellt hat, oder `null`, wenn der Server nicht durch einen Domänennamen identifiziert werden kann. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) Die schreibgeschützte firstChild-Eigenschaft der [`Node`](../../com.aspose.html.dom/node/) Schnittstelle gibt das erste Kind des Knotens im Baum zurück, oder null, wenn der Knoten keine Kinder hat. |
| [getFirstElementChild](../../com.aspose.html.dom/document/firstelementchild/) Gibt den ersten Kind‑Elementknoten dieses Elements zurück. null, wenn dieses Element keine Kind‑Elemente hat. |
| [getForms](../../com.aspose.html/htmldocument/forms/) Eine Sammlung aller Formulare eines Dokuments. |
| [getImages](../../com.aspose.html/htmldocument/images/) Eine Sammlung aller `IMG`-Elemente in einem Dokument. Das Verhalten ist aus Gründen der Abwärtskompatibilität auf `IMG`-Elemente beschränkt. Wie in [[HTML 4.01](http://www.w3.org/TR/1999/REC-html401-19991224)] vorgeschlagen, können Autoren zum Einbinden von Bildern das `OBJECT`-Element oder das `IMG`-Element verwenden. Daher wird empfohlen, dieses Attribut nicht zu benutzen, um Bilder im Dokument zu finden, sondern `getElementsByTagName` mit HTML 4.01 oder `getElementsByTagNameNS` mit XHTML 1.0. |
| [getImplementation](../../com.aspose.html.dom/document/implementation/) Das DOMImplementation‑Objekt, das dieses Dokument verarbeitet. |
| [getInputEncoding](../../com.aspose.html.dom/document/inputencoding/) Ruft die Kodierung des Dokuments ab. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) Die schreibgeschützte lastChild‑Eigenschaft der [`Node`](../../com.aspose.html.dom/node/)‑Schnittstelle gibt das letzte Kind des Knotens zurück. Wenn dessen übergeordnetes Element ein Element ist, ist das Kind in der Regel ein Elementknoten, ein Textknoten oder ein Kommentar‑Knoten. Sie gibt null zurück, wenn keine Kindelemente vorhanden sind. |
| [getLastElementChild](../../com.aspose.html.dom/document/lastelementchild/) Gibt den letzten Kind‑Elementknoten dieses Elements zurück. null, wenn dieses Element keine Kind‑Elemente hat. |
| [getLinks](../../com.aspose.html/htmldocument/links/) Eine Sammlung aller `AREA`-Elemente und Anker (`A`)-Elemente in einem Dokument, die einen Wert für das `href`-Attribut besitzen. |
| [getLocalName](../../com.aspose.html.dom/node/localname/) Gibt den lokalen Teil des qualifizierten Namens dieses Knotens zurück. Für Knoten jeglichen Typs außer [`ELEMENT_NODE`](../../com.aspose.html.dom/node/element_node/) und [`ATTRIBUTE_NODE`](../../com.aspose.html.dom/node/attribute_node/) sowie für mit einer DOM‑Level‑1‑Methode erstellte Knoten, wie [`Document.createElement()`](../../com.aspose.html.dom/document/createelement/), ist dies immer null. |
| [getLocation](../../com.aspose.html.dom/document/location/) Der Speicherort des Dokuments. |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) Die schreibgeschützte Eigenschaft Element.packageURI gibt die Paket‑URI des Elements zurück, oder null, wenn das Element nicht in einem Paket ist. |
| [getNextElementSibling](../../com.aspose.html.dom/document/nextelementsibling/) Gibt den nächsten Geschwister‑Elementknoten dieses Elements zurück. null, wenn dieses Element keine nachfolgenden Element‑Geschwisterknoten im Dokumentbaum hat. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) Die schreibgeschützte nextSibling‑Eigenschaft der [`Node`](../../com.aspose.html.dom/node/)‑Schnittstelle gibt den Knoten zurück, der dem angegebenen Knoten im `childNodes`‑Array des übergeordneten Elements unmittelbar folgt, oder null, wenn der angegebene Knoten das letzte Kind im übergeordneten Element ist. |
| [getNodeName](../../com.aspose.html.dom/document/nodename/) Der Name dieses Knotens, abhängig von seinem Typ. |
| [getNodeType](../../com.aspose.html.dom/document/nodetype/) Ein Code, der den Typ des zugrunde liegenden Objekts darstellt. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | Die nodeValue‑Eigenschaft der [`Node `](../../com.aspose.html.dom/node/)‑Schnittstelle gibt den Wert des aktuellen Knotens zurück oder setzt ihn. |
| [getOrigin](../../com.aspose.html.dom/document/origin/) Ruft die Herkunft des Dokuments ab. |
| [getOwnerDocument](../../com.aspose.html.dom/document/ownerdocument/) Ruft das Eigentümerdokument ab. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) Die schreibgeschützte parentElement‑Eigenschaft der [`Node`](../../com.aspose.html.dom/node/)‑Schnittstelle gibt das übergeordnete [`Element`](../../com.aspose.html.dom/element/) des DOM‑Knotens zurück, oder null, wenn der Knoten keinen Elternteil hat oder dessen Elternteil kein DOM‑Element ist. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Die schreibgeschützte parentNode‑Eigenschaft der Node‑Schnittstelle gibt den Elternknoten des angegebenen Knotens im DOM‑Baum zurück. |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | Die schreibgeschützte Eigenschaft prefix gibt das Paketpräfix des angegebenen Elements zurück oder null, wenn kein Präfix angegeben ist. |
| [getPreviousElementSibling](../../com.aspose.html.dom/document/previouselementsibling/) Gibt den vorherigen Geschwister-Elementknoten dieses Elements zurück. null, wenn dieses Element keine Element-Geschwisterknoten hat, die im Dokumentbaum vor diesem liegen. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) Die schreibgeschützte previousSibling‑Eigenschaft des [`Node`](../../com.aspose.html.dom/node/)‑Interfaces gibt den Knoten zurück, der dem angegebenen Knoten im [`childNodes`](../../com.aspose.html.dom/node/firstchild/)‑Verzeichnis seines Elternteils unmittelbar vorausgeht, oder null, wenn der angegebene Knoten der erste in dieser Liste ist. |
| [getReadyState](../../com.aspose.html.dom/document/readystate/) Gibt den Ladezustand des Dokuments zurück. "loading" während das Dokument lädt, "interactive" sobald das Parsen abgeschlossen ist, aber Unterressourcen noch geladen werden, und "complete" sobald es vollständig geladen ist. |
| [getReferrer](../../com.aspose.html/htmldocument/referrer/) Gibt die URI [[IETF RFC 2396](http://www.ietf.org/rfc/rfc2396.txt)] der Seite zurück, die auf diese Seite verlinkt hat. Der Wert ist ein leerer String, wenn der Benutzer direkt zur Seite navigierte (nicht über einen Link, sondern zum Beispiel über ein Lesezeichen). |
[getStrictErrorChecking]
[setStrictErrorChecking] An attribute specifying whether error checking is enforced or not. When set to false, the implementation is free to not test every possible error case normally defined on DOM operations, and not raise any DOMException on DOM operations or report errors while using Document.normalizeDocument(). In case of error, the behavior is undefined. This attribute is true by default. |
| [getStyleSheets](../../com.aspose.html.dom/document/stylesheets/) Eine Liste, die alle Stylesheets enthält, die explizit in ein Dokument verlinkt oder eingebettet sind. Für HTML‑Dokumente umfasst dies externe Stylesheets, die über das HTML‑LINK‑Element eingebunden werden, sowie inline STYLE‑Elemente. |
| [textContent](../../com.aspose.html.dom/node/textcontent/) { get; set; } | Die textContent‑Eigenschaft des [`Node`](../../com.aspose.html.dom/node/)‑Interfaces stellt den Textinhalt des Knotens und seiner Nachkommen dar. |
[getTitle]
[setTitle] The title of a document as specified by the `TITLE` element in the head of the document. |
[getXmlStandalone]
[setXmlStandalone] An attribute specifying, as part of the XML declaration, whether this document is standalone. This is false when unspecified. |
[getXmlVersion]
[setXmlVersion] An attribute specifying, as part of the XML declaration, the version number of this document. If there is no declaration and if this document supports the "XML" feature, the value is "1.0". If this document does not support the "XML" feature, the value is always null. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | Die addEventListener()-Methode des [`EventTarget `](../../com.aspose.html.dom/eventtarget/)‑Interfaces richtet eine Funktion ein, die aufgerufen wird, sobald das angegebene Ereignis an das Ziel übermittelt wird. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | Die addEventListener()-Methode des [EventTarget ](T:com.aspose.html.dom.EventTarget)‑Interfaces richtet eine Funktion ein, die aufgerufen wird, sobald das angegebene Ereignis an das Ziel übermittelt wird. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | Die addEventListener()-Methode des [EventTarget ](T:com.aspose.html.dom.EventTarget)‑Interfaces richtet eine Funktion ein, die aufgerufen wird, sobald das angegebene Ereignis an das Ziel übermittelt wird. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Die appendChild()-Methode des Node‑Interfaces fügt einen Knoten am Ende der Kindliste eines angegebenen Elternknotens hinzu. Wenn das angegebene Kind eine Referenz zu einem bereits im Dokument vorhandenen Knoten ist, verschiebt appendChild() ihn von seiner aktuellen Position an die neue Position (es ist nicht erforderlich, den Knoten vor dem Anhängen an einen anderen Knoten aus seinem Elternknoten zu entfernen). |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | Die cloneNode()-Methode des Node‑Interfaces gibt ein Duplikat des Knotens zurück, auf dem diese Methode aufgerufen wurde. Ihr Parameter steuert, ob der im Knoten enthaltene Teilbaum ebenfalls geklont wird oder nicht. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | Die cloneNode()-Methode des Node‑Interfaces gibt ein Duplikat des Knotens zurück, auf dem diese Methode aufgerufen wurde. Ihr Parameter steuert, ob der im Knoten enthaltene Teilbaum ebenfalls geklont wird oder nicht. |
| [createAttribute](../../com.aspose.html.dom/document/createattribute/)(String) | Die Methode Document.createAttribute() erstellt einen neuen Attributknoten und gibt ihn zurück. Das erstellte Objekt ist ein Knoten, der das [`Attr`](../../com.aspose.html.dom/attr/)‑Interface implementiert. Der DOM erzwingt nicht, welche Art von Attributen auf diese Weise zu einem bestimmten Element hinzugefügt werden können. |
| [createAttributeNS](../../com.aspose.html.dom/document/createattributens/)(String, String) | Die Methode Document.createAttribute() erstellt einen neuen Attributknoten und gibt ihn zurück. Das erstellte Objekt ist ein Knoten, der das [Attr](T:com.aspose.html.dom.Attr)‑Interface implementiert. Der DOM erzwingt nicht, welche Art von Attributen auf diese Weise zu einem bestimmten Element hinzugefügt werden können. |
| [createCDATASection](../../com.aspose.html.dom/document/createcdatasection/)(String) | Erstellt einen [`CDATASection`](../../com.aspose.html.dom/cdatasection/)‑Knoten, dessen Wert die angegebene Zeichenkette ist. |
| [createComment](../../com.aspose.html.dom/document/createcomment/)(String) | Erstellt einen [`Comment`](../../com.aspose.html.dom/comment/)‑Knoten mit der angegebenen Zeichenkette. |
| [createDocumentFragment](../../com.aspose.html.dom/document/createdocumentfragment/)() | Erstellt ein neues leeres [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/), in das DOM‑Knoten eingefügt werden können, um einen Off‑Screen‑DOM‑Baum zu bauen. |
| [createDocumentType](../../com.aspose.html.dom/document/createdocumenttype/)(String, String, String, String) | Die Methode gibt ein [`DocumentType`](../../com.aspose.html.dom/documenttype/) Objekt zurück, das entweder bei der Dokumenterstellung mit DOMImplementation.createDocument verwendet werden kann oder über Methoden wie Node.insertBefore() oder Node.replaceChild() in das Dokument eingefügt werden kann. |
| [createElement](../../com.aspose.html.dom/document/createelement/)(String) | In einem HTML-Dokument erstellt die Methode document.createElement() das HTML-Element, das durch tagName angegeben wird, oder ein [`HTMLUnknownElement`](../htmlunknownelement/), wenn tagName nicht erkannt wird. |
| [createElementNS](../../com.aspose.html.dom/document/createelementns/)(String, String) | Erstellt ein Element mit dem angegebenen qualifizierten Namen und der Paket-URI. |
| [createEntityReference](../../com.aspose.html.dom/document/createentityreference/)(String) | Erstellt ein EntityReference-Objekt. Zusätzlich wird, falls die referenzierte Entität bekannt ist, die Kindliste des EntityReference-Knotens mit der der entsprechenden Entity-Entität identisch gemacht. |
| [createEvent](../../com.aspose.html.dom/document/createevent/)(String) | Erstellt ein [`Event`](../../com.aspose.html.dom.events/event/) eines von der Implementierung unterstützten Typs. |
| [createExpression](../../com.aspose.html.dom/document/createexpression/)(String, IXPathNSResolver) | Erstellt einen geparsten XPath-Ausdruck mit aufgelösten Paketen. Dies ist nützlich, wenn ein Ausdruck in einer Anwendung wiederverwendet werden soll, da es ermöglicht, den Ausdrucks-String in eine effizientere interne Form zu kompilieren und alle im Ausdruck vorkommenden Paketpräfixe vorab aufzulösen. |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/)(Node) | Erstelle einen neuen NodeIterator über dem Teilbaum, der an dem angegebenen Knoten verwurzelt ist. |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/)(Node, long) | Erstelle einen neuen NodeIterator über dem Teilbaum, der an dem angegebenen Knoten verwurzelt ist. |
| [createNodeIterator](../../com.aspose.html.dom/document/createnodeiterator/)(Node, long, INodeFilter) | Erstelle einen neuen NodeIterator über dem Teilbaum, der an dem angegebenen Knoten verwurzelt ist. |
| [createNSResolver](../../com.aspose.html.dom/document/creatensresolver/)(Node) | Passt jeden DOM-Knoten an, um Pakete aufzulösen, sodass ein XPath-Ausdruck leicht relativ zum Kontext des Knotens, in dem er im Dokument erschien, ausgewertet werden kann. Dieser Adapter funktioniert wie die DOM Level 3‑Methode `lookupNamespaceURI` bei Knoten, indem er die packageURI aus einem gegebenen Präfix mithilfe der zum Zeitpunkt des Aufrufs von lookupNamespaceURI verfügbaren Informationen in der Knotenhierarchie auflöst und zudem das implizite xml‑Präfix korrekt behandelt. |
| [createProcessingInstruction](../../com.aspose.html.dom/document/createprocessinginstruction/)(String, String) | Erstellt einen ProcessingInstruction‑Knoten mit dem angegebenen Namen und den Daten‑Strings. |
| [createTextNode](../../com.aspose.html.dom/document/createtextnode/)(String) | Erstellt einen Text‑Knoten mit dem angegebenen String. |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/)(Node) | Erstelle einen neuen TreeWalker über dem Teilbaum, der an dem angegebenen Knoten verwurzelt ist. |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/)(Node, long) | Erstelle einen neuen TreeWalker über dem Teilbaum, der an dem angegebenen Knoten verwurzelt ist. |
| [createTreeWalker](../../com.aspose.html.dom/document/createtreewalker/)(Node, long, INodeFilter) | Erstelle einen neuen TreeWalker über dem Teilbaum, der an dem angegebenen Knoten verwurzelt ist. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Sendet ein Ereignis an das angegebene [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (synchron) und ruft die betroffenen EventListeners in der richtigen Reihenfolge auf. Die normalen Ereignisverarbeitungsregeln (einschließlich der Erfassungs- und optionalen Bubbling-Phase) gelten ebenfalls für manuell mit [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) gesendete Ereignisse. |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Führt anwendungsspezifische Aufgaben aus, die mit dem Freigeben, Freisetzen oder Zurücksetzen von nicht verwalteten Ressourcen verbunden sind. |
| [evaluate](../../com.aspose.html.dom/document/evaluate/)(String, Node, IXPathNSResolver, XPathResultType, object) | Wertet einen XPath‑Ausdruck‑String aus und gibt, falls möglich, ein Ergebnis des angegebenen Typs zurück. |
| [getElementById](../../com.aspose.html.dom/document/getelementbyid/)(String) | Die Document‑Methode getElementById() gibt ein [`Element`](../../com.aspose.html.dom/element/) Objekt zurück, das das Element repräsentiert, dessen id‑Eigenschaft dem angegebenen String entspricht. Da Element‑IDs, falls angegeben, eindeutig sein müssen, sind sie eine nützliche Möglichkeit, schnell Zugriff auf ein bestimmtes Element zu erhalten. |
| [getElementsByClassName](../../com.aspose.html.dom/document/getelementsbyclassname/)(String) | Die Methode getElementsByClassName des [`Document`](../../com.aspose.html.dom/document/) Interfaces gibt ein array‑ähnliches Objekt aller Kind‑Elemente zurück, die alle angegebenen Klassennamen besitzen. |
| [getElementsByTagName](../../com.aspose.html.dom/document/getelementsbytagname/)(String) | Die Methode getElementsByTagName des [`Document`](../../com.aspose.html.dom/document/) Interfaces gibt eine [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) von Elementen mit dem angegebenen Tag‑Namen zurück. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/document/getelementsbytagnamens/)(String, String) | Gibt eine Liste von Elementen mit dem angegebenen Tag‑Namen zurück, die zum angegebenen Paket gehören. Das gesamte Dokument wird durchsucht, einschließlich des Wurzelknotens. |
| [getOverrideStyle](../../com.aspose.html/htmldocument/getoverridestyle/)(Element, String) | Diese Methode wird verwendet, um die Override‑Stil‑Deklaration für ein angegebenes Element und ein angegebenes Pseudo‑Element abzurufen. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Diese Methode wird verwendet, um das ECMAScript‑Objekt abzurufen. |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Die Methode hasChildNodes() der Node‑Schnittstelle gibt einen booleschen Wert zurück, der angibt, ob der gegebene [`Node`](../../com.aspose.html.dom/node/) Kindknoten hat oder nicht. |
| [importNode](../../com.aspose.html.dom/document/importnode/)(Node, bool) | Importiert einen Knoten aus einem anderen Dokument in dieses Dokument, ohne den Quellknoten im Originaldokument zu verändern oder zu entfernen; diese Methode erstellt eine neue Kopie des Quellknotens. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Die Methode insertBefore() der Node‑Schnittstelle fügt einen Knoten vor einem Referenzknoten als Kind eines angegebenen Elternknotens ein. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Die Methode isDefaultNamespace() der Node‑Schnittstelle akzeptiert eine Paket‑URI als Argument. Sie gibt einen booleschen Wert zurück, der true ist, wenn das Paket das Standardpaket des angegebenen Knotens ist, und false, wenn nicht. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | Die Methode isEqualNode() der [`Node`](../../com.aspose.html.dom/node/)‑Schnittstelle prüft, ob zwei Knoten gleich sind. Zwei Knoten sind gleich, wenn sie denselben Typ, dieselben definierenden Merkmale (bei Elementen wären das ihre ID, Anzahl der Kinder usw.) und passende Attribute besitzen. Die genauen Datenpunkte, die übereinstimmen müssen, variieren je nach Knotentyp. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Die Methode isSameNode() der Node‑Schnittstelle ist ein Legacy‑Alias für den strikten Gleichheitsoperator ===. Sie prüft, ob zwei Knoten identisch sind (mit anderen Worten, ob sie auf dasselbe Objekt verweisen). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Die lookupNamespaceURI()-Methode des Node-Interfaces nimmt ein Präfix als Parameter und gibt die damit verbundene Paket-URI des angegebenen Knotens zurück, wenn sie gefunden wird (und null, wenn nicht). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Die lookupPrefix()-Methode des Node-Interfaces gibt einen String zurück, der das Präfix für eine gegebene Paket-URI enthält, falls vorhanden, und null, wenn nicht. Wenn mehrere Präfixe möglich sind, wird das erste Präfix zurückgegeben. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(RequestMessage) | Lädt das Dokument basierend auf dem angegebenen Anforderungsobjekt und ersetzt den vorherigen Inhalt. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(String) | Lädt das Dokument an der angegebenen Uniform Resource Locator (URL) in die aktuelle Instanz und ersetzt den vorherigen Inhalt. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(Url) | Lädt das Dokument an der angegebenen Uniform Resource Locator (URL) in die aktuelle Instanz und ersetzt den vorherigen Inhalt. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(Stream, String) | Lädt das Dokument aus dem angegebenen Inhalt und verwendet baseUri, um relative Ressourcen aufzulösen, wobei der vorherige Inhalt ersetzt wird. Das Laden des Dokuments beginnt an der aktuellen Position im Stream. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(Stream, Url) | Lädt das Dokument aus dem angegebenen Inhalt und verwendet baseUri, um relative Ressourcen aufzulösen, wobei der vorherige Inhalt ersetzt wird. Das Laden des Dokuments beginnt an der aktuellen Position im Stream. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(String, String) | Lädt das Dokument aus dem angegebenen Inhalt und verwendet baseUri, um relative Ressourcen aufzulösen, wobei der vorherige Inhalt ersetzt wird. |
| [navigate](../../com.aspose.html.dom/document/navigate/)(String, Url) | Lädt das Dokument aus dem angegebenen Inhalt und verwendet baseUri, um relative Ressourcen aufzulösen, wobei der vorherige Inhalt ersetzt wird. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Setzt alle [`Text`](../../com.aspose.html.dom/text/) Knoten in der vollen Tiefe des Unterbaums unterhalb dieses Knotens, einschließlich Attributknoten, in eine "normale" Form, bei der nur die Struktur (z. B. [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), und [`entity references`](../../com.aspose.html.dom/entityreference/)) die [`Text`](../../com.aspose.html.dom/text/) Knoten trennt, d. h. es gibt weder benachbarte Textknoten noch leere Textknoten. Dies kann verwendet werden, um sicherzustellen, dass die DOM‑Ansicht eines Dokuments dieselbe ist, als wäre sie gespeichert und erneut geladen worden, und ist nützlich, wenn Operationen (wie XPointer‑[XPointer]‑Nachschlagen), die von einer bestimmten Dokumentbaumstruktur abhängen, verwendet werden sollen. Ist der Parameter "normalize-characters" des [`DOMConfiguration`](../configuration/) Objekts, das an das [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) angehängt ist, wahr, normalisiert diese Methode außerdem vollständig die Zeichen der Text‑Knoten. |
| [querySelector](../../com.aspose.html.dom/document/queryselector/)(String) | Gibt das erste Element im Dokument zurück, das dem Selektor entspricht |
| [querySelectorAll](../../com.aspose.html.dom/document/queryselectorall/)(String) | Gibt eine NodeList aller Elemente im Dokument zurück, die dem Selektor entsprechen |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Die removeChild()-Methode des Node-Interfaces entfernt einen Kindknoten aus dem DOM und gibt den entfernten Knoten zurück. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Diese Methode ermöglicht das Entfernen von Event‑Listenern vom Ereignisziel. Wenn ein Listener während der Verarbeitung eines Ereignisses entfernt wird, wird er nicht durch die aktuellen Aktionen ausgelöst. Event‑Listener können nach dem Entfernen niemals mehr aufgerufen werden. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Diese Methode ermöglicht das Entfernen von Event‑Listenern vom Ereignisziel. Wenn ein Listener während der Verarbeitung eines Ereignisses entfernt wird, wird er nicht durch die aktuellen Aktionen ausgelöst. Event‑Listener können nach dem Entfernen niemals mehr aufgerufen werden. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Diese Methode ermöglicht das Entfernen von Event‑Listenern vom Ereignisziel. Wenn ein Listener während der Verarbeitung eines Ereignisses entfernt wird, wird er nicht durch die aktuellen Aktionen ausgelöst. Event‑Listener können nach dem Entfernen niemals mehr aufgerufen werden. |
| [renderTo](../../com.aspose.html/htmldocument/renderto/)(IDevice) | Diese Methode wird verwendet, um den Inhalt des aktuellen Dokuments auf das angegebene Gerät zu drucken. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Ersetzt den Kindknoten oldChild durch newChild in der Kindliste und gibt den oldChild‑Knoten zurück. Wenn newChild ein [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/)‑Objekt ist, wird oldChild durch alle Kinder des [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) ersetzt, die in derselben Reihenfolge eingefügt werden. Befindet sich newChild bereits im Baum, wird es zuerst entfernt. |
| [save](../../com.aspose.html/htmldocument/save/#save)(ResourceHandler) | Speichert den Dokumentinhalt und die Ressourcen mithilfe des [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |
| [save](../../com.aspose.html/htmldocument/save/#save_10)(String) | Speichert das Dokument in einer lokalen Datei, die durch den Pfad angegeben ist. Alle in diesem Dokument verwendeten Ressourcen werden in einen benachbarten Ordner gespeichert, dessen Name wie folgt zusammengesetzt wird: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_5)(Url) | Speichert das Dokument in einer lokalen Datei, die durch die URL angegeben ist. Alle in diesem Dokument verwendeten Ressourcen werden in einen benachbarten Ordner gespeichert, dessen Name wie folgt zusammengesetzt wird: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_1)(ResourceHandler, HTMLSaveFormat) | Speichert den Dokumentinhalt und die Ressourcen mithilfe des [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |
| [save](../../com.aspose.html/htmldocument/save/#save_2)(ResourceHandler, HTMLSaveOptions) | Speichert den Dokumentinhalt und die Ressourcen mithilfe des [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |
| [save](../../com.aspose.html/htmldocument/save/#save_3)(ResourceHandler, MarkdownSaveOptions) | Speichert den Dokumentinhalt und die Ressourcen mithilfe des [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |
| [save](../../com.aspose.html/htmldocument/save/#save_4)(ResourceHandler, MHTMLSaveOptions) | Speichert den Dokumentinhalt und die Ressourcen mithilfe des [`ResourceHandler`](../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |
| [save](../../com.aspose.html/htmldocument/save/#save_11)(String, HTMLSaveFormat) | Speichert das Dokument in einer lokalen Datei, die durch den Pfad angegeben ist. Alle in diesem Dokument verwendeten Ressourcen werden in einen benachbarten Ordner gespeichert, dessen Name wie folgt zusammengesetzt wird: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_12)(String, HTMLSaveOptions) | Speichert das Dokument in einer lokalen Datei, die durch den Pfad angegeben ist. Alle in diesem Dokument verwendeten Ressourcen werden in einen benachbarten Ordner gespeichert, dessen Name wie folgt zusammengesetzt wird: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_13)(String, MarkdownSaveOptions) | Speichert das Dokument in einer lokalen Datei, die durch den Pfad angegeben ist. Alle in diesem Dokument verwendeten Ressourcen werden in einen benachbarten Ordner gespeichert, dessen Name wie folgt zusammengesetzt wird: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_14)(String, MHTMLSaveOptions) | Speichert das Dokument in einer lokalen Datei, die durch den Pfad angegeben ist. Alle in diesem Dokument verwendeten Ressourcen werden in einen benachbarten Ordner gespeichert, dessen Name wie folgt zusammengesetzt wird: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_6)(Url, HTMLSaveFormat) | Speichert das Dokument in einer lokalen Datei, die durch die URL angegeben ist. Alle in diesem Dokument verwendeten Ressourcen werden in einen benachbarten Ordner gespeichert, dessen Name wie folgt zusammengesetzt wird: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_7)(Url, HTMLSaveOptions) | Speichert das Dokument in einer lokalen Datei, die durch die URL angegeben ist. Alle in diesem Dokument verwendeten Ressourcen werden in einen benachbarten Ordner gespeichert, dessen Name wie folgt zusammengesetzt wird: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_8)(Url, MarkdownSaveOptions) | Speichert das Dokument in einer lokalen Datei, die durch die URL angegeben ist. Alle in diesem Dokument verwendeten Ressourcen werden in einen benachbarten Ordner gespeichert, dessen Name wie folgt zusammengesetzt wird: output_file_name + "_files". |
| [save](../../com.aspose.html/htmldocument/save/#save_9)(Url, MHTMLSaveOptions) | Speichert das Dokument in einer lokalen Datei, die durch die URL angegeben ist. Alle in diesem Dokument verwendeten Ressourcen werden in einen benachbarten Ordner gespeichert, dessen Name wie folgt zusammengesetzt wird: output_file_name + "_files". |
| [toString](../../com.aspose.html.dom/node/toString/)() | Gibt einen String zurück, der diese Instanz darstellt. |
| [write](../../com.aspose.html.dom/document/write/)(params String[]) | Schreibt einen Textstring in einen Dokumenten-Stream, der mit open() geöffnet wurde. Beachten Sie, dass die Funktion ein Dokument erzeugt, das nicht unbedingt von einer DTD gesteuert wird und daher im Kontext des Dokuments ein ungültiges Ergebnis erzeugen kann. |
| [writeLn](../../com.aspose.html.dom/document/writeln/)(params String[]) | Schreibt einen Textstring, gefolgt von einem Zeilenumbruchzeichen, in einen Dokumenten-Stream, der mit open() geöffnet wurde. Beachten Sie, dass die Funktion ein Dokument erzeugt, das nicht unbedingt von einer DTD gesteuert wird und daher im Kontext des Dokuments ein ungültiges Ergebnis erzeugen kann. |

## Ereignisse

| Name | Beschreibung |
| --- | --- |
| event [OnAbort](../../com.aspose.html.dom/document/onabort/) | Liest oder setzt den Ereignishandler für das OnAbort-Ereignis. |
| event [OnBlur](../../com.aspose.html.dom/document/onblur/) | Liest oder setzt den Ereignishandler für das OnBlur-Ereignis. |
| event [OnCancel](../../com.aspose.html.dom/document/oncancel/) | Liest oder setzt den Ereignishandler für das OnCancel-Ereignis. |
| event [OnCanplay](../../com.aspose.html.dom/document/oncanplay/) | Liest oder setzt den Ereignishandler für das OnCanplay-Ereignis. |
| event [OnCanPlayThrough](../../com.aspose.html.dom/document/oncanplaythrough/) | Liest oder setzt den Ereignishandler für das OnCanPlayThrough-Ereignis. |
| event [OnChange](../../com.aspose.html.dom/document/onchange/) | Liest oder setzt den Ereignishandler für das OnChange-Ereignis. |
| event [OnClick](../../com.aspose.html.dom/document/onclick/) | Liest oder setzt den Ereignishandler für das OnClick-Ereignis. |
| event [OnCueChange](../../com.aspose.html.dom/document/oncuechange/) | Liest oder setzt den Ereignishandler für das OnCueChange-Ereignis. |
| event [OnDblClick](../../com.aspose.html.dom/document/ondblclick/) | Liest oder setzt den Ereignishandler für das OnDblClick-Ereignis. |
| event [OnDurationChange](../../com.aspose.html.dom/document/ondurationchange/) | Liest oder setzt den Ereignishandler für das OnDurationChange-Ereignis. |
| event [OnEmptied](../../com.aspose.html.dom/document/onemptied/) | Liest oder setzt den Ereignishandler für das OnEmptied-Ereignis. |
| event [OnEnded](../../com.aspose.html.dom/document/onended/) | Liest oder setzt den Ereignishandler für das OnEnded-Ereignis. |
| event [OnError](../../com.aspose.html.dom/document/onerror/) | Liest oder setzt den Ereignishandler für das OnError-Ereignis. |
| event [OnFocus](../../com.aspose.html.dom/document/onfocus/) | Liest oder setzt den Ereignishandler für das OnFocus-Ereignis. |
| event [OnInput](../../com.aspose.html.dom/document/oninput/) | Liest oder setzt den Ereignishandler für das OnInput-Ereignis. |
| event [OnInvalid](../../com.aspose.html.dom/document/oninvalid/) | Liest oder setzt Ereignis-Handler für das OnInvalid-Ereignis. |
| event [OnKeyDown](../../com.aspose.html.dom/document/onkeydown/) | Liest oder setzt Ereignis-Handler für das OnKeyDown-Ereignis. |
| event [OnKeyPress](../../com.aspose.html.dom/document/onkeypress/) | Liest oder setzt Ereignis-Handler für das OnKeyPress-Ereignis. |
| event [OnKeyUp](../../com.aspose.html.dom/document/onkeyup/) | Liest oder setzt Ereignis-Handler für das OnKeyUp-Ereignis. |
| event [OnLoad](../../com.aspose.html.dom/document/onload/) | Liest oder setzt Ereignis-Handler für das OnLoad-Ereignis. |
| event [OnLoadedData](../../com.aspose.html.dom/document/onloadeddata/) | Liest oder setzt Ereignis-Handler für das OnLoadedData-Ereignis. |
| event [OnLoadedMetadata](../../com.aspose.html.dom/document/onloadedmetadata/) | Liest oder setzt Ereignis-Handler für das OnLoadedMetadata-Ereignis. |
| event [OnLoadStart](../../com.aspose.html.dom/document/onloadstart/) | Liest oder setzt Ereignis-Handler für das OnLoadStart-Ereignis. |
| event [OnMouseDown](../../com.aspose.html.dom/document/onmousedown/) | Liest oder setzt Ereignis-Handler für das OnMouseDown-Ereignis. |
| event [OnMouseEnter](../../com.aspose.html.dom/document/onmouseenter/) | Liest oder setzt Ereignis-Handler für das OnMouseEnter-Ereignis. |
| event [OnMouseLeave](../../com.aspose.html.dom/document/onmouseleave/) | Liest oder setzt Ereignis-Handler für das OnMouseLeave-Ereignis. |
| event [OnMouseMove](../../com.aspose.html.dom/document/onmousemove/) | Liest oder setzt Ereignis-Handler für das OnMouseMove-Ereignis. |
| event [OnMouseOut](../../com.aspose.html.dom/document/onmouseout/) | Liest oder setzt Ereignis-Handler für das OnMouseOut-Ereignis. |
| event [OnMouseOver](../../com.aspose.html.dom/document/onmouseover/) | Liest oder setzt Ereignis-Handler für das OnMouseOver-Ereignis. |
| event [OnMouseUp](../../com.aspose.html.dom/document/onmouseup/) | Liest oder setzt Ereignis-Handler für das OnMouseUp-Ereignis. |
| event [OnMouseWheel](../../com.aspose.html.dom/document/onmousewheel/) | Liest oder setzt Ereignis-Handler für das OnMouseWheel-Ereignis. |
| event [OnPause](../../com.aspose.html.dom/document/onpause/) | Liest oder setzt Ereignis-Handler für das OnPause-Ereignis. |
| event [OnPlay](../../com.aspose.html.dom/document/onplay/) | Liest oder setzt Ereignis-Handler für das OnPlay-Ereignis. |
| event [OnPlaying](../../com.aspose.html.dom/document/onplaying/) | Liest oder setzt Ereignis-Handler für das OnPlaying-Ereignis. |
| event [OnProgress](../../com.aspose.html.dom/document/onprogress/) | Liest oder setzt Ereignis-Handler für das OnProgress-Ereignis. |
| event [OnRateChange](../../com.aspose.html.dom/document/onratechange/) | Liest oder setzt Ereignis-Handler für das OnRateChange-Ereignis. |
| event [OnReadyStateChange](../../com.aspose.html.dom/document/onreadystatechange/) | Liest oder setzt Ereignis-Handler für das OnReadyStateChange-Ereignis. |
| event [OnReset](../../com.aspose.html.dom/document/onreset/) | Liest oder setzt Ereignis-Handler für das OnReset-Ereignis. |
| event [OnResize](../../com.aspose.html.dom/document/onresize/) | Liest oder setzt Ereignis-Handler für das OnResize-Ereignis. |
| event [OnScroll](../../com.aspose.html.dom/document/onscroll/) | Liest oder setzt Ereignis-Handler für das OnScroll-Ereignis. |
| event [OnSeeked](../../com.aspose.html.dom/document/onseeked/) | Liest oder setzt den Ereignishandler für das OnSeeked-Ereignis. |
| event [OnSeeking](../../com.aspose.html.dom/document/onseeking/) | Liest oder setzt den Ereignishandler für das OnSeeking-Ereignis. |
| event [OnSelect](../../com.aspose.html.dom/document/onselect/) | Liest oder setzt den Ereignishandler für das OnSelect-Ereignis. |
| event [OnShow](../../com.aspose.html.dom/document/onshow/) | Liest oder setzt den Ereignishandler für das OnShow-Ereignis. |
| event [OnStalled](../../com.aspose.html.dom/document/onstalled/) | Liest oder setzt den Ereignishandler für das OnStalled-Ereignis. |
| event [OnSubmit](../../com.aspose.html.dom/document/onsubmit/) | Liest oder setzt den Ereignishandler für das OnSubmit-Ereignis. |
| event [OnSuspend](../../com.aspose.html.dom/document/onsuspend/) | Liest oder setzt den Ereignishandler für das OnSuspend-Ereignis. |
| event [OnTimeUpdate](../../com.aspose.html.dom/document/ontimeupdate/) | Liest oder setzt den Ereignishandler für das OnTimeUpdate-Ereignis. |
| event [OnToggle](../../com.aspose.html.dom/document/ontoggle/) | Liest oder setzt den Ereignishandler für das OnToggle-Ereignis. |
| event [OnVolumeChange](../../com.aspose.html.dom/document/onvolumechange/) | Liest oder setzt den Ereignishandler für das OnVolumeChange-Ereignis. |
| event [OnWaiting](../../com.aspose.html.dom/document/onwaiting/) | Liest oder setzt den Ereignishandler für das OnWaiting-Ereignis. |

## Hinweise

Weitere Informationen zu HTMLDocument, Document und DOM können in gängigen Webentwicklungsressourcen gefunden werden:

[General Document interface](https://developer.mozilla.org/en-US/docs/Web/API/Document).[Html specific HTMLDocument interface](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDocument).[What is the HTML DOM](https://www.w3schools.com/js/js_htmldom.asp).

Standardreferenz:

[DOM Standard](https://dom.spec.whatwg.org/) - defines a platform-neutral model for events, aborting activities, and node trees.[DOM Standard (DOM) # htmldocument](https://html.spec.whatwg.org/multipage/window-object.html#htmldocument).[GitHub](https://github.com/whatwg/dom) - repository hosts the DOM Standard.

## Beispiele

```java
    // Erstelle eine Instanz eines HTML-Dokuments
	using (var document = new HTMLDocument())
      {
        // Erstelle ein Style-Element und weise allen Elementen mit dem Klassennamen 'gr' die grüne Farbe zu.
        var style = document.CreateElement("style");
        style.TextContent = ".gr { color: green }";

        // Finde das Header-Element des Dokuments und füge das Style-Element dem Header hinzu
        var head = document.GetElementsByTagName("head").First();
        head.AppendChild(style);

        // Erstelle ein Absatz-Element mit dem Klassennamen 'gr'.
        var p = (HTMLParagraphElement)document.CreateElement("p");
        p.ClassName = "gr";

        // Erstelle einen Textknoten
        var text = document.CreateTextNode("Hello World!!");

        // Füge den Textknoten dem Absatz hinzu
        p.AppendChild(text);

        // Füge den Absatz dem Body-Element des Dokuments hinzu
        document.Body.AppendChild(p);

        // Speichere das HTML-Dokument in einer Datei 
        document.Save(Path.Combine(OutputDir, "using-dom.html"));

        // Erstelle eine Instanz des PDF-Ausgabegeräts und rendere das Dokument in dieses Gerät
        using (var device = new PdfDevice(Path.Combine(OutputDir, "using-dom.pdf")))
        {
          // HTML nach PDF rendern
          document.RenderTo(device);
        }
      }       
```

### Siehe auch

* class [Document](../../com.aspose.html.dom/document/)
* interface [IDocumentCSS](../../com.aspose.html.dom.css/idocumentcss/)
* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
