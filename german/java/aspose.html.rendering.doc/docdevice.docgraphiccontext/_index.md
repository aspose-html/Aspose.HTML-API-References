---
title: "DocDevice.DocGraphicContext Klasse"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.rendering.doc.DocDeviceDocGraphicContext Klasse. Hält die aktuellen Grafiksteuerungsparameter für das DocDevice. Diese Parameter definieren das globale Rahmenwerk, in dem die Grafikoperatoren ausgeführt werden."
type: docs

url: /de/java/com.aspose.html.rendering.doc/docdevice.docgraphiccontext/
---
## DocDevice.DocGraphicContext class

Hält die aktuellen Grafiksteuerungsparameter für das DocDevice. Diese Parameter definieren das globale Rahmenwerk, in dem die Grafikoperatoren ausgeführt werden.

```java
public class DocGraphicContext : GraphicContext
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [docGraphicContext](../../com.aspose.html.rendering.doc/docdevice.docgraphiccontext/.ctor)() | Der Standardkonstruktor. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [characterSpacing](../../com.aspose.html.rendering/graphiccontext/characterspacing/) { get; set; } | Legt den Zeichenabstand fest oder ruft ihn ab. |
| [fillBrush](../../com.aspose.html.rendering/graphiccontext/fillbrush/) { get; set; } | Legt das Pinselobjekt fest, das zum Füllen der Innenbereiche von Pfaden verwendet wird, oder ruft es ab. |
| [font](../../com.aspose.html.rendering/graphiccontext/font/) { get; set; } | Legt das TrueType-Schriftobjekt fest, das zum Rendern von Text verwendet wird, oder ruft es ab. |
| [fontSize](../../com.aspose.html.rendering/graphiccontext/fontsize/) { get; set; } | Legt die Schriftgröße des Textes fest oder ruft sie ab. |
| [fontStyle](../../com.aspose.html.rendering/graphiccontext/fontstyle/) { get; set; } | Legt den Schriftstil des Textes fest oder ruft ihn ab. |
| [lineCap](../../com.aspose.html.rendering/graphiccontext/linecap/) { get; set; } | Legt den Code fest, der die Form der Endpunkte für jeden offenen Pfad, der gezeichnet wird, angibt, oder ruft ihn ab. |
| [lineDashOffset](../../com.aspose.html.rendering/graphiccontext/linedashoffset/) { get; set; } | Legt den Phasenversatz des aktuellen Linien‑Strichmusters fest oder ruft ihn ab. |
| [lineDashPattern](../../com.aspose.html.rendering/graphiccontext/linedashpattern/) { get; set; } | Legt die Beschreibung des Strichmusters fest, das verwendet werden soll, wenn Pfade gezeichnet werden, oder ruft sie ab. |
| [lineJoin](../../com.aspose.html.rendering/graphiccontext/linejoin/) { get; set; } | Legt den Code fest, der die Form der Verbindungen zwischen verbundenen Segmenten eines gezeichneten Pfades angibt, oder ruft ihn ab. |
| [lineWidth](../../com.aspose.html.rendering/graphiccontext/linewidth/) { get; set; } | Legt die Dicke der zu zeichnenden Pfade fest oder ruft sie ab. |
| [miterLimit](../../com.aspose.html.rendering/graphiccontext/miterlimit/) { get; set; } | Legt die maximale Länge von Gehrungs‑Verbindungen für gezeichnete Pfade fest oder ruft sie ab. Dieser Parameter begrenzt die Länge der "Spitzen", die entstehen, wenn Liniensegmente an spitzen Winkeln zusammenstoßen. |
| [strokeBrush](../../com.aspose.html.rendering/graphiccontext/strokebrush/) { get; set; } | Legt das Pinselobjekt fest, das für gezeichnete Pfade verwendet wird, oder ruft es ab. |
| [getTextInfo](../../com.aspose.html.rendering/graphiccontext/textinfo/) Ruft ein [`TextInfo`](../../com.aspose.html.rendering/textinfo/) Objekt ab, das Informationen über gerenderten Text enthält. |
| [transformationMatrix](../../com.aspose.html.rendering.doc/docdevice.docgraphiccontext/transformationmatrix) { get; set; } | Legt die Transformationsmatrix fest oder ruft sie ab. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [clone](../../com.aspose.html.rendering.doc/docdevice.docgraphiccontext/clone)() | Erstellt eine neue Instanz einer [`GraphicContext`](../../com.aspose.html.rendering/graphiccontext/) Klasse mit denselben Eigenschaftswerten wie eine bestehende Instanz. |
| [transform](../../com.aspose.html.rendering.doc/docdevice.docgraphiccontext/transform)(IMatrix) | Modifiziert die aktuelle Transformationsmatrix, indem die angegebene Matrix multipliziert wird. |

### Siehe auch

* class [GraphicContext](../../com.aspose.html.rendering/graphiccontext/)
* class [DocDevice](../docdevice/)
* package [com.aspose.html.rendering.doc](../../com.aspose.html.rendering.doc/)
* package [Aspose.HTML](../../)
