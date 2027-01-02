---
title: "IElementTraversal Interface"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "com.aspose.html.dom.traversal.IElementTraversal interface. De ElementTraversal interface is een set van alleen-lezen attributen die een auteur in staat stelt om gemakkelijk tussen elementen in een document te navigeren. In conforme implementaties van Element Traversal moeten alle objecten die Element implementeren ook de ElementTraversal interface implementeren"
type: docs

url: /nl/java/com.aspose.html.dom.traversal/ielementtraversal/
---
## IElementTraversal interface

De ElementTraversal-interface is een set van alleen-lezen attributen die een auteur in staat stellen gemakkelijk tussen elementen in een document te navigeren. In conforme implementaties van Element Traversal moeten alle objecten die Element implementeren ook de ElementTraversal-interface implementeren.

```java
public interface IElementTraversal
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [getChildElementCount](../../com.aspose.html.dom.traversal/ielementtraversal/childelementcount/) Retourneert het huidige aantal elementknooppunten die kinderen zijn van dit element. 0 als dit element geen kindknooppunten heeft die van nodeType 1 zijn. |
| [getFirstElementChild](../../com.aspose.html.dom.traversal/ielementtraversal/firstelementchild/) Retourneert het eerste kind-elementknooppunt van dit element. null als dit element geen kindelementen heeft. |
| [getLastElementChild](../../com.aspose.html.dom.traversal/ielementtraversal/lastelementchild/) Retourneert het laatste kind-elementknooppunt van dit element. null als dit element geen kindelementen heeft. |
| [getNextElementSibling](../../com.aspose.html.dom.traversal/ielementtraversal/nextelementsibling/) Retourneert het volgende broeder-elementknooppunt van dit element. null als dit element geen elementbroederknooppunten heeft die na dit knooppunt komen in de documentboom. |
| [getPreviousElementSibling](../../com.aspose.html.dom.traversal/ielementtraversal/previouselementsibling/) Retourneert het vorige broeder-elementknooppunt van dit element. null als dit element geen elementbroederknooppunten heeft die vóór dit knooppunt komen in de documentboom. |

### Zie ook

* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
