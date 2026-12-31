---
title: "ICSS2Properties.Position"
second_title: "Aspose.HTML für Java API-Referenz"
description: "ICSS2Properties Eigenschaft. Die Werte dieser Eigenschaft haben die folgenden Bedeutungen"
type: docs

url: /de/java/com.aspose.html.dom.css/icss2properties/position/
---
## ICSS2Properties.Position property

Die Werte dieser Eigenschaft haben die folgenden Bedeutungen:

static - Die Box ist eine normale Box, die gemäß dem [normalen Fluss](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#normal-flow) angeordnet ist. Die ['left'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-left) und ['top'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-top) Eigenschaften gelten nicht.relative - Die Position der Box wird gemäß dem [normalen Fluss](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#normal-flow) berechnet (dies wird als Position im normalen Fluss bezeichnet). Dann wird die Box relativ zu ihrer normalen Position [relative](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#relative-positioning) verschoben. Wenn eine Box B relativ positioniert ist, wird die Position der folgenden Box so berechnet, als wäre B nicht verschoben.absolute - Die Position (und ggf. Größe) der Box wird mit den ['left'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-left), ['right'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-right), ['top'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-top) und ['bottom'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-bottom) Eigenschaften angegeben. Diese Eigenschaften geben Versätze relativ zum [umgebenden Block](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#containing-block) der Box an. Absolut positionierte Boxen werden aus dem normalen Fluss genommen. Das bedeutet, dass sie keinen Einfluss auf das Layout späterer Geschwister haben. Außerdem haben zwar [absolut positionierte](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#absolutely-positioned) Boxen Ränder, sie [verschmelzen](https://www.w3.org/TR/1998/REC-CSS2-19980512/box.html#collapsing-margins) jedoch nicht mit anderen Rändern.fixed - Die Position der Box wird nach dem 'absolute' Modell berechnet, zusätzlich wird die Box [fixed](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#fixed-positioning) relativ zu einer Referenz fixiert. Im Fall von [kontinuierlichen Medien](https://www.w3.org/TR/1998/REC-CSS2-19980512/media.html#continuous-media-group) ist die Box relativ zum [Ansichtsfenster](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#viewport) fixiert (und bewegt sich beim Scrollen nicht). Im Fall von [seitenbasierten Medien](https://www.w3.org/TR/1998/REC-CSS2-19980512/media.html#paged-media-group) ist die Box relativ zur Seite fixiert, selbst wenn diese Seite durch ein [Ansichtsfenster](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#viewport) betrachtet wird (z. B. bei einer Druckvorschau). Autoren können 'fixed' medienabhängig angeben.

```java
public String Position { get; set; }
```

### Rückgabewert

position-Eigenschaft

### Siehe auch

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
