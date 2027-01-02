---
title: "INodeFilter‑interface"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "com.aspose.html.dom.traversal.INodeFilter‑interface. Filters zijn objecten die weten hoe ze knooppunten moeten filteren. Als een NodeIterator of TreeWalker een NodeFilter krijgt, past hij het filter toe voordat hij het volgende knooppunt retourneert. Als het filter aangeeft het knooppunt te accepteren, retourneert de traversallogica het; anders zoekt de traversie naar het volgende knooppunt en doet alsof het afgewezen knooppunt niet bestaat."
type: docs

url: /nl/java/com.aspose.html.dom.traversal/inodefilter/
---
## INodeFilter interface

Filters zijn objecten die weten hoe ze nodes moeten "filteren". Als een NodeIterator of TreeWalker een NodeFilter krijgt, past hij de filter toe voordat hij de volgende node retourneert. Als de filter aangeeft de node te accepteren, retourneert de traversielogica deze; anders zoekt de traversie naar de volgende node en doet alsof de afgewezen node niet bestond.

De DOM biedt geen filters. NodeFilter is slechts een interface die gebruikers kunnen implementeren om hun eigen filters te leveren.

NodeFilters hoeven niet te weten hoe ze van knooppunt naar knooppunt moeten traverseren, noch hoeven ze iets te weten over de datastructuur die wordt doorlopen. Dit maakt het zeer eenvoudig om filters te schrijven, aangezien het enige wat ze moeten weten is hoe ze een enkel knooppunt moeten evalueren. Eén filter kan worden gebruikt met een aantal verschillende soorten traversals, wat codehergebruik stimuleert.

Zie ook de [Document object Model (DOM) Level 2 Traversal and Range Specification](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113). @since DOM Level 2

```java
public interface INodeFilter
```

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [acceptNode](../../com.aspose.html.dom.traversal/inodefilter/acceptnode/)(Node) | Test of een opgegeven knooppunt zichtbaar is in de logische weergave van een TreeWalker of NodeIterator. Deze functie wordt aangeroepen door de implementatie van TreeWalker en NodeIterator; hij wordt normaal niet direct vanuit gebruikerscode aangeroepen. (Hoewel je dit wel kunt doen als je dezelfde filter wilt gebruiken om je eigen toepassingslogica te sturen.) |

### Zie ook

* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
