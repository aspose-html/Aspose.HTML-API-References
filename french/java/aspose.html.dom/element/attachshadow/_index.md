---
title: "Element.AttachShadow"
second_title: "Référence de l'API Aspose.HTML pour Java"
description: "Méthode de l'Element. Crée un shadow root et l'attache à l'élément actuel"
type: docs

url: /fr/java/com.aspose.html.dom/element/attachshadow/
---
## Element.AttachShadow method

Crée une racine d'ombre et l'attache à l'élément actuel.

```java
public ShadowRoot AttachShadow(ShadowRootMode mode)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| mode | ShadowRootMode | Mode dans lequel le shadow root sera créé. |

### Valeur de retour

Créé [`ShadowRoot`](../../shadowroot/).

### Exceptions

| exception | condition |
| --- | --- |
| Erreur | NotSupportedError: L'Element ne prend pas en charge l'arbre d'ombre. |
| Erreur | InvalidStateError : l’élément possède déjà un arbre d’ombre. |

### Voir aussi

* class [ShadowRoot](../../shadowroot/)
* enum [ShadowRootMode](../../shadowrootmode/)
* class [Element](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
