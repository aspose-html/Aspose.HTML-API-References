---
title: "SVGGraphicsElement.GetScreenCTM"
second_title: "Aspose.HTML für Java API-Referenz"
description: "SVGGraphicsElement Methode. Gibt die Transformationsmatrix von den aktuellen Benutzereinheiten zurück, d.h. nach Anwendung des transform-Attributs, falls vorhanden, auf die übergeordnete Einheit des Pixels. Für Anzeigegeräte stellt dies idealerweise ein physikalisches Bildschirmpixel dar. Für andere Geräte oder Umgebungen, in denen die physikalische Pixelgröße nicht bekannt ist, kann stattdessen ein Algorithmus ähnlich der CSS2-Definition eines Pixels verwendet werden. Beachten Sie, dass null zurückgegeben wird, wenn dieses Element nicht im Dokumentbaum verankert ist. Diese Methode hätte treffender als getClientCTM bezeichnet werden können, aber der Name getScreenCTM wird aus historischen Gründen beibehalten."
type: docs

url: /de/java/com.aspose.html.dom.svg/svggraphicselement/getscreenctm/
---
## SVGGraphicsElement.GetScreenCTM method

Gibt die Transformationsmatrix von den aktuellen Benutzereinheiten (i.e., nach Anwendung des ‘transform’-Attributs, falls vorhanden) zur Ansicht des übergeordneten User‑Agents eines \"pixel\" zurück. Für Anzeigegeräte stellt sie idealerweise einen physischen Bildschirm‑Pixel dar. Für andere Geräte oder Umgebungen, in denen die physischen Pixelgrößen nicht bekannt sind, kann stattdessen ein Algorithmus verwendet werden, der der CSS2‑Definition eines \"pixel\" ähnelt. Hinweis: null wird zurückgegeben, wenn dieses Element nicht in den Dokumentbaum eingebunden ist. Diese Methode hätte passender getClientCTM heißen können, aber der Name getScreenCTM wird aus historischen Gründen beibehalten.

```java
public SVGMatrix GetScreenCTM()
```

### Rückgabewert

Ein SVGMatrix-Objekt, das die gegebene Transformationsmatrix definiert.

### Siehe auch

* class [SVGMatrix](../../../com.aspose.html.dom.svg.datatypes/svgmatrix/)
* class [SVGGraphicsElement](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)
