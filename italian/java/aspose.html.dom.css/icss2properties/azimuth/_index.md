---
title: "ICSS2Properties.Azimuth"
second_title: "Riferimento API Aspose.HTML per Java"
description: "Proprietà ICSS2Properties. L'audio spaziale è una proprietà stilistica importante per la presentazione uditiva. Fornisce un modo naturale per distinguere diverse voci, poiché nella vita reale le persone raramente si trovano tutte nello stesso punto di una stanza."
type: docs

url: /it/java/com.aspose.html.dom.css/icss2properties/azimuth/
---
## ICSS2Properties.Azimuth property

L'audio spaziale è una proprietà stilistica importante per la presentazione uditiva. Fornisce un modo naturale per distinguere diverse voci, come nella vita reale (le persone raramente si trovano tutte nello stesso punto di una stanza).

```java
public String Azimuth { get; set; }
```

### Valore di ritorno

La proprietà azimuth

### Property Value

I valori hanno i seguenti significati:

angolo - La posizione è descritta in termini di un angolo nell'intervallo da '-360deg' a '360deg'. Il valore '0deg' indica direttamente davanti al centro del palco sonoro. '90deg' è a destra, '180deg' dietro, e '270deg' (o, in modo equivalente e più comodo, '-90deg') a sinistra.

lato-sinistro - Stesso di '270deg'. Con 'behind', '270deg'.

estremo-sinistra - Stesso di '300deg'. Con 'behind', '240deg'.

sinistra - Stesso di '320deg'. Con 'behind', '220deg'.

centro-sinistra - Stesso di '340deg'. Con 'behind', '200deg'.

centro - Stesso di '0deg'. Con 'behind', '180deg'.

centro-destra - Stesso di '20deg'. Con 'behind', '160deg'.

destra - Stesso di '40deg'. Con 'behind', '140deg'.

far-right - Uguale a '60deg'. Con 'behind', '120deg'.

right-side - Uguale a '90deg'. Con 'behind', '90deg'.

leftwards - Sposta il suono a sinistra, rispetto all'angolo corrente. Più precisamente, sottrae 20 gradi. L'aritmetica è eseguita modulo 360 gradi. Nota che 'leftwards' è più accuratamente descritta come \"turned counter-clockwise\", poiché sottrae sempre 20 gradi, anche se l'azimut ereditato è già dietro l'ascoltatore (nel qual caso il suono appare effettivamente spostarsi a destra).

rightwards - Sposta il suono a destra, rispetto all'angolo corrente. Più precisamente, aggiunge 20 gradi. Vedi 'leftwards' per l'aritmetica.

### Vedi anche

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
