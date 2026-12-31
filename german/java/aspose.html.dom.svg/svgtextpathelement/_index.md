---
title: "SVGTextPathElement Klasse"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.dom.svg.SVGTextPathElement Klasse. Das SVGTextPathElement‑Interface entspricht dem textPath‑Element."
type: docs

url: /de/java/com.aspose.html.dom.svg/svgtextpathelement/
---
## SVGTextPathElement class

Das SVGTextPathElement-Interface entspricht dem ‘textPath’-Element.

```java
public class SVGTextPathElement : SVGTextContentElement, ISVGURIReference
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) Ein NamedNodeMap, das die Attribute dieses Knotens (falls es ein Element ist) enthält, oder sonst null. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Die schreibgeschützte baseURI-Eigenschaft der Node-Schnittstelle gibt die absolute Basis-URL des Dokuments zurück, das den Knoten enthält. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) Gibt die aktuelle Anzahl von Elementknoten zurück, die Kind dieses Elements sind. 0, wenn dieses Element keine Kindknoten vom Typ nodeType 1 hat. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Die schreibgeschützte childNodes-Eigenschaft der Node-Schnittstelle gibt eine Live-[`NodeList`](../../com.aspose.html.collections/nodelist/) von Kindknoten des angegebenen Elements zurück, wobei dem ersten Kindknoten der Index 0 zugewiesen wird. Kindknoten umfassen Elemente, Text und Kommentare. |
| [getChildren](../../com.aspose.html.dom/element/children/) Gibt die Kind-Elemente des aktuellen Elements zurück. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) Gibt eine Live-DOMTokenList zurück, die Token enthält, die beim Parsen des \"class\"-Attributs erhalten wurden. |
| [getClassName](../../com.aspose.html.dom.svg/svgelement/classname/) Entspricht dem Attribut ‘class’ des angegebenen Elements. |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
| [getFarthestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/farthestviewportelement/) Das am weitesten entfernte übergeordnete ‘svg’-Element. Null, wenn das aktuelle Element das äußerste svg-Element ist. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) Die schreibgeschützte firstChild-Eigenschaft der [`Node`](../../com.aspose.html.dom/node/) Schnittstelle gibt das erste Kind des Knotens im Baum zurück, oder null, wenn der Knoten keine Kinder hat. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) Gibt das erste Kind-Element dieses Elements zurück. Null, wenn dieses Element keine Kind-Elemente hat. |
| [getHref](../../com.aspose.html.dom.svg/svgtextpathelement/href/) Entspricht dem Attribut ‘xlink:href’ des angegebenen Elements. |
[getId]
[setId] The value of the ‘id’ attribute on the given element, or the empty String if ‘id’ is not present. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) Die schreibgeschützte lastChild‑Eigenschaft der [`Node`](../../com.aspose.html.dom/node/)‑Schnittstelle gibt das letzte Kind des Knotens zurück. Wenn dessen übergeordnetes Element ein Element ist, ist das Kind in der Regel ein Elementknoten, ein Textknoten oder ein Kommentar‑Knoten. Sie gibt null zurück, wenn keine Kindelemente vorhanden sind. |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) Gibt den letzten Kindelement‑Knoten dieses Elements zurück. null, wenn dieses Element keine Kindelemente hat. |
| [getLengthAdjust](../../com.aspose.html.dom.svg/svgtextcontentelement/lengthadjust/) Entspricht dem Attribut ‘lengthAdjust’ des angegebenen Elements. Der Wert muss einer der auf diesem Interface definierten Konstanten für die Längenanpassung entsprechen. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) Gibt den lokalen Teil des qualifizierten Namens dieses Knotens zurück. Für Knoten jeglichen Typs außer ELEMENT_NODE und ATTRIBUTE_NODE sowie für mit einer DOM‑Level‑1‑Methode erstellte Knoten, wie Document.createElement(), ist dies stets null. |
| [getMethod](../../com.aspose.html.dom.svg/svgtextpathelement/method/) Entspricht dem Attribut ‘method’ des angegebenen ‘textPath’-Elements. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) Der Namespace‑URI dieses Knotens, oder null, wenn er nicht angegeben ist. |
| [getNearestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/nearestviewportelement/) Das Element, das den aktuellen Ansichtsbereich festgelegt hat. Oft das nächstgelegene übergeordnete ‘svg’-Element. Null, wenn das aktuelle Element das äußerste svg-Element ist. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) Gibt den nächsten Geschwister‑Elementknoten dieses Elements zurück. null, wenn dieses Element keine nachfolgenden Element‑Geschwisterknoten im Dokumentbaum hat. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) Die schreibgeschützte nextSibling‑Eigenschaft der [`Node`](../../com.aspose.html.dom/node/)‑Schnittstelle gibt den Knoten zurück, der dem angegebenen Knoten im `childNodes`‑Array des übergeordneten Elements unmittelbar folgt, oder null, wenn der angegebene Knoten das letzte Kind im übergeordneten Element ist. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) Der Name dieses Knotens, abhängig von dessen Typ. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) Ein Code, der den Typ des zugrunde liegenden Objekts darstellt. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | Die nodeValue‑Eigenschaft der [`Node `](../../com.aspose.html.dom/node/)‑Schnittstelle gibt den Wert des aktuellen Knotens zurück oder setzt ihn. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) Die schreibgeschützte ownerDocument‑Eigenschaft der Node‑Schnittstelle gibt das oberste Dokumentobjekt des Knotens zurück. |
| [getOwnerSVGElement](../../com.aspose.html.dom.svg/svgelement/ownersvgelement/) Das nächstgelegene übergeordnete ‘svg’-Element. Null, wenn das angegebene Element das äußerste svg‑Element ist. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) Die schreibgeschützte parentElement‑Eigenschaft der [`Node`](../../com.aspose.html.dom/node/)‑Schnittstelle gibt das übergeordnete [`Element`](../../com.aspose.html.dom/element/) des DOM‑Knotens zurück, oder null, wenn der Knoten keinen Elternteil hat oder dessen Elternteil kein DOM‑Element ist. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Die schreibgeschützte parentNode‑Eigenschaft der Node‑Schnittstelle gibt den Elternknoten des angegebenen Knotens im DOM‑Baum zurück. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) Der Namespace‑Präfix dieses Knotens, oder null, wenn er nicht angegeben ist. Wenn er auf null gesetzt ist, hat das Setzen keine Wirkung |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) Gibt den vorherigen Geschwister‑Elementknoten dieses Elements zurück. null, wenn dieses Element keine Element‑Geschwisterknoten hat, die im Dokumentbaum vor diesem liegen. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) Die schreibgeschützte previousSibling‑Eigenschaft des [`Node`](../../com.aspose.html.dom/node/)‑Interfaces gibt den Knoten zurück, der dem angegebenen Knoten im [`childNodes`](../../com.aspose.html.dom/node/firstchild/)‑Verzeichnis seines Elternteils unmittelbar vorausgeht, oder null, wenn der angegebene Knoten der erste in dieser Liste ist. |
| [getRequiredExtensions](../../com.aspose.html.dom.svg/svggraphicselement/requiredextensions/) Entspricht dem Attribut ‘requiredExtensions’ des angegebenen Elements. |
| [getRequiredFeatures](../../com.aspose.html.dom.svg/svggraphicselement/requiredfeatures/) Entspricht dem Attribut ‘requiredFeatures’ des angegebenen Elements. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) Gibt das auf diesem Element gespeicherte shadowRoot zurück oder null, wenn es geschlossen ist. |
| [getSpacing](../../com.aspose.html.dom.svg/svgtextpathelement/spacing/) Entspricht dem Attribut ‘spacing’ des angegebenen ‘textPath’-Elements. |
| [getStartOffset](../../com.aspose.html.dom.svg/svgtextpathelement/startoffset/) Entspricht dem Attribut ‘startOffset’ des angegebenen ‘textPath’-Elements. |
| [getStyle](../../com.aspose.html.dom.svg/svgelement/style/) Entspricht dem Attribut ‘style’ des angegebenen Elements. Wenn der User‑Agent keine CSS‑Stilunterstützung bietet, muss dieses Attribut stets den Wert null haben. |
| [getSystemLanguage](../../com.aspose.html.dom.svg/svggraphicselement/systemlanguage/) Entspricht dem Attribut ‘systemLanguage’ des angegebenen Elements. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) Der Name des Elements. |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | Dieses Attribut gibt den Textinhalt dieses Knotens und seiner Nachkommen zurück. Wenn es auf null definiert ist, hat das Setzen keine Wirkung. Beim Setzen werden alle möglichen Kindknoten dieses Knotens entfernt und, falls die neue Zeichenkette nicht leer oder null ist, durch einen einzelnen Textknoten ersetzt, der die Zeichenkette enthält, auf die das Attribut gesetzt wurde. |
| [getTextLength](../../com.aspose.html.dom.svg/svgtextcontentelement/textlength/) Entspricht dem Attribut ‘textLength’ des angegebenen Elements. |
| [getTransform](../../com.aspose.html.dom.svg/svggraphicselement/transform/) Entspricht dem Attribut ‘transform’ des angegebenen Elements. |
| [getViewportElement](../../com.aspose.html.dom.svg/svgelement/viewportelement/) Das Element, das den aktuellen Ansichtsbereich festgelegt hat. Oft das nächstgelegene übergeordnete ‘svg’-Element. Null, wenn das angegebene Element das äußerste svg‑Element ist. |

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
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Sendet ein Ereignis an das angegebene [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (synchron) und ruft die betroffenen EventListeners in der richtigen Reihenfolge auf. Die normalen Ereignisverarbeitungsregeln (einschließlich der Erfassungs- und optionalen Bubbling-Phase) gelten ebenfalls für manuell mit [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) gesendete Ereignisse. |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Führt anwendungsspezifische Aufgaben aus, die mit dem Freigeben, Freisetzen oder Zurücksetzen von nicht verwalteten Ressourcen verbunden sind. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | Ruft einen Attributwert anhand des Namens ab. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | Gibt die Attributnamen des Elements als Array von Zeichenketten zurück. Hat das Element keine Attribute, wird ein leeres Array zurückgegeben. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | Ruft einen Attributknoten anhand des Namens ab. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | Ruft einen Attr-Knoten anhand des lokalen Namens und der Paket-URI ab. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | Ruft einen Attributwert anhand des lokalen Namens und der Paket-URI ab. |
| [getBBox](../../com.aspose.html.dom.svg/svggraphicselement/getbbox/)() | Gibt die enge Begrenzungsbox im aktuellen Benutzerraum zurück (d. h. nach Anwendung des Attributs ‘transform’, falls vorhanden) für die Geometrie aller enthaltenen Grafikelemente, ohne Berücksichtigung von Kontur, Beschneidung, Maskierung und Filtereffekten). Beachten Sie, dass getBBox die tatsächliche Begrenzungsbox zum Zeitpunkt des Aufrufs der Methode zurückgeben muss, selbst wenn das Element noch nicht gerendert wurde. |
| [getComputedTextLength](../../com.aspose.html.dom.svg/svgtextcontentelement/getcomputedtextlength/)() | Die Gesamtsumme aller Vorwärtswerte, die beim Rendern aller Zeichen innerhalb dieses Elements entstehen, einschließlich des Vorwärtswerts der Glyphen (horizontal oder vertikal), der Wirkung der Eigenschaften ‘kerning’, ‘letter-spacing’ und ‘word-spacing’ sowie der Anpassungen durch die Attribute ‘dx’ und ‘dy’ bei ‘tspan’-Elementen. Für nicht rendernde Umgebungen muss der User-Agent vernünftige Annahmen über Glyphenmetriken treffen. |
| [getCTM](../../com.aspose.html.dom.svg/svggraphicselement/getctm/)() | Gibt die Transformationsmatrix von den aktuellen Benutzereinheiten (d. h. nach Anwendung des Attributs ‘transform’, falls vorhanden) zum Ansichtsbereich-Koordinatensystem für das nearestViewportElement zurück. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | Gibt ein [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/)‑Objekt zurück, das alle Elemente innerhalb von [`element`](../../com.aspose.html.dom/element/) enthält, die alle im Argument angegebenen Klassen besitzen. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | Gibt ein [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/)‑Objekt zurück, das alle [`elements`](../../com.aspose.html.dom/element/) mit einem angegebenen Tag‑Namen in Dokumentreihenfolge enthält. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | Gibt ein [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/)‑Objekt zurück, das alle [`elements`](../../com.aspose.html.dom/element/) mit einem angegebenen lokalen Namen und einer Paket‑URI‑Zeichenkette in Dokumentreihenfolge enthält. |
| [getNumberOfChars](../../com.aspose.html.dom.svg/svgtextcontentelement/getnumberofchars/)() | Gibt die Gesamtzahl der für das Rendern im aktuellen Element verfügbaren Zeichen zurück, einschließlich der referenzierten Zeichen aus der ‘tref’-Referenz, unabhängig davon, ob sie gerendert werden. Im Wesentlichen entspricht dies der Länge des Node::textContent-Attributs aus DOM Level 3 Core ([DOM3], Abschnitt 1.4), falls dieses Attribut auch ‘tref’-Elemente expandiert. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Diese Methode wird verwendet, um das ECMAScript‑Objekt abzurufen. |
| [getScreenCTM](../../com.aspose.html.dom.svg/svggraphicselement/getscreenctm/)() | Gibt die Transformationsmatrix von den aktuellen Benutzereinheiten (i.e., nach Anwendung des ‘transform’-Attributs, falls vorhanden) zur Ansicht des übergeordneten User‑Agents eines \"pixel\" zurück. Für Anzeigegeräte stellt sie idealerweise einen physischen Bildschirm‑Pixel dar. Für andere Geräte oder Umgebungen, in denen die physischen Pixelgrößen nicht bekannt sind, kann stattdessen ein Algorithmus verwendet werden, der der CSS2‑Definition eines \"pixel\" ähnelt. Hinweis: null wird zurückgegeben, wenn dieses Element nicht in den Dokumentbaum eingebunden ist. Diese Methode hätte passender getClientCTM heißen können, aber der Name getScreenCTM wird aus historischen Gründen beibehalten. |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | Gibt true zurück, wenn ein Attribut mit dem angegebenen Namen an diesem Element definiert ist oder einen Standardwert hat, andernfalls false. |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | Gibt true zurück, wenn ein Attribut mit dem angegebenen lokalen Namen und der Paket‑URI an diesem Element definiert ist oder einen Standardwert hat, andernfalls false. |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | Gibt zurück, ob dieser Knoten (falls er ein Element ist) irgendwelche Attribute hat |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Die Methode hasChildNodes() der Node‑Schnittstelle gibt einen booleschen Wert zurück, der angibt, ob der gegebene [`Node`](../../com.aspose.html.dom/node/) Kindknoten hat oder nicht. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Die Methode insertBefore() der Node‑Schnittstelle fügt einen Knoten vor einem Referenzknoten als Kind eines angegebenen Elternknotens ein. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Die Methode isDefaultNamespace() der Node‑Schnittstelle akzeptiert eine Paket‑URI als Argument. Sie gibt einen booleschen Wert zurück, der true ist, wenn das Paket das Standardpaket des angegebenen Knotens ist, und false, wenn nicht. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | Die Methode isEqualNode() der [`Node`](../../com.aspose.html.dom/node/)‑Schnittstelle prüft, ob zwei Knoten gleich sind. Zwei Knoten sind gleich, wenn sie denselben Typ, dieselben definierenden Merkmale (bei Elementen wären das ihre ID, Anzahl der Kinder usw.) und passende Attribute besitzen. Die genauen Datenpunkte, die übereinstimmen müssen, variieren je nach Knotentyp. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Die Methode isSameNode() der Node‑Schnittstelle ist ein Legacy‑Alias für den strikten Gleichheitsoperator ===. Sie prüft, ob zwei Knoten identisch sind (mit anderen Worten, ob sie auf dasselbe Objekt verweisen). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Die lookupNamespaceURI()-Methode des Node-Interfaces nimmt ein Präfix als Parameter und gibt die damit verbundene Paket-URI des angegebenen Knotens zurück, wenn sie gefunden wird (und null, wenn nicht). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Die lookupPrefix()-Methode des Node-Interfaces gibt einen String zurück, der das Präfix für eine gegebene Paket-URI enthält, falls vorhanden, und null, wenn nicht. Wenn mehrere Präfixe möglich sind, wird das erste Präfix zurückgegeben. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Setzt alle [`Text`](../../com.aspose.html.dom/text/) Knoten in der vollen Tiefe des Unterbaums unterhalb dieses Knotens, einschließlich Attributknoten, in eine „normale“ Form, bei der nur die Struktur (z. B. [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), und [`entity references`](../../com.aspose.html.dom/entityreference/)) die [`Text`](../../com.aspose.html.dom/text/) Knoten trennt, d. h. es gibt weder benachbarte Textknoten noch leere Textknoten. Dies kann verwendet werden, um sicherzustellen, dass die DOM‑Ansicht eines Dokuments dieselbe ist, als wäre sie gespeichert und erneut geladen worden, und ist nützlich, wenn Operationen (wie XPointer‑[XPointer]-Nachschlagen), die von einer bestimmten Dokumentbaumstruktur abhängen, verwendet werden sollen. Wenn der Parameter „normalize-characters“ des [`DOMConfiguration`](../../com.aspose.html/configuration/)‑Objekts, das an das [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) angehängt ist, true ist, normalisiert diese Methode außerdem vollständig die Zeichen der Textknoten. |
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

## Felder

| Name | Beschreibung |
| --- | --- |
| const [TEXTPATH_METHODTYPE_ALIGN](../../com.aspose.html.dom.svg/svgtextpathelement/textpath_methodtype_align/) | Entspricht dem Wert 'align'. |
| const [TEXTPATH_METHODTYPE_STRETCH](../../com.aspose.html.dom.svg/svgtextpathelement/textpath_methodtype_stretch/) | Entspricht dem Wert 'stretch'. |
| const [TEXTPATH_METHODTYPE_UNKNOWN](../../com.aspose.html.dom.svg/svgtextpathelement/textpath_methodtype_unknown/) | Die Aufzählung wurde auf einen Wert gesetzt, der keiner der vordefinierten Typen ist. Es ist ungültig, zu versuchen, einen neuen Wert dieses Typs zu definieren oder einen bestehenden Wert zu diesem Typ zu wechseln. |
| const [TEXTPATH_SPACINGTYPE_AUTO](../../com.aspose.html.dom.svg/svgtextpathelement/textpath_spacingtype_auto/) | Entspricht dem Wert 'auto'. |
| const [TEXTPATH_SPACINGTYPE_EXACT](../../com.aspose.html.dom.svg/svgtextpathelement/textpath_spacingtype_exact/) | Entspricht dem Wert 'exact'. |
| const [TEXTPATH_SPACINGTYPE_UNKNOWN](../../com.aspose.html.dom.svg/svgtextpathelement/textpath_spacingtype_unknown/) | Die Aufzählung wurde auf einen Wert gesetzt, der keiner der vordefinierten Typen ist. Es ist ungültig, zu versuchen, einen neuen Wert dieses Typs zu definieren oder einen bestehenden Wert zu diesem Typ zu wechseln. |

### Siehe auch

* class [SVGTextContentElement](../svgtextcontentelement/)
* interface [ISVGURIReference](../isvgurireference/)
* package [com.aspose.html.dom.svg](../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../)
