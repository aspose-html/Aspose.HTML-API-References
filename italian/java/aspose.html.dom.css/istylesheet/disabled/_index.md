---
title: "IStyleSheet.Disabled"
second_title: "Riferimento API Aspose.HTML per Java"
description: "Proprietà IStyleSheet. La proprietà disabled dell'interfaccia StyleSheet determina se il foglio di stile è impedito di essere applicato al documento"
type: docs

url: /it/java/com.aspose.html.dom.css/istylesheet/disabled/
---
## IStyleSheet.Disabled property

La proprietà disabled dell'interfaccia [`StyleSheet`](../) determina se il foglio di stile è impedito di essere applicato al documento.

Un foglio di stile può essere disabilitato impostando manualmente questa proprietà su true o se è un foglio di stile alternativo inattivo. Nota che disabled == false non garantisce che il foglio di stile sia applicato (potrebbe essere rimosso dal documento, ad esempio).

Modificare questo attributo può causare una nuova risoluzione dello stile per il documento. Un foglio di stile si applica solo se è presente sia una definizione di medium appropriata sia l'attributo disabled impostato su false. Quindi, se il media non si applica all'agente utente corrente, l'attributo disabled viene ignorato.

```java
public bool Disabled { get; set; }
```

### Valore di ritorno

L'attributo disabled, al recupero, deve restituire true se il flag disabled è impostato, altrimenti false. All'impostazione, l'attributo disabled deve impostare il flag disabled se il nuovo valore è true, altrimenti rimuovere il flag disabled.

### Property Value

L'attributo disabled, al recupero, deve restituire true se il flag disabled è impostato, altrimenti false. All'impostazione, l'attributo disabled deve impostare il flag disabled se il nuovo valore è true, altrimenti rimuovere il flag disabled.

## Osservazioni

[CSSOM](https://drafts.csswg.org/cssom/) defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.

Riferimento

[CSS Working Group](https://wiki.csswg.org/) - The CSS Working Group is the W3C working group chartered to develop Cascading Style Sheets (CSS).[CSS Object Model (CSSOM)](https://drafts.csswg.org/cssom/) - CSSOM defines APIs (including generic parsing and serialization rules) for Media Queries, Selectors, and of course CSS itself.[CSS Object Model (CSSOM) # dom-stylesheet-disabled](https://drafts.csswg.org/cssom/#dom-stylesheet-disabled) – The CSSOM definition.

### Vedi anche

* interface [IStyleSheet](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
