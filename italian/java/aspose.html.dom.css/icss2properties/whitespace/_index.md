---
title: "ICSS2Properties.WhiteSpace"
second_title: "Riferimento API Aspose.HTML per Java"
description: "Proprietà ICSS2Properties. Questa proprietà dichiara come viene gestito lo spazio bianco all'interno dell'elemento. I valori hanno i seguenti significati"
type: docs

url: /it/java/com.aspose.html.dom.css/icss2properties/whitespace/
---
## ICSS2Properties.WhiteSpace property

Questa proprietà dichiara come lo [spazio bianco](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#whitespace) all'interno dell'elemento viene gestito. I valori hanno i seguenti significati:

normal - Questo valore indica agli user agent di comprimere le sequenze di spazi bianchi e di andare a capo quando necessario per riempire le line box. Interruzioni di linea aggiuntive possono essere create da occorrenze di "\A" nel contenuto generato (ad esempio, per l'elemento BR in HTML).pre - Questo valore impedisce agli user agent di comprimere le sequenze di spazi bianchi. Le linee vengono interrotte solo nei ritorni a capo della sorgente o nelle occorrenze di "\A" nel contenuto generato.nowrap - Questo valore comprime gli spazi bianchi come per 'normal', ma sopprime le interruzioni di linea all'interno del testo, eccetto quelle create da "\A" nel contenuto generato (ad esempio, per l'elemento BR in HTML).

```java
public String WhiteSpace { get; set; }
```

### Valore di ritorno

proprietà white-space

### Vedi anche

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
