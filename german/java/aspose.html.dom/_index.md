---
title: "com.aspose.html.dom"
second_title: "Aspose.HTML für Java API-Referenz"
description: "Das Paket com.aspose.html.dom Document Object Model stellt eine API bereit, die beliebige HTML-, XML- oder SVG-Dokumente darstellt und mit ihnen interagiert. Das DOM ist ein Dokumentenmodell, das im Browser geladen wird und das Dokument als Knotbaum darstellt, wobei jeder Knoten einen Teil des Dokuments repräsentiert, z. B. ein Element, Text, eine Zeichenkette oder einen Kommentar."
type: docs

url: /de/java/com.aspose.html.dom/
---
Das **com.aspose.html.dom (Document Object Model)**-Paket stellt eine API bereit, die beliebige HTML-, XML- oder SVG-Dokumente repräsentiert und mit ihnen interagiert. Das DOM ist ein Dokumentenmodell, das im Browser geladen wird und das Dokument als Knotbaum darstellt, wobei jeder Knoten einen Teil des Dokuments repräsentiert (z. B. ein Element, eine Text‑Zeichenkette oder ein Kommentar).

## Klassen

| Klasse | Beschreibung |
| --- | --- |
| [Attr](./attr/) | Das Attr-Interface repräsentiert ein Attribut in einem Element-Objekt. Typischerweise werden die zulässigen Werte für das Attribut in einem mit dem Dokument verbundenen Schema definiert. |
| [CDATASection](./cdatasection/) | CDATA-Abschnitte werden verwendet, um Textblöcke zu escapen, die Zeichen enthalten, die sonst als Markup betrachtet würden. |
| [CharacterData](./characterdata/) | CharacterData erweitert Node um eine Reihe von Attributen und Methoden zum Zugriff auf Zeichendaten im DOM. |
| [Comment](./comment/) | Erbt von CharacterData und stellt den Inhalt eines Kommentars dar, d. h. alle Zeichen zwischen dem startenden ''. |
| [Document](./document/) | Das Document repräsentiert das gesamte HTML-, XML- oder SVG-Dokument. Konzeptionell ist es die Wurzel des Dokumentbaums und bietet den primären Zugriff auf die Daten des Dokuments. |
| [DocumentFragment](./documentfragment/) | DocumentFragment ist ein \"leichtgewichtiges\" oder \"minimalistisches\" Document-Objekt. Es ist sehr üblich, einen Teil des Dokumentbaums extrahieren oder ein neues Fragment eines Dokuments erstellen zu wollen. |
| [DocumentType](./documenttype/) | Der DocumentType stellt ein Interface zur Liste der für das Dokument definierten Entitäten bereit. |
| [DOMException](./domexception/) | Das DOMException-Interface repräsentiert ein abnormalen Ereignis (eine Ausnahme), das als Ergebnis eines Methodenaufrufs oder des Zugriffs auf eine Eigenschaft einer Web-API auftritt. Im Grunde wird so beschrieben, wie Fehlersituationen in Web-APIs dargestellt werden. |
| [DOMObject](./domobject/) | Der DOMObject-Typ wird verwendet, um ein Basisobjekt für das gesamte Document Object Model darzustellen. Für Java und ECMAScript ist DOMObject an den Typ Object gebunden. |
| [Element](./element/) | Das Element-Interface repräsentiert ein Element in einem HTML- oder XML-Dokument. |
| [Entity](./entity/) | Stellt eine bekannte Entität dar, entweder geparst oder ungeparst, in einem XML-Dokument. |
| [EntityReference](./entityreference/) | EntityReference-Knoten können verwendet werden, um eine Entitätsreferenz im Baum darzustellen. |
| [EventTarget](./eventtarget/) | Das EventTarget-Interface wird von Objekten implementiert, die Ereignisse empfangen können und Listener dafür besitzen. Mit anderen Worten, jedes Ereignisziel implementiert die drei mit diesem Interface verbundenen Methoden. |
| [Node](./node/) | Die Node‑Schnittstelle ist der primäre Datentyp für das gesamte Document Object Model. Sie stellt einen einzelnen Knoten im Dokumentbaum dar. Während alle Objekte, die die Node‑Schnittstelle implementieren, Methoden zum Umgang mit Kindknoten bereitstellen, müssen nicht alle Objekte, die die Node‑Schnittstelle implementieren, Kindknoten besitzen. Zum Beispiel können [`Text`](../com.aspose.html.dom/text/)‑Knoten keine Kindknoten haben, und das Hinzufügen von Kindknoten zu solchen Knoten führt zu einer [`DOMException`](../com.aspose.html.dom/domexception/). |
| [Notation](./notation/) | Stellt eine im DTD deklarierte Notation dar. |
| [ProcessingInstruction](./processinginstruction/) | Die ProcessingInstruction stellt eine "processing instruction" dar, die in XML verwendet wird, um prozessor-spezifische Informationen im Text des Dokuments zu speichern. |
| [QualifiedName](./qualifiedname/) | Stellt einen qualifizierten HTML‑Namen dar. |
| [ShadowRoot](./shadowroot/) | ShadowRoot ist ein Wurzelknoten des Shadow‑Baums. |
| [Text](./text/) | Die Text‑Schnittstelle erbt von CharacterData und stellt den Textinhalt (in XML als Character Data bezeichnet) eines Elements oder Attributs dar. |
| [TypeInfo](./typeinfo/) | Die TypeInfo stellt einen Typ dar, der von Element‑ oder Attr‑Knoten referenziert wird und in den mit dem Dokument verknüpften Schemata angegeben ist. |
## Schnittstellen

| Schnittstelle | Beschreibung |
| --- | --- |
| [IBrowsingContext](./ibrowsingcontext/) | Ein Browsing‑Context ist eine Umgebung, in der [`Document`](../com.aspose.html.dom/document/)‑Objekte dem Benutzer präsentiert werden. |
| [IChildNode](./ichildnode/) | Definiert die [`IChildNode`](../com.aspose.html.dom/ichildnode/)‑Schnittstelle, die von [`Node`](../com.aspose.html.dom/node/) implementiert werden sollte, das einen Elternknoten haben kann. |
| [IDOMImplementation](./idomimplementation/) | Die DOMImplementation‑Schnittstelle bietet eine Reihe von Methoden zur Durchführung von Operationen, die unabhängig von einer konkreten Instanz des Document Object Model sind. |
| [IGlobalEventHandlers](./iglobaleventhandlers/) | Stellt eine Schnittstelle dar, die von allen Elementen, die systemweite Ereignisbehandlung unterstützen, geerbt werden muss. |
| [INonDocumentTypeChildNode](./inondocumenttypechildnode/) | Definiert [`IChildNode`](../com.aspose.html.dom/ichildnode/), die nicht [`DOCUMENT_TYPE_NODE`](../com.aspose.html.dom/node/document_type_node/) sind. |
| [INonElementParentNode](./inonelementparentnode/) | Definiert [`IParentNode`](../com.aspose.html.dom/iparentnode/), die kein Elementtyp sind. |
| [IParentNode](./iparentnode/) | Definiert die [`IParentNode`](../com.aspose.html.dom/iparentnode/)‑Schnittstelle, die von allen möglichen Eltern implementiert wird. |
| [IStorage](./istorage/) | Diese Schnittstelle der Web‑Storage‑API bietet Zugriff auf die Sitzungs‑ oder lokalen Speicher eines bestimmten Domänennamens. Siehe Web‑Storage‑Spezifikation: [https://html.spec.whatwg.org/multipage/webstorage.html#webstorage](https://html.spec.whatwg.org/multipage/webstorage.html#webstorage) |
## Aufzählung

| Aufzählung | Beschreibung |
| --- | --- |
| [ShadowRootMode](./shadowrootmode/) | Betriebsmodi, in denen ShadowRoot arbeiten kann. |
