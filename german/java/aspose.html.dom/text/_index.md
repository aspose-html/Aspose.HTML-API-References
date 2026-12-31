---
title: "Textklasse"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.dom.Text Klasse. Das Text‑Interface erbt von CharacterData und stellt den textuellen Inhalt dar, der in XML als Zeichendaten eines Elements oder Attributs bezeichnet wird."
type: docs

url: /de/java/com.aspose.html.dom/text/
---
## Text class

Die Text‑Schnittstelle erbt von CharacterData und stellt den Textinhalt (in XML als Character Data bezeichnet) eines Elements oder Attributs dar.

```java
public class Text : CharacterData
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Die schreibgeschützte baseURI-Eigenschaft der Node-Schnittstelle gibt die absolute Basis-URL des Dokuments zurück, das den Knoten enthält. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Die schreibgeschützte childNodes-Eigenschaft der Node-Schnittstelle gibt eine Live-[`NodeList`](../../com.aspose.html.collections/nodelist/) von Kindknoten des angegebenen Elements zurück, wobei dem ersten Kindknoten der Index 0 zugewiesen wird. Kindknoten umfassen Elemente, Text und Kommentare. |
| [data](../../com.aspose.html.dom/characterdata/data/) { get; set; } | Die Zeichendaten des Knotens, der dieses Interface implementiert. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) Die schreibgeschützte firstChild‑Eigenschaft des [`Node`](../node/) Interfaces gibt das erste Kind des Knotens im Baum zurück, oder null, wenn der Knoten keine Kinder hat. |
| [getIsElementContentWhitespace](../../com.aspose.html.dom/text/iselementcontentwhitespace/) Gibt zurück, ob dieser Textknoten Element‑Inhalts‑Leerzeichen enthält, oft missbräuchlich "ignorable whitespace" genannt. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) Die schreibgeschützte lastChild‑Eigenschaft des [`Node`](../node/) Interfaces gibt das letzte Kind des Knotens zurück. Wenn dessen Elternteil ein Element ist, ist das Kind in der Regel ein Element‑Knoten, ein Text‑Knoten oder ein Kommentar‑Knoten. Sie gibt null zurück, wenn keine Kindelemente vorhanden sind. |
| [getLength](../../com.aspose.html.dom/characterdata/length/) Die Anzahl der 16‑Bit‑Einheiten, die über data und die untenstehende subStringData‑Methode verfügbar sind. Dieser Wert kann null sein, d. h. CharacterData‑Knoten können leer sein. |
| [getLocalName](../../com.aspose.html.dom/node/localname/) Gibt den lokalen Teil des qualifizierten Namens dieses Knotens zurück. Für Knoten jeglichen Typs außer [`ELEMENT_NODE`](../node/element_node/) und [`ATTRIBUTE_NODE`](../node/attribute_node/) sowie für mit einer DOM‑Level‑1‑Methode erstellte Knoten, wie [`Document.createElement()`](../document/createelement/), ist dieser stets null. |
| [getNamespaceURI](../../com.aspose.html.dom/node/packageuri/) Die schreibgeschützte Eigenschaft Element.packageURI gibt die Paket‑URI des Elements zurück, oder null, wenn das Element nicht in einem Paket ist. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) Die schreibgeschützte nextSibling‑Eigenschaft des [`Node`](../node/) Interfaces gibt den Knoten zurück, der dem angegebenen Knoten unmittelbar im [`childNodes`](../node/childnodes/) des Elternteils folgt, oder null, wenn der angegebene Knoten das letzte Kind im Elternelement ist. |
| [getNodeName](../../com.aspose.html.dom/text/nodename/) Der Name dieses Knotens, abhängig von seinem Typ. |
| [getNodeType](../../com.aspose.html.dom/text/nodetype/) Ein Code, der den Typ des zugrunde liegenden Objekts darstellt. |
| [nodeValue](../../com.aspose.html.dom/text/nodevalue/) { get; set; } | Der Wert dieses Knotens, abhängig von seinem Typ. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) Die schreibgeschützte ownerDocument‑Eigenschaft der Node‑Schnittstelle gibt das oberste Dokumentobjekt des Knotens zurück. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) Die schreibgeschützte parentElement‑Eigenschaft des [`Node`](../node/) Interfaces gibt das übergeordnete [`Element`](../element/) des DOM‑Knotens zurück, oder null, wenn der Knoten keinen Elternteil hat oder sein Elternteil kein DOM‑Element ist. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Die schreibgeschützte parentNode‑Eigenschaft der Node‑Schnittstelle gibt den Elternknoten des angegebenen Knotens im DOM‑Baum zurück. |
| [prefix](../../com.aspose.html.dom/node/prefix/) { get; set; } | Die schreibgeschützte Eigenschaft prefix gibt das Paketpräfix des angegebenen Elements zurück oder null, wenn kein Präfix angegeben ist. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) Die schreibgeschützte previousSibling‑Eigenschaft des [`Node`](../node/) Interfaces gibt den Knoten zurück, der dem angegebenen Knoten unmittelbar im [`childNodes`](../node/firstchild/) des Elternteils vorausgeht, oder null, wenn der angegebene Knoten der erste in dieser Liste ist. |
| [textContent](../../com.aspose.html.dom/text/textcontent/) { get; set; } | Dieses Attribut gibt den Textinhalt dieses Knotens und seiner Nachkommen zurück. Wenn es auf null definiert ist, hat das Setzen keine Wirkung. Beim Setzen werden alle möglichen Kindknoten dieses Knotens entfernt und, falls die neue Zeichenkette nicht leer oder null ist, durch einen einzelnen Textknoten ersetzt, der die Zeichenkette enthält, auf die das Attribut gesetzt wurde. |
| [getWholeText](../../com.aspose.html.dom/text/wholetext/) Gibt den gesamten Text von logisch benachbarten Textknoten zu diesem Knoten zurück, in Dokumentreihenfolge zusammengefügt. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | Die addEventListener()-Methode des [`EventTarget `](../eventtarget/)‑Interface richtet eine Funktion ein, die immer dann aufgerufen wird, wenn das angegebene Ereignis an das Ziel geliefert wird. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | Die addEventListener()-Methode des [EventTarget ](T:com.aspose.html.dom.EventTarget)‑Interfaces richtet eine Funktion ein, die aufgerufen wird, sobald das angegebene Ereignis an das Ziel übermittelt wird. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | Die addEventListener()-Methode des [EventTarget ](T:com.aspose.html.dom.EventTarget)‑Interfaces richtet eine Funktion ein, die aufgerufen wird, sobald das angegebene Ereignis an das Ziel übermittelt wird. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | Die appendChild()-Methode des Node‑Interfaces fügt einen Knoten am Ende der Kindliste eines angegebenen Elternknotens hinzu. Wenn das angegebene Kind eine Referenz zu einem bereits im Dokument vorhandenen Knoten ist, verschiebt appendChild() ihn von seiner aktuellen Position an die neue Position (es ist nicht erforderlich, den Knoten vor dem Anhängen an einen anderen Knoten aus seinem Elternknoten zu entfernen). |
| [appendData](../../com.aspose.html.dom/characterdata/appenddata/)(String) | Fügt die Zeichenkette am Ende der Zeichendaten des Knotens an. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | Die cloneNode()-Methode des Node‑Interfaces gibt ein Duplikat des Knotens zurück, auf dem diese Methode aufgerufen wurde. Ihr Parameter steuert, ob der im Knoten enthaltene Teilbaum ebenfalls geklont wird oder nicht. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | Die cloneNode()-Methode des Node‑Interfaces gibt ein Duplikat des Knotens zurück, auf dem diese Methode aufgerufen wurde. Ihr Parameter steuert, ob der im Knoten enthaltene Teilbaum ebenfalls geklont wird oder nicht. |
| [deleteData](../../com.aspose.html.dom/characterdata/deletedata/)(int, int) | Entfernt einen Bereich von 16‑Bit‑Einheiten aus dem Knoten. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Sendet ein Ereignis an das angegebene [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (synchron) und ruft die betroffenen EventListeners in der richtigen Reihenfolge auf. Die normalen Ereignisverarbeitungsregeln (einschließlich der Erfassungs- und optionalen Bubbling-Phase) gelten ebenfalls für manuell mit [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/) gesendete Ereignisse. |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Führt anwendungsspezifische Aufgaben aus, die mit dem Freigeben, Freisetzen oder Zurücksetzen von nicht verwalteten Ressourcen verbunden sind. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Diese Methode wird verwendet, um das ECMAScript‑Objekt abzurufen. |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Die hasChildNodes()-Methode des Node‑Interface gibt einen booleschen Wert zurück, der angibt, ob der gegebene [`Node`](../node/) Kindknoten hat oder nicht. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Die Methode insertBefore() der Node‑Schnittstelle fügt einen Knoten vor einem Referenzknoten als Kind eines angegebenen Elternknotens ein. |
| [insertData](../../com.aspose.html.dom/characterdata/insertdata/)(int, String) | Fügt eine Zeichenkette an der angegebenen 16‑Bit‑Einheiten‑Position ein. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Die Methode isDefaultNamespace() der Node‑Schnittstelle akzeptiert eine Paket‑URI als Argument. Sie gibt einen booleschen Wert zurück, der true ist, wenn das Paket das Standardpaket des angegebenen Knotens ist, und false, wenn nicht. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | Die isEqualNode()-Methode des [`Node`](../node/)-Interface prüft, ob zwei Knoten gleich sind. Zwei Knoten sind gleich, wenn sie denselben Typ und dieselben definierenden Merkmale besitzen (bei Elementen wären das ihre ID, die Anzahl der Kindknoten usw.), ihre Attribute übereinstimmen und so weiter. Der genaue Satz von Datenpunkten, die übereinstimmen müssen, variiert je nach Knotentyp. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Die Methode isSameNode() der Node‑Schnittstelle ist ein Legacy‑Alias für den strikten Gleichheitsoperator ===. Sie prüft, ob zwei Knoten identisch sind (mit anderen Worten, ob sie auf dasselbe Objekt verweisen). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Die lookupNamespaceURI()-Methode des Node-Interfaces nimmt ein Präfix als Parameter und gibt die damit verbundene Paket-URI des angegebenen Knotens zurück, wenn sie gefunden wird (und null, wenn nicht). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Die lookupPrefix()-Methode des Node-Interfaces gibt einen String zurück, der das Präfix für eine gegebene Paket-URI enthält, falls vorhanden, und null, wenn nicht. Wenn mehrere Präfixe möglich sind, wird das erste Präfix zurückgegeben. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Setzt alle `Text`-Knoten in der vollen Tiefe des Unterbaums unterhalb dieses Knotens, einschließlich Attributknoten, in eine "normal" Form, bei der nur die Struktur (z. B. [`elements`](../element/), [`comments`](../comment/), [`processing instructions`](../processinginstruction/), [`CDATA sections`](../cdatasection/), und [`entity references`](../entityreference/)) die `Text`-Knoten trennt, d. h. es gibt weder benachbarte `Text`-Knoten noch leere `Text`-Knoten. Dies kann verwendet werden, um sicherzustellen, dass die DOM‑Ansicht eines Dokuments dieselbe ist, als wäre sie gespeichert und erneut geladen worden, und ist nützlich, wenn Vorgänge (wie XPointer‑[XPointer]-Nachschlagen), die von einer bestimmten Dokumentbaumstruktur abhängen, verwendet werden sollen. Wenn der Parameter "normalize-characters" des [`DOMConfiguration`](../../com.aspose.html/configuration/)-Objekts, das an das [`Node.ownerDocument`](../node/ownerdocument/) angehängt ist, wahr ist, normalisiert diese Methode außerdem vollständig die Zeichen der `Text`‑Knoten. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Die removeChild()-Methode des Node-Interfaces entfernt einen Kindknoten aus dem DOM und gibt den entfernten Knoten zurück. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Diese Methode ermöglicht das Entfernen von Event‑Listenern vom Ereignisziel. Wenn ein Listener während der Verarbeitung eines Ereignisses entfernt wird, wird er nicht durch die aktuellen Aktionen ausgelöst. Event‑Listener können nach dem Entfernen niemals mehr aufgerufen werden. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Diese Methode ermöglicht das Entfernen von Event‑Listenern vom Ereignisziel. Wenn ein Listener während der Verarbeitung eines Ereignisses entfernt wird, wird er nicht durch die aktuellen Aktionen ausgelöst. Event‑Listener können nach dem Entfernen niemals mehr aufgerufen werden. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Diese Methode ermöglicht das Entfernen von Event‑Listenern vom Ereignisziel. Wenn ein Listener während der Verarbeitung eines Ereignisses entfernt wird, wird er nicht durch die aktuellen Aktionen ausgelöst. Event‑Listener können nach dem Entfernen niemals mehr aufgerufen werden. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Ersetzt den Kindknoten oldChild durch newChild in der Kindliste und gibt den alten oldChild‑Knoten zurück. Ist newChild ein [`DocumentFragment`](../documentfragment/)-Objekt, wird oldChild durch alle Kinder des [`DocumentFragment`](../documentfragment/) ersetzt, die in derselben Reihenfolge eingefügt werden. Befindet sich newChild bereits im Baum, wird es zuerst entfernt. |
| [replaceData](../../com.aspose.html.dom/characterdata/replacedata/)(int, int, String) | Ersetzt die Zeichen, beginnend bei dem angegebenen 16‑Bit‑Einheiten‑Offset, durch den angegebenen String. |
| [replaceWholeText](../../com.aspose.html.dom/text/replacewholetext/)(String) | Ersetzt den Text des aktuellen Knotens und aller logisch benachbarten Textknoten durch den angegebenen Text. Alle logisch benachbarten Textknoten werden entfernt, einschließlich des aktuellen Knotens, es sei denn, er war Empfänger des Ersetzungstextes. |
| [splitText](../../com.aspose.html.dom/text/splittext/)(int) | Teilt diesen Knoten bei dem angegebenen Offset in zwei Knoten, die beide als Geschwister im Baum erhalten bleiben. |
| [subStringData](../../com.aspose.html.dom/characterdata/subStringdata/)(int, int) | Extrahiert einen Datenbereich aus dem Knoten. |
| [toString](../../com.aspose.html.dom/characterdata/toString/)() | Gibt einen String zurück, der diese Instanz darstellt. |

### Siehe auch

* class [CharacterData](../characterdata/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
