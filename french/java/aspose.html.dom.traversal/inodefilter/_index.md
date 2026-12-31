---
title: "Interface INodeFilter"
second_title: "Référence de l'API Aspose.HTML pour Java"
description: "interface com.aspose.html.dom.traversal.INodeFilter. Les filtres sont des objets qui savent comment filtrer les nœuds. Si un NodeIterator ou un TreeWalker reçoit un NodeFilter, il applique le filtre avant de renvoyer le nœud suivant. Si le filtre indique d'accepter le nœud, la logique de traversée le renvoie ; sinon la traversée recherche le nœud suivant et fait comme si le nœud rejeté n'existait pas."
type: docs

url: /fr/java/com.aspose.html.dom.traversal/inodefilter/
---
## INodeFilter interface

Les filtres sont des objets qui savent comment « filtrer » les nœuds. Si un NodeIterator ou un TreeWalker reçoit un NodeFilter, il applique le filtre avant de renvoyer le nœud suivant. Si le filtre indique d'accepter le nœud, la logique de parcours le renvoie ; sinon, le parcours recherche le nœud suivant et fait comme si le nœud rejeté n'existait pas.

Le DOM ne fournit aucun filtre. NodeFilter n'est qu'une interface que les utilisateurs peuvent implémenter pour fournir leurs propres filtres.

Les NodeFilters n'ont pas besoin de savoir comment traverser d'un nœud à l'autre, ni de connaître la structure de données traversée. Cela rend très facile l'écriture de filtres, car la seule chose qu'ils doivent savoir faire est d'évaluer un seul nœud. Un filtre peut être utilisé avec plusieurs types de traversées différents, favorisant la réutilisation du code.

Voir également le [Document object Model (DOM) Level 2 Traversal and Range Specification](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113). @since DOM Level 2

```java
public interface INodeFilter
```

## Méthodes

| Nom | Description |
| --- | --- |
| [acceptNode](../../com.aspose.html.dom.traversal/inodefilter/acceptnode/)(Node) | Vérifiez si un nœud spécifié est visible dans la vue logique d'un TreeWalker ou d'un NodeIterator. Cette fonction sera appelée par l'implémentation de TreeWalker et de NodeIterator ; elle n'est généralement pas appelée directement depuis le code utilisateur. (Cependant, vous pourriez le faire si vous souhaitiez utiliser le même filtre pour guider la logique de votre propre application.) |

### Voir aussi

* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
