---
title: "Node.ChildNodes"
second_title: "Référence de l'API Aspose.HTML pour Java"
description: "Propriété du Node. La propriété en lecture seule childNodes de l'interface Node renvoie une NodeList dynamique des nœuds enfants de l'élément donné, où le premier nœud enfant reçoit l'index 0. Les nœuds enfants comprennent les éléments, le texte et les commentaires."
type: docs

url: /fr/java/com.aspose.html.dom/node/childnodes/
---
## Node.ChildNodes property

La propriété en lecture seule childNodes de l'interface Node renvoie une [`NodeList`](../../../com.aspose.html.collections/nodelist/) dynamique des nœuds enfants de l'élément donné, où le premier nœud enfant reçoit l'index 0. Les nœuds enfants comprennent les éléments, le texte et les commentaires.

Remarque : le fait que la [`NodeList`](../../../com.aspose.html.collections/nodelist/) soit dynamique signifie que son contenu est modifié chaque fois que de nouveaux enfants sont ajoutés ou supprimés.

```java
public NodeList ChildNodes { get; }
```

### Property Value

Une [`NodeList`](../../../com.aspose.html.collections/nodelist/) dynamique contenant les enfants du nœud.

Remarque : plusieurs appels à childNodes renvoient la même [`NodeList`](../../../com.aspose.html.collections/nodelist/).

## Remarques

Référence:

[DOM Standard](https://dom.spec.whatwg.org/) - defines a platform-neutral model for events, aborting activities, and node trees.[DOM Standard (DOM) # dom-node-childnodes](https://dom.spec.whatwg.org/#dom-node-childnodes).[GitHub](https://github.com/whatwg/dom) - repository hosts the DOM Standard.

### Voir aussi

* class [NodeList](../../../com.aspose.html.collections/nodelist/)
* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
