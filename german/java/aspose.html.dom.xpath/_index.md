---
title: "com.aspose.html.dom.xpath"
second_title: "Aspose.HTML für Java API-Referenz"
description: "Das Paket enthält Methoden zum Navigieren durch Elemente und Attribute in einem XML‑Dokument"
type: docs

url: /de/java/com.aspose.html.dom.xpath/
---
Das Paket enthält Methoden, um durch Elemente und Attribute in einem XML‑Dokument zu navigieren.

## Schnittstellen

| Schnittstelle | Beschreibung |
| --- | --- |
| [IXPathEvaluator](./ixpathevaluator/) | Die Auswertung von XPath‑Ausdrücken wird bereitgestellt von [`IXPathEvaluator`](../com.aspose.html.dom.xpath/ixpathevaluator/). |
| [IXPathExpression](./ixpathexpression/) | Die Schnittstelle `XPathExpression` stellt einen geparsten und aufgelösten XPath‑Ausdruck dar. |
| [IXPathNamespace](./ixpathpackage/) | Die Schnittstelle XPathNamespace wird von XPathResult‑Schnittstellen zurückgegeben, um den XPath‑Paket‑Knotentyp zu repräsentieren, der im DOM fehlt. |
| [IXPathNSResolver](./ixpathnsresolver/) | Die Schnittstelle `XPathNSResolver` erlaubt es, dass `prefix`‑Zeichenketten im Ausdruck korrekt an `packageURI`‑Zeichenketten gebunden werden. [`IXPathEvaluator`](../com.aspose.html.dom.xpath/ixpathevaluator/) kann aus einem Knoten eine Implementierung von [`IXPathNSResolver`](../com.aspose.html.dom.xpath/ixpathnsresolver/) erstellen, oder die Schnittstelle kann von jeder Anwendung implementiert werden. |
| [IXPathResult](./ixpathresult/) | Die Schnittstelle `XPathResult` stellt das Ergebnis der Auswertung eines XPath 1.0‑Ausdrucks im Kontext eines bestimmten Knotens dar. Da die Auswertung eines XPath‑Ausdrucks zu verschiedenen Ergebnistypen führen kann, ermöglicht dieses Objekt das Erkennen und Manipulieren des Typs und des Werts des Ergebnisses. |
## Aufzählung

| Aufzählung | Beschreibung |
| --- | --- |
| [XPathResultType](./xpathresulttype/) | Ein unsigned short, das angibt, welcher Ergebnis‑Typ vorliegt. Wenn ein bestimmter `type` angegeben ist, wird das Ergebnis als entsprechender Typ zurückgegeben, wobei XPath‑Typkonvertierungen verwendet werden, wo dies erforderlich und möglich ist. |
