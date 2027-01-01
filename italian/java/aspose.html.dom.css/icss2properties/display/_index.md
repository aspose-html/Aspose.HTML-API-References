---
title: "ICSS2Properties.Display"
second_title: "Riferimento API Aspose.HTML per Java"
description: "Proprietà ICSS2Properties. I valori di questa proprietà hanno i seguenti significati"
type: docs

url: /it/java/com.aspose.html.dom.css/icss2properties/display/
---
## ICSS2Properties.Display property

I valori di questa proprietà hanno i seguenti significati:

block - Questo valore fa sì che un elemento generi un riquadro di blocco principale. inline - Questo valore fa sì che un elemento generi uno o più riquadri inline. list-item - Questo valore fa sì che un elemento (ad es., LI in HTML) generi un riquadro di blocco principale e un riquadro inline di tipo list-item. Per informazioni sulle liste e esempi di formattazione delle liste, consultare la sezione su [lists](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#lists). marker - Questo valore dichiara [generated content](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html) prima o dopo un riquadro come marcatore. Questo valore dovrebbe essere usato solo con gli pseudo-elementi [:before e :after pseudo-elements](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#before-after-content) collegati a elementi di livello blocco. In altri casi, questo valore è interpretato come 'inline'. Consultare la sezione su [markers](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#markers) per ulteriori informazioni. none - Questo valore fa sì che un elemento non generi riquadri nella [formatting structure](https://www.w3.org/TR/1998/REC-CSS2-19980512/intro.html#formatting-structure) (cioè, l'elemento non ha effetto sul layout). Gli elementi discendenti non generano nemmeno riquadri; questo comportamento non può essere sovrascritto impostando la proprietà ['display'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-display) sui discendenti. Si noti che un display di 'none' non crea un riquadro invisibile; non crea alcun riquadro. CSS include meccanismi che consentono a un elemento di generare riquadri nella struttura di formattazione che influenzano la formattazione ma non sono visibili. Consultare la sezione su [visibility](https://www.w3.org/TR/1998/REC-CSS2-19980512/visufx.html#visibility) per i dettagli.

```java
public String Display { get; set; }
```

### Valore di ritorno

proprietà display

### Vedi anche

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
