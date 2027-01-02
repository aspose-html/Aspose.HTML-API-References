---
title: "ICanvasRenderingContext2D.Clip"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "ICanvasRenderingContext2D method. Maakt een nieuw knipgebied door de intersectie te berekenen van het huidige knipgebied en het gebied dat door het pad wordt beschreven, met behulp van de non-zero winding number regel. Open subpaden moeten impliciet worden gesloten bij het berekenen van het knipgebied zonder de daadwerkelijke subpaden te beïnvloeden. Het nieuwe knipgebied vervangt het huidige knipgebied."
type: docs

url: /nl/java/com.aspose.html.dom.canvas/icanvasrenderingcontext2d/clip/
---
## Clip() {#clip}

Maakt een nieuw knipgebied door de intersectie van het huidige knipgebied en het door het pad beschreven gebied te berekenen, met behulp van de non-zero winding number-regel. Open subpaden moeten impliciet worden gesloten bij het berekenen van het knipgebied, zonder de daadwerkelijke subpaden te beïnvloeden. Het nieuwe knipgebied vervangt het huidige knipgebied.

```java
public void Clip()
```

### Zie ook

* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Clip(CanvasFillRule) {#clip_1}

Maakt een nieuw knipgebied door de intersectie van het huidige knipgebied en het door het pad beschreven gebied te berekenen, met behulp van de non-zero winding number-regel. Open subpaden moeten impliciet worden gesloten bij het berekenen van het knipgebied, zonder de daadwerkelijke subpaden te beïnvloeden. Het nieuwe knipgebied vervangt het huidige knipgebied.

```java
public void Clip(CanvasFillRule fillRule)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| fillRule | CanvasFillRule | Het algoritme om te bepalen of een punt zich binnen een pad of buiten een pad bevindt. |

### Zie ook

* enum [CanvasFillRule](../../canvasfillrule/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Clip(Path2D, CanvasFillRule) {#clip_2}

Maakt een nieuw knipgebied door de intersectie van het huidige knipgebied en het door het pad beschreven gebied te berekenen, met behulp van de non-zero winding number-regel. Open subpaden moeten impliciet worden gesloten bij het berekenen van het knipgebied, zonder de daadwerkelijke subpaden te beïnvloeden. Het nieuwe knipgebied vervangt het huidige knipgebied.

```java
public void Clip(Path2D path, CanvasFillRule fillRule)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| path | Path2D | Een Path2D-pad om te knippen. |
| fillRule | CanvasFillRule | Het algoritme waarmee wordt bepaald of een punt zich binnen of buiten een pad bevindt. |

### Zie ook

* class [Path2D](../../path2d/)
* enum [CanvasFillRule](../../canvasfillrule/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
