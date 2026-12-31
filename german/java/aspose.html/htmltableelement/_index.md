---
title: "HTMLTableElement Klasse"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.HTMLTableElement Klasse. Die Erstellungs‑ und Löschmethoden der Tabelle ermöglichen es Autoren, Tabellen zu konstruieren und zu ändern. HTML 4.01 legt fest, dass von den Elementen CAPTION, THEAD und TFOOT jeweils nur eines in einer Tabelle existieren darf. Daher wird, wenn eines existiert und die Methode createTHead oder createTFoot aufgerufen wird, das bereits vorhandene THead‑ bzw. TFoot‑Element zurückgegeben. Siehe die Definition des ELEMENTS TABLE in HTML 4.01."
type: docs

url: /de/java/com.aspose.html/htmltableelement/
---
## HTMLTableElement class

Die create*- und delete*-Methoden der Tabelle ermöglichen es Autoren, Tabellen zu erstellen und zu ändern. [[HTML 4.01](http://www.w3.org/TR/1999/REC-html401-19991224)] legt fest, dass jeweils nur ein `CAPTION`-, `THEAD`- und `TFOOT`-Element in einer Tabelle existieren darf. Daher wird, wenn ein solches Element bereits existiert und die Methode createTHead() oder createTFoot() aufgerufen wird, das bereits vorhandene THead- bzw. TFoot-Element zurückgegeben. Siehe die Definition des TABLE-Elements in HTML 4.01.

Siehe auch die [Document object Model (DOM) Level 2 HTML Specification](http://www.w3.org/TR/2003/REC-DOM-Level-2-HTML-20030109).

```java
public class HTMLTableElement : HTMLElement
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
[getAlign]
[setAlign] Specifies the table's position with respect to the rest of the document. See the align attribute definition in HTML 4.01. This attribute is deprecated in HTML 4.01. |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) Ein NamedNodeMap, das die Attribute dieses Knotens (falls es ein Element ist) enthält, oder sonst null. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Die schreibgeschützte baseURI-Eigenschaft der Node-Schnittstelle gibt die absolute Basis-URL des Dokuments zurück, das den Knoten enthält. |
[getBgColor]
[setBgColor] Cell background color. See the bgcolor attribute definition in HTML 4.01. This attribute is deprecated in HTML 4.01. |
[getBorder]
[setBorder] The width of the border around the table. See the border attribute definition in HTML 4.01. |
| [getCaption](../../com.aspose.html/htmltableelement/caption/) Gibt das `CAPTION` der Tabelle zurück, oder void, wenn keines existiert. @version DOM Level 2 |
[getCellPadding]
[setCellPadding] Specifies the horizontal and vertical space between cell content and cell borders. See the cellpadding attribute definition in HTML 4.01. |
[getCellSpacing]
[setCellSpacing] Specifies the horizontal and vertical separation between cells. See the cellspacing attribute definition in HTML 4.01. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) Gibt die aktuelle Anzahl von Elementknoten zurück, die Kind dieses Elements sind. 0, wenn dieses Element keine Kindknoten vom Typ nodeType 1 hat. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Die schreibgeschützte childNodes-Eigenschaft der Node-Schnittstelle gibt eine Live-[`NodeList`](../../com.aspose.html.collections/nodelist/) von Kindknoten des angegebenen Elements zurück, wobei dem ersten Kindknoten der Index 0 zugewiesen wird. Kindknoten umfassen Elemente, Text und Kommentare. |
| [getChildren](../../com.aspose.html.dom/element/children/) Gibt die Kind-Elemente des aktuellen Elements zurück. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) Gibt eine Live-DOMTokenList zurück, die Token enthält, die beim Parsen des \"class\"-Attributs erhalten wurden. |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
[getDir]
[setDir] Specifies the base direction of directionally neutral text and the directionality of tables. See the dir attribute definition in HTML 4.01. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) Die schreibgeschützte firstChild-Eigenschaft der [`Node`](../../com.aspose.html.dom/node/) Schnittstelle gibt das erste Kind des Knotens im Baum zurück, oder null, wenn der Knoten keine Kinder hat. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) Gibt das erste Kind-Element dieses Elements zurück. Null, wenn dieses Element keine Kind-Elemente hat. |
[getFrame]
[setFrame] Specifies which external table borders to render. See the frame attribute definition in HTML 4.01. |
[getId]
[setId] The element's identifier. See the id attribute definition in HTML 4.01. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
[getLang]
[setLang] Language code defined in RFC 1766. See the lang attribute definition in HTML 4.01. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) Die schreibgeschützte lastChild‑Eigenschaft der [`Node`](../../com.aspose.html.dom/node/)‑Schnittstelle gibt das letzte Kind des Knotens zurück. Wenn dessen übergeordnetes Element ein Element ist, ist das Kind in der Regel ein Elementknoten, ein Textknoten oder ein Kommentar‑Knoten. Sie gibt null zurück, wenn keine Kindelemente vorhanden sind. |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) Gibt den letzten Kindelement‑Knoten dieses Elements zurück. null, wenn dieses Element keine Kindelemente hat. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) Gibt den lokalen Teil des qualifizierten Namens dieses Knotens zurück. Für Knoten jeglichen Typs außer ELEMENT_NODE und ATTRIBUTE_NODE sowie für mit einer DOM‑Level‑1‑Methode erstellte Knoten, wie Document.createElement(), ist dies stets null. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) Der Namespace‑URI dieses Knotens, oder null, wenn er nicht angegeben ist. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) Gibt den nächsten Geschwister‑Elementknoten dieses Elements zurück. null, wenn dieses Element keine nachfolgenden Element‑Geschwisterknoten im Dokumentbaum hat. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) Die schreibgeschützte nextSibling‑Eigenschaft der [`Node`](../../com.aspose.html.dom/node/)‑Schnittstelle gibt den Knoten zurück, der dem angegebenen Knoten im `childNodes`‑Array des übergeordneten Elements unmittelbar folgt, oder null, wenn der angegebene Knoten das letzte Kind im übergeordneten Element ist. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) Der Name dieses Knotens, abhängig von dessen Typ. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) Ein Code, der den Typ des zugrunde liegenden Objekts darstellt. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | Die nodeValue‑Eigenschaft der [`Node `](../../com.aspose.html.dom/node/)‑Schnittstelle gibt den Wert des aktuellen Knotens zurück oder setzt ihn. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) Die schreibgeschützte ownerDocument‑Eigenschaft der Node‑Schnittstelle gibt das oberste Dokumentobjekt des Knotens zurück. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) Die schreibgeschützte parentElement‑Eigenschaft der [`Node`](../../com.aspose.html.dom/node/)‑Schnittstelle gibt das übergeordnete [`Element`](../../com.aspose.html.dom/element/) des DOM‑Knotens zurück, oder null, wenn der Knoten keinen Elternteil hat oder dessen Elternteil kein DOM‑Element ist. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Die schreibgeschützte parentNode‑Eigenschaft der Node‑Schnittstelle gibt den Elternknoten des angegebenen Knotens im DOM‑Baum zurück. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) Der Namespace‑Präfix dieses Knotens, oder null, wenn er nicht angegeben ist. Wenn er auf null gesetzt ist, hat das Setzen keine Wirkung |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) Gibt den vorherigen Geschwister‑Elementknoten dieses Elements zurück. null, wenn dieses Element keine Element‑Geschwisterknoten hat, die im Dokumentbaum vor diesem liegen. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) Die schreibgeschützte previousSibling‑Eigenschaft des [`Node`](../../com.aspose.html.dom/node/)‑Interfaces gibt den Knoten zurück, der dem angegebenen Knoten im [`childNodes`](../../com.aspose.html.dom/node/firstchild/)‑Verzeichnis seines Elternteils unmittelbar vorausgeht, oder null, wenn der angegebene Knoten der erste in dieser Liste ist. |
| [getRows](../../com.aspose.html/htmltableelement/rows/) Gibt das `TFOOT` der Tabelle zurück, oder `null`, wenn keines existiert. |
[getRules]
[setRules] Specifies which internal table borders to render. See the rules attribute definition in HTML 4.01. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) Gibt das auf diesem Element gespeicherte shadowRoot zurück oder null, wenn es geschlossen ist. |
| [getStyle](../../com.aspose.html/htmlelement/style/) Stellt ein Style‑Attribut dar, das es dem Autor ermöglicht, Stilinformationen direkt auf ein bestimmtes Element anzuwenden. |
[getSummary]
[setSummary] Description about the purpose or structure of a table. See the summary attribute definition in HTML 4.01. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) Der Name des Elements. |
| [getTBodies](../../com.aspose.html/htmltableelement/tbodies/) Gibt eine Sammlung der Tabellenkörper zurück (einschließlich impliziter Körper). |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | Dieses Attribut gibt den Textinhalt dieses Knotens und seiner Nachkommen zurück. Wenn es auf null definiert ist, hat das Setzen keine Wirkung. Beim Setzen werden alle möglichen Kindknoten dieses Knotens entfernt und, falls die neue Zeichenkette nicht leer oder null ist, durch einen einzelnen Textknoten ersetzt, der die Zeichenkette enthält, auf die das Attribut gesetzt wurde. |
| [getTFoot](../../com.aspose.html/htmltableelement/tfoot/) Gibt das `THEAD` der Tabelle zurück, oder `null`, wenn keines existiert. |
| [getTHead](../../com.aspose.html/htmltableelement/thead/) Gibt das `CAPTION` der Tabelle zurück, oder void, wenn keines existiert. |
[getTitle]
[setTitle] The element's advisory title. See the title attribute definition in HTML 4.01. |
[getWidth]
[setWidth] Specifies the desired table width. See the width attribute definition in HTML 4.01. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | Die addEventListener()-Methode des [`EventTarget `](../../com.aspose.html.dom/eventtarget/)‑Interfaces richtet eine Funktion ein, die aufgerufen wird, sobald das angegebene Ereignis an das Ziel übermittelt wird. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | Die addEventListener()-Methode des [EventTarget ](T:com.aspose.html.dom.EventTarget)‑Interfaces richtet eine Funktion ein, die aufgerufen wird, sobald das angegebene Ereignis an das Ziel übermittelt wird. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | Die addEventListener()-Methode des [EventTarget ](T:com.aspose.html.dom.EventTarget)‑Interfaces richtet eine Funktion ein, die aufgerufen wird, sobald das angegebene Ereignis an das Ziel übermittelt wird. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Die appendChild()-Methode des Node‑Interfaces fügt einen Knoten am Ende der Kindliste eines angegebenen Elternknotens hinzu. Wenn das angegebene Kind eine Referenz zu einem bereits im Dokument vorhandenen Knoten ist, verschiebt appendChild() ihn von seiner aktuellen Position an die neue Position (es ist nicht erforderlich, den Knoten vor dem Anhängen an einen anderen Knoten aus seinem Elternknoten zu entfernen). |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | Erstellt ein shadow root und fügt es dem aktuellen Element hinzu. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | Die cloneNode()-Methode des Node‑Interfaces gibt ein Duplikat des Knotens zurück, auf dem diese Methode aufgerufen wurde. Ihr Parameter steuert, ob der im Knoten enthaltene Teilbaum ebenfalls geklont wird oder nicht. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | Die cloneNode()-Methode des Node‑Interfaces gibt ein Duplikat des Knotens zurück, auf dem diese Methode aufgerufen wurde. Ihr Parameter steuert, ob der im Knoten enthaltene Teilbaum ebenfalls geklont wird oder nicht. |
| [createCaption](../../com.aspose.html/htmltableelement/createcaption/)() | Erstellt ein neues Tabellen‑Caption‑Objekt oder gibt ein vorhandenes zurück. |
| [createTFoot](../../com.aspose.html/htmltableelement/createtfoot/)() | Erstellt eine Tabellen‑Fußzeilen‑Zeile oder gibt eine vorhandene zurück. |
| [createTHead](../../com.aspose.html/htmltableelement/createthead/)() | Erstellt eine Tabellen‑Kopfzeilen‑Zeile oder gibt eine vorhandene zurück. |
| [deleteCaption](../../com.aspose.html/htmltableelement/deletecaption/)() | Löscht die Tabellen‑Caption, falls sie existiert. |
| [deleteRow](../../com.aspose.html/htmltableelement/deleterow/)(int) | Löscht eine Tabellenzeile. |
| [deleteTFoot](../../com.aspose.html/htmltableelement/deletetfoot/)() | Löscht die Fußzeile aus der Tabelle, falls sie existiert. |
| [deleteTHead](../../com.aspose.html/htmltableelement/deletethead/)() | Löscht die Kopfzeile aus der Tabelle, falls sie existiert. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Sendet ein Ereignis an das angegebene [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (synchron) und ruft die betroffenen EventListeners in der richtigen Reihenfolge auf. Die normalen Ereignisverarbeitungsregeln (einschließlich der Erfassungs- und optionalen Bubbling-Phase) gelten ebenfalls für manuell mit [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) gesendete Ereignisse. |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Führt anwendungsspezifische Aufgaben aus, die mit dem Freigeben, Freisetzen oder Zurücksetzen von nicht verwalteten Ressourcen verbunden sind. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | Ruft einen Attributwert anhand des Namens ab. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | Gibt die Attributnamen des Elements als Array von Zeichenketten zurück. Hat das Element keine Attribute, wird ein leeres Array zurückgegeben. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | Ruft einen Attributknoten anhand des Namens ab. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | Ruft einen Attr-Knoten anhand des lokalen Namens und der Paket-URI ab. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | Ruft einen Attributwert anhand des lokalen Namens und der Paket-URI ab. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | Gibt ein [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/)‑Objekt zurück, das alle Elemente innerhalb von [`element`](../../com.aspose.html.dom/element/) enthält, die alle im Argument angegebenen Klassen besitzen. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | Gibt ein [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/)‑Objekt zurück, das alle [`elements`](../../com.aspose.html.dom/element/) mit einem angegebenen Tag‑Namen in Dokumentreihenfolge enthält. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | Gibt ein [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/)‑Objekt zurück, das alle [`elements`](../../com.aspose.html.dom/element/) mit einem angegebenen lokalen Namen und einer Paket‑URI‑Zeichenkette in Dokumentreihenfolge enthält. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Diese Methode wird verwendet, um das ECMAScript‑Objekt abzurufen. |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | Gibt true zurück, wenn ein Attribut mit dem angegebenen Namen an diesem Element definiert ist oder einen Standardwert hat, andernfalls false. |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | Gibt true zurück, wenn ein Attribut mit dem angegebenen lokalen Namen und der Paket‑URI an diesem Element definiert ist oder einen Standardwert hat, andernfalls false. |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | Gibt zurück, ob dieser Knoten (falls er ein Element ist) irgendwelche Attribute hat |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Die Methode hasChildNodes() der Node‑Schnittstelle gibt einen booleschen Wert zurück, der angibt, ob der gegebene [`Node`](../../com.aspose.html.dom/node/) Kindknoten hat oder nicht. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Die Methode insertBefore() der Node‑Schnittstelle fügt einen Knoten vor einem Referenzknoten als Kind eines angegebenen Elternknotens ein. |
| [insertRow](../../com.aspose.html/htmltableelement/insertrow/)(int) | Fügt eine neue leere Zeile in die Tabelle ein. Die neue Zeile wird unmittelbar vor und im selben Abschnitt wie die aktuelle `index`‑te Zeile in der Tabelle eingefügt. Ist `index` -1 oder gleich der Anzahl der Zeilen, wird die neue Zeile angehängt. Zusätzlich wird, wenn die Tabelle leer ist, die Zeile in ein `TBODY` eingefügt, das erstellt und in die Tabelle eingefügt wird. Eine Tabellenzeile darf laut [[HTML 4.01](http://www.w3.org/TR/1999/REC-html401-19991224)] nicht leer sein. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Die Methode isDefaultNamespace() der Node‑Schnittstelle akzeptiert eine Paket‑URI als Argument. Sie gibt einen booleschen Wert zurück, der true ist, wenn das Paket das Standardpaket des angegebenen Knotens ist, und false, wenn nicht. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | Die Methode isEqualNode() der [`Node`](../../com.aspose.html.dom/node/)‑Schnittstelle prüft, ob zwei Knoten gleich sind. Zwei Knoten sind gleich, wenn sie denselben Typ, dieselben definierenden Merkmale (bei Elementen wären das ihre ID, Anzahl der Kinder usw.) und passende Attribute besitzen. Die genauen Datenpunkte, die übereinstimmen müssen, variieren je nach Knotentyp. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Die Methode isSameNode() der Node‑Schnittstelle ist ein Legacy‑Alias für den strikten Gleichheitsoperator ===. Sie prüft, ob zwei Knoten identisch sind (mit anderen Worten, ob sie auf dasselbe Objekt verweisen). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Die lookupNamespaceURI()-Methode des Node-Interfaces nimmt ein Präfix als Parameter und gibt die damit verbundene Paket-URI des angegebenen Knotens zurück, wenn sie gefunden wird (und null, wenn nicht). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Die lookupPrefix()-Methode des Node-Interfaces gibt einen String zurück, der das Präfix für eine gegebene Paket-URI enthält, falls vorhanden, und null, wenn nicht. Wenn mehrere Präfixe möglich sind, wird das erste Präfix zurückgegeben. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Setzt alle [`Text`](../../com.aspose.html.dom/text/) Knoten in der vollen Tiefe des Unterbaums unterhalb dieses Knotens, einschließlich Attributknoten, in eine "normale" Form, bei der nur die Struktur (z. B. [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), und [`entity references`](../../com.aspose.html.dom/entityreference/)) die [`Text`](../../com.aspose.html.dom/text/) Knoten trennt, d. h. es gibt weder benachbarte Textknoten noch leere Textknoten. Dies kann verwendet werden, um sicherzustellen, dass die DOM‑Ansicht eines Dokuments dieselbe ist, als wäre sie gespeichert und erneut geladen worden, und ist nützlich, wenn Operationen (wie XPointer‑[XPointer]‑Nachschlagen), die von einer bestimmten Dokumentbaumstruktur abhängen, verwendet werden sollen. Ist der Parameter "normalize-characters" des [`DOMConfiguration`](../configuration/) Objekts, das an das [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) angehängt ist, wahr, normalisiert diese Methode außerdem vollständig die Zeichen der Text‑Knoten. |
| [querySelector](../../com.aspose.html.dom/element/queryselector/)(String) | Gibt das erste Element im Dokument zurück, das dem Selektor entspricht |
| [querySelectorAll](../../com.aspose.html.dom/element/queryselectorall/)(String) | Gibt eine NodeList aller Elemente im Dokument zurück, die dem Selektor entsprechen |
| [remove](../../com.aspose.html.dom/element/remove/)() | Entfernt diese Instanz. |
| [removeAttribute](../../com.aspose.html.dom/element/removeattribute/)(String) | Entfernt ein Attribut nach Namen. |
| [removeAttributeNode](../../com.aspose.html.dom/element/removeattributenode/)(Attr) | Entfernt den angegebenen Attributknoten. |
| [removeAttributeNS](../../com.aspose.html.dom/element/removeattributens/)(String, String) | Entfernt ein Attribut nach lokalem Namen und Paket‑URI. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Die removeChild()-Methode des Node-Interfaces entfernt einen Kindknoten aus dem DOM und gibt den entfernten Knoten zurück. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Diese Methode ermöglicht das Entfernen von Event‑Listenern vom Ereignisziel. Wenn ein Listener während der Verarbeitung eines Ereignisses entfernt wird, wird er nicht durch die aktuellen Aktionen ausgelöst. Event‑Listener können nach dem Entfernen niemals mehr aufgerufen werden. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Diese Methode ermöglicht das Entfernen von Event‑Listenern vom Ereignisziel. Wenn ein Listener während der Verarbeitung eines Ereignisses entfernt wird, wird er nicht durch die aktuellen Aktionen ausgelöst. Event‑Listener können nach dem Entfernen niemals mehr aufgerufen werden. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Diese Methode ermöglicht das Entfernen von Event‑Listenern vom Ereignisziel. Wenn ein Listener während der Verarbeitung eines Ereignisses entfernt wird, wird er nicht durch die aktuellen Aktionen ausgelöst. Event‑Listener können nach dem Entfernen niemals mehr aufgerufen werden. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Ersetzt den Kindknoten oldChild durch newChild in der Kindliste und gibt den oldChild‑Knoten zurück. Wenn newChild ein [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/)‑Objekt ist, wird oldChild durch alle Kinder des [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/) ersetzt, die in derselben Reihenfolge eingefügt werden. Befindet sich newChild bereits im Baum, wird es zuerst entfernt. |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | Fügt ein neues Attribut hinzu. Wenn bereits ein Attribut mit diesem Namen im Element vorhanden ist, wird sein Wert auf den des value‑Parameters geändert. |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | Fügt einen neuen Attributknoten hinzu. Wenn bereits ein Attribut mit diesem Namen (nodeName) im Element vorhanden ist, wird es durch das neue ersetzt. |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | Fügt ein neues Attribut hinzu. Wenn bereits ein Attribut mit diesem lokalen Namen und dieser Paket‑URI im Element vorhanden ist, wird es durch das neue ersetzt. |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | Fügt ein neues Attribut hinzu. Wenn bereits ein Attribut mit demselben lokalen Namen und derselben Paket-URI auf dem Element vorhanden ist, wird dessen Präfix auf den Präfixteil des qualifiedName geändert und sein Wert auf den value-Parameter geändert. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | Wenn force nicht angegeben ist, \"schaltet\" qualifiedName um, entfernt es, wenn es vorhanden ist, und fügt es hinzu, wenn es nicht vorhanden ist. Wenn force true ist, wird qualifiedName hinzugefügt. Wenn force false ist, wird qualifiedName entfernt. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | Wenn force nicht angegeben ist, \"schaltet\" qualifiedName um, entfernt es, wenn es vorhanden ist, und fügt es hinzu, wenn es nicht vorhanden ist. Wenn force true ist, wird qualifiedName hinzugefügt. Wenn force false ist, wird qualifiedName entfernt. |
| [toString](../../com.aspose.html.dom/node/toString/)() | Gibt einen String zurück, der diese Instanz darstellt. |

## Ereignisse

| Name | Beschreibung |
| --- | --- |
| event [OnAbort](../../com.aspose.html/htmlelement/onabort/) | Liest oder setzt den Ereignishandler für das OnAbort-Ereignis. |
| event [OnBlur](../../com.aspose.html/htmlelement/onblur/) | Liest oder setzt den Ereignishandler für das OnBlur-Ereignis. |
| event [OnCancel](../../com.aspose.html/htmlelement/oncancel/) | Liest oder setzt den Ereignishandler für das OnCancel-Ereignis. |
| event [OnCanplay](../../com.aspose.html/htmlelement/oncanplay/) | Liest oder setzt den Ereignishandler für das OnCanplay-Ereignis. |
| event [OnCanPlayThrough](../../com.aspose.html/htmlelement/oncanplaythrough/) | Liest oder setzt den Ereignishandler für das OnCanPlayThrough-Ereignis. |
| event [OnChange](../../com.aspose.html/htmlelement/onchange/) | Liest oder setzt den Ereignishandler für das OnChange-Ereignis. |
| event [OnClick](../../com.aspose.html/htmlelement/onclick/) | Liest oder setzt den Ereignishandler für das OnClick-Ereignis. |
| event [OnCueChange](../../com.aspose.html/htmlelement/oncuechange/) | Liest oder setzt den Ereignishandler für das OnCueChange-Ereignis. |
| event [OnDblClick](../../com.aspose.html/htmlelement/ondblclick/) | Liest oder setzt den Ereignishandler für das OnDblClick-Ereignis. |
| event [OnDurationChange](../../com.aspose.html/htmlelement/ondurationchange/) | Liest oder setzt den Ereignishandler für das OnDurationChange-Ereignis. |
| event [OnEmptied](../../com.aspose.html/htmlelement/onemptied/) | Liest oder setzt den Ereignishandler für das OnEmptied-Ereignis. |
| event [OnEnded](../../com.aspose.html/htmlelement/onended/) | Liest oder setzt den Ereignishandler für das OnEnded-Ereignis. |
| event [OnError](../../com.aspose.html/htmlelement/onerror/) | Liest oder setzt den Ereignishandler für das OnError-Ereignis. |
| event [OnFocus](../../com.aspose.html/htmlelement/onfocus/) | Liest oder setzt den Ereignishandler für das OnFocus-Ereignis. |
| event [OnInput](../../com.aspose.html/htmlelement/oninput/) | Liest oder setzt den Ereignishandler für das OnInput-Ereignis. |
| event [OnInvalid](../../com.aspose.html/htmlelement/oninvalid/) | Liest oder setzt Ereignis-Handler für das OnInvalid-Ereignis. |
| event [OnKeyDown](../../com.aspose.html/htmlelement/onkeydown/) | Liest oder setzt Ereignis-Handler für das OnKeyDown-Ereignis. |
| event [OnKeyPress](../../com.aspose.html/htmlelement/onkeypress/) | Liest oder setzt Ereignis-Handler für das OnKeyPress-Ereignis. |
| event [OnKeyUp](../../com.aspose.html/htmlelement/onkeyup/) | Liest oder setzt Ereignis-Handler für das OnKeyUp-Ereignis. |
| event [OnLoad](../../com.aspose.html/htmlelement/onload/) | Liest oder setzt Ereignis-Handler für das OnLoad-Ereignis. |
| event [OnLoadedData](../../com.aspose.html/htmlelement/onloadeddata/) | Liest oder setzt Ereignis-Handler für das OnLoadedData-Ereignis. |
| event [OnLoadedMetadata](../../com.aspose.html/htmlelement/onloadedmetadata/) | Liest oder setzt Ereignis-Handler für das OnLoadedMetadata-Ereignis. |
| event [OnLoadStart](../../com.aspose.html/htmlelement/onloadstart/) | Liest oder setzt Ereignis-Handler für das OnLoadStart-Ereignis. |
| event [OnMouseDown](../../com.aspose.html/htmlelement/onmousedown/) | Liest oder setzt Ereignis-Handler für das OnMouseDown-Ereignis. |
| event [OnMouseEnter](../../com.aspose.html/htmlelement/onmouseenter/) | Liest oder setzt Ereignis-Handler für das OnMouseEnter-Ereignis. |
| event [OnMouseLeave](../../com.aspose.html/htmlelement/onmouseleave/) | Liest oder setzt Ereignis-Handler für das OnMouseLeave-Ereignis. |
| event [OnMouseMove](../../com.aspose.html/htmlelement/onmousemove/) | Liest oder setzt Ereignis-Handler für das OnMouseMove-Ereignis. |
| event [OnMouseOut](../../com.aspose.html/htmlelement/onmouseout/) | Liest oder setzt Ereignis-Handler für das OnMouseOut-Ereignis. |
| event [OnMouseOver](../../com.aspose.html/htmlelement/onmouseover/) | Liest oder setzt Ereignis-Handler für das OnMouseOver-Ereignis. |
| event [OnMouseUp](../../com.aspose.html/htmlelement/onmouseup/) | Liest oder setzt Ereignis-Handler für das OnMouseUp-Ereignis. |
| event [OnMouseWheel](../../com.aspose.html/htmlelement/onmousewheel/) | Liest oder setzt Ereignis-Handler für das OnMouseWheel-Ereignis. |
| event [OnPause](../../com.aspose.html/htmlelement/onpause/) | Liest oder setzt Ereignis-Handler für das OnPause-Ereignis. |
| event [OnPlay](../../com.aspose.html/htmlelement/onplay/) | Liest oder setzt Ereignis-Handler für das OnPlay-Ereignis. |
| event [OnPlaying](../../com.aspose.html/htmlelement/onplaying/) | Liest oder setzt Ereignis-Handler für das OnPlaying-Ereignis. |
| event [OnProgress](../../com.aspose.html/htmlelement/onprogress/) | Liest oder setzt Ereignis-Handler für das OnProgress-Ereignis. |
| event [OnRateChange](../../com.aspose.html/htmlelement/onratechange/) | Liest oder setzt Ereignis-Handler für das OnRateChange-Ereignis. |
| event [OnReset](../../com.aspose.html/htmlelement/onreset/) | Liest oder setzt Ereignis-Handler für das OnReset-Ereignis. |
| event [OnResize](../../com.aspose.html/htmlelement/onresize/) | Liest oder setzt Ereignis-Handler für das OnResize-Ereignis. |
| event [OnScroll](../../com.aspose.html/htmlelement/onscroll/) | Liest oder setzt Ereignis-Handler für das OnScroll-Ereignis. |
| event [OnSeeked](../../com.aspose.html/htmlelement/onseeked/) | Liest oder setzt den Ereignishandler für das OnSeeked-Ereignis. |
| event [OnSeeking](../../com.aspose.html/htmlelement/onseeking/) | Liest oder setzt den Ereignishandler für das OnSeeking-Ereignis. |
| event [OnSelect](../../com.aspose.html/htmlelement/onselect/) | Liest oder setzt den Ereignishandler für das OnSelect-Ereignis. |
| event [OnShow](../../com.aspose.html/htmlelement/onshow/) | Liest oder setzt den Ereignishandler für das OnShow-Ereignis. |
| event [OnStalled](../../com.aspose.html/htmlelement/onstalled/) | Liest oder setzt den Ereignishandler für das OnStalled-Ereignis. |
| event [OnSubmit](../../com.aspose.html/htmlelement/onsubmit/) | Liest oder setzt den Ereignishandler für das OnSubmit-Ereignis. |
| event [OnSuspend](../../com.aspose.html/htmlelement/onsuspend/) | Liest oder setzt den Ereignishandler für das OnSuspend-Ereignis. |
| event [OnTimeUpdate](../../com.aspose.html/htmlelement/ontimeupdate/) | Liest oder setzt den Ereignishandler für das OnTimeUpdate-Ereignis. |
| event [OnToggle](../../com.aspose.html/htmlelement/ontoggle/) | Liest oder setzt den Ereignishandler für das OnToggle-Ereignis. |
| event [OnVolumeChange](../../com.aspose.html/htmlelement/onvolumechange/) | Liest oder setzt den Ereignishandler für das OnVolumeChange-Ereignis. |
| event [OnWaiting](../../com.aspose.html/htmlelement/onwaiting/) | Liest oder setzt den Ereignishandler für das OnWaiting-Ereignis. |

### Siehe auch

* class [HTMLElement](../htmlelement/)
* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
