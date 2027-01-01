---
title: "ICSS2Properties.Volume"
second_title: "Riferimento API Aspose.HTML per Java"
description: "Proprietà ICSS2Properties. Volume si riferisce al volume medio dell'onda. In altre parole, una voce molto modulata a un volume di 50 potrebbe superare di gran lunga tale valore. I valori complessivi sono probabilmente regolabili dall'utente per comfort, ad esempio con un controllo del volume fisico che aumenterebbe proporzionalmente sia il valore 0 sia il valore 100; ciò che fa questa proprietà è regolare la gamma dinamica."
type: docs

url: /it/java/com.aspose.html.dom.css/icss2properties/volume/
---
## ICSS2Properties.Volume property

Volume si riferisce al volume medio dell'onda. In altre parole, una voce molto modulata a un volume di 50 potrebbe superare di gran lunga tale valore. I valori complessivi sono probabilmente regolabili dall'utente per comfort, ad esempio con un controllo del volume fisico (che aumenterebbe proporzionalmente sia il valore 0 sia il valore 100); ciò che fa questa proprietà è regolare la gamma dinamica.

I valori hanno i seguenti significati:

'[number](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-number)' - Qualsiasi numero compreso tra '0' e '100'. '0' rappresenta il livello di volume udibile minimo e 100 corrisponde al livello di comfort massimo.'[percentage](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-percentage)' - I valori percentuali sono calcolati rispetto al valore ereditato e poi limitati all'intervallo '0' a '100'.silent - Nessun suono. Il valore '0' non è sinonimo di 'silent'.x-soft - Uguale a '0'.soft - Uguale a '25'.medium - Uguale a '50'.loud - Uguale a '75'.x-loud - Uguale a '100'.

```java
public String Volume { get; set; }
```

### Valore di ritorno

proprietà volume

### Vedi anche

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
