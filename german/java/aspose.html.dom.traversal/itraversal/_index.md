---
title: "ITraversal Schnittstelle"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.dom.traversal.ITraversal Schnittstelle. Iteratoren werden verwendet, um durch eine Menge von Knoten zu schritteln, z. b. die Menge von Knoten in einer NodeList, das Dokument-Teilbaum, der von einem bestimmten Node gesteuert wird, die Ergebnisse einer Abfrage oder jede andere Knotengruppe. Die zu iterierende Knotengruppe wird durch die Implementierung des NodeIterator bestimmt. DOM Level 2 spezifiziert eine einzelne NodeIterator-Implementierung für die dokumentreihenfolge Traversierung eines Dokument-Teilbaums. Instanzen dieser Iteratoren werden erzeugt, indem DocumentTraversal.createNodeIterator aufgerufen wird."
type: docs

url: /de/java/com.aspose.html.dom.traversal/itraversal/
---
## ITraversal interface

Iteratoren werden verwendet, um durch eine Menge von Knoten zu schritteln, z. B. die Menge von Knoten in einer NodeList, das Dokumentunterbaum, der von einem bestimmten Node gesteuert wird, die Ergebnisse einer Abfrage oder jede andere Knotenmengen. Die zu iterierende Knotenmengen wird durch die Implementierung des NodeIterator bestimmt. DOM Level 2 spezifiziert eine einzelne NodeIterator-Implementierung für die Dokumentreihenfolge-Durchlauf eines Dokumentunterbaums. Instanzen dieser Iteratoren werden durch Aufruf von DocumentTraversal .createNodeIterator() erstellt.

Siehe auch das [Document object Model (DOM) Level 2 Traversal and Range Specification](http://www.w3.org/TR/2000/REC-DOM-Level-2-Traversal-Range-20001113). @since DOM Level 2

```java
public interface ITraversal : IDisposable
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [getFilter](../../com.aspose.html.dom.traversal/itraversal/filter/) Der zum Filtern von Knoten verwendete NodeFilter. |
| [getRoot](../../com.aspose.html.dom.traversal/itraversal/root/) Der Wurzelknoten des NodeIterator, wie beim Erstellen angegeben. |
| [getWhatToShow](../../com.aspose.html.dom.traversal/itraversal/whattoshow/) Dieses Attribut bestimmt, welche Knotentypen über den Iterator bereitgestellt werden. Der verfügbare Satz von Konstanten ist im NodeFilter-Interface definiert. Knoten, die von whatToShow nicht akzeptiert werden, werden übersprungen, aber ihre Kinder können weiterhin berücksichtigt werden. Beachten Sie, dass dieses Überspringen Vorrang vor dem Filter hat, falls vorhanden. |

### Siehe auch

* package [com.aspose.html.dom.traversal](../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../)
