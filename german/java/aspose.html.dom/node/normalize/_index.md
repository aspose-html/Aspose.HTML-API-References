---
title: "Node.Normalize"
second_title: "Aspose.HTML für Java API-Referenz"
description: "Node-Methode. Fügt alle [`Text`](../../text/) Knoten in der vollen Tiefe des Unterbaums unterhalb dieses Nodes, einschließlich Attributknoten, in eine Normalform ein, bei der nur die Struktur, z. B. Elemente, Kommentare, Verarbeitungsanweisungen, CDATA‑Abschnitte und Entity‑Referenzen, die [`Text`](../../text/) Knoten trennt, d. h. es gibt weder benachbarte [`Text`](../../text/) Knoten noch leere [`Text`](../../text/) Knoten. Dies kann verwendet werden, um sicherzustellen, dass die DOM‑Ansicht eines Dokuments dieselbe ist, als wäre sie gespeichert und erneut geladen worden, und ist nützlich, wenn Operationen wie XPointer‑Nachschlagen, die von einer bestimmten Dokumentbaumstruktur abhängen, verwendet werden sollen. Wenn der Parameter normalize-characters des [`DOMConfiguration`](../../../com.aspose.html/configuration/)‑Objekts, das an das [`Node.ownerDocument`](../ownerdocument/) angehängt ist, true ist, normalisiert diese Methode außerdem vollständig die Zeichen der [`Text`](../../text/) Knoten."
type: docs

url: /de/java/com.aspose.html.dom/node/normalize/
---
## Node.Normalize method

Fügt alle [`Text`](../../text/) Knoten in der vollen Tiefe des Unterbaums unterhalb dieses Nodes, einschließlich Attributknoten, in eine „normale“ Form ein, bei der nur die Struktur (z. B. [`elements`](../../element/), [`comments`](../../comment/), [`processing instructions`](../../processinginstruction/), [`CDATA sections`](../../cdatasection/), und [`entity references`](../../entityreference/)) die [`Text`](../../text/) Knoten trennt, d. h. es gibt weder benachbarte Text‑Knoten noch leere Text‑Knoten. Dies kann verwendet werden, um sicherzustellen, dass die DOM‑Ansicht eines Dokuments dieselbe ist, als wäre sie gespeichert und erneut geladen worden, und ist nützlich, wenn Operationen (wie XPointer‑Nachschlagen) verwendet werden, die von einer bestimmten Dokumentbaumstruktur abhängen. Wenn der Parameter "normalize-characters" des [`DOMConfiguration`](../../../com.aspose.html/configuration/) Objekts, das an das [`Node.ownerDocument`](../ownerdocument/) angehängt ist, true ist, normalisiert diese Methode außerdem vollständig die Zeichen der Text‑Knoten.

```java
public void Normalize()
```

### Siehe auch

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
