---
title: "Attr‑klass"
second_title: "Aspose.HTML för Java API-referens"
description: "com.aspose.html.dom.Attr‑klass. Attr‑gränssnittet representerar ett attribut i ett Element‑objekt. Vanligtvis definieras de tillåtna värdena för attributet i ett schema som är kopplat till dokumentet."
type: docs

url: /sv/java/com.aspose.html.dom/attr/
---
## Attr class

Attr-gränssnittet representerar ett attribut i ett Element-objekt. Vanligtvis definieras de tillåtna värdena för attributet i ett schema som är associerat med dokumentet.

```java
public sealed class Attr : Node
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) Den skrivskyddade baseURI‑egenskapen i Node‑gränssnittet returnerar den absoluta bas‑URL:en för dokumentet som innehåller noden. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) Den skrivskyddade childNodes‑egenskapen i Node‑gränssnittet returnerar en levande [`NodeList`](../../com.aspose.html.collections/nodelist/) av barnnoder för det givna elementet där den första barnnoden får index 0. Barnnoder inkluderar element, text och kommentarer. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) Den skrivskyddade firstChild‑egenskapen i [`Node`](../node/)‑gränssnittet returnerar nodens första barn i trädet, eller null om noden saknar barn. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) Den skrivskyddade lastChild‑egenskapen i [`Node`](../node/)‑gränssnittet returnerar nodens sista barn. Om dess förälder är ett element är barnet vanligtvis ett element‑nod, ett text‑nod eller ett kommentars‑nod. Den returnerar null om det inte finns några barn‑element. |
| [getLocalName](../../com.aspose.html.dom/attr/localname/) Returnerar den lokala delen av det kvalificerade namnet för denna nod. För noder av någon annan typ än ELEMENT_NODE och ATTRIBUTE_NODE samt noder skapade med en DOM‑Level‑1‑metod, såsom Document.createElement(), är detta alltid null. |
| [getName](../../com.aspose.html.dom/attr/name/) Returnerar namnet på detta attribut. |
| [getNamespaceURI](../../com.aspose.html.dom/attr/packageuri/) Paket‑URI:n för denna nod, eller null om den är ospecificerad. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) Den skrivskyddade nextSibling‑egenskapen i [`Node`](../node/)‑gränssnittet returnerar noden som omedelbart följer den angivna i deras förälders [`childNodes`](../node/childnodes/), eller returnerar null om den angivna noden är det sista barnet i förälderelementet. |
| [getNodeName](../../com.aspose.html.dom/attr/nodename/) Namnet på denna nod, beroende på dess typ. |
| [getNodeType](../../com.aspose.html.dom/attr/nodetype/) En kod som representerar typen av det underliggande objektet. |
| [nodeValue](../../com.aspose.html.dom/attr/nodevalue/) { get; set; } | Värdet på denna nod, beroende på dess typ. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) Den skrivskyddade ownerDocument‑egenskapen för Node‑gränssnittet returnerar nodens översta dokumentobjekt. |
| [getOwnerElement](../../com.aspose.html.dom/attr/ownerelement/) Det Element‑nod som detta attribut är knutet till, eller null om attributet inte används. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) Den skrivskyddade parentElement‑egenskapen i [`Node`](../node/)‑gränssnittet returnerar DOM‑nodens föräldra‑[`Element`](../element/), eller null om noden saknar förälder eller om dess förälder inte är ett DOM‑Element. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) Den skrivskyddade parentNode‑egenskapen för Node‑gränssnittet returnerar den angivna nodens förälder i DOM‑trädet. |
| [getPrefix](../../com.aspose.html.dom/attr/prefix/) Paket‑prefixet för denna nod, eller null om det är ospecificerat. När det är definierat som null har en ändring ingen effekt |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) Den skrivskyddade previousSibling‑egenskapen för [`Node`](../node/)‑gränssnittet returnerar noden som omedelbart föregår den angivna i dess förälders [`childNodes`](../node/firstchild/)‑lista, eller null om den angivna noden är den första i listan. |
| [getSpecified](../../com.aspose.html.dom/attr/specified/) Sant om detta attribut explicit tilldelades ett värde i instansdokumentet, falskt annars. |
| [textContent](../../com.aspose.html.dom/attr/textcontent/) { get; set; } | Detta attribut returnerar textinnehållet för denna nod och dess undernoder. När det är definierat som null har en inställning ingen effekt. Vid inställning tas eventuella barn till noden bort och, om den nya String inte är tom eller null, ersätts den med en enda Text-nod som innehåller den String som detta attribut sätts till. |
[getValue]
[setValue] On retrieval, the value of the attribute is returned as a String. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | addEventListener()-metoden för [`EventTarget `](../eventtarget/)‑gränssnittet ställer in en funktion som kommer att anropas varje gång den angivna händelsen levereras till målet. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | addEventListener()-metoden i [EventTarget ](T:com.aspose.html.dom.EventTarget)‑gränssnittet ställer in en funktion som kommer att anropas närhelst den specificerade händelsen levereras till målet. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | addEventListener()-metoden i [EventTarget ](T:com.aspose.html.dom.EventTarget)‑gränssnittet ställer in en funktion som kommer att anropas närhelst den specificerade händelsen levereras till målet. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | appendChild()-metoden i Node‑gränssnittet lägger till en nod i slutet av listan med barn till en angiven föräldranod. Om det givna barnet är en referens till en befintlig nod i dokumentet, flyttar appendChild() den från sin nuvarande position till den nya positionen (det finns inget krav på att ta bort noden från dess föräldranod innan den läggs till i någon annan nod). |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | cloneNode()-metoden i Node‑gränssnittet returnerar en duplikat av noden som metoden anropades på. Dess parameter styr om underträdet som finns i en nod också klonas eller inte. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | cloneNode()-metoden i Node‑gränssnittet returnerar en duplikat av noden som metoden anropades på. Dess parameter styr om underträdet som finns i en nod också klonas eller inte. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Skickar ett Event till det specificerade [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/), (synkront) och anropar de berörda EventListeners i rätt ordning. De vanliga reglerna för händelsebehandling (inklusive fångst- och valfri bubbelfas) gäller också för händelser som skickas manuellt med [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Utför applikationsdefinierade uppgifter som är kopplade till att frigöra, släppa eller återställa ohanterade resurser. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Denna metod används för att hämta ECMAScript-objektet. |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | hasChildNodes()-metoden för Node‑gränssnittet returnerar ett booleskt värde som indikerar om den givna [`Node`](../node/) har barnnoder eller inte. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | Metoden insertBefore() i Node‑gränssnittet infogar en nod före en referensnod som ett barn till en angiven föräldranod. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | Metoden isDefaultNamespace() i Node‑gränssnittet accepterar ett paket‑URI som argument. Den returnerar ett booleskt värde som är true om paketet är standardpaketet på den angivna noden och false annars. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | isEqualNode()-metoden för [`Node`](../node/)‑gränssnittet testar om två noder är lika. Två noder är lika när de har samma typ, definierande egenskaper (för element skulle detta vara deras ID, antal barn osv.), deras attribut matchar, och så vidare. Den specifika uppsättningen av datapunkter som måste matcha varierar beroende på nodernas typer. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | Metoden isSameNode() i Node‑gränssnittet är ett äldre alias för den strikta likhetsoperatorn ===. Den testar alltså om två noder är desamma (med andra ord, om de refererar till samma objekt). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | Metoden lookupNamespaceURI() i Node‑gränssnittet tar ett prefix som parameter och returnerar paket‑URI:n som är associerad med det på den angivna noden om den finns (annars null). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | Metoden lookupPrefix() i Node‑gränssnittet returnerar en String som innehåller prefixet för ett givet paket‑URI, om det finns, annars null. När flera prefix är möjliga returneras det första prefixet. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Placera alla [`Text`](../text/)‑noder i hela djupet av delträdet under denna Node, inklusive attributnoder, i ett \"normalt\" format där endast strukturen (t.ex. [`elements`](../element/), [`comments`](../comment/), [`processing instructions`](../processinginstruction/), [`CDATA sections`](../cdatasection/), och [`entity references`](../entityreference/)) separerar [`Text`](../text/)‑noder, d.v.s. det finns varken intilliggande Text‑noder eller tomma Text‑noder. Detta kan användas för att säkerställa att DOM‑vyn av ett dokument är densamma som om det sparades och laddades om, och är användbart när operationer (såsom XPointer‑uppslagningar) som beror på en viss dokumentträdstruktur ska användas. Om parametern \"normalize-characters\" för [`DOMConfiguration`](../../com.aspose.html/configuration/)‑objektet som är bifogat till [`Node.ownerDocument`](../node/ownerdocument/) är sann, kommer denna metod också att fullständigt normalisera tecknen i Text‑noderna. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | Metoden removeChild() i Node‑gränssnittet tar bort en barnnod från DOM och returnerar den borttagna noden. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Denna metod möjliggör borttagning av händelselyssnare från händelsemålet. Om en händelselyssnare tas bort från ett mål medan den bearbetar en händelse, kommer den inte att utlösas av de aktuella åtgärderna. Händelselyssnare kan aldrig anropas efter att de har tagits bort. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Denna metod möjliggör borttagning av händelselyssnare från händelsemålet. Om en händelselyssnare tas bort från ett mål medan den bearbetar en händelse, kommer den inte att utlösas av de aktuella åtgärderna. Händelselyssnare kan aldrig anropas efter att de har tagits bort. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Denna metod möjliggör borttagning av händelselyssnare från händelsemålet. Om en händelselyssnare tas bort från ett mål medan den bearbetar en händelse, kommer den inte att utlösas av de aktuella åtgärderna. Händelselyssnare kan aldrig anropas efter att de har tagits bort. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Ersätter barnnoden oldChild med newChild i listan av barn och returnerar oldChild‑noden. Om newChild är ett [`DocumentFragment`](../documentfragment/)‑objekt ersätts oldChild av alla [`DocumentFragment`](../documentfragment/)‑barn, som infogas i samma ordning. Om newChild redan finns i trädet tas den först bort. |
| [toString](../../com.aspose.html.dom/node/toString/)() | Returnerar en sträng som representerar den här instansen. |

### Se även

* class [Node](../node/)
* package [com.aspose.html.dom](../../com.aspose.html.dom/)
* package [Aspose.HTML](../../)
