---
title: "INodeIterator.PointerBeforeReferenceNode"
second_title: "Aspose.HTML für Java API-Referenz"
description: "INodeIterator-Eigenschaft. Der Wert dieses Flags bestimmt, ob die Kinder von Entity‑Referenzknoten für den Iterator sichtbar sind. Wenn false, werden sie und ihre Nachkommen abgelehnt. Beachten Sie, dass diese Ablehnung Vorrang vor whatToShow und dem Filter hat. Beachten Sie außerdem, dass dies derzeit die einzige Situation ist, in der NodeIterators einen gesamten Teilbaum ablehnen können, anstatt einzelne Knoten zu überspringen. Um eine Ansicht des Dokuments zu erzeugen, in der Entity‑Referenzen expandiert sind und der Entity‑Referenzknoten selbst nicht sichtbar ist, verwenden Sie die whatToShow‑Flags, um den Entity‑Referenzknoten zu verbergen, und setzen Sie expandEntityReferences beim Erzeugen des Iterators auf true. Um eine Ansicht des Dokuments zu erzeugen, die Entity‑Referenzknoten enthält, aber keine Entity‑Expansion, verwenden Sie die whatToShow‑Flags, um den Entity‑Referenzknoten anzuzeigen, und setzen Sie expandEntityReferences auf false"
type: docs

url: /de/java/com.aspose.html.dom.traversal/inodeiterator/pointerbeforereferencenode/
---
## INodeIterator.PointerBeforeReferenceNode property

Der Wert dieses Flags bestimmt, ob die Kinder von Entity‑Referenzknoten für den Iterator sichtbar sind. Wenn false, werden sie und ihre Nachkommen abgelehnt. Beachten Sie, dass diese Ablehnung Vorrang vor whatToShow und dem Filter hat. Beachten Sie außerdem, dass dies derzeit die einzige Situation ist, in der NodeIterators einen gesamten Teilbaum ablehnen können, anstatt einzelne Knoten zu überspringen. Um eine Ansicht des Dokuments zu erzeugen, in der Entity‑Referenzen expandiert sind und der Entity‑Referenzknoten selbst nicht sichtbar ist, verwenden Sie die whatToShow‑Flags, um den Entity‑Referenzknoten zu verbergen, und setzen Sie expandEntityReferences beim Erzeugen des Iterators auf true. Um eine Ansicht des Dokuments zu erzeugen, die Entity‑Referenzknoten enthält, aber keine Entity‑Expansion, verwenden Sie die whatToShow‑Flags, um den Entity‑Referenzknoten anzuzeigen, und setzen Sie expandEntityReferences auf false.

```java
public bool PointerBeforeReferenceNode { get; }
```

### Property Value

`true` wenn [expand entity references]; andernfalls `false`.

### Siehe auch

* interface [INodeIterator](../)
* package [com.aspose.html.dom.traversal](../../../com.aspose.html.dom.traversal/)
* package [Aspose.HTML](../../../)
