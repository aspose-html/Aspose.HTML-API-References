---
title: "ICSS2Properties.Size"
second_title: "Riferimento API Aspose.HTML per Java"
description: "Proprietà ICSS2Properties. Questa proprietà specifica la dimensione e l'orientamento di una page box"
type: docs

url: /it/java/com.aspose.html.dom.css/icss2properties/size/
---
## ICSS2Properties.Size property

Questa proprietà specifica la dimensione e l'orientamento di una page box.

La dimensione di una page box può essere sia \"absolute\" (dimensione fissa) sia \"relative\" (scalabile, cioè adattabile alle dimensioni disponibili del foglio). Le page box relative consentono agli user agent di scalare un documento e di utilizzare al meglio la dimensione di destinazione.

Tre valori per la proprietà ['size'](https://www.w3.org/TR/1998/REC-CSS2-19980512/page.html#propdef-size) creano una page box relativa:

auto - La page box sarà impostata alla dimensione e all'orientamento del foglio di destinazione. landscape - Sovrascrive l'orientamento del bersaglio. La page box ha la stessa dimensione del bersaglio, e i lati più lunghi sono orizzontali. portrait - Sovrascrive l'orientamento del bersaglio. La page box ha la stessa dimensione del bersaglio, e i lati più corti sono orizzontali.

```java
public String Size { get; set; }
```

### Valore di ritorno

proprietà size

### Vedi anche

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
