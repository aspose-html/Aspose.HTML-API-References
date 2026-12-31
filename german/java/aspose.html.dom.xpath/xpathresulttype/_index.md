---
title: "XPathResultType Aufzählung"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.dom.xpath.XPathResultType-Enum. Ein unsigned short, das angibt, welcher Ergebnis‑Typ dies ist. Wenn ein bestimmter Typ angegeben ist, wird das Ergebnis als der entsprechende Typ zurückgegeben, wobei bei Bedarf und Möglichkeit XPath‑Typkonvertierungen verwendet werden."
type: docs

url: /de/java/com.aspose.html.dom.xpath/xpathresulttype/
---
## XPathResultType enumeration

Ein unsigned short, das angibt, welcher Ergebnis‑Typ vorliegt. Wenn ein bestimmter `type` angegeben ist, wird das Ergebnis als entsprechender Typ zurückgegeben, wobei XPath‑Typkonvertierungen verwendet werden, wo dies erforderlich und möglich ist.

```java
public enum XPathResultType
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| Any | `0` | Dieser Code stellt keinen spezifischen Typ dar. Eine Auswertung eines XPath‑Ausdrucks wird niemals diesen Typ erzeugen. Wenn dieser Typ angefordert wird, gibt die Auswertung den Typ zurück, der sich natürlich aus der Auswertung des Ausdrucks ergibt. Wenn das natürliche Ergebnis ein Knotensatz ist, wenn der Typ `Any` angefordert wurde, ist `UnorderedNodeIterator` immer der resultierende Typ. Jede andere Darstellung eines Knotensatzes muss explizit angefordert werden. |
| Number | `1` | Das Ergebnis ist eine Zahl, wie in [XPath 1.0] definiert. Eine Dokumentenänderung macht die Zahl nicht ungültig, kann jedoch bedeuten, dass eine erneute Auswertung nicht dieselbe Zahl liefert. |
| String | `2` | Das Ergebnis ist ein String, wie in [XPath 1.0] definiert. Eine Dokumentenänderung macht den String nicht ungültig, kann jedoch bedeuten, dass der String nicht mehr dem aktuellen Dokument entspricht. |
| Boolean | `3` | Das Ergebnis ist ein Boolean, wie in [XPath 1.0] definiert. Eine Dokumentenänderung macht den Boolean nicht ungültig, kann jedoch bedeuten, dass eine erneute Auswertung nicht denselben Boolean liefert. |
| UnorderedNodeIterator | `4` | Das Ergebnis ist ein Knotensatz, wie in [XPath 1.0] definiert, der iterativ abgerufen wird und möglicherweise keine Knoten in einer bestimmten Reihenfolge liefert. Eine Dokumentenänderung macht die Iteration ungültig. Dies ist der Standardtyp, der zurückgegeben wird, wenn das Ergebnis ein Knotensatz ist und der Typ `Any`‑Typ angefordert wird. |
| OrderedNodeIterator | `5` | Das Ergebnis ist ein Knotensatz, wie in [XPath 1.0] definiert, der iterativ abgerufen wird und dokumentenreihenfolge‑Knoten liefert. Eine Dokumentenänderung macht die Iteration ungültig. |
| UnorderedNodeSnapshot | `6` | Das Ergebnis ist ein Knotensatz, wie in [XPath 1.0] definiert, der als Schnappschuss‑Liste von Knoten abgerufen wird, die möglicherweise nicht in einer bestimmten Reihenfolge stehen. Eine Dokumentenänderung macht den Schnappschuss nicht ungültig, kann jedoch bedeuten, dass eine erneute Auswertung nicht denselben Schnappschuss liefert und die Knoten im Schnappschuss geändert, verschoben oder aus dem Dokument entfernt worden sein können. |
| OrderedNodeSnapshot | `7` | Das Ergebnis ist ein Knotensatz, wie in [XPath 1.0] definiert, der als Schnappschuss‑Liste von Knoten abgerufen wird, die in der ursprünglichen Dokumentenreihenfolge stehen. Eine Dokumentenänderung macht den Schnappschuss nicht ungültig, kann jedoch bedeuten, dass eine erneute Auswertung nicht denselben Schnappschuss liefert und die Knoten im Schnappschuss geändert, verschoben oder aus dem Dokument entfernt worden sein können. |
| AnyUnorderedNode | `8` | Das Ergebnis ist ein Knotensatz, wie in [XPath 1.0] definiert, und wird als einzelner Knoten abgerufen, der `null` sein kann, wenn der Knotensatz leer ist. Eine Dokumentenänderung macht den Knoten nicht ungültig, kann jedoch bedeuten, dass der Ergebnis‑Knoten nicht mehr dem aktuellen Dokument entspricht. Dies ist ein Komfort, der Optimierungen ermöglicht, da die Implementierung stoppen kann, sobald ein beliebiger Knoten im Ergebnis‑Satz gefunden wurde. Wenn im tatsächlichen Ergebnis mehr als ein Knoten vorhanden ist, kann der zurückgegebene einzelne Knoten nicht der erste in Dokumentenreihenfolge sein. |
| FirstOrderedNode | `9` | Das Ergebnis ist ein Knotensatz, wie in [XPath 1.0] definiert, und wird als einzelner Knoten zugänglich sein, der `null` sein kann, wenn der Knotensatz leer ist. Dokumentänderungen machen den Knoten nicht ungültig, können jedoch bedeuten, dass der Ergebnis‑Knoten nicht mehr dem aktuellen Dokument entspricht. Dies ist ein Komfort, der Optimierung ermöglicht, da die Implementierung stoppen kann, sobald der erste Knoten in Dokumentreihenfolge des Ergebnis­satzes gefunden wurde. Wenn mehr als ein Knoten im tatsächlichen Ergebnis vorhanden ist, wird der zurückgegebene einzelne Knoten der erste in Dokumentreihenfolge sein. |

### Siehe auch

* package [com.aspose.html.dom.xpath](../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../)
