---
title: "ICSS2Properties.Clear"
second_title: "Riferimento API Aspose.HTML per Java"
description: "Proprietà ICSS2Properties. Questa proprietà indica quali lati delle scatole di un elemento non possono essere adiacenti a una scatola flottante precedente. È possibile che l'elemento stesso abbia discendenti flottanti; la proprietà clear non ha effetto su di essi."
type: docs

url: /it/java/com.aspose.html.dom.css/icss2properties/clear/
---
## ICSS2Properties.Clear property

Questa proprietà indica quali lati della/e scatola/e di un elemento non possono essere adiacenti a una scatola flottante precedente. (È possibile che l'elemento stesso abbia discendenti flottanti; la proprietà 'clear' non ha effetto su di essi.)

Questa proprietà può essere specificata solo per elementi a livello di blocco (inclusi i float). Per le scatole compatte e di tipo run-in, questa proprietà si applica alla scatola a blocco finale a cui appartiene la scatola compatta o run-in.

I valori hanno i seguenti significati quando applicati a scatole a blocco non flottanti:

left - Il margine superiore della scatola generata è aumentato sufficientemente perché il bordo superiore sia al di sotto del bordo esterno inferiore di qualsiasi scatola flottante a sinistra derivata da elementi precedenti nel documento sorgente.right - Il margine superiore della scatola generata è aumentato sufficientemente perché il bordo superiore sia al di sotto del bordo esterno inferiore di qualsiasi scatola flottante a destra derivata da elementi precedenti nel documento sorgente.both - La scatola generata è spostata al di sotto di tutte le scatole flottanti degli elementi precedenti nel documento sorgente..none - Nessuna restrizione sulla posizione della scatola rispetto ai float.

```java
public String Clear { get; set; }
```

### Valore di ritorno

proprietà clear

### Vedi anche

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
