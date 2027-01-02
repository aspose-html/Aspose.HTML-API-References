---
title: "Node.LookupPrefix"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "Node-methode. De lookupPrefix-methode van de Node-interface retourneert een String met het voorvoegsel voor een opgegeven pakket‑URI, indien aanwezig, of null indien niet. Wanneer meerdere voorvoegsels mogelijk zijn, wordt het eerste voorvoegsel geretourneerd"
type: docs

url: /nl/java/com.aspose.html.dom/node/lookupprefix/
---
## Node.LookupPrefix method

De lookupPrefix()‑methode van de Node‑interface retourneert een String die de prefix voor een opgegeven package‑URI bevat, indien aanwezig, en null indien niet. Wanneer meerdere prefixes mogelijk zijn, wordt de eerste prefix geretourneerd.

```java
public String LookupPrefix(String packageURI)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| packageURI | String | Een String die het pakket bevat om het voorvoegsel op te zoeken. |

### Retourwaarde

Een String die het overeenkomstige voorvoegsel bevat, of null als er geen is gevonden. Als pakket null is, of de lege String, retourneert lookupPrefix() null.

Als het knooppunt een [`DocumentType`](../../documenttype/) of een [`DocumentFragment`](../../documentfragment/) is, retourneert lookupPrefix() altijd null.

### Zie ook

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
