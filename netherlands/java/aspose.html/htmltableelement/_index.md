---
title: "HTMLTableElement Klasse"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "com.aspose.html.HTMLTableElement klasse. De create- en delete-methoden op de tabel stellen auteurs in staat tabellen te construeren en te wijzigen. HTML 4.01 specificeert dat er per tabel slechts één van elk van de CAPTION-, THEAD- en TFOOT-elementen mag bestaan. Daarom, als er één bestaat en de createTHead- of createTFoot-methode wordt aangeroepen, retourneert de methode het bestaande THead- of TFoot-element. Zie de definitie van het TABLE-element in HTML 4.01."
type: docs

url: /nl/java/com.aspose.html/htmltableelement/
---
## HTMLTableElement class

De create*‑ en delete*‑methoden op de tabel stellen auteurs in staat tabellen te construeren en te wijzigen. [[HTML 4.01](http://www.w3.org/TR/1999/REC-html401-19991224)] specificeert dat er per tabel slechts één van elk van de `CAPTION`‑, `THEAD`‑ en `TFOOT`‑elementen mag bestaan. Daarom, als er één bestaat en de createTHead()‑ of createTFoot()‑methode wordt aangeroepen, retourneert de methode het bestaande THead‑ of TFoot‑element. Zie de definitie van het TABLE‑element in HTML 4.01.

Zie ook de [Document object Model (DOM) Level 2 HTML Specification](http://www.w3.org/TR/2003/REC-DOM-Level-2-HTML-20030109).

```java
public class HTMLTableElement : HTMLElement
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
[getAlign]
[setAlign] Specifies the table's position with respect to the rest of the document. See the align attribute definition in HTML 4.01. This attribute is deprecated in HTML 4.01. |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) Een NamedNodeMap die de attributen van dit knooppunt bevat (als het een Element is) of anders null. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) De alleen-lezen baseURI‑eigenschap van de Node‑interface retourneert de absolute basis‑URL van het document dat het knooppunt bevat. |
[getBgColor]
[setBgColor] Cell background color. See the bgcolor attribute definition in HTML 4.01. This attribute is deprecated in HTML 4.01. |
[getBorder]
[setBorder] The width of the border around the table. See the border attribute definition in HTML 4.01. |
| [getCaption](../../com.aspose.html/htmltableelement/caption/) Retourneert de `CAPTION` van de tabel, of void als er geen bestaat. @version DOM Level 2 |
[getCellPadding]
[setCellPadding] Specifies the horizontal and vertical space between cell content and cell borders. See the cellpadding attribute definition in HTML 4.01. |
[getCellSpacing]
[setCellSpacing] Specifies the horizontal and vertical separation between cells. See the cellspacing attribute definition in HTML 4.01. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) Retourneert het huidige aantal elementknooppunten die kinderen zijn van dit element. 0 als dit element geen kindknooppunten heeft van nodeType 1. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) De alleen-lezen childNodes‑eigenschap van de Node‑interface retourneert een live [`NodeList`](../../com.aspose.html.collections/nodelist/) van kindknooppunten van het opgegeven element waarbij het eerste kindknooppunt index 0 krijgt. Kindknooppunten omvatten elementen, tekst en commentaren. |
| [getChildren](../../com.aspose.html.dom/element/children/) Retourneert de kindelementen van het huidige element. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) Retourneert een live DOMTokenList die tokens bevat die zijn verkregen uit het ontleden van het "class"‑attribuut. |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
[getDir]
[setDir] Specifies the base direction of directionally neutral text and the directionality of tables. See the dir attribute definition in HTML 4.01. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) De alleen-lezen firstChild‑eigenschap van de [`Node`](../../com.aspose.html.dom/node/) interface retourneert het eerste kind van het knooppunt in de boom, of null als het knooppunt geen kinderen heeft. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) Retourneert het eerste kind‑elementknooppunt van dit element. null als dit element geen kind‑elementen heeft. |
[getFrame]
[setFrame] Specifies which external table borders to render. See the frame attribute definition in HTML 4.01. |
[getId]
[setId] The element's identifier. See the id attribute definition in HTML 4.01. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
[getLang]
[setLang] Language code defined in RFC 1766. See the lang attribute definition in HTML 4.01. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) De alleen-lezen lastChild‑eigenschap van de [`Node`](../../com.aspose.html.dom/node/) interface retourneert het laatste kind van het knooppunt. Als de ouder een element is, is het kind doorgaans een elementknooppunt, een tekstknooppunt of een commentaarknooppunt. Het retourneert null als er geen kind‑elementen zijn. |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) Retourneert het laatste kind‑elementknooppunt van dit element. null als dit element geen kind‑elementen heeft. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) Retourneert het lokale deel van de gekwalificeerde naam van dit knooppunt. Voor knooppunten van elk type anders dan ELEMENT_NODE en ATTRIBUTE_NODE en knooppunten die zijn gemaakt met een DOM Level 1‑methode, zoals Document.createElement(), is dit altijd null. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) De pakket‑URI van dit knooppunt, of null als deze niet is gespecificeerd. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) Retourneert het volgende broertje‑elementknooppunt van dit element. null als dit element geen element‑broer‑knooppunten heeft die na dit knooppunt in de documentboom komen. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) De alleen‑lezen nextSibling‑eigenschap van de [`Node`](../../com.aspose.html.dom/node/) interface retourneert het knooppunt dat onmiddellijk volgt op het opgegeven knooppunt in de [`childNodes`](../../com.aspose.html.dom/node/childnodes/) van hun ouder, of retourneert null als het opgegeven knooppunt het laatste kind in het bovenliggende element is. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) De naam van dit knooppunt, afhankelijk van het type. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) Een code die het type van het onderliggende object vertegenwoordigt. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | De nodeValue‑eigenschap van de [`Node `](../../com.aspose.html.dom/node/)interface retourneert of stelt de waarde van het huidige knooppunt in. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) De alleen‑lezen ownerDocument‑eigenschap van de Node‑interface retourneert het bovenliggende documentobject van het knooppunt. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) De alleen‑lezen parentElement‑eigenschap van de [`Node`](../../com.aspose.html.dom/node/) interface retourneert de bovenliggende [`Element`](../../com.aspose.html.dom/element/) van het DOM‑knooppunt, of null als het knooppunt geen ouder heeft, of als de ouder geen DOM‑Element is. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) De alleen‑lezen parentNode‑eigenschap van de Node‑interface retourneert de ouder van het opgegeven knooppunt in de DOM‑boom. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) Het pakket‑prefix van dit knooppunt, of null als het niet gespecificeerd is. Wanneer het op null is ingesteld, heeft het instellen geen effect. |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) Retourneert het vorige broertje‑elementknooppunt van dit element. null als dit element geen element‑broertje‑knooppunten heeft die vóór dit in de documentboom staan. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) De alleen‑lezen previousSibling‑eigenschap van de [`Node`](../../com.aspose.html.dom/node/) interface retourneert het knooppunt dat onmiddellijk voorafgaat aan het opgegeven knooppunt in de [`childNodes`](../../com.aspose.html.dom/node/firstchild/) lijst van de ouder, of null als het opgegeven knooppunt het eerste in die lijst is. |
| [getRows](../../com.aspose.html/htmltableelement/rows/) Retourneert de `TFOOT` van de tabel, of `null` als er geen bestaat. |
[getRules]
[setRules] Specifies which internal table borders to render. See the rules attribute definition in HTML 4.01. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) Retourneert de shadowRoot die op dit element is opgeslagen of null als deze gesloten is. |
| [getStyle](../../com.aspose.html/htmlelement/style/) Stelt een style‑attribuut voor dat de auteur in staat stelt stijl‑informatie direct toe te passen op een specifiek element. |
[getSummary]
[setSummary] Description about the purpose or structure of a table. See the summary attribute definition in HTML 4.01. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) De naam van het element. |
| [getTBodies](../../com.aspose.html/htmltableelement/tbodies/) Retourneert een collectie van de tabellichamen (inclusief impliciete). |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | Dit attribuut retourneert de tekstinhoud van dit knooppunt en zijn afstammelingen. Wanneer het op null is ingesteld, heeft het instellen geen effect. Bij het instellen worden eventuele kinderen van dit knooppunt verwijderd en, als de nieuwe string niet leeg of null is, vervangen door één Text‑knooppunt dat de string bevat waar dit attribuut op is ingesteld. |
| [getTFoot](../../com.aspose.html/htmltableelement/tfoot/) Retourneert de `THEAD` van de tabel, of `null` als er geen bestaat. |
| [getTHead](../../com.aspose.html/htmltableelement/thead/) Retourneert de `CAPTION` van de tabel, of void als er geen bestaat. |
[getTitle]
[setTitle] The element's advisory title. See the title attribute definition in HTML 4.01. |
[getWidth]
[setWidth] Specifies the desired table width. See the width attribute definition in HTML 4.01. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | De addEventListener()-methode van de [`EventTarget `](../../com.aspose.html.dom/eventtarget/) interface stelt een functie in die wordt aangeroepen telkens wanneer het opgegeven evenement aan het doel wordt geleverd. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | De addEventListener()‑methode van de [EventTarget ](T:com.aspose.html.dom.EventTarget)interface stelt een functie in die wordt aangeroepen telkens wanneer het opgegeven evenement aan het doel wordt geleverd. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | De addEventListener()‑methode van de [EventTarget ](T:com.aspose.html.dom.EventTarget)interface stelt een functie in die wordt aangeroepen telkens wanneer het opgegeven evenement aan het doel wordt geleverd. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | De appendChild()‑methode van de Node‑interface voegt een knoop toe aan het einde van de lijst met kinderen van een opgegeven bovenliggende knoop. Als het opgegeven kind een verwijzing is naar een bestaande knoop in het document, verplaatst appendChild() deze van zijn huidige positie naar de nieuwe positie (er is geen vereiste om de knoop uit zijn bovenliggende knoop te verwijderen voordat hij aan een andere knoop wordt toegevoegd). |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | Maakt een shadow‑root aan en koppelt deze aan het huidige element. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | De cloneNode()‑methode van de Node‑interface retourneert een duplicaat van de knoop waarop deze methode is aangeroepen. De parameter bepaalt of de in een knoop aanwezige subboom ook wordt gekloond al dan niet. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | De cloneNode()‑methode van de Node‑interface retourneert een duplicaat van de knoop waarop deze methode is aangeroepen. De parameter bepaalt of de in een knoop aanwezige subboom ook wordt gekloond al dan niet. |
| [createCaption](../../com.aspose.html/htmltableelement/createcaption/)() | Maak een nieuw tabelcaption-object aan of retourneer een bestaand object. |
| [createTFoot](../../com.aspose.html/htmltableelement/createtfoot/)() | Maak een tabelvoettekstrij aan of retourneer een bestaande. |
| [createTHead](../../com.aspose.html/htmltableelement/createthead/)() | Maak een tabelkoprij aan of retourneer een bestaande. |
| [deleteCaption](../../com.aspose.html/htmltableelement/deletecaption/)() | Verwijder de tabelcaption, als deze bestaat. |
| [deleteRow](../../com.aspose.html/htmltableelement/deleterow/)(int) | Verwijder een tabelrij. |
| [deleteTFoot](../../com.aspose.html/htmltableelement/deletetfoot/)() | Verwijder de voettekst uit de tabel, als deze bestaat. |
| [deleteTHead](../../com.aspose.html/htmltableelement/deletethead/)() | Verwijder de kop uit de tabel, als deze bestaat. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Zend een Event naar het opgegeven [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (synchroon) waarbij de betrokken EventListeners in de juiste volgorde worden aangeroepen. De normale regels voor gebeurtenisverwerking (inclusief de capture‑ en optionele bubbling‑fase) zijn ook van toepassing op handmatig verzonden events met [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Voert door de toepassing gedefinieerde taken uit die verband houden met het vrijgeven, loslaten of opnieuw instellen van niet‑beheerde bronnen. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | Haalt een attribuutwaarde op op basis van de naam. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | Retourneert de attribuutnamen van het element als een array van strings. Als het element geen attributen heeft, wordt een lege array geretourneerd. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | Haalt een attribuutknoop op op basis van de naam. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | Haalt een Attr‑knoop op op basis van de lokale naam en package‑URI. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | Haalt een attribuutwaarde op op basis van de lokale naam en package‑URI. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | Retourneert een [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/)‑object dat alle elementen binnen [`element`](../../com.aspose.html.dom/element/) bevat die alle in het argument opgegeven klassen hebben. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | Retourneert een [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/)‑object dat alle [`elements`](../../com.aspose.html.dom/element/) met een opgegeven tag‑naam bevat, in documentvolgorde. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | Retourneert een [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/)‑object dat alle [`elements`](../../com.aspose.html.dom/element/) met een opgegeven lokale naam en package‑URI‑string bevat, in documentvolgorde. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Deze methode wordt gebruikt om het ECMAScript-object op te halen. |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | Retourneert true wanneer een attribuut met een opgegeven naam op dit element is gespecificeerd of een standaardwaarde heeft, anders false. |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | Retourneert true wanneer een attribuut met een opgegeven lokale naam en package‑URI op dit element is gespecificeerd of een standaardwaarde heeft, anders false. |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | Retourneert of deze knoop (indien het een element is) attributen heeft |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | De hasChildNodes()‑methode van de Node‑interface retourneert een booleaanse waarde die aangeeft of de opgegeven [`Node`](../../com.aspose.html.dom/node/) kindknopen heeft of niet. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | De insertBefore()‑methode van de Node‑interface voegt een knoop in vóór een referentieknoop als kind van een opgegeven bovenliggende knoop. |
| [insertRow](../../com.aspose.html/htmltableelement/insertrow/)(int) | Voeg een nieuwe lege rij toe aan de tabel. De nieuwe rij wordt direct vóór en in dezelfde sectie als de huidige `index`de rij in de tabel ingevoegd. Als `index` -1 is of gelijk aan het aantal rijen, wordt de nieuwe rij toegevoegd. Bovendien, wanneer de tabel leeg is, wordt de rij ingevoegd in een `TBODY` die wordt aangemaakt en in de tabel geplaatst. Een tabelrij mag niet leeg zijn volgens [[HTML 4.01](http://www.w3.org/TR/1999/REC-html401-19991224)]. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | De isDefaultNamespace()‑methode van de Node‑interface accepteert een package‑URI als argument. Ze retourneert een booleaanse waarde die true is als het package het standaardpackage is op de opgegeven knoop en false anders. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | De isEqualNode()‑methode van de [`Node`](../../com.aspose.html.dom/node/)‑interface test of twee knopen gelijk zijn. Twee knopen zijn gelijk wanneer ze hetzelfde type hebben, dezelfde bepalende kenmerken (voor elementen, hun ID, aantal kinderen, enzovoort), hun attributen overeenkomen, enzovoort. De specifieke set gegevenspunten die moeten overeenkomen varieert afhankelijk van de typen knopen. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | De isSameNode()‑methode van de Node‑interface is een legacy‑alias voor de === strikte gelijkheidsoperator. Met andere woorden, ze test of twee knopen identiek zijn (oftewel of ze naar hetzelfde object verwijzen). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | De lookupNamespaceURI()‑methode van de Node‑interface neemt een prefix als parameter en retourneert de package‑URI die eraan gekoppeld is op de opgegeven knoop, indien gevonden (en null indien niet). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | De lookupPrefix()‑methode van de Node‑interface retourneert een String die de prefix voor een opgegeven package‑URI bevat, indien aanwezig, en null indien niet. Wanneer meerdere prefixes mogelijk zijn, wordt de eerste prefix geretourneerd. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Plaatst alle [`Text`](../../com.aspose.html.dom/text/) knooppunten op de volledige diepte van de subboom onder deze Node, inclusief attribuutknooppunten, in een "normale" vorm waarbij alleen de structuur (bijv. [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), en [`entity references`](../../com.aspose.html.dom/entityreference/)) de [`Text`](../../com.aspose.html.dom/text/) knooppunten scheidt, d.w.z. er zijn geen aangrenzende Text‑knooppunten noch lege Text‑knooppunten. Dit kan worden gebruikt om te garanderen dat de DOM-weergave van een document hetzelfde is als wanneer het is opgeslagen en opnieuw geladen, en is nuttig wanneer bewerkingen (zoals XPointer‑opzoekingen [XPointer]) die afhankelijk zijn van een specifieke documentboomstructuur, moeten worden toegepast. Als de parameter "normalize-characters" van het [`DOMConfiguration`](../configuration/) object dat is gekoppeld aan de [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) true is, zal deze methode ook de tekens van de Text‑knooppunten volledig normaliseren. |
| [querySelector](../../com.aspose.html.dom/element/queryselector/)(String) | Retourneert het eerste Element in het document dat aan de selector voldoet. |
| [querySelectorAll](../../com.aspose.html.dom/element/queryselectorall/)(String) | Retourneert een NodeList van alle Elementen in het document die aan de selector voldoen. |
| [remove](../../com.aspose.html.dom/element/remove/)() | Verwijdert deze instantie. |
| [removeAttribute](../../com.aspose.html.dom/element/removeattribute/)(String) | Verwijdert een attribuut op naam. |
| [removeAttributeNode](../../com.aspose.html.dom/element/removeattributenode/)(Attr) | Verwijdert het opgegeven attribuutknooppunt. |
| [removeAttributeNS](../../com.aspose.html.dom/element/removeattributens/)(String, String) | Verwijdert een attribuut op basis van lokale naam en package‑URI. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | De removeChild()‑methode van de Node‑interface verwijdert een kindknooppunt uit de DOM en retourneert het verwijderde knooppunt. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Deze methode maakt het verwijderen van event listeners van het event‑target mogelijk. Als een listener wordt verwijderd terwijl deze een event verwerkt, zal deze niet worden geactiveerd door de huidige acties. Event listeners kunnen nooit meer worden aangeroepen nadat ze zijn verwijderd. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Deze methode maakt het verwijderen van event listeners van het event‑target mogelijk. Als een listener wordt verwijderd terwijl deze een event verwerkt, zal deze niet worden geactiveerd door de huidige acties. Event listeners kunnen nooit meer worden aangeroepen nadat ze zijn verwijderd. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Deze methode maakt het verwijderen van event listeners van het event‑target mogelijk. Als een listener wordt verwijderd terwijl deze een event verwerkt, zal deze niet worden geactiveerd door de huidige acties. Event listeners kunnen nooit meer worden aangeroepen nadat ze zijn verwijderd. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Vervangt het kindknooppunt oldChild door newChild in de lijst van kinderen en retourneert het oldChild‑knooppunt. Als newChild een [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/)‑object is, wordt oldChild vervangen door alle kinderen van het [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/), die in dezelfde volgorde worden ingevoegd. Als newChild al in de boom aanwezig is, wordt het eerst verwijderd. |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | Voegt een nieuw attribuut toe. Als er al een attribuut met die naam aanwezig is in het element, wordt de waarde ervan gewijzigd naar de waarde van de parameter. |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | Voegt een nieuw attribuutknooppunt toe. Als er al een attribuut met die naam (nodeName) aanwezig is in het element, wordt het vervangen door het nieuwe. |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | Voegt een nieuw attribuut toe. Als er al een attribuut met die lokale naam en die package‑URI aanwezig is in het element, wordt het vervangen door het nieuwe. |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | Voegt een nieuw attribuut toe. Als er al een attribuut met dezelfde lokale naam en package‑URI aanwezig is op het element, wordt het prefix aangepast naar het prefix‑deel van de qualifiedName, en wordt de waarde aangepast naar de waarde‑parameter. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | Als force niet is opgegeven, "schakelt" het qualifiedName, verwijdert het als het aanwezig is en voegt het toe als het niet aanwezig is. Als force true is, wordt qualifiedName toegevoegd. Als force false is, wordt qualifiedName verwijderd. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | Als force niet is opgegeven, "schakelt" het qualifiedName, verwijdert het als het aanwezig is en voegt het toe als het niet aanwezig is. Als force true is, wordt qualifiedName toegevoegd. Als force false is, wordt qualifiedName verwijderd. |
| [toString](../../com.aspose.html.dom/node/toString/)() | Retourneert een String die deze instantie vertegenwoordigt. |

## Gebeurtenissen

| Naam | Beschrijving |
| --- | --- |
| event [OnAbort](../../com.aspose.html/htmlelement/onabort/) | Haalt op of stelt de event‑handler in voor het OnAbort‑event. |
| event [OnBlur](../../com.aspose.html/htmlelement/onblur/) | Haalt op of stelt de event‑handler in voor het OnBlur‑event. |
| event [OnCancel](../../com.aspose.html/htmlelement/oncancel/) | Haalt op of stelt de event handler in voor het OnCancel event. |
| event [OnCanplay](../../com.aspose.html/htmlelement/oncanplay/) | Haalt op of stelt de event handler in voor het OnCanplay event. |
| event [OnCanPlayThrough](../../com.aspose.html/htmlelement/oncanplaythrough/) | Haalt op of stelt de event handler in voor het OnCanPlayThrough event. |
| event [OnChange](../../com.aspose.html/htmlelement/onchange/) | Haalt op of stelt de event handler in voor het OnChange event. |
| event [OnClick](../../com.aspose.html/htmlelement/onclick/) | Haalt op of stelt de event handler in voor het OnClick event. |
| event [OnCueChange](../../com.aspose.html/htmlelement/oncuechange/) | Haalt op of stelt de event handler in voor het OnCueChange event. |
| event [OnDblClick](../../com.aspose.html/htmlelement/ondblclick/) | Haalt op of stelt de event handler in voor het OnDblClick event. |
| event [OnDurationChange](../../com.aspose.html/htmlelement/ondurationchange/) | Haalt op of stelt de event handler in voor het OnDurationChange event. |
| event [OnEmptied](../../com.aspose.html/htmlelement/onemptied/) | Haalt op of stelt de event handler in voor het OnEmptied event. |
| event [OnEnded](../../com.aspose.html/htmlelement/onended/) | Haalt op of stelt de event handler in voor het OnEnded event. |
| event [OnError](../../com.aspose.html/htmlelement/onerror/) | Haalt op of stelt de event handler in voor het OnError event. |
| event [OnFocus](../../com.aspose.html/htmlelement/onfocus/) | Haalt op of stelt de event handler in voor het OnFocus event. |
| event [OnInput](../../com.aspose.html/htmlelement/oninput/) | Haalt op of stelt de event handler in voor het OnInput event. |
| event [OnInvalid](../../com.aspose.html/htmlelement/oninvalid/) | Haalt op of stelt de event handler in voor het OnInvalid event. |
| event [OnKeyDown](../../com.aspose.html/htmlelement/onkeydown/) | Haalt op of stelt de event handler in voor het OnKeyDown event. |
| event [OnKeyPress](../../com.aspose.html/htmlelement/onkeypress/) | Haalt op of stelt de event handler in voor het OnKeyPress event. |
| event [OnKeyUp](../../com.aspose.html/htmlelement/onkeyup/) | Haalt op of stelt de event handler in voor het OnKeyUp event. |
| event [OnLoad](../../com.aspose.html/htmlelement/onload/) | Haalt op of stelt de event handler in voor het OnLoad event. |
| event [OnLoadedData](../../com.aspose.html/htmlelement/onloadeddata/) | Haalt op of stelt de event handler in voor het OnLoadedData event. |
| event [OnLoadedMetadata](../../com.aspose.html/htmlelement/onloadedmetadata/) | Haalt op of stelt de event handler in voor het OnLoadedMetadata event. |
| event [OnLoadStart](../../com.aspose.html/htmlelement/onloadstart/) | Haalt op of stelt de event handler in voor het OnLoadStart event. |
| event [OnMouseDown](../../com.aspose.html/htmlelement/onmousedown/) | Haalt op of stelt de event handler in voor het OnMouseDown event. |
| event [OnMouseEnter](../../com.aspose.html/htmlelement/onmouseenter/) | Haalt op of stelt de event handler in voor het OnMouseEnter event. |
| event [OnMouseLeave](../../com.aspose.html/htmlelement/onmouseleave/) | Haalt op of stelt de event handler in voor het OnMouseLeave event. |
| event [OnMouseMove](../../com.aspose.html/htmlelement/onmousemove/) | Haalt op of stelt de event handler in voor het OnMouseMove event. |
| event [OnMouseOut](../../com.aspose.html/htmlelement/onmouseout/) | Krijgt of stelt de gebeurtenishandler in voor OnMouseOut-evenement. |
| event [OnMouseOver](../../com.aspose.html/htmlelement/onmouseover/) | Krijgt of stelt de gebeurtenishandler in voor OnMouseOver-evenement. |
| event [OnMouseUp](../../com.aspose.html/htmlelement/onmouseup/) | Krijgt of stelt de gebeurtenishandler in voor OnMouseUp-evenement. |
| event [OnMouseWheel](../../com.aspose.html/htmlelement/onmousewheel/) | Krijgt of stelt de gebeurtenishandler in voor OnMouseWheel-evenement. |
| event [OnPause](../../com.aspose.html/htmlelement/onpause/) | Krijgt of stelt de gebeurtenishandler in voor OnPause-evenement. |
| event [OnPlay](../../com.aspose.html/htmlelement/onplay/) | Krijgt of stelt de gebeurtenishandler in voor OnPlay-evenement. |
| event [OnPlaying](../../com.aspose.html/htmlelement/onplaying/) | Krijgt of stelt de gebeurtenishandler in voor OnPlaying-evenement. |
| event [OnProgress](../../com.aspose.html/htmlelement/onprogress/) | Krijgt of stelt de gebeurtenishandler in voor OnProgress-evenement. |
| event [OnRateChange](../../com.aspose.html/htmlelement/onratechange/) | Krijgt of stelt de gebeurtenishandler in voor OnRateChange-evenement. |
| event [OnReset](../../com.aspose.html/htmlelement/onreset/) | Krijgt of stelt de gebeurtenishandler in voor OnReset-evenement. |
| event [OnResize](../../com.aspose.html/htmlelement/onresize/) | Krijgt of stelt de gebeurtenishandler in voor OnResize-evenement. |
| event [OnScroll](../../com.aspose.html/htmlelement/onscroll/) | Krijgt of stelt de gebeurtenishandler in voor OnScroll-evenement. |
| event [OnSeeked](../../com.aspose.html/htmlelement/onseeked/) | Krijgt of stelt de gebeurtenishandler in voor OnSeeked-evenement. |
| event [OnSeeking](../../com.aspose.html/htmlelement/onseeking/) | Krijgt of stelt de gebeurtenishandler in voor OnSeeking-evenement. |
| event [OnSelect](../../com.aspose.html/htmlelement/onselect/) | Krijgt of stelt de gebeurtenishandler in voor OnSelect-evenement. |
| event [OnShow](../../com.aspose.html/htmlelement/onshow/) | Krijgt of stelt de gebeurtenishandler in voor OnShow-evenement. |
| event [OnStalled](../../com.aspose.html/htmlelement/onstalled/) | Krijgt of stelt de gebeurtenishandler in voor OnStalled-evenement. |
| event [OnSubmit](../../com.aspose.html/htmlelement/onsubmit/) | Krijgt of stelt de gebeurtenishandler in voor OnSubmit-evenement. |
| event [OnSuspend](../../com.aspose.html/htmlelement/onsuspend/) | Krijgt of stelt de gebeurtenishandler in voor OnSuspend-evenement. |
| event [OnTimeUpdate](../../com.aspose.html/htmlelement/ontimeupdate/) | Krijgt of stelt de gebeurtenishandler in voor OnTimeUpdate-evenement. |
| event [OnToggle](../../com.aspose.html/htmlelement/ontoggle/) | Krijgt of stelt de gebeurtenishandler in voor OnToggle-evenement. |
| event [OnVolumeChange](../../com.aspose.html/htmlelement/onvolumechange/) | Krijgt of stelt de gebeurtenishandler in voor OnVolumeChange-evenement. |
| event [OnWaiting](../../com.aspose.html/htmlelement/onwaiting/) | Krijgt of stelt de gebeurtenishandler in voor OnWaiting-evenement. |

### Zie ook

* class [HTMLElement](../htmlelement/)
* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
