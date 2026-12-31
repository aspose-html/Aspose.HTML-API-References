---
title: "NodeListT Classe"
second_title: "Référence de l'API Aspose.HTML pour Java"
description: "com.aspose.html.toolkit.markdown.syntax.NodeList1T classe. Implémentation de base du NodeList"
type: docs

url: /fr/java/com.aspose.html.toolkit.markdown.syntax/nodelist-1/
---
## NodeList&lt;T&gt; class

Implémentation de base du NodeList.

```java
public abstract class NodeList<T> : IEnumerable<T>, IWritable
    where T : MarkdownSyntaxNode
```

| Paramètre | Description |
| --- | --- |
| T | Le type T. |

## Propriétés

| Nom | Description |
| --- | --- |
| abstract [getCount](../../com.aspose.html.toolkit.markdown.syntax/nodelist-1/count/) Obtient le nombre de nœuds dans la liste. |

## Méthodes

| Nom | Description |
| --- | --- |
| abstract [Get](../../com.aspose.html.toolkit.markdown.syntax/nodelist-1/get/)(int) | Obtient le nœud à l'index donné. |
| abstract [GetEnumerator](../../com.aspose.html.toolkit.markdown.syntax/nodelist-1/getenumerator/)() | Obtient les nœuds de la collection. |
| [writeTo](../../com.aspose.html.toolkit.markdown.syntax/nodelist-1/writeto/)(TextWriter) | Écrire les nœuds dans le rédacteur de texte. |

### Voir aussi

* interface [IWritable](../iwritable/)
* class [MarkdownSyntaxNode](../markdownsyntaxnode/)
* package [com.aspose.html.toolkit.markdown.syntax](../../com.aspose.html.toolkit.markdown.syntax/)
* package [Aspose.HTML](../../)
