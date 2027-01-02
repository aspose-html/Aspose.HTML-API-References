---
title: "ICSS2Properties.Volume"
second_title: "Referencia de la API de Aspose.HTML para Java"
description: "Propiedad ICSS2Properties. Volume se refiere al volumen medio de la forma de onda. En otras palabras, una voz muy inflexionada con un volumen de 50 podría superar ese nivel. Los valores en general probablemente sean ajustables por el usuario para comodidad, por ejemplo con un control de volumen físico que aumentaría tanto los valores 0 como 100 de forma proporcional; lo que hace esta propiedad es ajustar el rango dinámico."
type: docs

url: /es/java/com.aspose.html.dom.css/icss2properties/volume/
---
## ICSS2Properties.Volume property

Volume se refiere al volumen medio de la forma de onda. En otras palabras, una voz muy inflexionada con un volumen de 50 podría superar ese nivel. Los valores en general probablemente sean ajustables por el usuario para comodidad, por ejemplo con un control de volumen físico (que aumentaría tanto los valores 0 como 100 de forma proporcional); lo que hace esta propiedad es ajustar el rango dinámico.

Propiedad ICSS2Properties. Los valores de esta propiedad tienen los siguientes significados

'[number](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-number)' - Cualquier número entre '0' y '100'. '0' representa el nivel de volumen audible mínimo y 100 corresponde al nivel máximo cómodo.'[percentage](https://www.w3.org/TR/1998/REC-CSS2-19980512/syndata.html#value-def-percentage)' - Los valores de porcentaje se calculan en relación al valor heredado y luego se recortan al rango '0' a '100'.silent - Ningún sonido. El valor '0' no significa lo mismo que 'silent'.x-soft - Igual que '0'.soft - Igual que '25'.medium - Igual que '50'.loud - Igual que '75'.x-loud - Igual que '100'.

```java
public String Volume { get; set; }
```

### Valor de retorno

propiedad volume

### Ver también

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
