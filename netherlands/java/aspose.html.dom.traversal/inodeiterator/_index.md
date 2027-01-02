---
title: "INodeIterator-interface"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "com.aspose.html.dom.traversal.INodeIterator interface. Iteratoren worden gebruikt om door een verzameling knooppunten te stappen, bijvoorbeeld de verzameling knooppunten in een NodeList, de documentsubboom die wordt beheerd door een bepaald Node, de resultaten van een query of elke andere verzameling knooppunten. De te itereren verzameling knooppunten wordt bepaald door de implementatie van de NodeIterator. DOM Level 2 specificeert één NodeIterator-implementatie voor documentvolgorde‑traversie van een documentsubboom. Exemplaren van deze iteratoren worden gecreëerd door DocumentTraversal.createNodeIterator aan te roepen."
type: docs

url: /nl/java/com.aspose.html.dom.traversal/inodeiterator/
---
## INodeIterator interface

Iterators worden gebruikt om door een verzameling nodes te stappen, bijv. de verzameling nodes in een NodeList, de document-subboom die wordt beheerd door een specifieke Node, de resultaten van een query, of elke andere verzameling nodes. De te itereren verzameling nodes wordt bepaald door de implementatie van de NodeIterator. DOM Level 2 specificeert een enkele NodeIterator-implementatie voor documentvolgorde-traversie van een document-subboom. Instanties van deze iterators worden gecreëerd door DocumentTraversal .createNodeIterator() aan te roepen.

Zie ook de [Document object Model (DOM) Level 2 Traversal and Range Specification](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113). @since DOM Level 2

```java
public interface INodeIterator : ITraversal
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [getPointerBeforeReferenceNode](../../com.aspose.html.dom.traversal/inodeiterator/pointerbeforereferencenode/) De waarde van deze vlag bepaalt of de kinderen van entiteitsreferatieknooppunten zichtbaar zijn voor de iterator. Als false, worden zij en hun afstammelingen afgewezen. Merk op dat deze afwijzing voorrang heeft boven whatToShow en het filter. Let ook op dat dit momenteel de enige situatie is waarin NodeIterators een volledige subboom kunnen afwijzen in plaats van individuele knooppunten over te slaan. Om een weergave van het document te produceren waarbij entiteitsreferenties zijn uitgeklapt en het entiteitsreferatieknooppunt zelf niet wordt blootgesteld, gebruik de whatToShow‑vlaggen om het entiteitsreferatieknooppunt te verbergen en stel expandEntityReferences in op true bij het maken van de iterator. Om een weergave van het document te produceren met entiteitsreferatieknooppunten maar zonder entiteitsexpansie, gebruik de whatToShow‑vlaggen om het entiteitsreferatieknooppunt weer te geven en stel expandEntityReferences in op false. |
| [getReferenceNode](../../com.aspose.html.dom.traversal/inodeiterator/referencenode/) Het huidige referentieknooppunt. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [detach](../../com.aspose.html.dom.traversal/inodeiterator/detach/)() | Ontkoppelt de NodeIterator van de set waarover deze heeft geïtereerd, waardoor eventuele computationele bronnen worden vrijgegeven en de iterator in de STATUS INVALID wordt geplaatst. Nadat detach is aangeroepen, zullen oproepen naar nextNode of previousNode de uitzondering INVALID_STATE_ERR veroorzaken. |
| [nextNode](../../com.aspose.html.dom.traversal/inodeiterator/nextnode/)() | Retourneert het volgende knooppunt in de set en verschuift de positie van de iterator in de set. Nadat een NodeIterator is aangemaakt, retourneert de eerste oproep van nextNode() het eerste knooppunt in de set. |
| [previousNode](../../com.aspose.html.dom.traversal/inodeiterator/previousnode/)() | Retourneert het vorige knooppunt in de set en verplaatst de positie van de NodeIterator achterwaarts in de set. |

### Zie ook

* interface [ITraversal](../itraversal/)
* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
