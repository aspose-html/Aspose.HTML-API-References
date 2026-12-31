---
title: "ISVGAnimatedPathData Schnittstelle"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.dom.svg.paths.ISVGAnimatedPathData Schnittstelle. Das SVGAnimatedPathData-Interface unterstützt Elemente, die ein d-Attribut besitzen, das SVG-Pfad-Daten enthält, und ermöglicht die Animation dieses Attributs"
type: docs

url: /de/java/com.aspose.html.dom.svg.paths/isvganimatedpathdata/
---
## ISVGAnimatedPathData interface

Das SVGAnimatedPathData interface unterstützt Elemente, die ein ‘d’-Attribut besitzen, das SVG-Pfaddaten enthält, und unterstützt die Möglichkeit, dieses Attribut zu animieren.

```java
public interface ISVGAnimatedPathData
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [getAnimatedPathSegList](../../com.aspose.html.dom.svg.paths/isvganimatedpathdata/animatedpathseglist/) Bietet Zugriff auf die aktuellen animierten Inhalte des ‘d’-Attributs in einer Form, die eins-zu-eins mit der SVG-Syntax übereinstimmt. Wenn das angegebene Attribut oder die Eigenschaft animiert wird, enthält es den aktuellen animierten Wert des Attributs oder der Eigenschaft, und sowohl das Objekt selbst als auch dessen Inhalte sind schreibgeschützt. Wenn das angegebene Attribut oder die Eigenschaft derzeit nicht animiert wird, enthält es denselben Wert wie pathSegList. |
| [getPathSegList](../../com.aspose.html.dom.svg.paths/isvganimatedpathdata/pathseglist/) Bietet Zugriff auf die Basis (d.h. statische) Inhalte des ‘d’-Attributs in einer Form, die eins-zu-eins mit der SVG-Syntax übereinstimmt. Somit hat die ‘d’-Attribute, wenn sie einen "absoluten moveto (M)" und einen "absoluten arcto (A)" Befehl enthält, die pathSegList zwei Einträge: ein SVG_PATHSEG_MOVETO_ABS und ein SVG_PATHSEG_ARC_ABS. |

### Siehe auch

* package [com.aspose.html.dom.svg.paths](../../com.aspose.html.dom.svg.paths/)
* package [Aspose.HTML](../../)
