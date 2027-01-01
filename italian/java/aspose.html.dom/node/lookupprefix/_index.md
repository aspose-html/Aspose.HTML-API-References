---
title: "Node.LookupPrefix"
second_title: "Riferimento API Aspose.HTML per Java"
description: "Metodo Node. Il metodo lookupPrefix dell'interfaccia Node restituisce una Stringa contenente il prefisso per un determinato URI di pacchetto, se presente, o null se assente. Quando sono possibili più prefissi, viene restituito il primo prefisso."
type: docs

url: /it/java/com.aspose.html.dom/node/lookupprefix/
---
## Node.LookupPrefix method

Il metodo lookupPrefix() dell'interfaccia Node restituisce una String contenente il prefisso per un determinato URI di pacchetto, se presente, e null se non lo è. Quando sono possibili più prefissi, viene restituito il primo prefisso.

```java
public String LookupPrefix(String packageURI)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| packageURI | Stringa | Una stringa contenente il pacchetto per cercare il prefisso. |

### Valore di ritorno

Una stringa contenente il prefisso corrispondente, o null se non è stato trovato alcuno. Se il pacchetto è null, o la stringa è vuota, lookupPrefix() restituisce null.

Se il nodo è un [`DocumentType`](../../documenttype/) o un [`DocumentFragment`](../../documentfragment/), lookupPrefix() restituisce sempre null.

### Vedi anche

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
