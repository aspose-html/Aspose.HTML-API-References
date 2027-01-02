---
title: "ICSS2Properties.UnicodeBidi"
second_title: "Referencia de la API de Aspose.HTML para Java"
description: "propiedad ICSS2Properties. Los valores de esta propiedad tienen los siguientes significados"
type: docs

url: /es/java/com.aspose.html.dom.css/icss2properties/unicodebidi/
---
## ICSS2Properties.UnicodeBidi property

Los valores de esta propiedad tienen los siguientes significados:

normal - El elemento no abre un nivel adicional de incrustación con respecto al algoritmo bidireccional. Para los elementos de nivel en línea, el reordenamiento implícito funciona a través de los límites de los elementos.embed - Si el elemento es de nivel en línea, este valor abre un nivel adicional de incrustación con respecto al algoritmo bidireccional. La dirección de este nivel de incrustación se indica mediante la propiedad ['direction'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-direction). Dentro del elemento, el reordenamiento se realiza implícitamente. Esto corresponde a añadir un LRE (U+202A; para 'direction: ltr') o RLE (U+202B; para 'direction: rtl') al inicio del elemento y un PDF (U+202C) al final del elemento.bidi-override - Si el elemento es de nivel en línea o un elemento de nivel de bloque que contiene solo elementos de nivel en línea, esto crea una sobrescritura. Esto significa que dentro del elemento, el reordenamiento se realiza estrictamente en secuencia según la propiedad ['direction'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-direction); se ignora la parte implícita del algoritmo bidireccional. Esto corresponde a añadir un LRO (U+202D; para 'direction: ltr') o RLO (U+202E; para 'direction: rtl') al inicio del elemento y un PDF (U+202C) al final del elemento.

```java
public String UnicodeBidi { get; set; }
```

### Valor de retorno

propiedad unicode-bidi

### Ver también

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
