---
title: "Node.Normalize"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "Node-methode. Plaatst alle Text nodes in de volledige diepte van de subboom onder deze Node, inclusief attribuut nodes, in een \"normale\" vorm waarbij alleen structuur, bijvoorbeeld elementen, commentaren, verwerkingsinstructies, CDATA‑secties en entiteitsreferenties, Text nodes scheidt, d.w.z. er zijn geen aangrenzende Text nodes noch lege Text nodes. Dit kan worden gebruikt om te garanderen dat de DOM‑weergave van een document hetzelfde is als wanneer het is opgeslagen en opnieuw geladen, en is nuttig wanneer bewerkingen zoals XPointer‑opzoekingen die afhankelijk zijn van een specifieke documentboomstructuur, moeten worden gebruikt. Als de parameter normalize-characters van het DOMConfiguration‑object dat is gekoppeld aan de Node.ownerDocument true is, normaliseert deze methode ook volledig de tekens van de Text nodes."
type: docs

url: /nl/java/com.aspose.html.dom/node/normalize/
---
## Node.Normalize method

Plaatst alle [`Text`](../../text/) nodes in de volledige diepte van de subboom onder deze Node, inclusief attribuut nodes, in een "normale" vorm waarbij alleen structuur (bijv. [`elements`](../../element/), [`comments`](../../comment/), [`processing instructions`](../../processinginstruction/), [`CDATA sections`](../../cdatasection/), en [`entity references`](../../entityreference/)) [`Text`](../../text/) nodes scheidt, d.w.z. er zijn geen aangrenzende Text nodes noch lege Text nodes. Dit kan worden gebruikt om te garanderen dat de DOM‑weergave van een document hetzelfde is als wanneer het is opgeslagen en opnieuw geladen, en is nuttig wanneer bewerkingen (zoals XPointer‑opzoekingen) die afhankelijk zijn van een specifieke documentboomstructuur, moeten worden gebruikt. Als de parameter "normalize-characters" van de [`DOMConfiguration`](../../../com.aspose.html/configuration/) object dat is gekoppeld aan de [`Node.ownerDocument`](../ownerdocument/) true is, zal deze methode ook volledig de tekens van de Text nodes normaliseren.

```java
public void Normalize()
```

### Zie ook

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
