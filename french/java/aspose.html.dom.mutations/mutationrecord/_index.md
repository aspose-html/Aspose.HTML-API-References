---
title: "Classe MutationRecord"
second_title: "Référence de l'API Aspose.HTML pour Java"
description: "classe com.aspose.html.dom.mutations.MutationRecord. Un MutationRecord représente une mutation DOM individuelle. C'est l'objet qui est transmis au MutationObservers MutationCallback"
type: docs

url: /fr/java/com.aspose.html.dom.mutations/mutationrecord/
---
## MutationRecord class

Un MutationRecord représente une mutation DOM individuelle. C'est l'objet qui est transmis au [`MutationObserver`](../mutationobserver/)'s [`MutationCallback`](../mutationcallback/).

```java
public class MutationRecord : DOMObject
```

## Propriétés

| Nom | Description |
| --- | --- |
| [getAddedNodes](../../com.aspose.html.dom.mutations/mutationrecord/addednodes/) Renvoie les nœuds ajoutés. |
| [getAttributeName](../../com.aspose.html.dom.mutations/mutationrecord/attributename/) Renvoie le nom local de l'attribut modifié, et null sinon. |
| [getAttributeNamespace](../../com.aspose.html.dom.mutations/mutationrecord/attributepackage/) Renvoie le package de l'attribut modifié, et null sinon. |
| [getNextSibling](../../com.aspose.html.dom.mutations/mutationrecord/nextsibling/) Renvoie le frère suivant des nœuds ajoutés ou supprimés, ou null. |
| [getOldValue](../../com.aspose.html.dom.mutations/mutationrecord/oldvalue/) La valeur de retour dépend du type. Pour \"attributes\", il s'agit de la valeur de l'attribut modifié avant la modification. Pour \"characterData\", il s'agit des données du nœud modifié avant la modification. Pour \"childList\", il est null. |
| [getPreviousSibling](../../com.aspose.html.dom.mutations/mutationrecord/previoussibling/) Renvoie le frère précédent des nœuds ajoutés ou supprimés, ou null. |
| [getRemovedNodes](../../com.aspose.html.dom.mutations/mutationrecord/removednodes/) Retourne les nœuds supprimés. |
| [getTarget](../../com.aspose.html.dom.mutations/mutationrecord/target/) Retourne le nœud affecté par la mutation, selon le type. Pour "attributes", il s'agit de l'élément dont l'attribut a changé. Pour "characterData", il s'agit du nœud CharacterData. Pour "childList", il s'agit du nœud dont les enfants ont changé. |
| [getType](../../com.aspose.html.dom.mutations/mutationrecord/type/) Retourne "attributes" s'il s'agissait d'une mutation d'attribut, "characterData" s'il s'agissait d'une mutation d'un nœud CharacterData et "childList" s'il s'agissait d'une mutation de l'arbre de nœuds. |

## Méthodes

| Nom | Description |
| --- | --- |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Cette méthode est utilisée pour récupérer l'objet ECMAScript. |

### Voir aussi

* class [DOMObject](../../com.aspose.html.dom/domobject/)
* package [com.aspose.html.dom.mutations](../../com.aspose.html.dom.mutations/)
* package [Aspose.HTML](../../)
