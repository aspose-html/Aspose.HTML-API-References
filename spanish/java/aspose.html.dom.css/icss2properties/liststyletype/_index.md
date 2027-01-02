---
title: "ICSS2Properties.ListStyleType"
second_title: "Referencia de la API de Aspose.HTML para Java"
description: "ICSS2Properties property. Esta propiedad especifica la apariencia del marcador de elemento de lista si list-style-image tiene el valor none o si la imagen a la que apunta el URI no puede mostrarse. El valor none indica que no hay marcador; de lo contrario existen tres tipos de marcadores: glifos, sistemas de numeración y sistemas alfabéticos. Nota. Las listas numeradas mejoran la accesibilidad del documento al facilitar la navegación por las listas."
type: docs

url: /es/java/com.aspose.html.dom.css/icss2properties/liststyletype/
---
## ICSS2Properties.ListStyleType property

Esta propiedad especifica la apariencia del marcador de elemento de lista si ['list-style-image'](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#propdef-list-style-image) tiene el valor 'none' o si la imagen a la que apunta el URI no puede mostrarse. El valor 'none' indica que no hay marcador; de lo contrario existen tres tipos de marcadores: glifos, sistemas de numeración y sistemas alfabéticos. Nota. Las listas numeradas mejoran la accesibilidad del documento al facilitar la navegación por las listas.

Los glifos se especifican con disc, circle y square. Su renderizado exacto depende del agente de usuario.

Los sistemas de numeración se especifican con:

decimal - Números decimales, comenzando con 1. decimal-leading-zero - Números decimales con ceros iniciales (p.ej., 01, 02, 03, ..., 98, 99). lower-roman - Numerales romanos en minúsculas (i, ii, iii, iv, v, etc.). upper-roman - Numerales romanos en mayúsculas (I, II, III, IV, V, etc.). hebrew - Numeración tradicional hebrea. georgian - Numeración tradicional georgiana (an, ban, gan, ..., he, tan, in, in-an, ...). armenian - Numeración tradicional armenia. cjk-ideographic - Números ideográficos simples. hiragana - a, i, u, e, o, ka, ki, ... katakana - A, I, U, E, O, KA, KI, ... hiragana-iroha - i, ro, ha, ni, ho, he, to, ... katakana-iroha - I, RO, HA, NI, HO, HE, TO, ...

```java
public String ListStyleType { get; set; }
```

### Valor de retorno

propiedad list-style-type

### Ver también

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
