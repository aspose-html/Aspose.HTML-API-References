---
title: "IXPathResult.SnapshotItem"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "IXPathResult-methode. Retourneert het item op de indexe positie in de snapshotcollectie. Als index groter dan of gelijk aan het aantal knooppunten in de lijst is, retourneert deze methode null. In tegenstelling tot het iteratorresultaat wordt de snapshot niet ongeldig, maar kan deze mogelijk niet overeenkomen met het huidige document als dat is gewijzigd."
type: docs

url: /nl/java/com.aspose.html.dom.xpath/ixpathresult/snapshotitem/
---
## IXPathResult.SnapshotItem method

Retourneert het `index`-de item in de snapshotcollectie. Als `index` groter dan of gelijk is aan het aantal knooppunten in de lijst, retourneert deze methode `null`. In tegenstelling tot het iteratorresultaat wordt de snapshot niet ongeldig, maar kan deze mogelijk niet overeenkomen met het huidige document als het is gewijzigd.

```java
public Node SnapshotItem(int index)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| index | Int32 | Index in de snapshotcollectie. |

### Retourwaarde

Het knooppunt op de `index`e positie in de `NodeList`, of `null` als dat geen geldige index is.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | TYPE_ERR: opgegooid als `resultType` geen `UnorderedNodeSnapshot`-type of `OrderedNodeSnapshot`-type is. |

### Zie ook

* class [Node](../../../com.aspose.html.dom/node/)
* interface [IXPathResult](../)
* package [com.aspose.html.dom.xpath](../../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../../)
