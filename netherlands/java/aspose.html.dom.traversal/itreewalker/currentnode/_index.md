---
title: "ITreeWalker.CurrentNode"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "ITreeWalker property. De node waarop de TreeWalker momenteel is gepositioneerd. Wijzigingen in de DOM‑boom kunnen ervoor zorgen dat de huidige node niet langer wordt geaccepteerd door de bijbehorende filter van de TreeWalker. currentNode kan ook expliciet worden ingesteld op elke node, ongeacht of deze zich binnen de door de root‑node gespecificeerde subboom bevindt of al dan niet wordt geaccepteerd door de filter‑ en whatToShow‑vlaggen. Verdere traversals vinden plaats relatief aan currentNode, zelfs als deze niet deel uitmaakt van de huidige weergave, door de filters toe te passen in de gevraagde richting; als er geen traversals mogelijk zijn, wordt currentNode niet gewijzigd"
type: docs

url: /nl/java/com.aspose.html.dom.traversal/itreewalker/currentnode/
---
## ITreeWalker.CurrentNode property

De knoop waarop de TreeWalker zich momenteel bevindt. Wijzigingen aan de DOM-boom kunnen ertoe leiden dat de huidige knoop niet langer wordt geaccepteerd door het bijbehorende filter van de TreeWalker. currentNode kan ook expliciet worden ingesteld op elke knoop, ongeacht of deze zich binnen de subtree bevindt die door de rootknoop is gespecificeerd of al dan niet wordt geaccepteerd door het filter en de whatToShow‑vlaggen. Verdere traversals gebeuren relatief ten opzichte van currentNode, zelfs als deze niet deel uitmaakt van de huidige weergave, door de filters in de gevraagde richting toe te passen; als er geen traversals mogelijk zijn, wordt currentNode niet gewijzigd.

```java
public Node CurrentNode { get; set; }
```

### Property Value

De huidige knoop.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: Opgeworpen als een poging wordt gedaan om currentNode op null in te stellen. |

### Zie ook

* class [Node](../../../com.aspose.html.dom/node/)
* interface [ITreeWalker](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)
