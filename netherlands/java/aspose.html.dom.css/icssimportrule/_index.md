---
title: "ICSSImportRule-interface"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "com.aspose.html.dom.css.ICSSImportRule interface. De CSSImportRule-interface vertegenwoordigt een importregel binnen een CSS-stijlblad. De importregel wordt gebruikt om stijlregels te importeren uit andere stijlbladen."
type: docs

url: /nl/java/com.aspose.html.dom.css/icssimportrule/
---
## ICSSImportRule interface

De CSSImportRule-interface vertegenwoordigt een @import-regel binnen een CSS-stylesheet. De @import-regel wordt gebruikt om stijlregels uit andere stylesheets te importeren.

```java
public interface ICSSImportRule : ICSSRule
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [getHref](../../com.aspose.html.dom.css/icssimportrule/href/) De alleen-lezen href-eigenschap van de CSSImportRule-interface retourneert de URL die is opgegeven door de @import-at-regel. |
| [getMedia](../../com.aspose.html.dom.css/icssimportrule/media/) De alleen-lezen media-eigenschap van de CSSImportRule-interface retourneert een MediaList-object, dat de waarde van het media-attribuut van het gekoppelde stylesheet bevat. |
| [getStyleSheet](../../com.aspose.html.dom.css/icssimportrule/stylesheet/) Het stylesheet waarnaar deze regel verwijst, als het is geladen. De waarde van dit attribuut is null als het stylesheet nog niet is geladen of niet zal worden geladen (bijv. als het stylesheet bedoeld is voor een mediatype dat niet wordt ondersteund door de user agent). |

### Zie ook

* interface [ICSSRule](../icssrule/)
* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
