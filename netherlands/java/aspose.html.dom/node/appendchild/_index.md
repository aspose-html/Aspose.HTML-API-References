---
title: "Node.AppendChild"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "Node-methode. De appendChild-methode van de Node-interface voegt een knooppunt toe aan het einde van de lijst met kinderen van een opgegeven bovenliggend knooppunt. Als het opgegeven kind een verwijzing is naar een bestaand knooppunt in het document, verplaatst appendChild het van zijn huidige positie naar de nieuwe positie; er is geen vereiste om het knooppunt eerst uit zijn bovenliggend knooppunt te verwijderen voordat het aan een ander knooppunt wordt toegevoegd."
type: docs

url: /nl/java/com.aspose.html.dom/node/appendchild/
---
## Node.AppendChild method

De appendChild()‑methode van de Node‑interface voegt een knoop toe aan het einde van de lijst met kinderen van een opgegeven bovenliggende knoop. Als het opgegeven kind een verwijzing is naar een bestaande knoop in het document, verplaatst appendChild() deze van zijn huidige positie naar de nieuwe positie (er is geen vereiste om de knoop uit zijn bovenliggende knoop te verwijderen voordat hij aan een andere knoop wordt toegevoegd).

Dit betekent dat een knooppunt niet op twee plaatsen in het document tegelijk kan staan. Dus als het knooppunt al een bovenliggend knooppunt heeft, wordt het eerst verwijderd en vervolgens op de nieuwe positie ingevoegd. De [`Node.cloneNode()`](../clonenode/)‑methode kan worden gebruikt om een kopie van het knooppunt te maken voordat het onder het nieuwe bovenliggend knooppunt wordt ingevoegd. Kopieën gemaakt met [`cloneNode`](../clonenode/) worden niet automatisch gesynchroniseerd.

```java
public Node AppendChild(Node node)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| node | Node | Het knooppunt dat moet worden toegevoegd aan het opgegeven bovenliggende knooppunt (meestal een element). |

### Retourwaarde

Een Node die het toegevoegde kind (aChild) is, behalve wanneer aChild een [`DocumentFragment`](../../documentfragment/) is, in dat geval wordt het lege [`DocumentFragment`](../../documentfragment/) geretourneerd.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| [dOMException](../../domexception/) | Wordt gegooid wanneer de beperkingen van de DOM-boom worden geschonden. |

### Zie ook

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
