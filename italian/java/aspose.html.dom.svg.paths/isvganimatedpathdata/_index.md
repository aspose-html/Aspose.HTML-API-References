---
title: "ISVGAnimatedPathData Interfaccia"
second_title: "Riferimento API Aspose.HTML per Java"
description: "com.aspose.html.dom.svg.paths.ISVGAnimatedPathData interfaccia. L'interfaccia SVGAnimatedPathData supporta gli elementi che hanno un attributo d che contiene dati di percorso SVG e supporta la possibilità di animare tale attributo"
type: docs

url: /it/java/com.aspose.html.dom.svg.paths/isvganimatedpathdata/
---
## ISVGAnimatedPathData interface

L'interfaccia SVGAnimatedPathData supporta gli elementi che hanno un attributo ‘d’ che contiene dati di percorso SVG, e supporta la possibilità di animare tale attributo.

```java
public interface ISVGAnimatedPathData
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [getAnimatedPathSegList](../../com.aspose.html.dom.svg.paths/isvganimatedpathdata/animatedpathseglist/) Fornisce l'accesso al contenuto animato corrente dell'attributo ‘d’ in una forma che corrisponde uno a uno con la sintassi di SVG. Se l'attributo o la proprietà forniti sono animati, contiene il valore animato corrente dell'attributo o della proprietà, e sia l'oggetto stesso sia i suoi contenuti sono di sola lettura. Se l'attributo o la proprietà forniti non sono attualmente animati, contiene lo stesso valore di pathSegList. |
| [getPathSegList](../../com.aspose.html.dom.svg.paths/isvganimatedpathdata/pathseglist/) Fornisce l'accesso ai contenuti di base (cioè statici) dell'attributo ‘d’ in una forma che corrisponde uno a uno con la sintassi di SVG. Pertanto, se l'attributo ‘d’ contiene un comando "moveto assoluto (M)" e un comando "arcto assoluto (A)", allora pathSegList avrà due voci: un SVG_PATHSEG_MOVETO_ABS e un SVG_PATHSEG_ARC_ABS. |

### Vedi anche

* package [com.aspose.html.dom.svg.paths](../../com.aspose.html.dom.svg.paths/)
* package [Aspose.HTML](../../)
