---
title: "Element‑klasse"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "com.aspose.html.dom.Element‑klasse. De Element‑interface vertegenwoordigt een element in een HTML‑ of XML‑document."
type: docs

url: /nl/java/com.aspose.html.dom/element/
---
## Element class

De Element-interface vertegenwoordigt een element in een HTML- of XML-document.

```java
public class Element : Node, IChildNode, IParentNode
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Element](element/)(QualifiedName, Document) | Initialiseert een nieuwe instantie van de `Element`‑klasse. Roep deze constructor niet direct aan; gebruik [`CreateElement`](../document/createelement/) of [`CreateElementNS`](../document/createelementns/). |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) Een NamedNodeMap die de attributen van dit knooppunt bevat (als het een Element is) of anders null. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) De alleen-lezen baseURI‑eigenschap van de Node‑interface retourneert de absolute basis‑URL van het document dat het knooppunt bevat. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) Retourneert het huidige aantal elementknooppunten die kinderen zijn van dit element. 0 als dit element geen kindknooppunten heeft van nodeType 1. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) De alleen-lezen childNodes‑eigenschap van de Node‑interface retourneert een live [`NodeList`](../../com.aspose.html.collections/nodelist/) van kindknooppunten van het opgegeven element waarbij het eerste kindknooppunt index 0 krijgt. Kindknooppunten omvatten elementen, tekst en commentaren. |
| [getChildren](../../com.aspose.html.dom/element/children/) Retourneert de kindelementen van het huidige element. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) Retourneert een live DOMTokenList die tokens bevat die zijn verkregen uit het ontleden van het "class"‑attribuut. |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) De alleen-lezen firstChild-eigenschap van de [`Node`](../node/) interface retourneert het eerste kind van de node in de boom, of null als de node geen kinderen heeft. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) Retourneert het eerste kind‑elementknooppunt van dit element. null als dit element geen kind‑elementen heeft. |
[getId]
[setId] The element's identifier. See the id attribute definition in HTML 4.01. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) De alleen-lezen lastChild-eigenschap van de [`Node`](../node/) interface retourneert het laatste kind van de node. Als de ouder een element is, is het kind doorgaans een elementnode, een tekstnode of een commentaarnode. Het retourneert null als er geen kindelementen zijn. |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) Retourneert het laatste kind‑elementknooppunt van dit element. null als dit element geen kind‑elementen heeft. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) Retourneert het lokale deel van de gekwalificeerde naam van dit knooppunt. Voor knooppunten van elk type anders dan ELEMENT_NODE en ATTRIBUTE_NODE en knooppunten die zijn gemaakt met een DOM Level 1‑methode, zoals Document.createElement(), is dit altijd null. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) De pakket‑URI van dit knooppunt, of null als deze niet is gespecificeerd. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) Retourneert het volgende broertje‑elementknooppunt van dit element. null als dit element geen element‑broer‑knooppunten heeft die na dit knooppunt in de documentboom komen. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) De alleen-lezen nextSibling-eigenschap van de [`Node`](../node/) interface retourneert de node die direct volgt op de opgegeven node in de [`childNodes`](../node/childnodes/) van hun ouder, of retourneert null als de opgegeven node het laatste kind in het bovenliggende element is. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) De naam van dit knooppunt, afhankelijk van het type. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) Een code die het type van het onderliggende object vertegenwoordigt. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | De nodeValue-eigenschap van de [`Node `](../node/)interface retourneert of stelt de waarde van het huidige knooppunt in. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) De alleen‑lezen ownerDocument‑eigenschap van de Node‑interface retourneert het bovenliggende documentobject van het knooppunt. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) De alleen‑lezen parentElement‑eigenschap van de [`Node`](../node/)‑interface retourneert het bovenliggende `Element` van het DOM‑knooppunt, of null als het knooppunt geen ouder heeft, of als de ouder geen DOM‑Element is. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) De alleen‑lezen parentNode‑eigenschap van de Node‑interface retourneert de ouder van het opgegeven knooppunt in de DOM‑boom. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) Het pakket‑prefix van dit knooppunt, of null als het niet gespecificeerd is. Wanneer het op null is ingesteld, heeft het instellen geen effect. |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) Retourneert het vorige broertje‑elementknooppunt van dit element. null als dit element geen element‑broertje‑knooppunten heeft die vóór dit in de documentboom staan. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) De alleen-lezen previousSibling-eigenschap van de [`Node`](../node/) interface retourneert de node die direct voorafgaat aan de opgegeven node in de [`childNodes`](../node/firstchild/) lijst van zijn ouder, of null als de opgegeven node de eerste in die lijst is. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) Retourneert de shadowRoot die op dit element is opgeslagen of null als deze gesloten is. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) De naam van het element. |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | Dit attribuut retourneert de tekstinhoud van dit knooppunt en zijn afstammelingen. Wanneer het op null is ingesteld, heeft het instellen geen effect. Bij het instellen worden eventuele kinderen van dit knooppunt verwijderd en, als de nieuwe string niet leeg of null is, vervangen door één Text‑knooppunt dat de string bevat waar dit attribuut op is ingesteld. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | De addEventListener()-methode van de [`EventTarget `](../eventtarget/)interface stelt een functie in die wordt aangeroepen telkens wanneer het opgegeven evenement aan het doel wordt geleverd. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | De addEventListener()‑methode van de [EventTarget ](T:com.aspose.html.dom.EventTarget)interface stelt een functie in die wordt aangeroepen telkens wanneer het opgegeven evenement aan het doel wordt geleverd. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | De addEventListener()‑methode van de [EventTarget ](T:com.aspose.html.dom.EventTarget)interface stelt een functie in die wordt aangeroepen telkens wanneer het opgegeven evenement aan het doel wordt geleverd. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | De appendChild()‑methode van de Node‑interface voegt een knoop toe aan het einde van de lijst met kinderen van een opgegeven bovenliggende knoop. Als het opgegeven kind een verwijzing is naar een bestaande knoop in het document, verplaatst appendChild() deze van zijn huidige positie naar de nieuwe positie (er is geen vereiste om de knoop uit zijn bovenliggende knoop te verwijderen voordat hij aan een andere knoop wordt toegevoegd). |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | Maakt een shadow‑root aan en koppelt deze aan het huidige element. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | De cloneNode()‑methode van de Node‑interface retourneert een duplicaat van de knoop waarop deze methode is aangeroepen. De parameter bepaalt of de in een knoop aanwezige subboom ook wordt gekloond al dan niet. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | De cloneNode()‑methode van de Node‑interface retourneert een duplicaat van de knoop waarop deze methode is aangeroepen. De parameter bepaalt of de in een knoop aanwezige subboom ook wordt gekloond al dan niet. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Zend een Event naar het opgegeven [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (synchroon) waarbij de betrokken EventListeners in de juiste volgorde worden aangeroepen. De normale regels voor gebeurtenisverwerking (inclusief de capture‑ en optionele bubbling‑fase) zijn ook van toepassing op handmatig verzonden events met [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Voert door de toepassing gedefinieerde taken uit die verband houden met het vrijgeven, loslaten of opnieuw instellen van niet‑beheerde bronnen. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | Haalt een attribuutwaarde op op basis van de naam. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | Retourneert de attribuutnamen van het element als een array van strings. Als het element geen attributen heeft, wordt een lege array geretourneerd. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | Haalt een attribuutknoop op op basis van de naam. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | Haalt een Attr‑knoop op op basis van de lokale naam en package‑URI. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | Haalt een attribuutwaarde op op basis van de lokale naam en package‑URI. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | Retourneert een [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) object dat alle elementen binnen `element` bevat die alle in het argument opgegeven klassen hebben. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | Retourneert een [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) object dat alle `elements` met een opgegeven tagnaam bevat, in documentvolgorde. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | Retourneert een [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) object dat alle `elements` met een opgegeven lokale naam en pakket‑URI‑String bevat, in documentvolgorde. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Deze methode wordt gebruikt om het ECMAScript-object op te halen. |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | Retourneert true wanneer een attribuut met een opgegeven naam op dit element is gespecificeerd of een standaardwaarde heeft, anders false. |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | Retourneert true wanneer een attribuut met een opgegeven lokale naam en package‑URI op dit element is gespecificeerd of een standaardwaarde heeft, anders false. |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | Retourneert of deze knoop (indien het een element is) attributen heeft |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | De hasChildNodes()-methode van de Node-interface retourneert een booleaanse waarde die aangeeft of de opgegeven [`Node`](../node/) kindnodes heeft of niet. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | De insertBefore()‑methode van de Node‑interface voegt een knoop in vóór een referentieknoop als kind van een opgegeven bovenliggende knoop. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | De isDefaultNamespace()‑methode van de Node‑interface accepteert een package‑URI als argument. Ze retourneert een booleaanse waarde die true is als het package het standaardpackage is op de opgegeven knoop en false anders. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | De isEqualNode()-methode van de [`Node`](../node/) interface test of twee nodes gelijk zijn. Twee nodes zijn gelijk wanneer ze hetzelfde type hebben, dezelfde bepalende kenmerken (voor elementen zou dit hun ID, aantal kinderen, enzovoort zijn), hun attributen overeenkomen, enzovoort. De specifieke set gegevenspunten die moeten overeenkomen varieert afhankelijk van de typen van de nodes. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | De isSameNode()‑methode van de Node‑interface is een legacy‑alias voor de === strikte gelijkheidsoperator. Met andere woorden, ze test of twee knopen identiek zijn (oftewel of ze naar hetzelfde object verwijzen). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | De lookupNamespaceURI()‑methode van de Node‑interface neemt een prefix als parameter en retourneert de package‑URI die eraan gekoppeld is op de opgegeven knoop, indien gevonden (en null indien niet). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | De lookupPrefix()‑methode van de Node‑interface retourneert een String die de prefix voor een opgegeven package‑URI bevat, indien aanwezig, en null indien niet. Wanneer meerdere prefixes mogelijk zijn, wordt de eerste prefix geretourneerd. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Plaatst alle [`Text`](../text/) knooppunten op de volledige diepte van de subboom onder deze Node, inclusief attribuutknooppunten, in een "normale" vorm waarbij alleen de structuur (bijv. `elements`, [`comments`](../comment/), [`processing instructions`](../processinginstruction/), [`CDATA sections`](../cdatasection/), en [`entity references`](../entityreference/)) de [`Text`](../text/) knooppunten scheidt, d.w.z. er zijn geen aangrenzende Text-knooppunten of lege Text-knooppunten. Dit kan worden gebruikt om te garanderen dat de DOM-weergave van een document hetzelfde is als wanneer het zou worden opgeslagen en opnieuw geladen, en is nuttig wanneer bewerkingen (zoals XPointer [XPointer] lookups) die afhankelijk zijn van een specifieke documentboomstructuur, moeten worden gebruikt. Als de parameter "normalize-characters" van de [`DOMConfiguration`](../../com.aspose.html/configuration/) object dat is gekoppeld aan de [`Node.ownerDocument`](../node/ownerdocument/) waar is, zal deze methode ook de tekens van de Text-knooppunten volledig normaliseren. |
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
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Vervangt het kindknooppunt oldChild door newChild in de lijst van kinderen, en retourneert het oldChild-knooppunt. Als newChild een [`DocumentFragment`](../documentfragment/) object is, wordt oldChild vervangen door alle [`DocumentFragment`](../documentfragment/) kinderen, die in dezelfde volgorde worden ingevoegd. Als newChild al in de boom aanwezig is, wordt het eerst verwijderd. |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | Voegt een nieuw attribuut toe. Als er al een attribuut met die naam aanwezig is in het element, wordt de waarde ervan gewijzigd naar de waarde van de parameter. |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | Voegt een nieuw attribuutknooppunt toe. Als er al een attribuut met die naam (nodeName) aanwezig is in het element, wordt het vervangen door het nieuwe. |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | Voegt een nieuw attribuut toe. Als er al een attribuut met die lokale naam en die package‑URI aanwezig is in het element, wordt het vervangen door het nieuwe. |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | Voegt een nieuw attribuut toe. Als er al een attribuut met dezelfde lokale naam en package‑URI aanwezig is op het element, wordt het prefix aangepast naar het prefix‑deel van de qualifiedName, en wordt de waarde aangepast naar de waarde‑parameter. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/#toggleattribute)(String) | Als force niet is opgegeven, "schakelt" het qualifiedName, verwijdert het als het aanwezig is en voegt het toe als het niet aanwezig is. Als force true is, wordt qualifiedName toegevoegd. Als force false is, wordt qualifiedName verwijderd. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/#toggleattribute_1)(String, bool) | Als force niet is opgegeven, "schakelt" het qualifiedName, verwijdert het als het aanwezig is en voegt het toe als het niet aanwezig is. Als force true is, wordt qualifiedName toegevoegd. Als force false is, wordt qualifiedName verwijderd. |
| [toString](../../com.aspose.html.dom/node/toString/)() | Retourneert een String die deze instantie vertegenwoordigt. |

### Zie ook

* class [Node](../node/)
* interface [IChildNode](../ichildnode/)
* interface [IParentNode](../iparentnode/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
