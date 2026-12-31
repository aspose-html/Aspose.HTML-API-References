---
title: "SvgRenderer Class"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.rendering.SvgRenderer class. Stellt einen SVG-Dokument-Renderer dar."
type: docs

url: /de/java/com.aspose.html.rendering/svgrenderer/
---
## SvgRenderer class

Stellt einen SVG-Dokumentrenderer dar.

```java
public class SvgRenderer : Renderer<SVGDocument>
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [SvgRenderer](svgrenderer/)() | Der Standardkonstruktor. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [dispose](../../com.aspose.html.rendering/renderer/dispose/)() | Gibt nicht verwaltete und - optional - verwaltete Ressourcen frei. |
| [render](../../com.aspose.html.rendering/renderer-1/render/)(IDevice, SVGDocument) |  |
| [render](../../com.aspose.html.rendering/renderer-1/render/)(IDevice, params SVGDocument[]) |  |
| [render](../../com.aspose.html.rendering/svgrenderer/render/#render_5)(IDevice, CancellationToken, params SVGDocument[]) | Definiert eine Methode zum Rendern mehrerer [`SVGDocument`](../../com.aspose.html.dom.svg/svgdocument/)s in ein bestimmtes [`IDevice`](../idevice/), wobei ein Abbruch-Token verwendet wird, um die Operation abzubrechen. |
| [render](../../com.aspose.html.rendering/renderer-1/render/)(IDevice, int, params SVGDocument[]) |  |
| [render](../../com.aspose.html.rendering/renderer-1/render/)(IDevice, SVGDocument, int) |  |
| [render](../../com.aspose.html.rendering/renderer-1/render/)(IDevice, SVGDocument, TimeSpan) |  |
| [render](../../com.aspose.html.rendering/svgrenderer/render/#render_6)(IDevice, TimeSpan, params SVGDocument[]) | Definiert eine Methode zum Rendern mehrerer [`SVGDocument`](../../com.aspose.html.dom.svg/svgdocument/)s in ein bestimmtes [`IDevice`](../idevice/). Das Rendering wird durchgeführt, sobald keine Netzwerkoperationen zum Laden von Ressourcen, aktive Timer, Animationsaufgaben mehr vorhanden sind oder die angegebene Zeitüberschreitung abgelaufen ist. |

### Siehe auch

* class [SVGDocument](../../com.aspose.html.dom.svg/svgdocument/)
* class [Renderer&lt;TSource&gt;](../renderer-1/)
* package [com.aspose.html.rendering](../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../)
