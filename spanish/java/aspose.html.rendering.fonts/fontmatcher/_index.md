---
title: "FontMatcher Clase"
second_title: "Referencia de la API de Aspose.HTML para Java"
description: "com.aspose.html.rendering.fonts.FontMatcher clase. Esta clase le permite controlar algunas partes del algoritmo de emparejamiento de fuentes."
type: docs

url: /es/java/com.aspose.html.rendering.fonts/fontmatcher/
---
## FontMatcher class

Esta clase le permite controlar algunas partes del algoritmo de coincidencia de fuentes.

```java
public abstract class FontMatcher
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| abstract [MatchFontFallback](../../com.aspose.html.rendering.fonts/fontmatcher/matchfontfallback/)(FontMatchingProperties, uint) | Este método se llama si no se encuentra una fuente adecuada en las carpetas de búsqueda de fuentes. Debe devolver una fuente TrueType basada en *fontMatchingProperties* que pueda renderizar *charCode*, o `null` si dicha fuente no está disponible. |

### Ver también

* package [com.aspose.html.rendering.fonts](../../com.aspose.html.rendering.fonts/)
* package [Aspose.HTML](../../)
