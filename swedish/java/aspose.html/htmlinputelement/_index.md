---
title: "HTMLInputElement klass"
second_title: "Aspose.HTML för Java API-referens"
description: "com.aspose.html.HTMLInputElement-klass. Formulärkontroll. Beroende på vilken miljö sidan visas i kan värdeegenskapen vara skrivskyddad för filuppladdningstypen. För lösenordstypen kan det faktiska värdet maskeras för att förhindra obehörig användning. Se INPUT-elementdefinitionen i HTML 4.01. Se även Document object Model DOM Level 2 HTML Specification."
type: docs

url: /sv/java/com.aspose.html/htmlinputelement/
---
## HTMLInputElement class

Formulärkontroll. Beroende på den miljö där sidan visas kan egenskapen value vara skrivskyddad för filuppladdnings‑inputtypen. För \"password\"‑inputtypen kan det faktiska värdet maskeras för att förhindra obehörig användning. Se definitionen av INPUT-elementet i [[HTML 4.01](http://www.w3.org/TR/1999/REC-html401-19991224)]. Se även [Document object Model (DOM) Level 2 HTML Specification](http://www.w3.org/TR/2003/REC-DOM-Level-2-HTML-20030109).

```java
public class HTMLInputElement : HTMLElement
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
[getAccept]
[setAccept] A comma-separated list of content types that a server processing this form will handle correctly. See the accept attribute definition in HTML 4.01. |
[getAccessKey]
[setAccessKey] A single character access key to give access to the form control. See the accesskey attribute definition in HTML 4.01. |
[getAlign]
[setAlign] Aligns this object (vertically or horizontally) with respect to its surrounding text. See the align attribute definition in HTML 4.01. This attribute is deprecated in HTML 4.01. |
[getAlt]
[setAlt] Alternate text for user agents not rendering the normal content of this element. See the alt attribute definition in HTML 4.01. |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) En NamedNodeMap som innehåller attributen för denna nod (om den är ett Element) eller null annars. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Den skrivskyddade baseURI‑egenskapen i Node‑gränssnittet returnerar den absoluta bas‑URL:en för dokumentet som innehåller noden. |
[getChecked]
[setChecked] When the `type` attribute of the element has the value "radio" or "checkbox", this represents the current state of the form control, in an interactive user agent. Changes to this attribute change the state of the form control, but do not change the value of the HTML checked attribute of the INPUT element.During the handling of a click event on an input element with a type attribute that has the value "radio" or "checkbox", some implementations may change the value of this property before the event is being dispatched in the document. If the default action of the event is canceled, the value of the property may be changed back to its original value. This means that the value of this property during the handling of click events is implementation dependent. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) Returnerar det aktuella antalet elementnoder som är barn till detta element. 0 om detta element inte har några barnnoder av nodeType 1. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Den skrivskyddade childNodes‑egenskapen i Node‑gränssnittet returnerar en levande [`NodeList`](../../com.aspose.html.collections/nodelist/) av barnnoder för det givna elementet där den första barnnoden får index 0. Barnnoder inkluderar element, text och kommentarer. |
| [getChildren](../../com.aspose.html.dom/element/children/) Returnerar barn‑elementen för det aktuella elementet. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) Returnerar en levande DOMTokenList som innehåller token som erhållits genom att tolka \"class\"‑attributet. |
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
| [getFiles](../../com.aspose.html/htmlinputelement/files/) IDL-attributet files tillåter skript att komma åt elementets valda filer. Vid hämtning, om IDL-attributet gäller, måste det returnera ett FileList-objekt som representerar de aktuellt valda filerna. Samma objekt måste returneras tills listan över valda filer ändras. Om IDL-attributet inte gäller, ska det istället returnera null. [FILEAPI] |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) Den skrivskyddade firstChild‑egenskapen i [`Node`](../../com.aspose.html.dom/node/)‑gränssnittet returnerar nodens första barn i trädet, eller null om noden saknar barn. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) Returnerar den första barn‑elementnoden för detta element. null om detta element inte har några barn‑element. |
[getForm]
[setForm] Returns the `FORM` element containing this control. Returns `null` if this control is not within the context of a form. |
[getId]
[setId] The element's identifier. See the id attribute definition in HTML 4.01. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
[getLang]
[setLang] Language code defined in RFC 1766. See the lang attribute definition in HTML 4.01. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) Den skrivskyddade lastChild‑egenskapen i [`Node`](../../com.aspose.html.dom/node/)‑gränssnittet returnerar nodens sista barn. Om dess förälder är ett element är barnet vanligtvis en elementnod, en textnod eller en kommentarnod. Den returnerar null om det inte finns några barn‑element. |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) Returnerar det sista barn-elementnoden för detta element. null om detta element inte har några barn-element. |
[getList]
[setList] The list attribute is used to identify an element that lists predefined options suggested to the user. If present, its value must be the ID of a datalist element in the same document. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) Returnerar den lokala delen av det kvalificerade namnet för denna nod. För noder av någon annan typ än ELEMENT_NODE och ATTRIBUTE_NODE samt noder skapade med en DOM Level 1‑metod, såsom Document.createElement(), är detta alltid null. |
[getMaxLength]
[setMaxLength] Maximum number of characters for text fields, when `type`has the value "text" or "password". See the maxlength attribute definition in HTML 4.01. |
[getName]
[setName] Form control or object name when submitted with a form. See the name attribute definition in HTML 4.01. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) Paket‑URI:n för denna nod, eller null om den är ospecificerad. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) Returnerar nästa syskon‑elementnod för detta element. null om detta element inte har några element‑syskonnoder som kommer efter detta i dokumentträdet. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) Den skrivskyddade nextSibling‑egenskapen för [`Node`](../../com.aspose.html.dom/node/)‑gränssnittet returnerar noden som omedelbart följer den angivna i deras förälders [`childNodes`](../../com.aspose.html.dom/node/childnodes/), eller returnerar null om den angivna noden är det sista barnet i förälderelementet. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) Namnet på denna nod, beroende på dess typ. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) En kod som representerar typen av det underliggande objektet. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | nodeValue‑egenskapen för [`Node `](../../com.aspose.html.dom/node/)‑gränssnittet returnerar eller sätter värdet för den aktuella noden. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) Den skrivskyddade ownerDocument‑egenskapen för Node‑gränssnittet returnerar nodens översta dokumentobjekt. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) Den skrivskyddade parentElement‑egenskapen för [`Node`](../../com.aspose.html.dom/node/)‑gränssnittet returnerar DOM‑nodens föräldra‑[`Element`](../../com.aspose.html.dom/element/), eller null om noden antingen saknar förälder eller om dess förälder inte är ett DOM‑Element. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Den skrivskyddade parentNode‑egenskapen för Node‑gränssnittet returnerar den angivna nodens förälder i DOM‑trädet. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) Paket‑prefixet för denna nod, eller null om det är ospecificerat. När det är definierat som null har en inställning ingen effekt |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) Returnerar föregående syskon‑elementnod för detta element. null om detta element inte har några element‑syskonnoder som kommer före detta i dokumentträdet. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) Den skrivskyddade previousSibling‑egenskapen för [`Node`](../../com.aspose.html.dom/node/)‑gränssnittet returnerar noden som omedelbart föregår den angivna i dess förälders [`childNodes`](../../com.aspose.html.dom/node/firstchild/)‑lista, eller null om den angivna noden är den första i den listan. |
[getReadOnly]
[setReadOnly] This control is read-only. Relevant only when `type` has the value "text" or "password". See the readonly attribute definition in HTML 4.01. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) Returnerar shadowRoot som lagras på detta element eller null om det är stängt. |
[getSize]
[setSize] Size information. The precise meaning is specific to each type of field. See the size attribute definition in HTML 4.01. @version DOM Level 2 |
[getSrc]
[setSrc] When the `type` attribute has the value "image", this attribute specifies the location of the image to be used to decorate the graphical submit button. See the src attribute definition in HTML 4.01. |
| [getStyle](../../com.aspose.html/htmlelement/style/) Representerar ett stilattribut som tillåter författaren att direkt applicera stilinformation på ett specifikt element. |
[getTabIndex]
[setTabIndex] Index that represents the element's position in the tabbing order. See the tabindex attribute definition in HTML 4.01. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) Namnet på elementet. |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | Detta attribut returnerar textinnehållet för denna nod och dess undernoder. När det är definierat som null har en inställning ingen effekt. Vid inställning tas eventuella barn till noden bort och, om den nya String inte är tom eller null, ersätts den med en enda Text-nod som innehåller den String som detta attribut sätts till. |
[getTitle]
[setTitle] The element's advisory title. See the title attribute definition in HTML 4.01. |
[getType]
[setType] The type of control created (all lower case). See the type attribute definition in HTML 4.01. @version DOM Level 2 |
[getUseMap]
[setUseMap] Use client-side image map. See the usemap attribute definition in HTML 4.01. |
[getValue]
[setValue] When the `type` attribute of the element has the value "text", "file" or "password", this represents the current contents of the corresponding form control, in an interactive user agent. Changing this attribute changes the contents of the form control, but does not change the value of the HTML value attribute of the element. When the `type` attribute of the element has the value "button", "hidden", "submit", "reset", "image", "checkbox" or "radio", this represents the HTML value attribute of the element. See the value attribute definition in HTML 4.01. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | addEventListener()-metoden i [`EventTarget `](../../com.aspose.html.dom/eventtarget/)‑gränssnittet ställer in en funktion som kommer att anropas närhelst det specificerade händelsen levereras till målet. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | addEventListener()-metoden i [EventTarget ](T:com.aspose.html.dom.EventTarget)‑gränssnittet ställer in en funktion som kommer att anropas närhelst den specificerade händelsen levereras till målet. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | addEventListener()-metoden i [EventTarget ](T:com.aspose.html.dom.EventTarget)‑gränssnittet ställer in en funktion som kommer att anropas närhelst den specificerade händelsen levereras till målet. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | appendChild()-metoden i Node‑gränssnittet lägger till en nod i slutet av listan med barn till en angiven föräldranod. Om det givna barnet är en referens till en befintlig nod i dokumentet, flyttar appendChild() den från sin nuvarande position till den nya positionen (det finns inget krav på att ta bort noden från dess föräldranod innan den läggs till i någon annan nod). |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | Skapar ett shadow root och fäster det på det aktuella elementet. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | cloneNode()-metoden i Node‑gränssnittet returnerar en duplikat av noden som metoden anropades på. Dess parameter styr om underträdet som finns i en nod också klonas eller inte. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | cloneNode()-metoden i Node‑gränssnittet returnerar en duplikat av noden som metoden anropades på. Dess parameter styr om underträdet som finns i en nod också klonas eller inte. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Skickar ett Event till det specificerade [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (synkront) och anropar de berörda EventListeners i rätt ordning. De vanliga reglerna för händelsebehandling (inklusive fångst- och valfri bubbelfas) gäller också för händelser som skickas manuellt med [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Utför applikationsdefinierade uppgifter som är kopplade till att frigöra, släppa eller återställa ohanterade resurser. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | Hämtar ett attributvärde efter namn. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | Returnerar attributnamnen för elementet som en Array av Strings. Om elementet saknar attribut returneras en tom array. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | Hämtar en attributnod efter namn. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | Hämtar en Attr-nod efter lokalt namn och paket-URI. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | Hämtar ett attributvärde efter lokalt namn och paket-URI. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | Returnerar [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/)‑objekt som innehåller alla element inom [`element`](../../com.aspose.html.dom/element/) som har alla de klasser som anges i argumentet. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | Returnerar [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/)‑objekt som innehåller alla [`elements`](../../com.aspose.html.dom/element/) med ett givet taggnamn, i dokumentordning. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | Returnerar [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/)‑objekt som innehåller alla [`elements`](../../com.aspose.html.dom/element/) med ett givet lokalt namn och paket‑URI‑sträng i dokumentordning. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Denna metod används för att hämta ECMAScript-objektet. |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | Returnerar true när ett attribut med ett givet namn är specificerat på detta element eller har ett standardvärde, annars false. |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | Returnerar true när ett attribut med ett givet lokalt namn och paket‑URI är specificerat på detta element eller har ett standardvärde, annars false. |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | Returnerar om denna nod (om den är ett element) har några attribut |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | Metoden hasChildNodes() i Node‑gränssnittet returnerar ett booleskt värde som indikerar om den angivna [`Node`](../../com.aspose.html.dom/node/) har barnnoder eller inte. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Metoden insertBefore() i Node‑gränssnittet infogar en nod före en referensnod som ett barn till en angiven föräldranod. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Metoden isDefaultNamespace() i Node‑gränssnittet accepterar ett paket‑URI som argument. Den returnerar ett booleskt värde som är true om paketet är standardpaketet på den angivna noden och false annars. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | Metoden isEqualNode() i [`Node`](../../com.aspose.html.dom/node/)‑gränssnittet testar om två noder är lika. Två noder är lika när de har samma typ, definierande egenskaper (för element skulle detta vara deras ID, antal barn osv.), deras attribut matchar och så vidare. Den specifika uppsättningen av datapunkter som måste matcha varierar beroende på nodernas typer. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Metoden isSameNode() i Node‑gränssnittet är ett äldre alias för den strikta likhetsoperatorn ===. Den testar alltså om två noder är desamma (med andra ord, om de refererar till samma objekt). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Metoden lookupNamespaceURI() i Node‑gränssnittet tar ett prefix som parameter och returnerar paket‑URI:n som är associerad med det på den angivna noden om den finns (annars null). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Metoden lookupPrefix() i Node‑gränssnittet returnerar en String som innehåller prefixet för ett givet paket‑URI, om det finns, annars null. När flera prefix är möjliga returneras det första prefixet. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Placera alla [`Text`](../../com.aspose.html.dom/text/) noder i hela djupet av delträdet under denna Nod, inklusive attributnoder, i ett "normalt" format där endast strukturen (t.ex. [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), och [`entity references`](../../com.aspose.html.dom/entityreference/)) separerar [`Text`](../../com.aspose.html.dom/text/) noder, d.v.s. det finns varken intilliggande Text-noder eller tomma Text-noder. Detta kan användas för att säkerställa att DOM-vyn av ett dokument är densamma som om det sparades och laddades om, och är användbart när operationer (såsom XPointer [XPointer] uppslag) som beror på en viss dokumentträdstruktur ska användas. Om parametern "normalize-characters" för [`DOMConfiguration`](../configuration/) objektet som är bifogat till [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) är sann, kommer denna metod även att fullt normalisera tecknen i Text-noderna. |
| [querySelector](../../com.aspose.html.dom/element/queryselector/)(String) | Returnerar det första Elementet i dokumentet som matchar selektorn |
| [querySelectorAll](../../com.aspose.html.dom/element/queryselectorall/)(String) | Returnerar en NodeList med alla Element i dokumentet som matchar selektorn |
| [remove](../../com.aspose.html.dom/element/remove/)() | Tar bort den här instansen. |
| [removeAttribute](../../com.aspose.html.dom/element/removeattribute/)(String) | Tar bort ett attribut efter namn. |
| [removeAttributeNode](../../com.aspose.html.dom/element/removeattributenode/)(Attr) | Tar bort den angivna attributnoden. |
| [removeAttributeNS](../../com.aspose.html.dom/element/removeattributens/)(String, String) | Tar bort ett attribut efter lokalt namn och paket‑URI. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Metoden removeChild() i Node‑gränssnittet tar bort en barnnod från DOM och returnerar den borttagna noden. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Denna metod möjliggör borttagning av händelselyssnare från händelsemålet. Om en händelselyssnare tas bort från ett mål medan den bearbetar en händelse, kommer den inte att utlösas av de aktuella åtgärderna. Händelselyssnare kan aldrig anropas efter att de har tagits bort. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Denna metod möjliggör borttagning av händelselyssnare från händelsemålet. Om en händelselyssnare tas bort från ett mål medan den bearbetar en händelse, kommer den inte att utlösas av de aktuella åtgärderna. Händelselyssnare kan aldrig anropas efter att de har tagits bort. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Denna metod möjliggör borttagning av händelselyssnare från händelsemålet. Om en händelselyssnare tas bort från ett mål medan den bearbetar en händelse, kommer den inte att utlösas av de aktuella åtgärderna. Händelselyssnare kan aldrig anropas efter att de har tagits bort. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Ersätter barnnoden oldChild med newChild i listan över barn och returnerar oldChild‑noden. Om newChild är ett [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/)‑objekt, ersätts oldChild av alla [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/)‑barn, som infogas i samma ordning. Om newChild redan finns i trädet tas den först bort. |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | Lägger till ett nytt attribut. Om ett attribut med det namnet redan finns i elementet, ändras dess värde till värde‑parametern. |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | Lägger till en ny attributnod. Om ett attribut med det namnet (nodeName) redan finns i elementet, ersätts det med det nya. |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | Lägger till ett nytt attribut. Om ett attribut med det lokala namnet och den paket‑URI redan finns i elementet, ersätts det med det nya. |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | Lägger till ett nytt attribut. Om ett attribut med samma lokala namn och paket‑URI redan finns på elementet, ändras dess prefix till prefixdelen av qualifiedName och dess värde ändras till värde‑parametern. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | Om force inte anges, "växlar" den qualifiedName, tar bort den om den finns och lägger till den om den inte finns. Om force är true, läggs qualifiedName till. Om force är false, tas qualifiedName bort. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | Om force inte anges, "växlar" den qualifiedName, tar bort den om den finns och lägger till den om den inte finns. Om force är true, läggs qualifiedName till. Om force är false, tas qualifiedName bort. |
| [toString](../../com.aspose.html.dom/node/toString/)() | Returnerar en sträng som representerar den här instansen. |

## Händelser

| Namn | Beskrivning |
| --- | --- |
| event [OnAbort](../../com.aspose.html/htmlelement/onabort/) | Hämtar eller anger händelsehanterare för OnAbort‑händelsen. |
| event [OnBlur](../../com.aspose.html/htmlelement/onblur/) | Hämtar eller anger händelsehanterare för OnBlur‑händelsen. |
| event [OnCancel](../../com.aspose.html/htmlelement/oncancel/) | Hämtar eller anger händelsehanterare för OnCancel‑händelsen. |
| event [OnCanplay](../../com.aspose.html/htmlelement/oncanplay/) | Hämtar eller anger händelsehanterare för OnCanplay‑händelsen. |
| event [OnCanPlayThrough](../../com.aspose.html/htmlelement/oncanplaythrough/) | Hämtar eller anger händelsehanterare för OnCanPlayThrough‑händelsen. |
| event [OnChange](../../com.aspose.html/htmlelement/onchange/) | Hämtar eller anger händelsehanterare för OnChange‑händelsen. |
| event [OnClick](../../com.aspose.html/htmlelement/onclick/) | Hämtar eller anger händelsehanterare för OnClick‑händelsen. |
| event [OnCueChange](../../com.aspose.html/htmlelement/oncuechange/) | Hämtar eller anger händelsehanterare för OnCueChange‑händelsen. |
| event [OnDblClick](../../com.aspose.html/htmlelement/ondblclick/) | Hämtar eller anger händelsehanterare för OnDblClick‑händelsen. |
| event [OnDurationChange](../../com.aspose.html/htmlelement/ondurationchange/) | Hämtar eller anger händelsehanterare för OnDurationChange‑händelsen. |
| event [OnEmptied](../../com.aspose.html/htmlelement/onemptied/) | Hämtar eller anger händelsehanterare för OnEmptied‑händelsen. |
| event [OnEnded](../../com.aspose.html/htmlelement/onended/) | Hämtar eller anger händelsehanterare för OnEnded‑händelsen. |
| event [OnError](../../com.aspose.html/htmlelement/onerror/) | Hämtar eller anger händelsehanterare för OnError‑händelsen. |
| event [OnFocus](../../com.aspose.html/htmlelement/onfocus/) | Hämtar eller anger händelsehanterare för OnFocus‑händelsen. |
| event [OnInput](../../com.aspose.html/htmlelement/oninput/) | Hämtar eller anger händelsehanterare för OnInput‑händelsen. |
| event [OnInvalid](../../com.aspose.html/htmlelement/oninvalid/) | Hämtar eller anger händelsehanterare för OnInvalid‑händelsen. |
| event [OnKeyDown](../../com.aspose.html/htmlelement/onkeydown/) | Hämtar eller anger händelsehanterare för OnKeyDown‑händelsen. |
| event [OnKeyPress](../../com.aspose.html/htmlelement/onkeypress/) | Hämtar eller anger händelsehanterare för OnKeyPress‑händelsen. |
| event [OnKeyUp](../../com.aspose.html/htmlelement/onkeyup/) | Hämtar eller anger händelsehanterare för OnKeyUp‑händelsen. |
| event [OnLoad](../../com.aspose.html/htmlelement/onload/) | Hämtar eller anger händelsehanterare för OnLoad‑händelsen. |
| event [OnLoadedData](../../com.aspose.html/htmlelement/onloadeddata/) | Hämtar eller anger händelsehanterare för OnLoadedData‑händelsen. |
| event [OnLoadedMetadata](../../com.aspose.html/htmlelement/onloadedmetadata/) | Hämtar eller anger händelsehanterare för OnLoadedMetadata‑händelsen. |
| event [OnLoadStart](../../com.aspose.html/htmlelement/onloadstart/) | Hämtar eller anger händelsehanterare för OnLoadStart‑händelsen. |
| event [OnMouseDown](../../com.aspose.html/htmlelement/onmousedown/) | Hämtar eller anger händelsehanterare för OnMouseDown‑händelsen. |
| event [OnMouseEnter](../../com.aspose.html/htmlelement/onmouseenter/) | Hämtar eller anger händelsehanterare för OnMouseEnter‑händelsen. |
| event [OnMouseLeave](../../com.aspose.html/htmlelement/onmouseleave/) | Hämtar eller anger händelsehanterare för OnMouseLeave‑händelsen. |
| event [OnMouseMove](../../com.aspose.html/htmlelement/onmousemove/) | Hämtar eller anger händelsehanterare för OnMouseMove‑händelsen. |
| event [OnMouseOut](../../com.aspose.html/htmlelement/onmouseout/) | Hämtar eller anger händelsehanterare för OnMouseOut‑händelsen. |
| event [OnMouseOver](../../com.aspose.html/htmlelement/onmouseover/) | Hämtar eller anger händelsehanterare för OnMouseOver‑händelsen. |
| event [OnMouseUp](../../com.aspose.html/htmlelement/onmouseup/) | Hämtar eller anger händelsehanterare för OnMouseUp‑händelsen. |
| event [OnMouseWheel](../../com.aspose.html/htmlelement/onmousewheel/) | Hämtar eller anger händelsehanterare för OnMouseWheel‑händelsen. |
| event [OnPause](../../com.aspose.html/htmlelement/onpause/) | Hämtar eller anger händelsehanterare för OnPause‑händelsen. |
| event [OnPlay](../../com.aspose.html/htmlelement/onplay/) | Hämtar eller anger händelsehanterare för OnPlay‑händelsen. |
| event [OnPlaying](../../com.aspose.html/htmlelement/onplaying/) | Hämtar eller anger händelsehanterare för OnPlaying‑händelsen. |
| event [OnProgress](../../com.aspose.html/htmlelement/onprogress/) | Hämtar eller anger händelsehanterare för OnProgress‑händelsen. |
| event [OnRateChange](../../com.aspose.html/htmlelement/onratechange/) | Hämtar eller anger händelsehanterare för OnRateChange‑händelsen. |
| event [OnReset](../../com.aspose.html/htmlelement/onreset/) | Hämtar eller anger händelsehanterare för OnReset‑händelsen. |
| event [OnResize](../../com.aspose.html/htmlelement/onresize/) | Hämtar eller anger händelsehanterare för OnResize‑händelsen. |
| event [OnScroll](../../com.aspose.html/htmlelement/onscroll/) | Hämtar eller anger händelsehanterare för OnScroll‑händelsen. |
| event [OnSeeked](../../com.aspose.html/htmlelement/onseeked/) | Hämtar eller anger händelsehanterare för OnSeeked‑händelsen. |
| event [OnSeeking](../../com.aspose.html/htmlelement/onseeking/) | Hämtar eller anger händelsehanterare för OnSeeking‑händelsen. |
| event [OnSelect](../../com.aspose.html/htmlelement/onselect/) | Hämtar eller anger händelsehanterare för OnSelect‑händelsen. |
| event [OnShow](../../com.aspose.html/htmlelement/onshow/) | Hämtar eller anger händelsehanterare för OnShow‑händelsen. |
| event [OnStalled](../../com.aspose.html/htmlelement/onstalled/) | Hämtar eller anger händelsehanterare för OnStalled‑händelsen. |
| event [OnSubmit](../../com.aspose.html/htmlelement/onsubmit/) | Hämtar eller anger händelsehanterare för OnSubmit‑händelsen. |
| event [OnSuspend](../../com.aspose.html/htmlelement/onsuspend/) | Hämtar eller anger händelsehanterare för OnSuspend‑händelsen. |
| event [OnTimeUpdate](../../com.aspose.html/htmlelement/ontimeupdate/) | Hämtar eller anger händelsehanterare för OnTimeUpdate‑händelsen. |
| event [OnToggle](../../com.aspose.html/htmlelement/ontoggle/) | Hämtar eller anger händelsehanterare för OnToggle‑händelsen. |
| event [OnVolumeChange](../../com.aspose.html/htmlelement/onvolumechange/) | Hämtar eller anger händelsehanterare för OnVolumeChange‑händelsen. |
| event [OnWaiting](../../com.aspose.html/htmlelement/onwaiting/) | Hämtar eller anger händelsehanterare för OnWaiting‑händelsen. |

## Exempel

```java
import System;
import System.IO;
import Aspose.Html;
import com.aspose.html.forms;
...
import (var document = new HTMLDocument(inputHtmlPath))
{
	HTMLFormElement formElement = (HTMLFormElement) document.CreateElement("form");
	// Etikettselement - Förnamn
	// <label for=\"fname\">Förnamn:</label><br>
	HTMLLabelElement labelFirstName = (HTMLLabelElement)document.CreateElement("label");
	labelFirstName.For = "fname";
	labelFirstName.InnerHTML = "First name:";
	formElement.AppendChild(labelFirstName);
	formElement.AppendChild(document.CreateElement("br"));

	// Inmatningselement för förnamn
	// <input type=\"text\" id=\"fname\" name=\"fname\"><br>
	HTMLInputElement inputFirstName = (HTMLInputElement)document.CreateElement("input");
	inputFirstName.Type = InputElementType.Text.ToString(); // "text";
	inputFirstName.Id = "fname";
	inputFirstName.Name = "fname";
	formElement.AppendChild(inputFirstName);
	formElement.AppendChild(document.CreateElement("br"));

	// Etikettselement - Efternamn
	// <label for=\"lname\">Efternamn:</label><br>
	HTMLLabelElement labelLastName = (HTMLLabelElement)document.CreateElement("label");
	labelLastName.For = "lname";
	labelLastName.InnerHTML = "Last name:";
	formElement.AppendChild(labelLastName);
	formElement.AppendChild(document.CreateElement("br"));

	// Inmatningselement för efternamn
	// <input type=\"text\" id=\"lname\" name=\"lname\"><br><br>
	HTMLInputElement inputLastName = (HTMLInputElement)document.CreateElement("input");
	inputLastName.Type = InputElementType.Text.ToString(); // "text";
	inputLastName.Id = "lname";
	inputLastName.Name = "lname";
	formElement.AppendChild(inputLastName);
	formElement.AppendChild(document.CreateElement("br"));
	formElement.AppendChild(document.CreateElement("br"));

	// Inmatningselement - Skicka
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

### Se även

* class [HTMLElement](../htmlelement/)
* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
