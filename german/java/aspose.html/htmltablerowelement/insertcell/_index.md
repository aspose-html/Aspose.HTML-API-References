---
title: "HTMLTableRowElement.InsertCell"
second_title: "Aspose.HTML für Java API-Referenz"
description: "HTMLTableRowElement Methode. Fügt eine leere TD-Zelle in diese Zeile ein. Wenn index -1 ist oder gleich der Anzahl der Zellen, wird die neue Zelle angehängt"
type: docs

url: /de/java/com.aspose.html/htmltablerowelement/insertcell/
---
## HTMLTableRowElement.InsertCell method

Füge eine leere `TD`‑Zelle in diese Zeile ein. Wenn `index` -1 ist oder der Anzahl der Zellen entspricht, wird die neue Zelle angehängt.

```java
public HTMLElement InsertCell(int index)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| index | Int32 | Der Ort, an dem die Zelle eingefügt wird, beginnend bei 0. |

### Rückgabewert

Die neu erstellte Zelle.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | INDEX_SIZE_ERR: Wird ausgelöst, wenn das angegebene `index` größer ist als die Anzahl der Zellen oder wenn das index eine negative Zahl ist, die nicht -1 ist. @version DOM Level 2 |

### Siehe auch

* class [HTMLElement](../../htmlelement/)
* class [HTMLTableRowElement](../)
* package [com.aspose.html](../../../com.aspose.html/)
* package [Aspose.HTML](../../../)
