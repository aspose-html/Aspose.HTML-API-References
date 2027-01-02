---
title: "ISVGAnimatedPathData интерфейс"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "com.aspose.html.dom.svg.paths.ISVGAnimatedPathData интерфейс. Интерфейс SVGAnimatedPathData поддерживает элементы, у которых есть атрибут d, содержащий данные пути SVG, и предоставляет возможность анимировать этот атрибут."
type: docs

url: /ru/java/com.aspose.html.dom.svg.paths/isvganimatedpathdata/
---
## ISVGAnimatedPathData interface

Интерфейс SVGAnimatedPathData поддерживает элементы, имеющие атрибут ‘d’, содержащий данные пути SVG, и обеспечивает возможность анимировать этот атрибут.

```java
public interface ISVGAnimatedPathData
```

## Свойства

| Имя | Описание |
| --- | --- |
| [getAnimatedPathSegList](../../com.aspose.html.dom.svg.paths/isvganimatedpathdata/animatedpathseglist/) Предоставляет доступ к текущему анимированному содержимому атрибута ‘d’ в форме, полностью соответствующей синтаксису SVG. Если данный атрибут или свойство анимируется, содержит текущее анимированное значение атрибута или свойства, и как объект, так и его содержимое доступны только для чтения. Если данный атрибут или свойство в данный момент не анимируется, содержит то же значение, что и pathSegList. |
| [getPathSegList](../../com.aspose.html.dom.svg.paths/isvganimatedpathdata/pathseglist/) Предоставляет доступ к базовому (т.е. статическому) содержимому атрибута ‘d’ в форме, полностью соответствующей синтаксису SVG. Таким образом, если атрибут ‘d’ содержит команду «абсолютный moveto (M)» и команду «абсолютный arcto (A)», то pathSegList будет иметь две записи: SVG_PATHSEG_MOVETO_ABS и SVG_PATHSEG_ARC_ABS. |

### См. также

* package [com.aspose.html.dom.svg.paths](../../com.aspose.html.dom.svg.paths/)
* package [Aspose.HTML](../../)
