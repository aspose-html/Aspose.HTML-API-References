---
title: "XpsSaveOptions Klasse"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.saving.XpsSaveOptions Klasse. Spezifische Optionsdatenklasse bietet einige Eigenschaften zur Verwaltung des Konvertierungsergebnisses. Zum Beispiel legt PageSetup die Seiteneigenschaften fest. Siehe den Dokumentationsartikel"
type: docs

url: /de/java/com.aspose.html.saving/xpssaveoptions/
---
## XpsSaveOptions class

Spezifische Optionsdatenklasse bietet einige Eigenschaften zur Verwaltung des Konvertierungsergebnisses. Zum Beispiel legt [`PageSetup`](../../com.aspose.html.rendering/pagesetup/) die Seiteneigenschaften fest. Siehe den Dokumentations-[Artikel](https://docs.aspose.com/html/net/converting-between-formats/html-to-xps/#save-options).

```java
public class XpsSaveOptions : XpsRenderingOptions
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [XpsSaveOptions](xpssaveoptions/)() | Der Standardkonstruktor. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
[getBackgroundColor]
[setBackgroundColor] Gets or sets Color which will fill background of every page. Default value is Transparent. |
| [getCss](../../com.aspose.html.rendering/renderingoptions/css/) Gibt ein [`CssOptions`](../../com.aspose.html.rendering/cssoptions/) Objekt zurück, das zur Konfiguration der Verarbeitung von CSS‑Eigenschaften verwendet wird. |
| [horizontalResolution](../../com.aspose.html.rendering/renderingoptions/horizontalresolution/) { get; set; } | Setzt oder liest die horizontale Auflösung für interne (bei der Filterverarbeitung verwendete) Bilder in Pixel pro Zoll. Standardmäßig ist diese Eigenschaft 300 dpi. |
| [getPageSetup](../../com.aspose.html.rendering/renderingoptions/pagesetup/) Ruft ein Seiten-Setup-Objekt ab, das für die Konfiguration des Ausgabeseiten-Setups verwendet wird. |
| [verticalResolution](../../com.aspose.html.rendering/renderingoptions/verticalresolution/) { get; set; } | Legt die vertikale Auflösung für interne (die bei der Filterverarbeitung verwendet werden) Bilder fest oder ruft sie ab, gemessen in Pixel pro Zoll. Standardmäßig ist diese Eigenschaft 300 dpi. |

## Hinweise

Sie können vollständige Beispiele und Datendateien auf [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) finden.

## Beispiele

```java
import Aspose.Html;
import com.aspose.html.converters;
import com.aspose.html.saving;
import System;
...
	  String documentPath = Path.Combine(OutputDir, "save-options.html");
      String savePath = Path.Combine(OutputDir, "save-options-output.xps");

      // Bereiten Sie HTML‑Code vor und speichern Sie ihn in einer Datei
      var code = "<h1> XpsSaveOptions Class</h1>\r\n" +
            "<p>Using XpsSaveOptions Class, you can programmatically apply a wide range of conversion parameters such as BackgroundColor, PageSetup, etc.</p>\r\n";

      File.WriteAllText(documentPath, code);

      // Initialisieren Sie ein HTML‑Dokument aus der HTML‑Datei
      using var document = new HTMLDocument(documentPath);
       
      // Legen Sie die Seitengröße, Ränder fest und ändern Sie die Hintergrundfarbe zu AntiqueWhite
      var options = new XpsSaveOptions()
      {
        BackgroundColor = Color.AntiqueWhite
      };
      options.PageSetup.AnyPage = new Page(new com.aspose.html.drawing.Size(Length.FromInches(4.9f), Length.FromInches(3.5f)), new Margin(30, 20, 10, 10));

      // Konvertieren Sie HTML zu XPS
      Converter.ConvertHTML(document, options, savePath); 
```

### Siehe auch

* class [XpsRenderingOptions](../../com.aspose.html.rendering.xps/xpsrenderingoptions/)
* package [com.aspose.html.saving](../../com.aspose.html.saving/)
* package [Aspose.HTML](../../)
