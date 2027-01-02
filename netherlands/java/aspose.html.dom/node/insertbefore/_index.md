---
title: "Node.InsertBefore"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "Node-methode. De insertBefore-methode van de Node-interface voegt een knooppunt in vóór een referentieknooppunt als kind van een opgegeven bovenliggend knooppunt."
type: docs

url: /nl/java/com.aspose.html.dom/node/insertbefore/
---
## Node.InsertBefore method

De insertBefore()‑methode van de Node‑interface voegt een knoop in vóór een referentieknoop als kind van een opgegeven bovenliggende knoop.

Als het opgegeven knooppunt al bestaat in het document, verplaatst insertBefore() het van zijn huidige positie naar de nieuwe positie. (Dat wil zeggen, het wordt automatisch verwijderd uit zijn bestaande bovenliggend knooppunt voordat het wordt toegevoegd aan het opgegeven nieuwe bovenliggend knooppunt.)

Dit betekent dat een knooppunt niet op twee locaties van het document tegelijk kan staan.

```java
public Node InsertBefore(Node node, Node child)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| node | Node | Het knooppunt dat moet worden ingevoegd. |
| child | Node | Het knooppunt vóór welk newNode wordt ingevoegd. Als dit null is, wordt newNode aan het einde van de kindknooppunten van het knooppunt ingevoegd. |

### Retourwaarde

Retourneert het toegevoegde kind (tenzij newNode een [`DocumentFragment`](../../documentfragment/) is, in dat geval wordt het lege [`DocumentFragment`](../../documentfragment/) geretourneerd).

### Zie ook

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
