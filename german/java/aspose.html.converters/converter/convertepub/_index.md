---
title: "Converter.ConvertEPUB"
second_title: "Aspose.HTML für Java API-Referenz"
description: "Converter‑Methode. Konvertieren Sie die EPUB‑Quelle, die durch einen Eingabestream bereitgestellt wird. Das Ergebnis ist eine Datei, die durch den Ausgabepfad erzeugt wird."
type: docs

url: /de/java/com.aspose.html.converters/converter/convertepub/
---
## ConvertEPUB(Stream, ImageSaveOptions, String) {#convertepub_27}

Konvertieren Sie die EPUB-Quelle, die über einen Daten‑Eingabestream bereitgestellt wird. Das Ergebnis ist eine Datei, die durch den Ausgabedateipfad erzeugt wird.

```java
public static void ConvertEPUB(Stream stream, ImageSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| options | ImageSaveOptions | Neue erstellte Bildoptionen wie Format, Auflösung usw. Siehe die Klasse [`ImageSaveOptions `](../../../com.aspose.html.saving/imagesaveoptions/) und die [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/#save-options). |
| outputPath | Zeichenkette | Vollständiger Bilddateipfad als Ergebnis der Konvertierung. |

## Hinweise

Wie man EPUB in ein Bild konvertiert

EPUB ist ein E‑Book-Dateiformat, das ein standardisiertes digitales Publikationsformat bereitstellt. Es wurde vom International Digital Publishing Forum (IDPF) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt.

Das Konvertieren von EPUB‑Dateien in das PNG‑Format kann hilfreich sein, wenn Sie Dateien in eine PowerPoint‑Präsentation einbinden oder per E‑Mail versenden müssen. Bitte konvertieren Sie sie in das Bildformat und verwenden Sie sie nach Belieben! Sie können zusätzliche Konvertierungsparameter verwenden, um das gewünschte Ergebnis zu erzielen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und wie sie mithilfe einer Converter‑Klasse durchgeführt werden, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑Leitfaden finden Sie die folgenden Artikel:

[Convert EPUB to JPG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/) - You learn how to convert EPUB to JPEG image using the Aspose.HTML API and consider examples to illustrate them.

[Convert EPUB to PNG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/) - You learn how to convert EPUB to PNG using the Aspose.HTML API and apply ImageSaveOptions and ICreateStreamProvider parameters.

[Convert EPUB to BMP](https://docs.aspose.com/html/net/converting-between-formats/epub-to-bmp/) - You learn how to convert EPUB to BMP using the Aspose.HTML API and apply image save options.

[Convert EPUB to TIFF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-tiff/) - You learn how to convert EPUB to TIFF using the Aspose.HTML API and consider examples to illustrate the conversion.

[Convert EPUB to GIF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-gif/) - You find out the supported EPUB to GIFconversion scenarios and consider examples to illustrate them.

EPUB in Bild konvertieren

Um EPUB in ein Bilddateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Definieren Sie die URL basierend auf der vorhandenen EPUB‑Datei am angegebenen Pfad. Definieren Sie den Ausgabepfad für das Ergebnis. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)-Objekt mit dem erforderlichen ImageFormat. Standardmäßig ist die Format‑Eigenschaft PNG. Verwenden Sie die Methode ConvertEPUB() der Converter‑Klasse, um EPUB als Bild zu speichern. Sie müssen außerdem ImageSaveOptions und das Configuration‑Objekt an die Bildkonvertierung übergeben. Online‑EPUB‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑zu‑PNG](https://products.aspose.app/html/en/conversion/epub-to-png)‑Konverter, der EPUB in ein PNG‑Bild mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Vielleicht sind Sie auch an einer spezifischen Bildformatkonvertierung interessiert

[EPUB to JPG](https://products.aspose.app/html/en/conversion/epub-to-jpg)

[EPUB to BMP](https://products.aspose.app/html/en/conversion/epub-to-bmp)

[EPUB to TIFF](https://products.aspose.app/html/en/conversion/epub-to-tiff)

[EPUB to GIF](https://products.aspose.app/html/en/conversion/epub-to-gif)

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = System.IO.File.OpenRead(Path.Combine(InputFolder, "sample.epub"));

// Ausgabedateipfad definieren
var resultPath = Path.Combine(OutputFolder, "sample.png");

// Standard‑Optionen‑Instanz definieren
var options = new ImageSaveOptions();

// Konvertierungsprozess initiieren
Converter.ConvertEPUB(inputStream, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, ImageSaveOptions, String) {#convertepub_43}

Konvertieren Sie die EPUB-Quelle, die über einen vollständigen Dateipfad angegeben wird. Das Ergebnis ist eine Bilddatei, die durch den Ausgabedateipfad erzeugt wird. Das Bildformat wird durch das ImageSaveOptions‑Objekt festgelegt.

```java
public static void ConvertEPUB(String sourcePath, ImageSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | EPUB‑Quelldateipfad als Eingabeparameter. |
| options | ImageSaveOptions | Die Verwendung des ImageSaveOptions‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| outputPath | Zeichenkette | Vollständiger Bilddateipfad als Ergebnis der Konvertierung. |

## Hinweise

Wie man EPUB in ein Bild konvertiert

EPUB ist ein E‑Book-Dateiformat, das ein standardisiertes digitales Publikationsformat bereitstellt. Es wurde vom International Digital Publishing Forum (IDPF) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt.

Das Konvertieren von EPUB‑Dateien in das PNG‑Format kann hilfreich sein, wenn Sie Dateien in eine PowerPoint‑Präsentation einbinden oder per E‑Mail versenden müssen. Bitte konvertieren Sie sie in das Bildformat und verwenden Sie sie nach Belieben! Sie können zusätzliche Konvertierungsparameter verwenden, um das gewünschte Ergebnis zu erzielen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und wie sie mithilfe einer Converter‑Klasse durchgeführt werden, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑Leitfaden finden Sie die folgenden Artikel:

[Convert EPUB to JPG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/) - You learn how to convert EPUB to JPEG image using the Aspose.HTML API and consider examples to illustrate them.

[Convert EPUB to PNG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/) - You learn how to convert EPUB to PNG using the Aspose.HTML API and apply ImageSaveOptions and ICreateStreamProvider parameters.

[Convert EPUB to BMP](https://docs.aspose.com/html/net/converting-between-formats/epub-to-bmp/) - You learn how to convert EPUB to BMP using the Aspose.HTML API and apply image save options.

[Convert EPUB to TIFF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-tiff/) - You learn how to convert EPUB to TIFF using the Aspose.HTML API and consider examples to illustrate the conversion.

[Convert EPUB to GIF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-gif/) - You find out the supported EPUB to GIFconversion scenarios and consider examples to illustrate them.

EPUB in Bild konvertieren

Um EPUB in ein Bilddateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Definieren Sie die URL basierend auf der vorhandenen EPUB‑Datei am angegebenen Pfad. Definieren Sie den Ausgabepfad für das Ergebnis. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)-Objekt mit dem erforderlichen ImageFormat. Standardmäßig ist die Format‑Eigenschaft PNG. Verwenden Sie die Methode ConvertEPUB() der Converter‑Klasse, um EPUB als Bild zu speichern. Sie müssen außerdem ImageSaveOptions und das Configuration‑Objekt an die Bildkonvertierung übergeben. Online‑EPUB‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑zu‑PNG](https://products.aspose.app/html/en/conversion/epub-to-png)‑Konverter, der EPUB in ein PNG‑Bild mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Vielleicht sind Sie auch an einer spezifischen Bildformatkonvertierung interessiert

[EPUB to JPG](https://products.aspose.app/html/en/conversion/epub-to-jpg)

[EPUB to BMP](https://products.aspose.app/html/en/conversion/epub-to-bmp)

[EPUB to TIFF](https://products.aspose.app/html/en/conversion/epub-to-tiff)

[EPUB to GIF](https://products.aspose.app/html/en/conversion/epub-to-gif)

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters; 
...
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub"); 

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.png"); 

// Standard‑ImageSaveOptions‑Objektinstanz definieren
var options = new ImageSaveOptions(); 

// Konvertierungsprozess initiieren
Converter.ConvertEPUB(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - custom output folder path.

### Siehe auch

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, ImageSaveOptions, String) {#convertepub_11}

Konvertieren Sie die EPUB-Quelle, die durch eine URL definiert ist. Das Ergebnis ist eine Bilddatei, die über den Ausgabedateipfad erstellt wird. Das Bildformat wird durch das ImageSaveOptions‑Objekt angegeben.

```java
public static void ConvertEPUB(Url sourceUrl, ImageSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| options | ImageSaveOptions | Die Verwendung des ImageSaveOptions‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), die [`margins`](../../../com.aspose.html.drawing/page/margin/), den [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. Siehe die Klasse [`ImageSaveOptions `](../../../com.aspose.html.saving/imagesaveoptions/). |
| outputPath | Zeichenkette | Vollständiger Bilddateipfad als Ergebnis der Konvertierung. |

## Hinweise

Wie man EPUB in ein Bild konvertiert

EPUB ist ein E‑Book-Dateiformat, das ein standardisiertes digitales Publikationsformat bereitstellt. Es wurde vom International Digital Publishing Forum (IDPF) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt.

Das Konvertieren von EPUB‑Dateien in das PNG‑Format kann hilfreich sein, wenn Sie Dateien in eine PowerPoint‑Präsentation einbinden oder per E‑Mail versenden müssen. Bitte konvertieren Sie sie in das Bildformat und verwenden Sie sie nach Belieben! Sie können zusätzliche Konvertierungsparameter verwenden, um das gewünschte Ergebnis zu erzielen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und wie sie mithilfe einer Converter‑Klasse durchgeführt werden, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑Leitfaden finden Sie die folgenden Artikel:

[Convert EPUB to JPG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/) - You learn how to convert EPUB to JPEG image using the Aspose.HTML API and consider examples to illustrate them.

[Convert EPUB to PNG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/) - You learn how to convert EPUB to PNG using the Aspose.HTML API and apply ImageSaveOptions and ICreateStreamProvider parameters.

[Convert EPUB to BMP](https://docs.aspose.com/html/net/converting-between-formats/epub-to-bmp/) - You learn how to convert EPUB to BMP using the Aspose.HTML API and apply image save options.

[Convert EPUB to TIFF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-tiff/) - You learn how to convert EPUB to TIFF using the Aspose.HTML API and consider examples to illustrate the conversion.

[Convert EPUB to GIF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-gif/) - You find out the supported EPUB to GIFconversion scenarios and consider examples to illustrate them.

EPUB in Bild konvertieren

Um EPUB in ein Bilddateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Definieren Sie die URL basierend auf der vorhandenen EPUB‑Datei am angegebenen Pfad. Definieren Sie den Ausgabepfad für das Ergebnis. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)-Objekt mit dem erforderlichen ImageFormat. Standardmäßig ist die Format‑Eigenschaft PNG. Verwenden Sie die Methode ConvertEPUB() der Converter‑Klasse, um EPUB als Bild zu speichern. Sie müssen außerdem ImageSaveOptions und das Configuration‑Objekt an die Bildkonvertierung übergeben. Online‑EPUB‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑zu‑PNG](https://products.aspose.app/html/en/conversion/epub-to-png)‑Konverter, der EPUB in ein PNG‑Bild mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Vielleicht sind Sie auch an einer spezifischen Bildformatkonvertierung interessiert

[EPUB to JPG](https://products.aspose.app/html/en/conversion/epub-to-jpg)

[EPUB to BMP](https://products.aspose.app/html/en/conversion/epub-to-bmp)

[EPUB to TIFF](https://products.aspose.app/html/en/conversion/epub-to-tiff)

[EPUB to GIF](https://products.aspose.app/html/en/conversion/epub-to-gif)

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
// Url basierend auf Eingabedateipfad erstellen
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.png");

// Standard‑Optionen‑Instanz definieren
var options = new ImageSaveOptions();

// Konvertierungsprozess initiieren
Converter.ConvertEPUB(sourceUrl, options, resultPath);
```

*InputFolder - user input folder path.

*OutputFolder - user output folder.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, Configuration, ImageSaveOptions, String) {#convertepub_19}

Konvertieren Sie die EPUB-Quelle, die über einen Daten‑Eingabestream bereitgestellt wird. Das Ergebnis ist eine Bilddatei, die über den Ausgabedateipfad erstellt wird. Das Bildformat wird durch das ImageSaveOptions‑Objekt angegeben.

```java
public static void ConvertEPUB(Stream stream, Configuration configuration, 
    ImageSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | ImageSaveOptions | Die Verwendung des ImageSaveOptions‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| outputPath | Zeichenkette | Vollständiger Bilddateipfad als Ergebnis der Konvertierung. |

## Hinweise

Wie man EPUB in ein Bild konvertiert

EPUB ist ein E‑Book-Dateiformat, das ein standardisiertes digitales Publikationsformat bereitstellt. Es wurde vom International Digital Publishing Forum (IDPF) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt.

Das Konvertieren von EPUB‑Dateien in das PNG‑Format kann hilfreich sein, wenn Sie Dateien in eine PowerPoint‑Präsentation einbinden oder per E‑Mail versenden müssen. Bitte konvertieren Sie sie in das Bildformat und verwenden Sie sie nach Belieben! Sie können zusätzliche Konvertierungsparameter verwenden, um das gewünschte Ergebnis zu erzielen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und wie sie mithilfe einer Converter‑Klasse durchgeführt werden, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑Leitfaden finden Sie die folgenden Artikel:

[Convert EPUB to JPG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/) - You learn how to convert EPUB to JPEG image using the Aspose.HTML API and consider examples to illustrate them.

[Convert EPUB to PNG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/) - You learn how to convert EPUB to PNG using the Aspose.HTML API and apply ImageSaveOptions and ICreateStreamProvider parameters.

[Convert EPUB to BMP](https://docs.aspose.com/html/net/converting-between-formats/epub-to-bmp/) - You learn how to convert EPUB to BMP using the Aspose.HTML API and apply image save options.

[Convert EPUB to TIFF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-tiff/) - You learn how to convert EPUB to TIFF using the Aspose.HTML API and consider examples to illustrate the conversion.

[Convert EPUB to GIF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-gif/) - You find out the supported EPUB to GIFconversion scenarios and consider examples to illustrate them.

EPUB in Bild konvertieren

Um EPUB in ein Bilddateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Definieren Sie die URL basierend auf der vorhandenen EPUB‑Datei am angegebenen Pfad. Definieren Sie den Ausgabepfad für das Ergebnis. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)-Objekt mit dem erforderlichen ImageFormat. Standardmäßig ist die Format‑Eigenschaft PNG. Verwenden Sie die Methode ConvertEPUB() der Converter‑Klasse, um EPUB als Bild zu speichern. Sie müssen außerdem ImageSaveOptions und das Configuration‑Objekt an die Bildkonvertierung übergeben. Online‑EPUB‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑zu‑PNG](https://products.aspose.app/html/en/conversion/epub-to-png)‑Konverter, der EPUB in ein PNG‑Bild mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Vielleicht sind Sie auch an einer spezifischen Bildformatkonvertierung interessiert

[EPUB to JPG](https://products.aspose.app/html/en/conversion/epub-to-jpg)

[EPUB to BMP](https://products.aspose.app/html/en/conversion/epub-to-bmp)

[EPUB to TIFF](https://products.aspose.app/html/en/conversion/epub-to-tiff)

[EPUB to GIF](https://products.aspose.app/html/en/conversion/epub-to-gif)

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = System.IO.File.OpenRead(Path.Combine(InputFolder, "sample.epub"));

// Ausgabedateipfad definieren
var resultPath = Path.Combine(OutputFolder, "sample.png");

// Standard‑Optionen‑Instanz definieren
var options = new ImageSaveOptions();

// Konvertierungsprozess mit Standard‑Konfigurationsobjekt initiieren
Converter.ConvertEPUB(inputStream, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, Configuration, ImageSaveOptions, String) {#convertepub_35}

Konvertieren Sie die EPUB-Quelle, die über einen vollständigen Dateipfad angegeben wird. Das Ergebnis ist eine Bilddatei, die durch den Ausgabedateipfad erzeugt wird. Das Bildformat wird durch das ImageSaveOptions‑Objekt festgelegt.

```java
public static void ConvertEPUB(String sourcePath, Configuration configuration, 
    ImageSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | EPUB‑Quelldateipfad als Eingabeparameter. |
| configuration | Configuration | Die Umgebungskonfiguration. Stellt das [Konfiguration](https://apireference.aspose.com/html/net/aspose.html/configuration) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | ImageSaveOptions | Die Verwendung des ImageSaveOptions‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), die [`margins`](../../../com.aspose.html.drawing/page/margin/), den [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. Siehe die Klasse [`ImageSaveOptions `](../../../com.aspose.html.saving/imagesaveoptions/). |
| outputPath | Zeichenkette | Vollständiger Bilddateipfad als Ergebnis der Konvertierung. |

## Hinweise

Wie man EPUB in ein Bild konvertiert

EPUB ist ein E‑Book-Dateiformat, das ein standardisiertes digitales Publikationsformat bereitstellt. Es wurde vom International Digital Publishing Forum (IDPF) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt.

Das Konvertieren von EPUB‑Dateien in das PNG‑Format kann hilfreich sein, wenn Sie Dateien in eine PowerPoint‑Präsentation einbinden oder per E‑Mail versenden müssen. Bitte konvertieren Sie sie in das Bildformat und verwenden Sie sie nach Belieben! Sie können zusätzliche Konvertierungsparameter verwenden, um das gewünschte Ergebnis zu erzielen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und wie sie mithilfe einer Converter‑Klasse durchgeführt werden, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑Leitfaden finden Sie die folgenden Artikel:

[Convert EPUB to JPG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/) - You learn how to convert EPUB to JPEG image using the Aspose.HTML API and consider examples to illustrate them.

[Convert EPUB to PNG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/) - You learn how to convert EPUB to PNG using the Aspose.HTML API and apply ImageSaveOptions and ICreateStreamProvider parameters.

[Convert EPUB to BMP](https://docs.aspose.com/html/net/converting-between-formats/epub-to-bmp/) - You learn how to convert EPUB to BMP using the Aspose.HTML API and apply image save options.

[Convert EPUB to TIFF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-tiff/) - You learn how to convert EPUB to TIFF using the Aspose.HTML API and consider examples to illustrate the conversion.

[Convert EPUB to GIF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-gif/) - You find out the supported EPUB to GIFconversion scenarios and consider examples to illustrate them.

EPUB in Bild konvertieren

Um EPUB in ein Bilddateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Definieren Sie die URL basierend auf der vorhandenen EPUB‑Datei am angegebenen Pfad. Definieren Sie den Ausgabepfad für das Ergebnis. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)-Objekt mit dem erforderlichen ImageFormat. Standardmäßig ist die Format‑Eigenschaft PNG. Verwenden Sie die Methode ConvertEPUB() der Converter‑Klasse, um EPUB als Bild zu speichern. Sie müssen außerdem ImageSaveOptions und das Configuration‑Objekt an die Bildkonvertierung übergeben. Online‑EPUB‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑zu‑PNG](https://products.aspose.app/html/en/conversion/epub-to-png)‑Konverter, der EPUB in ein PNG‑Bild mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Vielleicht sind Sie auch an einer spezifischen Bildformatkonvertierung interessiert

[EPUB to JPG](https://products.aspose.app/html/en/conversion/epub-to-jpg)

[EPUB to BMP](https://products.aspose.app/html/en/conversion/epub-to-bmp)

[EPUB to TIFF](https://products.aspose.app/html/en/conversion/epub-to-tiff)

[EPUB to GIF](https://products.aspose.app/html/en/conversion/epub-to-gif)

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters; 
...
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub"); 

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.png"); 

// Standard‑ImageSaveOptions‑Objektinstanz definieren
var options = new ImageSaveOptions(); 

// Konvertierungsprozess mit Standard‑Konfigurationsobjekt initiieren
Converter.ConvertEPUB(sourcePath, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, Configuration, ImageSaveOptions, String) {#convertepub_3}

Konvertieren Sie die EPUB-Quelle, die durch eine URL definiert ist. Das Ergebnis ist eine Bilddatei, die über den Ausgabedateipfad erstellt wird. Das Bildformat wird durch das ImageSaveOptions‑Objekt angegeben.

```java
public static void ConvertEPUB(Url sourceUrl, Configuration configuration, 
    ImageSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | ImageSaveOptions | Die Verwendung des ImageSaveOptions‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Sie können die [Seitengröße](https://apireference.aspose.com/html/net/aspose.html.rendering/renderingoptions/properties/pagesetup), die [Ränder](https://apireference.aspose.com/html/net/aspose.html.drawing/page/properties/margin), den [CSS media-type](https://apireference.aspose.com/html/net/aspose.html.rendering/mediatype) usw. angeben. Siehe die Klasse [ImageSaveOptions ](https://apireference.aspose.com/html/net/aspose.html.saving/imagesaveoptions). |
| outputPath | Zeichenkette | Vollständiger Bilddateipfad als Ergebnis der Konvertierung. |

## Hinweise

Wie man EPUB in ein Bild konvertiert

EPUB ist ein E‑Book-Dateiformat, das ein standardisiertes digitales Publikationsformat bereitstellt. Es wurde vom International Digital Publishing Forum (IDPF) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt.

Das Konvertieren von EPUB‑Dateien in das PNG‑Format kann hilfreich sein, wenn Sie Dateien in eine PowerPoint‑Präsentation einbinden oder per E‑Mail versenden müssen. Bitte konvertieren Sie sie in das Bildformat und verwenden Sie sie nach Belieben! Sie können zusätzliche Konvertierungsparameter verwenden, um das gewünschte Ergebnis zu erzielen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und wie sie mithilfe einer Converter‑Klasse durchgeführt werden, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑Leitfaden finden Sie die folgenden Artikel:

[Convert EPUB to JPG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/) - You learn how to convert EPUB to JPEG image using the Aspose.HTML API and consider examples to illustrate them.

[Convert EPUB to PNG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/) - You learn how to convert EPUB to PNG using the Aspose.HTML API and apply ImageSaveOptions and ICreateStreamProvider parameters.

[Convert EPUB to BMP](https://docs.aspose.com/html/net/converting-between-formats/epub-to-bmp/) - You learn how to convert EPUB to BMP using the Aspose.HTML API and apply image save options.

[Convert EPUB to TIFF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-tiff/) - You learn how to convert EPUB to TIFF using the Aspose.HTML API and consider examples to illustrate the conversion.

[Convert EPUB to GIF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-gif/) - You find out the supported EPUB to GIFconversion scenarios and consider examples to illustrate them.

EPUB in Bild konvertieren

Um EPUB in ein Bilddateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Definieren Sie die URL basierend auf der vorhandenen EPUB‑Datei am angegebenen Pfad. Definieren Sie den Ausgabepfad für das Ergebnis. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)-Objekt mit dem erforderlichen ImageFormat. Standardmäßig ist die Format‑Eigenschaft PNG. Verwenden Sie die Methode ConvertEPUB() der Converter‑Klasse, um EPUB als Bild zu speichern. Sie müssen außerdem ImageSaveOptions und das Configuration‑Objekt an die Bildkonvertierung übergeben. Online‑EPUB‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑zu‑PNG](https://products.aspose.app/html/en/conversion/epub-to-png)‑Konverter, der EPUB in ein PNG‑Bild mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Vielleicht sind Sie auch an einer spezifischen Bildformatkonvertierung interessiert

[EPUB to JPG](https://products.aspose.app/html/en/conversion/epub-to-jpg)

[EPUB to BMP](https://products.aspose.app/html/en/conversion/epub-to-bmp)

[EPUB to TIFF](https://products.aspose.app/html/en/conversion/epub-to-tiff)

[EPUB to GIF](https://products.aspose.app/html/en/conversion/epub-to-gif)

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
// Url basierend auf Eingabedateipfad erstellen
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));  

// Ausgabedateipfad definieren
var resultPath = Path.Combine(OutputFolder, "sample.png"); 
 
// Standard‑Optionen‑Instanz definieren
var options = new ImageSaveOptions(); 

// Konvertierungsprozess mit Standard‑Konfigurationsobjekt initiieren
Converter.ConvertEPUB(sourceUrl, new Configuration(), options, resultPath);  
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, ImageSaveOptions, ICreateStreamProvider) {#convertepub_26}

Konvertieren Sie die EPUB-Quelle, die durch den Eingabe-[Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-5.0) bereitgestellt wird, in ein Bild. Das Ergebnis ist eine Bilddatei, die durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)‑Interfaces entsteht.

```java
public static void ConvertEPUB(Stream stream, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| options | ImageSaveOptions | Die Verwendung des ImageSaveOptions‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), die [`margins`](../../../com.aspose.html.drawing/page/margin/), den [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. Siehe die Klasse [`ImageSaveOptions `](../../../com.aspose.html.saving/imagesaveoptions/). |
| provider | ICreateStreamProvider | Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)‑Interfaces, das verwendet wird, um einen Ausgabestream zu erhalten. Siehe ein erweitertes Beispiel in der [Aspose‑Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/#output-stream-providers). |

## Hinweise

Wie man EPUB in ein Bild konvertiert

EPUB ist ein E‑Book-Dateiformat, das ein standardisiertes digitales Publikationsformat bereitstellt. Es wurde vom International Digital Publishing Forum (IDPF) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt.

Das Konvertieren von EPUB‑Dateien in das PNG‑Format kann hilfreich sein, wenn Sie Dateien in eine PowerPoint‑Präsentation einbinden oder per E‑Mail versenden müssen. Bitte konvertieren Sie sie in das Bildformat und verwenden Sie sie nach Belieben! Sie können zusätzliche Konvertierungsparameter verwenden, um das gewünschte Ergebnis zu erzielen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und wie sie mithilfe einer Converter‑Klasse durchgeführt werden, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑Leitfaden finden Sie die folgenden Artikel:

[Convert EPUB to JPG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/) - You learn how to convert EPUB to JPEG image using the Aspose.HTML API and consider examples to illustrate them.

[Convert EPUB to PNG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/) - You learn how to convert EPUB to PNG using the Aspose.HTML API and apply ImageSaveOptions and ICreateStreamProvider parameters.

[Convert EPUB to BMP](https://docs.aspose.com/html/net/converting-between-formats/epub-to-bmp/) - You learn how to convert EPUB to BMP using the Aspose.HTML API and apply image save options.

[Convert EPUB to TIFF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-tiff/) - You learn how to convert EPUB to TIFF using the Aspose.HTML API and consider examples to illustrate the conversion.

[Convert EPUB to GIF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-gif/) - You find out the supported EPUB to GIFconversion scenarios and consider examples to illustrate them.

EPUB in Bild konvertieren

Um EPUB in ein Bilddateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Im Beispiel verwenden wir die Methode OpenRead() der Klasse System.IO.FileStream, um eine EPUB-Datei aus dem Dateisystem am angegebenen Pfad zu öffnen und zu lesen. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)‑Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekt mit dem erforderlichen ImageFormat. Standardmäßig ist die Eigenschaft Format PNG. Verwenden Sie die Methode ConvertEPUB() der Converter‑Klasse, um EPUB als Bild zu speichern. Sie müssen den EPUB‑inputStream, ImageSaveOptions und den Ausgabestream an die Methode ConvertEPUB() übergeben, um EPUB in ein Bild zu konvertieren. Online EPUB-Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑zu‑PNG](https://products.aspose.app/html/en/conversion/epub-to-png)‑Konverter, der EPUB in ein PNG‑Bild mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Vielleicht sind Sie auch an einer spezifischen Bildformatkonvertierung interessiert

[EPUB to JPG](https://products.aspose.app/html/en/conversion/epub-to-jpg)

[EPUB to BMP](https://products.aspose.app/html/en/conversion/epub-to-bmp)

[EPUB to TIFF](https://products.aspose.app/html/en/conversion/epub-to-tiff)

[EPUB to GIF](https://products.aspose.app/html/en/conversion/epub-to-gif)

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = File.OpenRead(Path.Combine(InputFolder, "sample.epub"));  

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.png"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new ImageSaveOptions();    

// Starten Sie den Konvertierungsprozess
Converter.ConvertEPUB(inputStream, options, sp);
```

*InputFolder - user input folder path.

*OutputFolder - user output folder path.

### Siehe auch

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, ImageSaveOptions, ICreateStreamProvider) {#convertepub_42}

Konvertieren Sie die EPUB-Quelle, die über einen Dateipfad bereitgestellt wird, in ein Bild. Das Ergebnis ist eine Bilddatei, die durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)‑Interfaces entsteht.

```java
public static void ConvertEPUB(String sourcePath, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Dateipfad der EPUB-Quelldatei. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| options | ImageSaveOptions | Neue erstellte Bildoptionen wie Format, Auflösung usw. Siehe die Klasse [`ImageSaveOptions `](../../../com.aspose.html.saving/imagesaveoptions/) und die [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/#save-options). |
| provider | ICreateStreamProvider | Implementierung der Schnittstelle, die verwendet wird, um einen Ausgabestream zu erhalten. Weitere Informationen zu Anbietern finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/#output-stream-providers). |

## Hinweise

Wie man EPUB in ein Bild konvertiert

EPUB ist ein E‑Book-Dateiformat, das ein standardisiertes digitales Publikationsformat bereitstellt. Es wurde vom International Digital Publishing Forum (IDPF) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt.

Das Konvertieren von EPUB‑Dateien in das PNG‑Format kann hilfreich sein, wenn Sie Dateien in eine PowerPoint‑Präsentation einbinden oder per E‑Mail versenden müssen. Bitte konvertieren Sie sie in das Bildformat und verwenden Sie sie nach Belieben! Sie können zusätzliche Konvertierungsparameter verwenden, um das gewünschte Ergebnis zu erzielen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und wie sie mithilfe einer Converter‑Klasse durchgeführt werden, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑Leitfaden finden Sie die folgenden Artikel:

[Convert EPUB to JPG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/) - You learn how to convert EPUB to JPEG image using the Aspose.HTML API and consider examples to illustrate them.

[Convert EPUB to PNG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/) - You learn how to convert EPUB to PNG using the Aspose.HTML API and apply ImageSaveOptions and ICreateStreamProvider parameters.

[Convert EPUB to BMP](https://docs.aspose.com/html/net/converting-between-formats/epub-to-bmp/) - You learn how to convert EPUB to BMP using the Aspose.HTML API and apply image save options.

[Convert EPUB to TIFF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-tiff/) - You learn how to convert EPUB to TIFF using the Aspose.HTML API and consider examples to illustrate the conversion.

[Convert EPUB to GIF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-gif/) - You find out the supported EPUB to GIFconversion scenarios and consider examples to illustrate them.

EPUB in Bild konvertieren

Um EPUB in ein Bilddateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Im Beispiel verwenden wir die Methode OpenRead() der Klasse System.IO.FileStream, um eine EPUB-Datei aus dem Dateisystem am angegebenen Pfad zu öffnen und zu lesen. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle ICreateStreamProvider als Ausgabedatenpuffer. Erstellen Sie ein neues ImageSaveOptions-Objekt mit dem erforderlichen ImageFormat. Standardmäßig ist die Eigenschaft Format PNG. Verwenden Sie die Methode ConvertEPUB() der Klasse Converter, um EPUB als Bild zu speichern. Sie müssen den EPUB inputStream, ImageSaveOptions und den Ausgabestream an die Methode ConvertEPUB() übergeben, um EPUB in ein Bild zu konvertieren. Online EPUB-Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑zu‑PNG](https://products.aspose.app/html/en/conversion/epub-to-png)‑Konverter, der EPUB in ein PNG‑Bild mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Vielleicht sind Sie auch an einer spezifischen Bildformatkonvertierung interessiert

[EPUB to JPG](https://products.aspose.app/html/en/conversion/epub-to-jpg)

[EPUB to BMP](https://products.aspose.app/html/en/conversion/epub-to-bmp)

[EPUB to TIFF](https://products.aspose.app/html/en/conversion/epub-to-tiff)

[EPUB to GIF](https://products.aspose.app/html/en/conversion/epub-to-gif)

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

EPUB zu JPG in zwei Codezeilen

```java
import System.IO;
import com.aspose.html.converters;
import com.aspose.html.rendering.image;
import com.aspose.html.saving;
...
// Öffnen Sie eine vorhandene EPUB-Datei zum Lesen.
import var stream = File.OpenRead(DataDir + "input.epub");

// Rufen Sie die Methode ConvertEPUB auf, um den EPUB-Code in ein JPG-Bild zu konvertieren.
Converter.ConvertEPUB(stream, new ImageSaveOptions(ImageFormat.Jpeg), Path.Combine(OutputDir, "convert-by-two-lines.jpg"));
```

*DataDir - user source file path.

*OutputDir - user output file path.

### Siehe auch

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, ImageSaveOptions, ICreateStreamProvider) {#convertepub_10}

Konvertieren Sie die EPUB-Quelle, die per URL bereitgestellt wird, in ein Bild. Das Ergebnis ist eine Bilddatei, die durch die Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) entsteht.

```java
public static void ConvertEPUB(Url sourceUrl, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| options | ImageSaveOptions | Die Verwendung des ImageSaveOptions‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), die [`margins`](../../../com.aspose.html.drawing/page/margin/), den [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. Siehe die Klasse [`ImageSaveOptions `](../../../com.aspose.html.saving/imagesaveoptions/). |
| provider | ICreateStreamProvider | Implementierung der Schnittstelle, die verwendet wird, um einen Ausgabestream zu erhalten. Weitere Informationen zu Anbietern finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/#output-stream-providers). |

## Hinweise

Wie man EPUB in ein Bild konvertiert

EPUB ist ein E‑Book-Dateiformat, das ein standardisiertes digitales Publikationsformat bereitstellt. Es wurde vom International Digital Publishing Forum (IDPF) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt.

Das Konvertieren von EPUB‑Dateien in das PNG‑Format kann hilfreich sein, wenn Sie Dateien in eine PowerPoint‑Präsentation einbinden oder per E‑Mail versenden müssen. Bitte konvertieren Sie sie in das Bildformat und verwenden Sie sie nach Belieben! Sie können zusätzliche Konvertierungsparameter verwenden, um das gewünschte Ergebnis zu erzielen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und wie sie mithilfe einer Converter‑Klasse durchgeführt werden, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑Leitfaden finden Sie die folgenden Artikel:

[Convert EPUB to JPG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/) - You learn how to convert EPUB to JPEG image using the Aspose.HTML API and consider examples to illustrate them.

[Convert EPUB to PNG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/) - You learn how to convert EPUB to PNG using the Aspose.HTML API and apply ImageSaveOptions and ICreateStreamProvider parameters.

[Convert EPUB to BMP](https://docs.aspose.com/html/net/converting-between-formats/epub-to-bmp/) - You learn how to convert EPUB to BMP using the Aspose.HTML API and apply image save options.

[Convert EPUB to TIFF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-tiff/) - You learn how to convert EPUB to TIFF using the Aspose.HTML API and consider examples to illustrate the conversion.

[Convert EPUB to GIF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-gif/) - You find out the supported EPUB to GIFconversion scenarios and consider examples to illustrate them.

EPUB in Bild konvertieren

Um EPUB in ein Bilddateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Im Beispiel verwenden wir die Methode OpenRead() der Klasse System.IO.FileStream, um eine EPUB-Datei aus dem Dateisystem am angegebenen Pfad zu öffnen und zu lesen. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle ICreateStreamProvider als Ausgabedatenpuffer. Erstellen Sie ein neues ImageSaveOptions-Objekt mit dem erforderlichen ImageFormat. Standardmäßig ist die Eigenschaft Format PNG. Verwenden Sie die Methode ConvertEPUB() der Klasse Converter, um EPUB als Bild zu speichern. Sie müssen den EPUB inputStream, ImageSaveOptions und den Ausgabestream an die Methode ConvertEPUB() übergeben, um EPUB in ein Bild zu konvertieren. Online EPUB-Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑zu‑PNG](https://products.aspose.app/html/en/conversion/epub-to-png)‑Konverter, der EPUB in ein PNG‑Bild mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Vielleicht sind Sie auch an einer spezifischen Bildformatkonvertierung interessiert

[EPUB to JPG](https://products.aspose.app/html/en/conversion/epub-to-jpg)

[EPUB to BMP](https://products.aspose.app/html/en/conversion/epub-to-bmp)

[EPUB to TIFF](https://products.aspose.app/html/en/conversion/epub-to-tiff)

[EPUB to GIF](https://products.aspose.app/html/en/conversion/epub-to-gif)

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  

// Url basierend auf Eingabedateipfad erstellen
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.png"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new ImageSaveOptions();

// Starten Sie den Konvertierungsprozess
Converter.ConvertEPUB(sourceUrl, options, sp);
```

*InputFolder - user input folder.

*OutputFolder - user output folder.

*ImageSaveOptions supposes PNG format of new formed image.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, Configuration, ImageSaveOptions, ICreateStreamProvider) {#convertepub_18}

Konvertieren Sie die EPUB-Quelle, die durch den Eingabe-[Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-5.0) bereitgestellt wird, in ein Bild. Das Ergebnis ist eine Bilddatei, die durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)‑Interfaces entsteht.

```java
public static void ConvertEPUB(Stream stream, Configuration configuration, 
    ImageSaveOptions options, ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | ImageSaveOptions | Die Verwendung des ImageSaveOptions‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| Anbieter | ICreateStreamProvider | Implementierung der Schnittstelle, die verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

Wie man EPUB in ein Bild konvertiert

EPUB ist ein E‑Book-Dateiformat, das ein standardisiertes digitales Publikationsformat bereitstellt. Es wurde vom International Digital Publishing Forum (IDPF) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt.

Das Konvertieren von EPUB‑Dateien in das PNG‑Format kann hilfreich sein, wenn Sie Dateien in eine PowerPoint‑Präsentation einbinden oder per E‑Mail versenden müssen. Bitte konvertieren Sie sie in das Bildformat und verwenden Sie sie nach Belieben! Sie können zusätzliche Konvertierungsparameter verwenden, um das gewünschte Ergebnis zu erzielen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und wie sie mithilfe einer Converter‑Klasse durchgeführt werden, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑Leitfaden finden Sie die folgenden Artikel:

[Convert EPUB to JPG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/) - You learn how to convert EPUB to JPEG image using the Aspose.HTML API and consider examples to illustrate them.

[Convert EPUB to PNG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/) - You learn how to convert EPUB to PNG using the Aspose.HTML API and apply ImageSaveOptions and ICreateStreamProvider parameters.

[Convert EPUB to BMP](https://docs.aspose.com/html/net/converting-between-formats/epub-to-bmp/) - You learn how to convert EPUB to BMP using the Aspose.HTML API and apply image save options.

[Convert EPUB to TIFF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-tiff/) - You learn how to convert EPUB to TIFF using the Aspose.HTML API and consider examples to illustrate the conversion.

[Convert EPUB to GIF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-gif/) - You find out the supported EPUB to GIFconversion scenarios and consider examples to illustrate them.

EPUB in Bild konvertieren

Um EPUB in ein Bilddateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Im Beispiel verwenden wir die Methode OpenRead() der Klasse System.IO.FileStream, um eine EPUB-Datei aus dem Dateisystem am angegebenen Pfad zu öffnen und zu lesen. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle ICreateStreamProvider als Ausgabedatenpuffer. Erstellen Sie ein neues ImageSaveOptions-Objekt mit dem erforderlichen ImageFormat. Standardmäßig ist die Eigenschaft Format PNG. Verwenden Sie die Methode ConvertEPUB() der Klasse Converter, um EPUB als Bild zu speichern. Sie müssen den EPUB inputStream, ImageSaveOptions und den Ausgabestream an die Methode ConvertEPUB() übergeben, um EPUB in ein Bild zu konvertieren. Online EPUB-Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑zu‑PNG](https://products.aspose.app/html/en/conversion/epub-to-png)‑Konverter, der EPUB in ein PNG‑Bild mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Vielleicht sind Sie auch an einer spezifischen Bildformatkonvertierung interessiert

[EPUB to JPG](https://products.aspose.app/html/en/conversion/epub-to-jpg)

[EPUB to BMP](https://products.aspose.app/html/en/conversion/epub-to-bmp)

[EPUB to TIFF](https://products.aspose.app/html/en/conversion/epub-to-tiff)

[EPUB to GIF](https://products.aspose.app/html/en/conversion/epub-to-gif)

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = File.OpenRead(Path.Combine(InputFolder, "sample.epub"));  


// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.png"));  


// Erstellen Sie eine Instanz der Standardoptionen
var options = new ImageSaveOptions();    


// Starten Sie den Konvertierungsprozess mit der Standardkonfiguration
Converter.ConvertEPUB(inputStream, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

*ImageSaveOptions supposes PNG format of new formed image.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, Configuration, ImageSaveOptions, ICreateStreamProvider) {#convertepub_34}

Konvertieren Sie die EPUB-Quelle, die über einen Dateipfad bereitgestellt wird, in ein Bild. Das Ergebnis ist eine Bilddatei, die durch die Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) entsteht.

```java
public static void ConvertEPUB(String sourcePath, Configuration configuration, 
    ImageSaveOptions options, ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | EPUB-Quelle, die durch einen Dateipfad definiert ist. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | ImageSaveOptions | Die Verwendung des ImageSaveOptions‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| provider | ICreateStreamProvider | Implementierung der Schnittstelle, die verwendet wird, um einen Ausgabestream zu erhalten. Siehe ein Beispiel für die ICreateStreamProvider-Implementierung in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/#output-stream-providers). |

## Hinweise

Wie man EPUB in ein Bild konvertiert

EPUB ist ein E‑Book-Dateiformat, das ein standardisiertes digitales Publikationsformat bereitstellt. Es wurde vom International Digital Publishing Forum (IDPF) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt.

Das Konvertieren von EPUB‑Dateien in das PNG‑Format kann hilfreich sein, wenn Sie Dateien in eine PowerPoint‑Präsentation einbinden oder per E‑Mail versenden müssen. Bitte konvertieren Sie sie in das Bildformat und verwenden Sie sie nach Belieben! Sie können zusätzliche Konvertierungsparameter verwenden, um das gewünschte Ergebnis zu erzielen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und wie sie mithilfe einer Converter‑Klasse durchgeführt werden, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑Leitfaden finden Sie die folgenden Artikel:

[Convert EPUB to JPG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/) - You learn how to convert EPUB to JPEG image using the Aspose.HTML API and consider examples to illustrate them.

[Convert EPUB to PNG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/) - You learn how to convert EPUB to PNG using the Aspose.HTML API and apply ImageSaveOptions and ICreateStreamProvider parameters.

[Convert EPUB to BMP](https://docs.aspose.com/html/net/converting-between-formats/epub-to-bmp/) - You learn how to convert EPUB to BMP using the Aspose.HTML API and apply image save options.

[Convert EPUB to TIFF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-tiff/) - You learn how to convert EPUB to TIFF using the Aspose.HTML API and consider examples to illustrate the conversion.

[Convert EPUB to GIF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-gif/) - You find out the supported EPUB to GIFconversion scenarios and consider examples to illustrate them.

EPUB in Bild konvertieren

Um EPUB in ein Bilddateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Im Beispiel verwenden wir die Methode OpenRead() der Klasse System.IO.FileStream, um eine EPUB-Datei aus dem Dateisystem am angegebenen Pfad zu öffnen und zu lesen. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle ICreateStreamProvider als Ausgabedatenpuffer. Erstellen Sie ein neues ImageSaveOptions-Objekt mit dem erforderlichen ImageFormat. Standardmäßig ist die Eigenschaft Format PNG. Verwenden Sie die Methode ConvertEPUB() der Klasse Converter, um EPUB als Bild zu speichern. Sie müssen den EPUB inputStream, ImageSaveOptions und den Ausgabestream an die Methode ConvertEPUB() übergeben, um EPUB in ein Bild zu konvertieren. Online EPUB-Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑zu‑PNG](https://products.aspose.app/html/en/conversion/epub-to-png)‑Konverter, der EPUB in ein PNG‑Bild mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Vielleicht sind Sie auch an einer spezifischen Bildformatkonvertierung interessiert

[EPUB to JPG](https://products.aspose.app/html/en/conversion/epub-to-jpg)

[EPUB to BMP](https://products.aspose.app/html/en/conversion/epub-to-bmp)

[EPUB to TIFF](https://products.aspose.app/html/en/conversion/epub-to-tiff)

[EPUB to GIF](https://products.aspose.app/html/en/conversion/epub-to-gif)

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters; 
...
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub"); 

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.png"));  

// Standard‑ImageSaveOptions‑Objektinstanz definieren
var options = new ImageSaveOptions(); 

// Konvertierungsprozess mit Standard‑Konfigurationsobjekt initiieren
Converter.ConvertEPUB(sourcePath, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, Configuration, ImageSaveOptions, ICreateStreamProvider) {#convertepub_2}

Konvertiere die EPUB-Quelle, die über eine URL angegeben wird, zu einem Bild. Das Ergebnis ist eine Bilddatei, die durch die Implementierung der [ICreateStreamProvider](https://apireference.aspose.com/html/net/aspose.html.io/icreatestreamprovider) Schnittstelle entsteht.

```java
public static void ConvertEPUB(Url sourceUrl, Configuration configuration, 
    ImageSaveOptions options, ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | ImageSaveOptions | Die Verwendung des ImageSaveOptions‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| provider | ICreateStreamProvider | Implementierung der Schnittstelle, die verwendet wird, um einen Ausgabestream zu erhalten. Siehe ein Beispiel für die ICreateStreamProvider-Implementierung in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/#output-stream-providers). |

## Hinweise

Wie man EPUB in ein Bild konvertiert

EPUB ist ein E‑Book-Dateiformat, das ein standardisiertes digitales Publikationsformat bereitstellt. Es wurde vom International Digital Publishing Forum (IDPF) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt.

Das Konvertieren von EPUB‑Dateien in das PNG‑Format kann hilfreich sein, wenn Sie Dateien in eine PowerPoint‑Präsentation einbinden oder per E‑Mail versenden müssen. Bitte konvertieren Sie sie in das Bildformat und verwenden Sie sie nach Belieben! Sie können zusätzliche Konvertierungsparameter verwenden, um das gewünschte Ergebnis zu erzielen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und wie sie mithilfe einer Converter‑Klasse durchgeführt werden, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑Leitfaden finden Sie die folgenden Artikel:

[Convert EPUB to JPG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-jpg/) - You learn how to convert EPUB to JPEG image using the Aspose.HTML API and consider examples to illustrate them.

[Convert EPUB to PNG](https://docs.aspose.com/html/net/converting-between-formats/epub-to-png/) - You learn how to convert EPUB to PNG using the Aspose.HTML API and apply ImageSaveOptions and ICreateStreamProvider parameters.

[Convert EPUB to BMP](https://docs.aspose.com/html/net/converting-between-formats/epub-to-bmp/) - You learn how to convert EPUB to BMP using the Aspose.HTML API and apply image save options.

[Convert EPUB to TIFF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-tiff/) - You learn how to convert EPUB to TIFF using the Aspose.HTML API and consider examples to illustrate the conversion.

[Convert EPUB to GIF](https://docs.aspose.com/html/net/converting-between-formats/epub-to-gif/) - You find out the supported EPUB to GIFconversion scenarios and consider examples to illustrate them.

EPUB in Bild konvertieren

Um EPUB in ein Bilddateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Im Beispiel verwenden wir die Methode OpenRead() der Klasse System.IO.FileStream, um eine EPUB-Datei aus dem Dateisystem am angegebenen Pfad zu öffnen und zu lesen. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle ICreateStreamProvider als Ausgabedatenpuffer. Erstellen Sie ein neues ImageSaveOptions-Objekt mit dem erforderlichen ImageFormat. Standardmäßig ist die Eigenschaft Format PNG. Verwenden Sie die Methode ConvertEPUB() der Klasse Converter, um EPUB als Bild zu speichern. Sie müssen den EPUB inputStream, ImageSaveOptions und den Ausgabestream an die Methode ConvertEPUB() übergeben, um EPUB in ein Bild zu konvertieren. Online EPUB-Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑zu‑PNG](https://products.aspose.app/html/en/conversion/epub-to-png)‑Konverter, der EPUB in ein PNG‑Bild mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Vielleicht sind Sie auch an einer spezifischen Bildformatkonvertierung interessiert

[EPUB to JPG](https://products.aspose.app/html/en/conversion/epub-to-jpg)

[EPUB to BMP](https://products.aspose.app/html/en/conversion/epub-to-bmp)

[EPUB to TIFF](https://products.aspose.app/html/en/conversion/epub-to-tiff)

[EPUB to GIF](https://products.aspose.app/html/en/conversion/epub-to-gif)

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.saving; 
import com.aspose.html.converters;
...
// Erstellen Sie die Quell-URL anhand des Eingabedateipfads
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.png"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new ImageSaveOptions();

// Konvertierungsprozess mit Standard‑Konfiguration initiieren
Converter.ConvertEPUB(sourceUrl, new Configuration(), options, sp);

```

*InputFolder - user source file path.

*OutputFolder - user output file path.

*ImageSaveOptions supposes PNG format of new formed image.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, XpsSaveOptions, String) {#convertepub_31}

Konvertieren Sie die EPUB-Quelle, die über einen Eingabestream bereitgestellt wird, zu XPS. Das Ergebnis ist eine XPS-Datei, die durch den vollständigen Pfad definiert wird.

```java
public static void ConvertEPUB(Stream stream, XpsSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | Stream | Eingabestream als Konvertierungsquelle. Siehe die Stream-Spezifikation in der [official source](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-5.0). |
| options | XpsSaveOptions | Konvertierungsoptionen. Die Verwendung des Objekts [`XpsSaveOptions `](../../../com.aspose.html.saving/xpssaveoptions/) ermöglicht es Ihnen, den Rendering-Prozess anzupassen; Sie können die Seitengröße, Ränder, CSS usw. festlegen. |
| outputPath | Zeichenkette | Vollständiger .xps-Dateipfad als Ergebnis der Ausgabe-Konvertierung. |

## Hinweise

Wie man EPUB zu XPS konvertiert

Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den von Microsoft erstellten XML Paper Specifications basieren. Sie wurde als Ersatz des EMF-Dateiformats entwickelt und ist dem PDF-Dateiformat ähnlich, verwendet jedoch XML für Layout-, Erscheinungs- und Druckinformationen eines Dokuments.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB-Konvertierungsszenarien und wie man sie mithilfe einer [`Converter`](../)-Klasse ausführt, die alle Low-Level-Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB Converter XPS-spezifischen Leitfaden finden Sie den folgenden Artikel:

[Convert EPUB to XPS](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/) - You learn how to convert an EPUB document into XML Paper Specification ([XPS](https://docs.fileformat.com/page-description-language/xps/)) file format, use save options and ICreateStreamProvider parameters.

EPUB zu XPS konvertieren

Um EPUB in das XPS-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues XpsSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der Klasse XpsSaveOptions zu verwenden. Verwenden Sie die Methode ConvertEPUB() der statischen Klasse Converter, um EPUB als XPS-Datei zu speichern. Sie müssen das EPUB-Quelldatum, XpsSaveOptions und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Online EPUB‑zu‑XPS‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑to‑XPS](https://products.aspose.app/html/en/conversion/epub-to-xps)‑Konverter, der EPUB in eine XPS‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import Aspose.Html;
import com.aspose.html.converters;
import com.aspose.html.saving;
import System.Drawing;
import com.aspose.html.drawing;
...
  // Öffnen Sie eine vorhandene EPUB-Datei zum Lesen
  using var stream = File.OpenRead(DataDir + "input.epub");

  // Bereiten Sie einen Pfad vor, um die konvertierte Datei zu speichern
  String savePath = Path.Combine(OutputDir, "input-options.xps");
   
  // Erstellen Sie eine Instanz von XpsSaveOptions. Richten Sie die Seitengröße ein und ändern Sie die Hintergrundfarbe zu LightGray
  var options = new XpsSaveOptions()
  {
    PageSetup =
      {
        AnyPage = new Page()
        {
          Size = new com.aspose.html.drawing.Size(Length.FromPixels(500), Length.FromPixels(500))
        }
      },
    BackgroundColor = Color.LightGray
  };
   
  // Rufen Sie die Methode ConvertEPUB auf, um EPUB in XPS zu konvertieren
  Converter.ConvertEPUB(stream, options, savePath); 
```

*DataDir - some user input folder.

*OutputDir - user output folder.

### Siehe auch

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, XpsSaveOptions, String) {#convertepub_47}

Konvertieren Sie die EPUB-Quelle, die über den Eingabe‑EPUB-Dateipfad bereitgestellt wird, zu XPS. Das Ergebnis ist eine XPS-Datei, die über den vollständigen Pfad definiert wird.

```java
public static void ConvertEPUB(String sourcePath, XpsSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Dateipfad der EPUB-Quelldatei. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| options | XpsSaveOptions | Konvertierungsoptionen. [`XpsSaveOptions `](../../../com.aspose.html.saving/xpssaveoptions/)Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media type`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. |
| outputPath | Zeichenkette | Vollständiger .xps-Dateipfad als Ergebnis der Ausgabe-Konvertierung. |

## Hinweise

Wie man EPUB zu XPS konvertiert

Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den von Microsoft erstellten XML Paper Specifications basieren. Sie wurde als Ersatz des EMF-Dateiformats entwickelt und ist dem PDF-Dateiformat ähnlich, verwendet jedoch XML für Layout-, Erscheinungs- und Druckinformationen eines Dokuments.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB-Konvertierungsszenarien und wie man sie mithilfe einer [`Converter`](../)-Klasse ausführt, die alle Low-Level-Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB Converter XPS-spezifischen Leitfaden finden Sie den folgenden Artikel:

[Convert EPUB to XPS](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/) - You learn how to convert an EPUB document into XML Paper Specification ([XPS](https://docs.fileformat.com/page-description-language/xps/)) file format, use save options and ICreateStreamProvider parameters.

EPUB zu XPS konvertieren

Um EPUB in das XPS-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues XpsSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der Klasse XpsSaveOptions zu verwenden. Verwenden Sie die Methode ConvertEPUB() der statischen Klasse Converter, um EPUB als XPS‑Datei zu speichern. Sie müssen das EPUB‑Quelldatum, [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Online EPUB‑zu‑XPS‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑to‑XPS](https://products.aspose.app/html/en/conversion/epub-to-xps)‑Konverter, der EPUB in eine XPS‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.saving;
import com.aspose.html.converters;
...
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub");

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.xps");

// Erstellen Sie eine Instanz der Standardoptionen
var options = new XpsSaveOptions();

// Konvertierungsprozess mit Standard‑Konfiguration initiieren
Converter.ConvertEPUB(sourcePath, options, resultPath);  
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, XpsSaveOptions, String) {#convertepub_15}

Konvertieren Sie die EPUB-Quelle, die über eine URL bereitgestellt wird, zu einer XPS-Datei, die über den vollständigen Pfad definiert ist. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/).

```java
public static void ConvertEPUB(Url sourceUrl, XpsSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| options | XpsSaveOptions | Konvertierungsoptionen. [`XpsSaveOptions `](../../../com.aspose.html.saving/xpssaveoptions/)Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media type`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. |
| outputPath | Zeichenkette | Vollständiger .xps-Dateipfad als Ergebnis der Ausgabe-Konvertierung. |

## Hinweise

Wie man EPUB zu XPS konvertiert

Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den von Microsoft erstellten XML Paper Specifications basieren. Sie wurde als Ersatz des EMF-Dateiformats entwickelt und ist dem PDF-Dateiformat ähnlich, verwendet jedoch XML für Layout-, Erscheinungs- und Druckinformationen eines Dokuments.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB-Konvertierungsszenarien und wie man sie mithilfe einer [`Converter`](../)-Klasse ausführt, die alle Low-Level-Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB Converter XPS-spezifischen Leitfaden finden Sie den folgenden Artikel:

[Convert EPUB to XPS](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/) - You learn how to convert an EPUB document into XML Paper Specification ([XPS](https://docs.fileformat.com/page-description-language/xps/)) file format, use save options and ICreateStreamProvider parameters.

EPUB zu XPS konvertieren

Um EPUB in das XPS-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues XpsSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der Klasse XpsSaveOptions zu verwenden. Verwenden Sie die Methode ConvertEPUB() der statischen Klasse Converter, um EPUB als XPS‑Datei zu speichern. Sie müssen das EPUB‑Quelldatum, XpsSaveOptions und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten.

Online EPUB‑zu‑XPS‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑to‑XPS](https://products.aspose.app/html/en/conversion/epub-to-xps)‑Konverter, der EPUB in eine XPS‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.saving; 
import com.aspose.html.converters;
...
// Erstellen Sie die Quell-URL anhand des Eingabedateipfads
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.xps");

// Erstellen Sie eine Instanz der Standardoptionen
var options = new XpsSaveOptions();

// Konvertierungsprozess initiieren
Converter.ConvertEPUB(sourceUrl, options, resultPath);





*InputFolder - user input directory.

```

*OutputFolder - user output directory.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, Configuration, XpsSaveOptions, String) {#convertepub_23}

Konvertieren Sie die EPUB-Quelle, die über einen Eingabe-[Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-5.0) bereitgestellt wird, zu XPS. Das Ergebnis ist eine XPS-Datei, die über den vollständigen Pfad definiert wird.

```java
public static void ConvertEPUB(Stream stream, Configuration configuration, XpsSaveOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | XpsSaveOptions | Konvertierungsoptionen. [`XpsSaveOptions `](../../../com.aspose.html.saving/xpssaveoptions/)Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media type`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. |
| outputPath | Zeichenkette | Vollständiger .xps-Dateipfad als Ergebnis der Ausgabe-Konvertierung. |

## Hinweise

Wie man EPUB zu XPS konvertiert

Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den von Microsoft erstellten XML Paper Specifications basieren. Sie wurde als Ersatz des EMF-Dateiformats entwickelt und ist dem PDF-Dateiformat ähnlich, verwendet jedoch XML für Layout-, Erscheinungs- und Druckinformationen eines Dokuments.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB-Konvertierungsszenarien und wie man sie mithilfe einer [`Converter`](../)-Klasse ausführt, die alle Low-Level-Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB Converter XPS-spezifischen Leitfaden finden Sie den folgenden Artikel:

[Convert EPUB to XPS](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/) - You learn how to convert an EPUB document into XML Paper Specification ([XPS](https://docs.fileformat.com/page-description-language/xps/)) file format, use save options and ICreateStreamProvider parameters.

EPUB zu XPS konvertieren

Um EPUB in das XPS-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB‑Methode definieren. Verwenden Sie eine bekannte oder benutzerdefinierte ICreateStreamProvider‑Schnittstellenimplementierung als Ausgabedatenpuffer. Wir können eine einfachere Alternative als Ergebnis‑Ausgabedateipfad verwenden. Erstellen Sie ein neues XpsSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der XpsSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als XPS‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten, XpsSaveOptions und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungseinstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑XPS‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑to‑XPS](https://products.aspose.app/html/en/conversion/epub-to-xps)‑Konverter, der EPUB in eine XPS‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.saving; 
import com.aspose.html.converters;
...

// Öffnen Sie eine vorhandene EPUB-Datei zum Lesen
import var stream = File.OpenRead(DataDir + "input.epub");

// Bereiten Sie einen Pfad für das Speichern der konvertierten Datei vor
String savePath = Path.Combine(OutputDir, "input-output.xps");       
   
// XpsSaveOptions initialisieren
var options = new XpsSaveOptions();
   
// Rufen Sie die Methode ConvertEPUB auf, um EPUB in XPS zu konvertieren
Converter.ConvertEPUB(stream, new Configuration(), options, savePath);





*DataDir - user input folder.

```

*OutputDir - user output folder.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, Configuration, XpsSaveOptions, String) {#convertepub_39}

Konvertieren Sie die EPUB-Quelle, die über den Eingabe‑EPUB-Dateipfad bereitgestellt wird, zu XPS. Das Ergebnis ist eine XPS-Datei, die über den vollständigen Pfad definiert wird.

```java
public static void ConvertEPUB(String sourcePath, Configuration configuration, 
    XpsSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Dateipfad der EPUB-Quelldatei. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| configuration | Configuration | Die Umgebungskonfiguration. Stellt das [Konfiguration](https://apireference.aspose.com/html/net/aspose.html/configuration) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | XpsSaveOptions | Konvertierungsoptionen. [XpsSaveOptions ](https://apireference.aspose.com/html/net/aspose.html.saving/xpssaveoptions) Objektverwendung ermöglicht es Ihnen, den Renderprozess anzupassen; Sie können die Seitengröße, Ränder, CSS usw. angeben. |
| outputPath | Zeichenkette | Vollständiger .xps-Dateipfad als Ergebnis der Ausgabe-Konvertierung. |

## Hinweise

Wie man EPUB zu XPS konvertiert

Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den von Microsoft erstellten XML Paper Specifications basieren. Sie wurde als Ersatz des EMF-Dateiformats entwickelt und ist dem PDF-Dateiformat ähnlich, verwendet jedoch XML für Layout-, Erscheinungs- und Druckinformationen eines Dokuments.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB-Konvertierungsszenarien und wie man sie mithilfe einer [`Converter`](../)-Klasse ausführt, die alle Low-Level-Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB Converter XPS-spezifischen Leitfaden finden Sie den folgenden Artikel:

[Convert EPUB to XPS](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/) - You learn how to convert an EPUB document into XML Paper Specification ([XPS](https://docs.fileformat.com/page-description-language/xps/)) file format, use save options and ICreateStreamProvider parameters.

EPUB zu XPS konvertieren

Um EPUB in das XPS-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB‑Methode definieren. Verwenden Sie eine bekannte oder benutzerdefinierte ICreateStreamProvider‑Schnittstellenimplementierung als Ausgabedatenpuffer. Wir können eine einfachere Alternative als Ergebnis‑Ausgabedateipfad verwenden. Erstellen Sie ein neues XpsSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der XpsSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als XPS‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten, XpsSaveOptions und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungseinstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑XPS‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑to‑XPS](https://products.aspose.app/html/en/conversion/epub-to-xps)‑Konverter, der EPUB in eine XPS‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.saving;
import com.aspose.html.converters;
...
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub");

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.xps");

// Erstellen Sie eine Instanz der Standardoptionen
var options = new XpsSaveOptions();

// Konvertierungsprozess mit Standard‑Konfiguration initiieren
Converter.ConvertEPUB(sourcePath, new Configuration(), options, resultPath);  
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, Configuration, XpsSaveOptions, String) {#convertepub_7}

Konvertieren Sie die EPUB-Quelle, die über eine URL bereitgestellt wird, zu einer XPS-Datei, die über den vollständigen Pfad definiert ist. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/).

```java
public static void ConvertEPUB(Url sourceUrl, Configuration configuration, XpsSaveOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungskonfiguration. Stellt das [Konfiguration](https://apireference.aspose.com/html/net/aspose.html/configuration) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | XpsSaveOptions | Konvertierungsoptionen. [XpsSaveOptions ](https://apireference.aspose.com/html/net/aspose.html.saving/xpssaveoptions) Objektverwendung ermöglicht es Ihnen, den Renderprozess anzupassen; Sie können die Seitengröße, Ränder, CSS usw. angeben. |
| outputPath | Zeichenkette | Vollständiger .xps-Dateipfad als Ergebnis der Ausgabe-Konvertierung. |

## Hinweise

Wie man EPUB zu XPS konvertiert

Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den von Microsoft erstellten XML Paper Specifications basieren. Sie wurde als Ersatz des EMF-Dateiformats entwickelt und ist dem PDF-Dateiformat ähnlich, verwendet jedoch XML für Layout-, Erscheinungs- und Druckinformationen eines Dokuments.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB-Konvertierungsszenarien und wie man sie mithilfe einer [`Converter`](../)-Klasse ausführt, die alle Low-Level-Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB Converter XPS-spezifischen Leitfaden finden Sie den folgenden Artikel:

[Convert EPUB to XPS](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/) - You learn how to convert an EPUB document into XML Paper Specification ([XPS](https://docs.fileformat.com/page-description-language/xps/)) file format, use save options and ICreateStreamProvider parameters.

EPUB zu XPS konvertieren

Um EPUB in das XPS-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB‑Methode definieren. Verwenden Sie eine bekannte oder benutzerdefinierte ICreateStreamProvider‑Schnittstellenimplementierung als Ausgabedatenpuffer. Wir können eine einfachere Alternative als Ergebnis‑Ausgabedateipfad verwenden. Erstellen Sie ein neues XpsSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der XpsSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als XPS‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten, XpsSaveOptions und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungseinstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑XPS‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑to‑XPS](https://products.aspose.app/html/en/conversion/epub-to-xps)‑Konverter, der EPUB in eine XPS‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.saving;
import com.aspose.html.converters;
...
// Erstellen Sie die Quell-URL anhand des Eingabedateipfads
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.xps");

// Erstellen Sie eine Instanz der Standardoptionen
var options = new XpsSaveOptions();

// Konvertierungsprozess mit Standardkonfiguration starten
Converter.ConvertEPUB(sourceUrl, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, XpsSaveOptions, ICreateStreamProvider) {#convertepub_30}

Konvertieren Sie die EPUB‑Quelle, die durch den Eingabe‑[Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-5.0) bereitgestellt wird, zu XPS. Das Ergebnis sind XPS‑Ausgabedaten, die durch eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung definiert werden.

```java
public static void ConvertEPUB(Stream stream, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| options | XpsSaveOptions | Konvertierungsoptionen. [`XpsSaveOptions `](../../../com.aspose.html.saving/xpssaveoptions/) Objektverwendung ermöglicht es Ihnen, den Renderprozess anzupassen; Sie können die [`Seiten­größe`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`Ränder`](../../../com.aspose.html.drawing/page/margin/), [`CSS‑Medientyp`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. |
| provider | ICreateStreamProvider | Implementierung der Schnittstelle, die verwendet wird, um einen Ausgabestream zu erhalten. Siehe das ICreateStreamProvider‑Implementierungsbeispiel in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/#output-stream-providers). |

## Hinweise

Wie man EPUB zu XPS konvertiert

Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den von Microsoft erstellten XML Paper Specifications basieren. Sie wurde als Ersatz des EMF-Dateiformats entwickelt und ist dem PDF-Dateiformat ähnlich, verwendet jedoch XML für Layout-, Erscheinungs- und Druckinformationen eines Dokuments.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB-Konvertierungsszenarien und wie man sie mithilfe einer [`Converter`](../)-Klasse ausführt, die alle Low-Level-Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB Converter XPS-spezifischen Leitfaden finden Sie den folgenden Artikel:

[Convert EPUB to XPS](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/) - You learn how to convert an EPUB document into XML Paper Specification ([XPS](https://docs.fileformat.com/page-description-language/xps/)) file format, use save options and ICreateStreamProvider parameters.

EPUB zu XPS konvertieren

Um EPUB in das XPS-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB‑Methode definieren. Verwenden Sie eine bekannte oder benutzerdefinierte ICreateStreamProvider‑Schnittstellenimplementierung als Ausgabedatenpuffer. Wir können eine einfachere Alternative als Ergebnis‑Ausgabedateipfad verwenden. Erstellen Sie ein neues XpsSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der XpsSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als XPS‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten, XpsSaveOptions und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungseinstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑XPS‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑to‑XPS](https://products.aspose.app/html/en/conversion/epub-to-xps)‑Konverter, der EPUB in eine XPS‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import Aspose.Html;
import System.Linq;
import com.aspose.html.converters;
import com.aspose.html.saving;
...
 // Erstellen Sie eine Instanz von MemoryStreamProvider
 using var streamProvider = new MemoryStreamProvider();

 // Öffnen Sie eine vorhandene EPUB-Datei zum Lesen
 using var stream = File.OpenRead(DataDir + "input.epub");
  
 // Bereiten Sie einen Pfad vor, um die konvertierte Datei zu speichern
 String savePath = Path.Combine(OutputDir, "stream-provider.xps");
  
 // Konvertieren Sie EPUB zu XPS mithilfe der MemoryStreamProvider‑Klasse
 Converter.ConvertEPUB(stream, new XpsSaveOptions(), streamProvider);
  
 // Zugriff auf den Speicherstream erhalten, der die Ergebnisdaten enthält
 var memory = streamProvider.Streams.First();
 memory.Seek(0, SeekOrigin.Begin);

 // Schreiben Sie die Ergebnisdaten in die Ausgabedatei
 using (FileStream fs = File.Create(savePath))
 {
  memory.CopyTo(fs);
 }
```

*DataDir - user source file path.

*OutputDir- user output file path.

*See MemoryStreamProvider class as ICreateStreamProvider implementation in [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/#output-stream-providers).

### Siehe auch

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, XpsSaveOptions, ICreateStreamProvider) {#convertepub_46}

Konvertieren Sie die EPUB‑Quelle, die durch den Eingabe‑EPUB‑Dateipfad bereitgestellt wird, zu XPS. Das Ergebnis sind XPS‑Ausgabedaten, die durch eine bekannte oder benutzerdefinierte [`ICreateStreamProvider `](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung definiert werden.

```java
public static void ConvertEPUB(String sourcePath, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Dateipfad der EPUB-Quelldatei. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| options | XpsSaveOptions | Konvertierungsoptionen. [XpsSaveOptions ](https://apireference.aspose.com/html/net/aspose.html.saving/xpssaveoptions) Objektverwendung ermöglicht es Ihnen, den Renderprozess anzupassen; Sie können die Seitengröße, Ränder, CSS usw. angeben. |
| provider | ICreateStreamProvider | Implementierung der Schnittstelle, die verwendet wird, um einen Ausgabestream zu erhalten. Siehe das erweiterte Beispiel in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/#output-stream-providers). |

## Hinweise

Wie man EPUB zu XPS konvertiert

Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den von Microsoft erstellten XML Paper Specifications basieren. Sie wurde als Ersatz des EMF-Dateiformats entwickelt und ist dem PDF-Dateiformat ähnlich, verwendet jedoch XML für Layout-, Erscheinungs- und Druckinformationen eines Dokuments.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB-Konvertierungsszenarien und wie man sie mithilfe einer [`Converter`](../)-Klasse ausführt, die alle Low-Level-Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB Converter XPS-spezifischen Leitfaden finden Sie den folgenden Artikel:

[Convert EPUB to XPS](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/) - You learn how to convert an EPUB document into XML Paper Specification ([XPS](https://docs.fileformat.com/page-description-language/xps/)) file format, use save options and ICreateStreamProvider parameters.

EPUB zu XPS konvertieren

Um EPUB in das XPS-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues XpsSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der Klasse XpsSaveOptions zu verwenden. Verwenden Sie die Methode ConvertEPUB() der statischen Klasse Converter, um EPUB als XPS-Datei zu speichern. Sie müssen das EPUB-Quelldatum, XpsSaveOptions und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Online EPUB‑zu‑XPS‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑to‑XPS](https://products.aspose.app/html/en/conversion/epub-to-xps)‑Konverter, der EPUB in eine XPS‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.saving; 
import com.aspose.html.converters;

// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub");

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.xps"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new XpsSaveOptions();

// Konvertierungsprozess mit Standard‑Konfiguration initiieren
Converter.ConvertEPUB(sourcePath, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, XpsSaveOptions, ICreateStreamProvider) {#convertepub_14}

Konvertieren Sie die EPUB‑Quelle, die durch eine URL bereitgestellt wird, zu einer XPS‑Datei, die durch einen vollständigen Pfad definiert ist. Das Ergebnis sind XPS‑Ausgabedaten, die durch eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung definiert werden.

```java
public static void ConvertEPUB(Url sourceUrl, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| options | XpsSaveOptions | Konvertierungsoptionen. [`XpsSaveOptions `](../../../com.aspose.html.saving/xpssaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die Seitengröße, Ränder, CSS usw. angeben. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/#save-options). |
| provider | ICreateStreamProvider | Implementierung der [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), die verwendet wird, um einen Ausgabestream zu erhalten. Siehe fortgeschrittenes Beispiel in [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/#output-stream-providers). |

## Hinweise

Wie man EPUB zu XPS konvertiert

Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den von Microsoft erstellten XML Paper Specifications basieren. Sie wurde als Ersatz des EMF-Dateiformats entwickelt und ist dem PDF-Dateiformat ähnlich, verwendet jedoch XML für Layout-, Erscheinungs- und Druckinformationen eines Dokuments.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB-Konvertierungsszenarien und wie man sie mithilfe einer [`Converter`](../)-Klasse ausführt, die alle Low-Level-Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB Converter XPS-spezifischen Leitfaden finden Sie den folgenden Artikel:

[Convert EPUB to XPS](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/) - You learn how to convert an EPUB document into XML Paper Specification ([XPS](https://docs.fileformat.com/page-description-language/xps/)) file format, use save options and ICreateStreamProvider parameters.

EPUB zu XPS konvertieren

Um EPUB in das XPS-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB‑Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Wir können eine einfachere Alternative als Ergebnis‑Ausgabedateipfad verwenden. Erstellen Sie ein neues XpsSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der Klasse XpsSaveOptions zu verwenden. Verwenden Sie die Methode ConvertEPUB() der statischen Klasse Converter, um EPUB als XPS‑Datei zu speichern. Sie müssen das EPUB‑Quelldatum, XpsSaveOptions und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Online EPUB‑zu‑XPS‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑to‑XPS](https://products.aspose.app/html/en/conversion/epub-to-xps)‑Konverter, der EPUB in eine XPS‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.saving; 
import com.aspose.html.converters;

// Erstellen Sie die Quell-URL anhand des Eingabedateipfads
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.xps"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new XpsSaveOptions();

// Konvertierungsprozess initiieren
Converter.ConvertEPUB(sourceUrl, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, Configuration, XpsSaveOptions, ICreateStreamProvider) {#convertepub_22}

Konvertieren Sie die EPUB‑Quelle, die durch den Eingabe‑[Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-5.0) bereitgestellt wird, zu XPS. Das Ergebnis sind XPS‑Ausgabedaten, die durch eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung definiert werden.

```java
public static void ConvertEPUB(Stream stream, Configuration configuration, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | XpsSaveOptions | Konvertierungsoptionen. [`XpsSaveOptions `](../../../com.aspose.html.saving/xpssaveoptions/) Objektverwendung ermöglicht es Ihnen, den Renderprozess anzupassen; Sie können die [`Seiten­größe`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`Ränder`](../../../com.aspose.html.drawing/page/margin/), [`CSS‑Medientyp`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. |
| provider | ICreateStreamProvider | Implementierung der [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstelle, die verwendet wird, um einen Ausgabestream zu erhalten. Siehe fortgeschrittenes Beispiel in [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/#output-stream-providers). |

## Hinweise

Wie man EPUB zu XPS konvertiert

Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den von Microsoft erstellten XML Paper Specifications basieren. Sie wurde als Ersatz des EMF-Dateiformats entwickelt und ist dem PDF-Dateiformat ähnlich, verwendet jedoch XML für Layout-, Erscheinungs- und Druckinformationen eines Dokuments.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB-Konvertierungsszenarien und wie man sie mithilfe einer [`Converter`](../)-Klasse ausführt, die alle Low-Level-Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB Converter XPS-spezifischen Leitfaden finden Sie den folgenden Artikel:

[Convert EPUB to XPS](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/) - You learn how to convert an EPUB document into XML Paper Specification ([XPS](https://docs.fileformat.com/page-description-language/xps/)) file format, use save options and ICreateStreamProvider parameters.

EPUB zu XPS konvertieren

Um EPUB in das XPS-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB‑Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Wir können eine einfachere Alternative als Ergebnis‑Ausgabedateipfad verwenden. Erstellen Sie ein neues XpsSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der Klasse XpsSaveOptions zu verwenden. Verwenden Sie die Methode ConvertEPUB() der statischen Klasse Converter, um EPUB als XPS‑Datei zu speichern. Sie müssen das EPUB‑Quelldatum, XpsSaveOptions und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungseinstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑XPS‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑to‑XPS](https://products.aspose.app/html/en/conversion/epub-to-xps)‑Konverter, der EPUB in eine XPS‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.saving; 
import com.aspose.html.converters;

// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = File.OpenRead(Path.Combine(InputFolder, "sample.epub"));  

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.xps"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new XpsSaveOptions();

// Konvertierungsprozess mit Standard‑Konfiguration initiieren
Converter.ConvertEPUB(inputStream, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, Configuration, XpsSaveOptions, ICreateStreamProvider) {#convertepub_38}

Konvertieren Sie die EPUB‑Quelle, die durch den Eingabe‑EPUB‑Dateipfad angegeben wird, zu XPS. Das Ergebnis ist XPS‑Ausgabedaten, definiert durch eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung.

```java
public static void ConvertEPUB(String sourcePath, Configuration configuration, 
    XpsSaveOptions options, ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Dateipfad der EPUB-Quelldatei. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | XpsSaveOptions | Konvertierungsoptionen. Die Verwendung des Objekts [`XpsSaveOptions `](../../../com.aspose.html.saving/xpssaveoptions/) ermöglicht es Ihnen, den Rendering-Prozess anzupassen; Sie können die Seitengröße, Ränder, CSS usw. festlegen. |
| provider | ICreateStreamProvider | Implementierung der [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstelle, die verwendet wird, um einen Ausgabestream zu erhalten. Siehe fortgeschrittenes Beispiel in [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/#output-stream-providers). |

## Hinweise

Wie man EPUB zu XPS konvertiert

Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den von Microsoft erstellten XML Paper Specifications basieren. Sie wurde als Ersatz des EMF-Dateiformats entwickelt und ist dem PDF-Dateiformat ähnlich, verwendet jedoch XML für Layout-, Erscheinungs- und Druckinformationen eines Dokuments.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB-Konvertierungsszenarien und wie man sie mithilfe einer [`Converter`](../)-Klasse ausführt, die alle Low-Level-Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB Converter XPS-spezifischen Leitfaden finden Sie den folgenden Artikel:

[Convert EPUB to XPS](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/) - You learn how to convert an EPUB document into XML Paper Specification ([XPS](https://docs.fileformat.com/page-description-language/xps/)) file format, use save options and ICreateStreamProvider parameters.

EPUB zu XPS konvertieren

Um EPUB in das XPS-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB‑Methode definieren. Verwenden Sie eine bekannte oder benutzerdefinierte ICreateStreamProvider‑Schnittstellenimplementierung als Ausgabedatenpuffer. Wir können eine einfachere Alternative als Ergebnis‑Ausgabedateipfad verwenden. Erstellen Sie ein neues XpsSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der XpsSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als XPS‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten, XpsSaveOptions und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungseinstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑XPS‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑to‑XPS](https://products.aspose.app/html/en/conversion/epub-to-xps)‑Konverter, der EPUB in eine XPS‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.saving; 
import com.aspose.html.converters;

// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub");

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.xps"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new XpsSaveOptions();

// Konvertierungsprozess mit Standard‑Konfiguration initiieren
Converter.ConvertEPUB(sourcePath, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, Configuration, XpsSaveOptions, ICreateStreamProvider) {#convertepub_6}

Konvertieren Sie die EPUB‑Quelle, die durch eine URL bereitgestellt wird, zu einer XPS‑Datei, die durch einen vollständigen Pfad definiert ist. Das Ergebnis sind XPS‑Ausgabedaten, die durch eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung definiert werden.

```java
public static void ConvertEPUB(Url sourceUrl, Configuration configuration, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | XpsSaveOptions | Konvertierungsoptionen. [`XpsSaveOptions `](../../../com.aspose.html.saving/xpssaveoptions/)Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), usw. festlegen. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/#save-options). |
| provider | ICreateStreamProvider | Implementierung der [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstelle, die verwendet wird, um einen Ausgabestream zu erhalten. Siehe fortgeschrittenes Beispiel in [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/#output-stream-providers). |

## Hinweise

Wie man EPUB zu XPS konvertiert

Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den von Microsoft erstellten XML Paper Specifications basieren. Sie wurde als Ersatz des EMF-Dateiformats entwickelt und ist dem PDF-Dateiformat ähnlich, verwendet jedoch XML für Layout-, Erscheinungs- und Druckinformationen eines Dokuments.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB-Konvertierungsszenarien und wie man sie mithilfe einer [`Converter`](../)-Klasse ausführt, die alle Low-Level-Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB Converter XPS-spezifischen Leitfaden finden Sie den folgenden Artikel:

[Convert EPUB to XPS](https://docs.aspose.com/html/net/converting-between-formats/epub-to-xps/) - You learn how to convert an EPUB document into XML Paper Specification ([XPS](https://docs.fileformat.com/page-description-language/xps/)) file format, use save options and ICreateStreamProvider parameters.

EPUB zu XPS konvertieren

Um EPUB in das XPS-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB‑Methode definieren. Verwenden Sie eine bekannte oder benutzerdefinierte ICreateStreamProvider‑Schnittstellenimplementierung als Ausgabedatenpuffer. Wir können eine einfachere Alternative als Ergebnis‑Ausgabedateipfad verwenden. Erstellen Sie ein neues XpsSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der XpsSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als XPS‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten, XpsSaveOptions und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungseinstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑XPS‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[EPUB‑to‑XPS](https://products.aspose.app/html/en/conversion/epub-to-xps)‑Konverter, der EPUB in eine XPS‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.saving; 
import com.aspose.html.converters;

// Erstellen Sie die Quell-URL anhand des Eingabedateipfads
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, " sample.xps");

// Erstellen Sie eine Instanz der Standardoptionen
var options = new XpsSaveOptions();

// Konvertierungsprozess mit Standard‑Konfiguration initiieren
Converter.ConvertEPUB(sourceUrl, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, DocSaveOptions, String) {#convertepub_25}

Konvertieren Sie die EPUB-Quelldatei, die über einen vollständigen Pfad angegeben wird, zu DOCX. Das Ergebnis ist eine DOCX-Datei, die durch den vollständigen Pfad definiert wird.

```java
public static void ConvertEPUB(Stream stream, DocSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| stream | Stream | Die Konvertierungsquelle wird durch die Eingabe‑[Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-5.0) bereitgestellt. |
| options | DocSaveOptions | Konvertierungsoptionen. [`DocSaveOptions `](../../../com.aspose.html.saving/docsaveoptions/)Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), usw. festlegen. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#save-options). |
| outputPath | Zeichenkette | Vollständiger .docx-Dateipfad als Ergebnis der Ausgabe‑Konvertierung. |

## Hinweise

Wie man EPUB nach DOCX konvertiert

DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Dieses Format ist beliebt, weil es eine breite Palette von Formatierungsfunktionen unterstützt und den Benutzern zahlreiche Möglichkeiten bietet, jede Art von Dokument zu erstellen. DOCX‑Dateien können mit Word 2007 und späteren Versionen geöffnet werden, jedoch nicht mit den früheren Versionen von MS Word, die das DOC‑Dateiformat unterstützen. Die Konvertierung von EPUB zu DOCX wird häufig benötigt, um das DOCX‑Format für bestimmte Benutzeraufgaben zu nutzen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste unterstützter EPUB‑Konvertierungsszenarien und wie man sie mit der Klasse [`Converter`](../) ausführt, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑DOCX‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to DOCX ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [DOCX](https://docs.fileformat.com/word-processing/docx/) document using ConvertEPUB() methods of the Converter class and how to apply [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB nach DOCX konvertieren

Um das EPUB‑zu‑DOCX‑Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB‑Datei. Als Beispiel können wir den Quellpfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider‑Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues DocSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitenformat, Ränder, CSS usw. Es ist möglich, die Standardinstanz der DocSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als docx‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten entweder als Dateipfad oder Eingabestream sowie Url, DocSaveOptions‑Instanz und Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungs‑Einstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑DOCX‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu DOC](https://products.aspose.app/html/en/conversion/epub-to-docx)[X](https://products.aspose.app/html/en/conversion/epub-to-xps) Konverter, der EPUB in DOCX‑Dateien mit hoher Qualität, einfach und schnell konvertiert. Einfach hochladen, Ihre Dateien konvertieren und die Ergebnisse in wenigen Sekunden erhalten!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = File.OpenRead(Path.Combine(InputFolder, "sample.epub"));  

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.docx");

// Erstellen Sie eine Instanz der Standardoptionen
var options = new DocSaveOptions();   

// Konvertierungsprozess initiieren
Converter.ConvertEPUB(inputStream, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, DocSaveOptions, String) {#convertepub_41}

Konvertieren Sie die EPUB-Quelle, die über einen vollständigen Dateipfad angegeben wird, zu DOCX. Das Ergebnis ist eine DOCX-Datei, die durch den Ausgabedateipfad erzeugt wird.

```java
public static void ConvertEPUB(String sourcePath, DocSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | EPUB‑Quelldateipfad als Eingabeparameter. |
| options | DocSaveOptions | Konvertierungsoptionen. [`DocSaveOptions `](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`Seitengröße`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/),[` Ränder`](../../../com.aspose.html.drawing/page/margin/), [`CSS‑Medientyp`](../../../com.aspose.html.rendering/mediatype/), usw. angeben. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#save-options). |
| outputPath | Zeichenkette | Vollständiger .docx-Dateipfad als Ergebnis der Ausgabe‑Konvertierung. |

## Hinweise

Wie man EPUB nach DOCX konvertiert

DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Dieses Format ist beliebt, weil es eine breite Palette von Formatierungsfunktionen unterstützt und den Benutzern zahlreiche Möglichkeiten bietet, jede Art von Dokument zu erstellen. DOCX‑Dateien können mit Word 2007 und späteren Versionen geöffnet werden, jedoch nicht mit den früheren Versionen von MS Word, die das DOC‑Dateiformat unterstützen. Die Konvertierung von EPUB zu DOCX wird häufig benötigt, um das DOCX‑Format für bestimmte Benutzeraufgaben zu nutzen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste unterstützter EPUB‑Konvertierungsszenarien und wie man sie mit der Klasse [`Converter`](../) ausführt, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑DOCX‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to DOCX ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [DOCX](https://docs.fileformat.com/word-processing/docx/) document using ConvertEPUB() methods of the Converter class and how to apply [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB nach DOCX konvertieren

Um das EPUB‑zu‑DOCX‑Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB‑Datei. Als Beispiel können wir den Quellpfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider‑Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues DocSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitenformat, Ränder, CSS usw. Es ist möglich, die Standardinstanz der DocSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als docx‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten entweder als Dateipfad oder Eingabestream sowie Url, DocSaveOptions‑Instanz und Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungs‑Einstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑DOCX‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu DOC](https://products.aspose.app/html/en/conversion/epub-to-docx)[X](https://products.aspose.app/html/en/conversion/epub-to-xps) Konverter, der EPUB in DOCX‑Dateien mit hoher Qualität, einfach und schnell konvertiert. Einfach hochladen, Ihre Dateien konvertieren und die Ergebnisse in wenigen Sekunden erhalten!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub");

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.docx");

// Standard‑Optionen‑Instanz definieren
var options = new DocSaveOptions();

// Konvertierungsprozess starten
Converter.ConvertEPUB(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, DocSaveOptions, String) {#convertepub_9}

Konvertieren Sie die EPUB-Quelle, die über eine URL bereitgestellt wird. Das Ergebnis ist eine DOCX-Datei, die über den Ausgabedateipfad erstellt wird.

```java
public static void ConvertEPUB(Url sourceUrl, DocSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Nutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`Seitengröße`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`Ränder`](../../../com.aspose.html.drawing/page/margin/), [`Auflösungen`](../../../com.aspose.html.rendering.image/imagerenderingoptions/), [`CSS‑Medientyp`](../../../com.aspose.html.rendering/mediatype/), usw. angeben. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#save-options). |
| outputPath | Zeichenkette | Vollständiger .docx-Dateipfad als Ergebnis der Ausgabe‑Konvertierung. |

## Hinweise

Wie man EPUB nach DOCX konvertiert

DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Dieses Format ist beliebt, weil es eine breite Palette von Formatierungsfunktionen unterstützt und den Benutzern zahlreiche Möglichkeiten bietet, jede Art von Dokument zu erstellen. DOCX‑Dateien können mit Word 2007 und späteren Versionen geöffnet werden, jedoch nicht mit den früheren Versionen von MS Word, die das DOC‑Dateiformat unterstützen. Die Konvertierung von EPUB zu DOCX wird häufig benötigt, um das DOCX‑Format für bestimmte Benutzeraufgaben zu nutzen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste unterstützter EPUB‑Konvertierungsszenarien und wie man sie mit der Klasse [`Converter`](../) ausführt, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑DOCX‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to DOCX ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [DOCX](https://docs.fileformat.com/word-processing/docx/) document using ConvertEPUB() methods of the Converter class and how to apply [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB nach DOCX konvertieren

Um das EPUB‑zu‑DOCX‑Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB‑Datei. Als Beispiel können wir den Quellpfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider‑Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues DocSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitenformat, Ränder, CSS usw. Es ist möglich, die Standardinstanz der DocSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als docx‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten entweder als Dateipfad oder Eingabestream sowie Url, DocSaveOptions‑Instanz und Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungs‑Einstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑DOCX‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu DOC](https://products.aspose.app/html/en/conversion/epub-to-docx)[X](https://products.aspose.app/html/en/conversion/epub-to-xps) Konverter, der EPUB in DOCX‑Dateien mit hoher Qualität, einfach und schnell konvertiert. Einfach hochladen, Ihre Dateien konvertieren und die Ergebnisse in wenigen Sekunden erhalten!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Erstellen Sie die Quell-URL anhand des Eingabedateipfads
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.docx");

// Standard‑Optionen‑Instanz definieren
var options = new DocSaveOptions();

// Konvertierungsprozess starten
Converter.ConvertEPUB(sourceUrl, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, Configuration, DocSaveOptions, String) {#convertepub_17}

Konvertieren Sie die EPUB-Quelle, die über einen Daten‑Eingabestream bereitgestellt wird. Das Ergebnis ist eine DOCX-Datei, die über den Ausgabedateipfad erstellt wird.

```java
public static void ConvertEPUB(Stream stream, Configuration configuration, DocSaveOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | DocSaveOptions | Konvertierungsoptionen. [`DocSaveOptions `](../../../com.aspose.html.saving/docsaveoptions/)Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), usw. festlegen. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#save-options). |
| outputPath | Zeichenkette | Vollständiger .docx-Dateipfad als Ergebnis der Ausgabe‑Konvertierung. |

## Hinweise

Wie man EPUB nach DOCX konvertiert

DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Dieses Format ist beliebt, weil es eine breite Palette von Formatierungsfunktionen unterstützt und den Benutzern zahlreiche Möglichkeiten bietet, jede Art von Dokument zu erstellen. DOCX‑Dateien können mit Word 2007 und späteren Versionen geöffnet werden, jedoch nicht mit den früheren Versionen von MS Word, die das DOC‑Dateiformat unterstützen. Die Konvertierung von EPUB zu DOCX wird häufig benötigt, um das DOCX‑Format für bestimmte Benutzeraufgaben zu nutzen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste unterstützter EPUB‑Konvertierungsszenarien und wie man sie mit der Klasse [`Converter`](../) ausführt, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑DOCX‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to DOCX ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [DOCX](https://docs.fileformat.com/word-processing/docx/) document using ConvertEPUB() methods of the Converter class and how to apply [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB nach DOCX konvertieren

Um das EPUB‑zu‑DOCX‑Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB‑Datei. Als Beispiel können wir den Quellpfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider‑Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues DocSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitenformat, Ränder, CSS usw. Es ist möglich, die Standardinstanz der DocSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als docx‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten entweder als Dateipfad oder Eingabestream sowie Url, DocSaveOptions‑Instanz und Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungs‑Einstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑DOCX‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu DOC](https://products.aspose.app/html/en/conversion/epub-to-docx)[X](https://products.aspose.app/html/en/conversion/epub-to-xps) Konverter, der EPUB in DOCX‑Dateien mit hoher Qualität, einfach und schnell konvertiert. Einfach hochladen, Ihre Dateien konvertieren und die Ergebnisse in wenigen Sekunden erhalten!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = File.OpenRead(Path.Combine(InputFolder, "sample.epub"));  

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.docx");

// Erstellen Sie eine Instanz der Standardoptionen
var options = new DocSaveOptions();   

// Konvertierungsprozess mit Standardkonfiguration starten
Converter.ConvertEPUB(inputStream, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, Configuration, DocSaveOptions, String) {#convertepub_33}

Konvertieren Sie die EPUB-Quelle, die über einen vollständigen Dateipfad angegeben wird, zu DOCX. Das Ergebnis ist eine DOCX-Datei, die durch den Ausgabedateipfad erzeugt wird.

```java
public static void ConvertEPUB(String sourcePath, Configuration configuration, 
    DocSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Dateipfad der EPUB-Quelldatei. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | DocSaveOptions | Konvertierungsoptionen. [DocSaveOptions ](https://apireference.aspose.com/html/net/aspose.html.saving/docsaveoptions) Objektverwendung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die Seitengröße, Ränder, CSS usw. angeben. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#save-options). |
| outputPath | Zeichenkette | Vollständiger .docx-Dateipfad als Ergebnis der Ausgabe‑Konvertierung. |

## Hinweise

Wie man EPUB nach DOCX konvertiert

DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Dieses Format ist beliebt, weil es eine breite Palette von Formatierungsfunktionen unterstützt und den Benutzern zahlreiche Möglichkeiten bietet, jede Art von Dokument zu erstellen. DOCX‑Dateien können mit Word 2007 und späteren Versionen geöffnet werden, jedoch nicht mit den früheren Versionen von MS Word, die das DOC‑Dateiformat unterstützen. Die Konvertierung von EPUB zu DOCX wird häufig benötigt, um das DOCX‑Format für bestimmte Benutzeraufgaben zu nutzen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste unterstützter EPUB‑Konvertierungsszenarien und wie man sie mit der Klasse [`Converter`](../) ausführt, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑DOCX‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to DOCX ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [DOCX](https://docs.fileformat.com/word-processing/docx/) document using ConvertEPUB() methods of the Converter class and how to apply [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB nach DOCX konvertieren

Um das EPUB‑zu‑DOCX‑Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB‑Datei. Als Beispiel können wir den Quellpfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider‑Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues DocSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitenformat, Ränder, CSS usw. Es ist möglich, die Standardinstanz der DocSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als docx‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten entweder als Dateipfad oder Eingabestream sowie Url, DocSaveOptions‑Instanz und Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungs‑Einstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑DOCX‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu DOC](https://products.aspose.app/html/en/conversion/epub-to-docx)[X](https://products.aspose.app/html/en/conversion/epub-to-xps) Konverter, der EPUB in DOCX‑Dateien mit hoher Qualität, einfach und schnell konvertiert. Einfach hochladen, Ihre Dateien konvertieren und die Ergebnisse in wenigen Sekunden erhalten!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub");

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.docx");

// Standard‑Optionen‑Instanz definieren
var options = new DocSaveOptions();

// Konvertierungsprozess mit Standardkonfiguration starten
Converter.ConvertEPUB(sourcePath, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, Configuration, DocSaveOptions, String) {#convertepub_1}

Konvertieren Sie die EPUB-Quelle, die über eine URL bereitgestellt wird. Das Ergebnis ist eine DOCX-Datei, die über den Ausgabedateipfad erstellt wird.

```java
public static void ConvertEPUB(Url sourceUrl, Configuration configuration, DocSaveOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Nutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`Seitengröße`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`Ränder`](../../../com.aspose.html.drawing/page/margin/), [`Auflösungen`](../../../com.aspose.html.rendering.image/imagerenderingoptions/), [`CSS‑Medientyp`](../../../com.aspose.html.rendering/mediatype/), usw. angeben. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#save-options). |
| outputPath | Zeichenkette | Vollständiger .docx-Dateipfad als Ergebnis der Ausgabe‑Konvertierung. |

## Hinweise

Wie man EPUB nach DOCX konvertiert

DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Dieses Format ist beliebt, weil es eine breite Palette von Formatierungsfunktionen unterstützt und den Benutzern zahlreiche Möglichkeiten bietet, jede Art von Dokument zu erstellen. DOCX‑Dateien können mit Word 2007 und späteren Versionen geöffnet werden, jedoch nicht mit den früheren Versionen von MS Word, die das DOC‑Dateiformat unterstützen. Die Konvertierung von EPUB zu DOCX wird häufig benötigt, um das DOCX‑Format für bestimmte Benutzeraufgaben zu nutzen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste unterstützter EPUB‑Konvertierungsszenarien und wie man sie mit der Klasse [`Converter`](../) ausführt, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑DOCX‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to DOCX ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [DOCX](https://docs.fileformat.com/word-processing/docx/) document using ConvertEPUB() methods of the Converter class and how to apply [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB nach DOCX konvertieren

Um das EPUB‑zu‑DOCX‑Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB‑Datei. Als Beispiel können wir den Quellpfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider‑Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues DocSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitenformat, Ränder, CSS usw. Es ist möglich, die Standardinstanz der DocSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als docx‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten entweder als Dateipfad oder Eingabestream sowie Url, DocSaveOptions‑Instanz und Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungs‑Einstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑DOCX‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu DOC](https://products.aspose.app/html/en/conversion/epub-to-docx)[X](https://products.aspose.app/html/en/conversion/epub-to-xps) Konverter, der EPUB in DOCX‑Dateien mit hoher Qualität, einfach und schnell konvertiert. Einfach hochladen, Ihre Dateien konvertieren und die Ergebnisse in wenigen Sekunden erhalten!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Erstellen Sie die Quell-URL anhand des Eingabedateipfads
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Pfad zur Ergebnisdatei der Formularkonvertierung
var resultPath = Path.Combine(OutputFolder, "sample.docx");

// Erstellen Sie eine Instanz der Standardoptionen
var options = new DocSaveOptions();

// Starten Sie den Konvertierungsprozess mit der Standardkonfiguration
Converter.ConvertEPUB(sourceUrl, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, DocSaveOptions, ICreateStreamProvider) {#convertepub_24}

Konvertieren Sie die EPUB-Quelle als Eingabestream zu DOCX. Das Ergebnis ist eine DOCX-Datei, die durch eine ICreateStreamProvider‑Implementierung erzeugt wird.

```java
public static void ConvertEPUB(Stream stream, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| options | DocSaveOptions | Konvertierungsoptionen. [`DocSaveOptions `](../../../com.aspose.html.saving/docsaveoptions/)Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), usw. festlegen. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces, das verwendet wird, um einen Ausgabestream zu erhalten. Siehe ein erweitertes Beispiel in [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#output-stream-providers). |

## Hinweise

Wie man EPUB nach DOCX konvertiert

DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Dieses Format ist beliebt, weil es eine breite Palette von Formatierungsfunktionen unterstützt und den Benutzern zahlreiche Möglichkeiten bietet, jede Art von Dokument zu erstellen. DOCX‑Dateien können mit Word 2007 und späteren Versionen geöffnet werden, jedoch nicht mit den früheren Versionen von MS Word, die das DOC‑Dateiformat unterstützen. Die Konvertierung von EPUB zu DOCX wird häufig benötigt, um das DOCX‑Format für bestimmte Benutzeraufgaben zu nutzen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste unterstützter EPUB‑Konvertierungsszenarien und wie man sie mit der Klasse [`Converter`](../) ausführt, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑DOCX‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to DOCX ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [DOCX](https://docs.fileformat.com/word-processing/docx/) document using ConvertEPUB() methods of the Converter class and how to apply [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB nach DOCX konvertieren

Um das EPUB‑zu‑DOCX‑Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB‑Datei. Als Beispiel können wir den Quellpfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider‑Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues DocSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitenformat, Ränder, CSS usw. Es ist möglich, die Standardinstanz der DocSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als docx‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten entweder als Dateipfad oder Eingabestream sowie Url, DocSaveOptions‑Instanz und Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungs‑Einstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑DOCX‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu DOC](https://products.aspose.app/html/en/conversion/epub-to-docx)[X](https://products.aspose.app/html/en/conversion/epub-to-xps) Konverter, der EPUB in DOCX‑Dateien mit hoher Qualität, einfach und schnell konvertiert. Einfach hochladen, Ihre Dateien konvertieren und die Ergebnisse in wenigen Sekunden erhalten!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = File.OpenRead(Path.Combine(InputFolder, "sample.epub"));  

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.docx"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new DocSaveOptions();   

// Konvertierungsprozess initiieren
Converter.ConvertEPUB(inputStream, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, DocSaveOptions, ICreateStreamProvider) {#convertepub_40}

Konvertieren Sie die EPUB‑Quelle, die durch einen vollständigen Dateipfad angegeben wird, in DOCX. Das Ergebnis sind Ausgabedaten, die durch die Implementierung von [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) erzeugt werden.

```java
public static void ConvertEPUB(String sourcePath, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Dateipfad der EPUB-Quelldatei. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| options | DocSaveOptions | Konvertierungsoptionen. [`DocSaveOptions `](../../../com.aspose.html.saving/docsaveoptions/)Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), usw. festlegen. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces, das verwendet wird, um einen Ausgabestream zu erhalten. Siehe ein erweitertes Beispiel in [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#output-stream-providers). |

## Hinweise

Wie man EPUB nach DOCX konvertiert

DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Dieses Format ist beliebt, weil es eine breite Palette von Formatierungsfunktionen unterstützt und den Benutzern zahlreiche Möglichkeiten bietet, jede Art von Dokument zu erstellen. DOCX‑Dateien können mit Word 2007 und späteren Versionen geöffnet werden, jedoch nicht mit den früheren Versionen von MS Word, die das DOC‑Dateiformat unterstützen. Die Konvertierung von EPUB zu DOCX wird häufig benötigt, um das DOCX‑Format für bestimmte Benutzeraufgaben zu nutzen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste unterstützter EPUB‑Konvertierungsszenarien und wie man sie mit der Klasse [`Converter`](../) ausführt, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑DOCX‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to DOCX ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [DOCX](https://docs.fileformat.com/word-processing/docx/) document using ConvertEPUB() methods of the Converter class and how to apply [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB nach DOCX konvertieren

Um das EPUB‑zu‑DOCX‑Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB‑Datei. Als Beispiel können wir den Quellpfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider‑Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues DocSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitenformat, Ränder, CSS usw. Es ist möglich, die Standardinstanz der DocSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als docx‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten entweder als Dateipfad oder Eingabestream sowie Url, DocSaveOptions‑Instanz und Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungs‑Einstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑DOCX‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu DOC](https://products.aspose.app/html/en/conversion/epub-to-docx)[X](https://products.aspose.app/html/en/conversion/epub-to-xps) Konverter, der EPUB in DOCX‑Dateien mit hoher Qualität, einfach und schnell konvertiert. Einfach hochladen, Ihre Dateien konvertieren und die Ergebnisse in wenigen Sekunden erhalten!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub");

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.docx"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new DocSaveOptions ();   

// Starten Sie den Konvertierungsprozess
Converter.ConvertEPUB(sourcePath, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, DocSaveOptions, ICreateStreamProvider) {#convertepub_8}

Konvertieren Sie die EPUB-Quelle, die über eine URL bereitgestellt wird. Das Ergebnis sind Ausgabedaten, die durch die Implementierung der ICreateStreamProvider‑Schnittstelle gebildet werden.

```java
public static void ConvertEPUB(Url sourceUrl, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Nutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die Seitengröße, Ränder, Auflösungen, CSS usw. angeben. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces, das verwendet wird, um einen Ausgabestream zu erhalten. Siehe ein erweitertes Beispiel in [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#output-stream-providers). |

## Hinweise

Wie man EPUB nach DOCX konvertiert

DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Dieses Format ist beliebt, weil es eine breite Palette von Formatierungsfunktionen unterstützt und den Benutzern zahlreiche Möglichkeiten bietet, jede Art von Dokument zu erstellen. DOCX‑Dateien können mit Word 2007 und späteren Versionen geöffnet werden, jedoch nicht mit den früheren Versionen von MS Word, die das DOC‑Dateiformat unterstützen. Die Konvertierung von EPUB zu DOCX wird häufig benötigt, um das DOCX‑Format für bestimmte Benutzeraufgaben zu nutzen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste unterstützter EPUB‑Konvertierungsszenarien und wie man sie mit der Klasse [`Converter`](../) ausführt, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑DOCX‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to DOCX ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [DOCX](https://docs.fileformat.com/word-processing/docx/) document using ConvertEPUB() methods of the Converter class and how to apply [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB nach DOCX konvertieren

Um das EPUB‑zu‑DOCX‑Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB‑Datei. Als Beispiel können wir den Quellpfad als ersten Parameter der Methode ConvertEPUB definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider‑Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis‑Ausgabepfad verwenden. Erstellen Sie ein neues DocSaveOptions‑Objekt mit einer Reihe bevorzugter Parameter wie Seitenformat, Ränder, CSS usw. Es ist möglich, die Standardinstanz der DocSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als docx‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten entweder als Dateipfad oder Eingabestream sowie Url, DocSaveOptions‑Instanz und Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die Konfiguration verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt, das zum Einrichten der Umgebungs‑Einstellungen für die Anwendung verwendet wird. Online EPUB‑zu‑DOCX‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu DOC](https://products.aspose.app/html/en/conversion/epub-to-docx)[X](https://products.aspose.app/html/en/conversion/epub-to-xps) Konverter, der EPUB in DOCX‑Dateien mit hoher Qualität, einfach und schnell konvertiert. Einfach hochladen, Ihre Dateien konvertieren und die Ergebnisse in wenigen Sekunden erhalten!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Erstellen Sie die Quell-URL anhand des Eingabedateipfads
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.docx"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new DocSaveOptions ();   

// Konvertierungsprozess initiieren
Converter.ConvertEPUB(sourceUrl, options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, Configuration, DocSaveOptions, ICreateStreamProvider) {#convertepub_16}

Konvertieren Sie die EPUB-Quelle, die über einen Daten‑Eingabestream bereitgestellt wird. Das Ergebnis sind Ausgabedaten, die durch die Implementierung der ICreateStreamProvider‑Schnittstelle gebildet werden.

```java
public static void ConvertEPUB(Stream stream, Configuration configuration, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Nutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`Seitengröße`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`Ränder`](../../../com.aspose.html.drawing/page/margin/), [`Auflösungen`](../../../com.aspose.html.rendering.image/imagerenderingoptions/), [`CSS‑Medientyp`](../../../com.aspose.html.rendering/mediatype/), usw. angeben. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces, das verwendet wird, um einen Ausgabestream zu erhalten. Siehe ein erweitertes Beispiel in [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#output-stream-providers). |

## Hinweise

Wie man EPUB nach DOCX konvertiert

DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Dieses Format ist beliebt, weil es eine breite Palette von Formatierungsfunktionen unterstützt und den Benutzern zahlreiche Möglichkeiten bietet, jede Art von Dokument zu erstellen. DOCX‑Dateien können mit Word 2007 und späteren Versionen geöffnet werden, jedoch nicht mit den früheren Versionen von MS Word, die das DOC‑Dateiformat unterstützen. Die Konvertierung von EPUB zu DOCX wird häufig benötigt, um das DOCX‑Format für bestimmte Benutzeraufgaben zu nutzen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste unterstützter EPUB‑Konvertierungsszenarien und wie man sie mit der Klasse [`Converter`](../) ausführt, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑DOCX‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to DOCX ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [DOCX](https://docs.fileformat.com/word-processing/docx/) document using ConvertEPUB() methods of the Converter class and how to apply [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB nach DOCX konvertieren

Um das EPUB‑zu‑DOCX‑Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB‑Methode definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider‑Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis‑Ausgabedateipfad verwenden. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der DocSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als DOCX‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten als Dateipfad oder Eingabestream sowie Url, DocSaveOptions‑Instanz und Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt verwenden, das zum Einrichten der Umgebungseinstellungen für die Anwendung dient. Online EPUB‑zu‑DOCX‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu DOC](https://products.aspose.app/html/en/conversion/epub-to-docx)[X](https://products.aspose.app/html/en/conversion/epub-to-xps) Konverter, der EPUB in DOCX‑Dateien mit hoher Qualität, einfach und schnell konvertiert. Einfach hochladen, Ihre Dateien konvertieren und die Ergebnisse in wenigen Sekunden erhalten!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = File.OpenRead(Path.Combine(InputFolder, "sample.epub"));  

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.docx"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new DocSaveOptions();   

// Konvertierungsprozess mit Standardkonfiguration starten
Converter.ConvertEPUB(inputStream, new Configuration(), options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, Configuration, DocSaveOptions, ICreateStreamProvider) {#convertepub_32}

Konvertieren Sie die EPUB‑Quelle, die durch einen vollständigen Dateipfad angegeben ist, zu DOCX. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces erzeugt wird.

```java
public static void ConvertEPUB(String sourcePath, Configuration configuration, 
    DocSaveOptions options, ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Dateipfad der EPUB-Quelldatei. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | DocSaveOptions | Konvertierungsoptionen. [`DocSaveOptions `](../../../com.aspose.html.saving/docsaveoptions/)Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), usw. festlegen. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces, das verwendet wird, um einen Ausgabestream zu erhalten. Siehe ein erweitertes Beispiel in [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#output-stream-providers). |

## Hinweise

Wie man EPUB nach DOCX konvertiert

DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Dieses Format ist beliebt, weil es eine breite Palette von Formatierungsfunktionen unterstützt und den Benutzern zahlreiche Möglichkeiten bietet, jede Art von Dokument zu erstellen. DOCX‑Dateien können mit Word 2007 und späteren Versionen geöffnet werden, jedoch nicht mit den früheren Versionen von MS Word, die das DOC‑Dateiformat unterstützen. Die Konvertierung von EPUB zu DOCX wird häufig benötigt, um das DOCX‑Format für bestimmte Benutzeraufgaben zu nutzen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste unterstützter EPUB‑Konvertierungsszenarien und wie man sie mit der Klasse [`Converter`](../) ausführt, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑DOCX‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to DOCX ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [DOCX](https://docs.fileformat.com/word-processing/docx/) document using ConvertEPUB() methods of the Converter class and how to apply [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB nach DOCX konvertieren

Um das EPUB‑zu‑DOCX‑Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB‑Methode definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider‑Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis‑Ausgabedateipfad verwenden. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der DocSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als DOCX‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten als Dateipfad oder Eingabestream sowie Url, DocSaveOptions‑Instanz und Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt verwenden, das zum Einrichten der Umgebungseinstellungen für die Anwendung dient. Online EPUB‑zu‑DOCX‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu DOC](https://products.aspose.app/html/en/conversion/epub-to-docx)[X](https://products.aspose.app/html/en/conversion/epub-to-xps) Konverter, der EPUB in DOCX‑Dateien mit hoher Qualität, einfach und schnell konvertiert. Einfach hochladen, Ihre Dateien konvertieren und die Ergebnisse in wenigen Sekunden erhalten!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub");

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.docx"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new DocSaveOptions ();   

// Starten Sie den Konvertierungsprozess
Converter.ConvertEPUB(sourcePath, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, Configuration, DocSaveOptions, ICreateStreamProvider) {#convertepub}

Konvertieren Sie die EPUB‑Quelle, die über eine URL bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces erzeugt wird.

```java
public static void ConvertEPUB(Url sourceUrl, Configuration configuration, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungskonfiguration. Stellt das [Konfiguration](https://apireference.aspose.com/html/net/aspose.html/configuration) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Nutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`Seitengröße`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`Ränder`](../../../com.aspose.html.drawing/page/margin/), [`Auflösungen`](../../../com.aspose.html.rendering.image/imagerenderingoptions/), [`CSS‑Medientyp`](../../../com.aspose.html.rendering/mediatype/), usw. angeben. Siehe [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces, das verwendet wird, um einen Ausgabestream zu erhalten. Siehe ein erweitertes Beispiel in [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/#output-stream-providers). |

## Hinweise

Wie man EPUB nach DOCX konvertiert

DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Dieses Format ist beliebt, weil es eine breite Palette von Formatierungsfunktionen unterstützt und den Benutzern zahlreiche Möglichkeiten bietet, jede Art von Dokument zu erstellen. DOCX‑Dateien können mit Word 2007 und späteren Versionen geöffnet werden, jedoch nicht mit den früheren Versionen von MS Word, die das DOC‑Dateiformat unterstützen. Die Konvertierung von EPUB zu DOCX wird häufig benötigt, um das DOCX‑Format für bestimmte Benutzeraufgaben zu nutzen.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste unterstützter EPUB‑Konvertierungsszenarien und wie man sie mit der Klasse [`Converter`](../) ausführt, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie bequem und einfach zu verwenden. Im EPUB‑Converter‑DOCX‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to DOCX ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-docx/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [DOCX](https://docs.fileformat.com/word-processing/docx/) document using ConvertEPUB() methods of the Converter class and how to apply [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB nach DOCX konvertieren

Um das EPUB‑zu‑DOCX‑Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Zum Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB‑Methode definieren. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider‑Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis‑Ausgabedateipfad verwenden. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Ränder, CSS usw. Es ist möglich, die Standardinstanz der DocSaveOptions‑Klasse zu verwenden. Verwenden Sie die ConvertEPUB()‑Methode der statischen Converter‑Klasse, um EPUB als DOCX‑Datei zu speichern. Sie müssen die EPUB‑Quelldaten als Dateipfad oder Eingabestream sowie Url, DocSaveOptions‑Instanz und Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt verwenden, das zum Einrichten der Umgebungseinstellungen für die Anwendung dient. Online EPUB‑zu‑DOCX‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu DOC](https://products.aspose.app/html/en/conversion/epub-to-docx)[X](https://products.aspose.app/html/en/conversion/epub-to-xps) Konverter, der EPUB in DOCX‑Dateien mit hoher Qualität, einfach und schnell konvertiert. Einfach hochladen, Ihre Dateien konvertieren und die Ergebnisse in wenigen Sekunden erhalten!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Url basierend auf Eingabedateipfad erstellen
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.docx"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new DocSaveOptions();   

// Konvertierungsprozess mit Standardkonfiguration starten
Converter.ConvertEPUB(sourceUrl, new Configuration(), options, sp);





*InputFolder - user source file path.



```

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, PdfSaveOptions, String) {#convertepub_29}

Konvertieren Sie die EPUB-Quelle, die über einen Daten‑Eingabestream bereitgestellt wird. Das Ergebnis ist eine PDF-Datei, die durch den Ausgabedateipfad erzeugt wird.

```java
public static void ConvertEPUB(Stream stream, PdfSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | EPUB‑Quelldateipfad als Eingabeparameter. |
| options | PdfSaveOptions | Konvertierungsoptionen. Die Verwendung des [`PdfSaveOption`](../../../com.aspose.html.saving/pdfsaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. Siehe [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#save-options). |
| outputPath | Zeichenkette | Vollständiger .pdf-Dateipfad als Ergebnis der Konvertierung. |

## Hinweise

Wie man EPUB zu PDF konvertiert

EPUB ist ein E‑Book‑Dateiformat, das ein standardisiertes digitales Veröffentlichungsformat bereitstellt. Es wurde vom International Digital Publishing Forum ([IDPF](http://idpf.org/)) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt. Die Konvertierung von EPUB zu PDF ist häufig erforderlich, um die Vorteile des PDF‑Formats zu nutzen. Das PDF‑Dateiformat kann vollständig Informationen wie Text, Bilder, Hyperlinks, Formularfelder, Rich Media, Metadaten usw. enthalten. PDF‑Dateien können mit Adobe Acrobat Reader/Writer und den meisten modernen Browsern wie Chrome, Safari, Firefox geöffnet werden. Sie sind für den Druck optimiert und eignen sich ideal zur Erstellung physischer Kopien Ihrer Dokumente; Sie können zudem die Sicherheitseinstellungen für PDF konfigurieren.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und deren Durchführung mithilfe einer [`Converter`](../) Klasse, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB‑Converter‑PDF‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to PDF ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [PDF](https://docs.fileformat.com/pdf/) document using ConvertEPUB() methods of the Converter class and how to apply [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB zu PDF konvertieren

Um EPUB in das PDF-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB-Methode festlegen. Alternativ können wir einen Eingabestream oder eine Url-Objektinstanz verwenden. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis-Ausgabedateipfad verwenden. Erstellen Sie ein neues PdfSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Rändern, CSS usw. Es ist möglich, die Standardinstanz der PdfSaveOptions-Klasse zu verwenden. Verwenden Sie die ConvertEPUB()-Methode der statischen Converter-Klasse, um EPUB als PDF-Datei zu speichern. Sie müssen das EPUB-Quelldatum als Dateipfad oder Eingabestream sowie Url, eine PdfSaveOptions-Instanz und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die `configuration` verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt und zum Einrichten der Umgebungsparameter für die Anwendung verwendet wird. Online EPUB-zu-PDF-Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu PDF](https://products.aspose.app/html/en/conversion/epub-to-pdf) Konverter, der EPUB in PDF-Dateien mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = File.OpenRead(Path.Combine(InputFolder, "sample.epub"));  

// Formular Ergebnis-Dateipfad  
var resultPath = Path.Combine(OutputFolder, "sample.pdf"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new PdfSaveOptions();   

// Starten Sie den Konvertierungsprozess
Converter.ConvertEPUB(inputStream, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, PdfSaveOptions, String) {#convertepub_45}

Konvertieren Sie die EPUB-Quelle, die über einen vollständigen Dateipfad bereitgestellt wird, zu PDF. Das Ergebnis ist eine PDF-Datei, die über den Ausgabedateipfad erstellt wird.

```java
public static void ConvertEPUB(String sourcePath, PdfSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Dateipfad der EPUB-Quelldatei. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| options | PdfSaveOptions | Konvertierungsoptionen. Die Verwendung des [`PdfSaveOption`](../../../com.aspose.html.saving/pdfsaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. Siehe [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#save-options). |
| outputPath | Zeichenkette | Vollständiger .pdf-Dateipfad als Ergebnis der Konvertierung. |

## Hinweise

Wie man EPUB zu PDF konvertiert

EPUB ist ein E‑Book‑Dateiformat, das ein standardisiertes digitales Veröffentlichungsformat bereitstellt. Es wurde vom International Digital Publishing Forum ([IDPF](http://idpf.org/)) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt. Die Konvertierung von EPUB zu PDF ist häufig erforderlich, um die Vorteile des PDF‑Formats zu nutzen. Das PDF‑Dateiformat kann vollständig Informationen wie Text, Bilder, Hyperlinks, Formularfelder, Rich Media, Metadaten usw. enthalten. PDF‑Dateien können mit Adobe Acrobat Reader/Writer und den meisten modernen Browsern wie Chrome, Safari, Firefox geöffnet werden. Sie sind für den Druck optimiert und eignen sich ideal zur Erstellung physischer Kopien Ihrer Dokumente; Sie können zudem die Sicherheitseinstellungen für PDF konfigurieren.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und deren Durchführung mithilfe einer [`Converter`](../) Klasse, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB‑Converter‑PDF‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to PDF ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [PDF](https://docs.fileformat.com/pdf/) document using ConvertEPUB() methods of the Converter class and how to apply [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB zu PDF konvertieren

Um EPUB in das PDF-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB-Methode festlegen. Alternativ können wir einen Eingabestream oder eine Url-Objektinstanz verwenden. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis-Ausgabedateipfad verwenden. Erstellen Sie ein neues [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Rändern, CSS usw. Es ist möglich, die Standardinstanz der PdfSaveOptions-Klasse zu verwenden. Verwenden Sie die ConvertEPUB()-Methode der statischen Converter-Klasse, um EPUB als PDF-Datei zu speichern. Sie müssen das EPUB-Quelldatum als Dateipfad oder Eingabestream sowie Url, eine PdfSaveOptions-Instanz und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die `configuration` verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt und zum Einrichten der Umgebungsparameter für die Anwendung verwendet wird. Online EPUB-zu-PDF-Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu PDF](https://products.aspose.app/html/en/conversion/epub-to-pdf) Konverter, der EPUB in PDF-Dateien mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub");

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.pdf");

// Standard‑Optionen‑Instanz definieren
var options = new PdfSaveOptions();

// Konvertierungsprozess starten
Converter.ConvertEPUB(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, PdfSaveOptions, String) {#convertepub_13}

Konvertieren Sie die EPUB-Quelle, die über eine URL bereitgestellt wird. Das Ergebnis ist eine PDF-Datei, die über den Ausgabedateipfad erstellt wird.

```java
public static void ConvertEPUB(Url sourceUrl, PdfSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) Verwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`file permissions`](../../../com.aspose.html.rendering.pdf.encryption/pdfencryptioninfo/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. Siehe [Aspose Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#save-options). |
| outputPath | Zeichenkette | Vollständiger .pdf-Dateipfad als Ergebnis der Konvertierung. |

## Hinweise

Wie man EPUB zu PDF konvertiert

EPUB ist ein E‑Book‑Dateiformat, das ein standardisiertes digitales Veröffentlichungsformat bereitstellt. Es wurde vom International Digital Publishing Forum ([IDPF](http://idpf.org/)) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt. Die Konvertierung von EPUB zu PDF ist häufig erforderlich, um die Vorteile des PDF‑Formats zu nutzen. Das PDF‑Dateiformat kann vollständig Informationen wie Text, Bilder, Hyperlinks, Formularfelder, Rich Media, Metadaten usw. enthalten. PDF‑Dateien können mit Adobe Acrobat Reader/Writer und den meisten modernen Browsern wie Chrome, Safari, Firefox geöffnet werden. Sie sind für den Druck optimiert und eignen sich ideal zur Erstellung physischer Kopien Ihrer Dokumente; Sie können zudem die Sicherheitseinstellungen für PDF konfigurieren.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und deren Durchführung mithilfe einer [`Converter`](../) Klasse, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB‑Converter‑PDF‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to PDF ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [PDF](https://docs.fileformat.com/pdf/) document using ConvertEPUB() methods of the Converter class and how to apply [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB zu PDF konvertieren

Um EPUB in das PDF-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB-Methode festlegen. Alternativ können wir einen Eingabestream oder eine Url-Objektinstanz verwenden. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis-Ausgabedateipfad verwenden. Erstellen Sie ein neues PdfSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Rändern, CSS usw. Es ist möglich, die Standardinstanz der PdfSaveOptions-Klasse zu verwenden. Verwenden Sie die ConvertEPUB()-Methode der statischen Converter-Klasse, um EPUB als PDF-Datei zu speichern. Sie müssen das EPUB-Quelldatum als Dateipfad oder Eingabestream sowie Url, eine PdfSaveOptions-Instanz und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die `configuration` verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt und zum Einrichten der Umgebungsparameter für die Anwendung verwendet wird. Online EPUB-zu-PDF-Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu PDF](https://products.aspose.app/html/en/conversion/epub-to-pdf) Konverter, der EPUB in PDF-Dateien mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.saving;  
import com.aspose.html.converters; 

// Url basierend auf Eingabedateipfad erstellen
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.pdf");

// Standard‑Optionen‑Instanz definieren
var options = new com.aspose.html.saving.PdfSaveOptions();

// Konvertierungsprozess starten
Converter.ConvertEPUB(sourceUrl, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, Configuration, PdfSaveOptions, String) {#convertepub_21}

Konvertieren Sie die EPUB-Quelle, die über einen Daten‑Eingabestream bereitgestellt wird. Das Ergebnis ist eine PDF-Datei, die durch den Ausgabedateipfad erzeugt wird.

```java
public static void ConvertEPUB(Stream stream, Configuration configuration, PdfSaveOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | PdfSaveOptions | Konvertierungsoptionen. Die Verwendung des [`PdfSaveOption`](../../../com.aspose.html.saving/pdfsaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. Siehe [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#save-options). |
| outputPath | Zeichenkette | Vollständiger .pdf-Dateipfad als Ergebnis der Konvertierung. |

## Hinweise

Wie man EPUB zu PDF konvertiert

EPUB ist ein E‑Book‑Dateiformat, das ein standardisiertes digitales Veröffentlichungsformat bereitstellt. Es wurde vom International Digital Publishing Forum ([IDPF](http://idpf.org/)) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt. Die Konvertierung von EPUB zu PDF ist häufig erforderlich, um die Vorteile des PDF‑Formats zu nutzen. Das PDF‑Dateiformat kann vollständig Informationen wie Text, Bilder, Hyperlinks, Formularfelder, Rich Media, Metadaten usw. enthalten. PDF‑Dateien können mit Adobe Acrobat Reader/Writer und den meisten modernen Browsern wie Chrome, Safari, Firefox geöffnet werden. Sie sind für den Druck optimiert und eignen sich ideal zur Erstellung physischer Kopien Ihrer Dokumente; Sie können zudem die Sicherheitseinstellungen für PDF konfigurieren.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und deren Durchführung mithilfe einer [`Converter`](../) Klasse, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB‑Converter‑PDF‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to PDF ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [PDF](https://docs.fileformat.com/pdf/) document using ConvertEPUB() methods of the Converter class and how to apply [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB zu PDF konvertieren

Um EPUB in das PDF-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB-Methode festlegen. Alternativ können wir einen Eingabestream oder eine Url-Objektinstanz verwenden. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis-Ausgabedateipfad verwenden. Erstellen Sie ein neues PdfSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Rändern, CSS usw. Es ist möglich, die Standardinstanz der PdfSaveOptions-Klasse zu verwenden. Verwenden Sie die ConvertEPUB()-Methode der statischen Converter-Klasse, um EPUB als PDF-Datei zu speichern. Sie müssen das EPUB-Quelldatum als Dateipfad oder Eingabestream sowie Url, eine PdfSaveOptions-Instanz und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die `configuration` verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt und zum Einrichten der Umgebungsparameter für die Anwendung verwendet wird. Online EPUB-zu-PDF-Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu PDF](https://products.aspose.app/html/en/conversion/epub-to-pdf) Konverter, der EPUB in PDF-Dateien mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = File.OpenRead(Path.Combine(InputFolder, "sample.epub"));  

// Formular Ergebnis-Dateipfad  
var resultPath = Path.Combine(OutputFolder, "sample.pdf"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new PdfSaveOptions();   

// Konvertierungsprozess mit Standardkonfiguration starten
Converter.ConvertEPUB(inputStream, new Configuration(), options, resultPath);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, Configuration, PdfSaveOptions, String) {#convertepub_37}

Konvertieren Sie die EPUB-Quelle, die über einen Daten‑Eingabestream bereitgestellt wird. Das Ergebnis ist eine PDF-Datei, die durch den Ausgabedateipfad erzeugt wird.

```java
public static void ConvertEPUB(String sourcePath, Configuration configuration, 
    PdfSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Dateipfad der EPUB-Quelldatei. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | PdfSaveOptions | Konvertierungsoptionen. Die Verwendung des [`PdfSaveOption`](../../../com.aspose.html.saving/pdfsaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. Siehe [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#save-options). |
| outputPath | Zeichenkette | Vollständiger .pdf-Dateipfad als Ergebnis der Konvertierung. |

## Hinweise

Wie man EPUB zu PDF konvertiert

EPUB ist ein E‑Book‑Dateiformat, das ein standardisiertes digitales Veröffentlichungsformat bereitstellt. Es wurde vom International Digital Publishing Forum ([IDPF](http://idpf.org/)) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt. Die Konvertierung von EPUB zu PDF ist häufig erforderlich, um die Vorteile des PDF‑Formats zu nutzen. Das PDF‑Dateiformat kann vollständig Informationen wie Text, Bilder, Hyperlinks, Formularfelder, Rich Media, Metadaten usw. enthalten. PDF‑Dateien können mit Adobe Acrobat Reader/Writer und den meisten modernen Browsern wie Chrome, Safari, Firefox geöffnet werden. Sie sind für den Druck optimiert und eignen sich ideal zur Erstellung physischer Kopien Ihrer Dokumente; Sie können zudem die Sicherheitseinstellungen für PDF konfigurieren.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und deren Durchführung mithilfe einer [`Converter`](../) Klasse, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB‑Converter‑PDF‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to PDF ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [PDF](https://docs.fileformat.com/pdf/) document using ConvertEPUB() methods of the Converter class and how to apply [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB zu PDF konvertieren

Um EPUB in das PDF-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB-Methode festlegen. Alternativ können wir einen Eingabestream oder eine Url-Objektinstanz verwenden. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis-Ausgabedateipfad verwenden. Erstellen Sie ein neues PdfSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Rändern, CSS usw. Es ist möglich, die Standardinstanz der PdfSaveOptions-Klasse zu verwenden. Verwenden Sie die ConvertEPUB()-Methode der statischen Converter-Klasse, um EPUB als PDF-Datei zu speichern. Sie müssen das EPUB-Quelldatum als Dateipfad oder Eingabestream sowie Url, eine PdfSaveOptions-Instanz und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die `configuration` verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt und zum Einrichten der Umgebungsparameter für die Anwendung verwendet wird. Online EPUB-zu-PDF-Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu PDF](https://products.aspose.app/html/en/conversion/epub-to-pdf) Konverter, der EPUB in PDF-Dateien mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.saving;  
import com.aspose.html.converters; 
...
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub");

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.pdf");

// Standard‑Optionen‑Instanz definieren
var options = new PdfSaveOptions();

// Konvertierungsprozess mit Standardkonfiguration starten
Converter.ConvertEPUB(sourcePath, new Configuration(), options, resultPath);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, Configuration, PdfSaveOptions, String) {#convertepub_5}

Konvertieren Sie die EPUB-Quelle, die über eine URL bereitgestellt wird. Das Ergebnis ist eine PDF-Datei, die über den Ausgabedateipfad erstellt wird.

```java
public static void ConvertEPUB(Url sourceUrl, Configuration configuration, PdfSaveOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungskonfiguration. Stellt das [Konfiguration](https://apireference.aspose.com/html/net/aspose.html/configuration) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) Verwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`file permissions`](../../../com.aspose.html.rendering.pdf.encryption/pdfencryptioninfo/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. Siehe [Aspose Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#save-options). |
| outputPath | Zeichenkette | Vollständiger .pdf-Dateipfad als Ergebnis der Konvertierung. |

## Hinweise

Wie man EPUB zu PDF konvertiert

EPUB ist ein E‑Book‑Dateiformat, das ein standardisiertes digitales Veröffentlichungsformat bereitstellt. Es wurde vom International Digital Publishing Forum ([IDPF](http://idpf.org/)) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt. Die Konvertierung von EPUB zu PDF ist häufig erforderlich, um die Vorteile des PDF‑Formats zu nutzen. Das PDF‑Dateiformat kann vollständig Informationen wie Text, Bilder, Hyperlinks, Formularfelder, Rich Media, Metadaten usw. enthalten. PDF‑Dateien können mit Adobe Acrobat Reader/Writer und den meisten modernen Browsern wie Chrome, Safari, Firefox geöffnet werden. Sie sind für den Druck optimiert und eignen sich ideal zur Erstellung physischer Kopien Ihrer Dokumente; Sie können zudem die Sicherheitseinstellungen für PDF konfigurieren.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und deren Durchführung mithilfe einer [`Converter`](../) Klasse, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB‑Converter‑PDF‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to PDF ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [PDF](https://docs.fileformat.com/pdf/) document using ConvertEPUB() methods of the Converter class and how to apply [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB zu PDF konvertieren

Um EPUB in das PDF-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB-Methode festlegen. Alternativ können wir einen Eingabestream oder eine Url-Objektinstanz verwenden. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis-Ausgabedateipfad verwenden. Erstellen Sie ein neues PdfSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Rändern, CSS usw. Es ist möglich, die Standardinstanz der PdfSaveOptions-Klasse zu verwenden. Verwenden Sie die ConvertEPUB()-Methode der statischen Converter-Klasse, um EPUB als PDF-Datei zu speichern. Sie müssen das EPUB-Quelldatum als Dateipfad oder Eingabestream sowie Url, eine PdfSaveOptions-Instanz und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die `configuration` verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt und zum Einrichten der Umgebungsparameter für die Anwendung verwendet wird. Online EPUB-zu-PDF-Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu PDF](https://products.aspose.app/html/en/conversion/epub-to-pdf) Konverter, der EPUB in PDF-Dateien mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;
import com.aspose.html.converters;
...  
// Url basierend auf Eingabedateipfad erstellen
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Ausgabepfad für das Ergebnis festlegen
var resultPath = Path.Combine(OutputFolder, "sample.pdf");

// Standard‑Optionen‑Instanz definieren
var options = new PdfSaveOptions();

// Konvertierungsprozess mit Standardkonfiguration starten
Converter.ConvertEPUB(sourceUrl, new Configuration(), options, resultPath);





*InputFolder - user source file path.



```

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, PdfSaveOptions, ICreateStreamProvider) {#convertepub_28}

Konvertieren Sie die EPUB-Quelle, die über einen Daten-Eingabestream bereitgestellt wird. Das Ergebnis ist Ausgabedaten, die durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet werden.

```java
public static void ConvertEPUB(Stream stream, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| options | PdfSaveOptions | Konvertierungsoptionen. Die Verwendung des [`PdfSaveOption`](../../../com.aspose.html.saving/pdfsaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. Siehe [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Bekannt (siehe [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) oder benutzerdefinierte [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/) Interface-Implementierung. |

## Hinweise

Wie man EPUB zu PDF konvertiert

EPUB ist ein E‑Book‑Dateiformat, das ein standardisiertes digitales Veröffentlichungsformat bereitstellt. Es wurde vom International Digital Publishing Forum ([IDPF](http://idpf.org/)) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt. Die Konvertierung von EPUB zu PDF ist häufig erforderlich, um die Vorteile des PDF‑Formats zu nutzen. Das PDF‑Dateiformat kann vollständig Informationen wie Text, Bilder, Hyperlinks, Formularfelder, Rich Media, Metadaten usw. enthalten. PDF‑Dateien können mit Adobe Acrobat Reader/Writer und den meisten modernen Browsern wie Chrome, Safari, Firefox geöffnet werden. Sie sind für den Druck optimiert und eignen sich ideal zur Erstellung physischer Kopien Ihrer Dokumente; Sie können zudem die Sicherheitseinstellungen für PDF konfigurieren.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und deren Durchführung mithilfe einer [`Converter`](../) Klasse, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB‑Converter‑PDF‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to PDF ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [PDF](https://docs.fileformat.com/pdf/) document using ConvertEPUB() methods of the Converter class and how to apply [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB zu PDF konvertieren

Um EPUB in das PDF-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB-Methode festlegen. Alternativ können wir einen Eingabestream oder eine Url-Objektinstanz verwenden. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis-Ausgabedateipfad verwenden. Erstellen Sie ein neues PdfSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Rändern, CSS usw. Es ist möglich, die Standardinstanz der PdfSaveOptions-Klasse zu verwenden. Verwenden Sie die ConvertEPUB()-Methode der statischen Converter-Klasse, um EPUB als PDF-Datei zu speichern. Sie müssen das EPUB-Quelldatum als Dateipfad oder Eingabestream sowie Url, eine PdfSaveOptions-Instanz und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die `configuration` verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt und zum Einrichten der Umgebungsparameter für die Anwendung verwendet wird. Online EPUB-zu-PDF-Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu PDF](https://products.aspose.app/html/en/conversion/epub-to-pdf) Konverter, der EPUB in PDF-Dateien mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = File.OpenRead(Path.Combine(InputFolder, "sample.epub"));  

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.pdf"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new PdfSaveOptions ();   

// Starten Sie den Konvertierungsprozess
Converter.ConvertEPUB(inputStream, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, PdfSaveOptions, ICreateStreamProvider) {#convertepub_44}

Konvertieren Sie die EPUB-Quelle, die über einen vollständigen Dateipfad bereitgestellt wird, zu PDF. Das Ergebnis ist Ausgabedaten, die durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet werden.

```java
public static void ConvertEPUB(String sourcePath, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Dateipfad der EPUB-Quelldatei. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| options | PdfSaveOptions | Konvertierungsoptionen. Die Verwendung des [`PdfSaveOption`](../../../com.aspose.html.saving/pdfsaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. Siehe [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces, das verwendet wird, um einen Ausgabestream zu erhalten. Siehe fortgeschrittenes Beispiel in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#output-stream-providers). |

## Hinweise

Wie man EPUB zu PDF konvertiert

EPUB ist ein E‑Book‑Dateiformat, das ein standardisiertes digitales Veröffentlichungsformat bereitstellt. Es wurde vom International Digital Publishing Forum ([IDPF](http://idpf.org/)) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt. Die Konvertierung von EPUB zu PDF ist häufig erforderlich, um die Vorteile des PDF‑Formats zu nutzen. Das PDF‑Dateiformat kann vollständig Informationen wie Text, Bilder, Hyperlinks, Formularfelder, Rich Media, Metadaten usw. enthalten. PDF‑Dateien können mit Adobe Acrobat Reader/Writer und den meisten modernen Browsern wie Chrome, Safari, Firefox geöffnet werden. Sie sind für den Druck optimiert und eignen sich ideal zur Erstellung physischer Kopien Ihrer Dokumente; Sie können zudem die Sicherheitseinstellungen für PDF konfigurieren.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und deren Durchführung mithilfe einer [`Converter`](../) Klasse, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB‑Converter‑PDF‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to PDF ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [PDF](https://docs.fileformat.com/pdf/) document using ConvertEPUB() methods of the Converter class and how to apply [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB zu PDF konvertieren

Um EPUB in das PDF-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB-Methode festlegen. Alternativ können wir einen Eingabestream oder eine Url-Objektinstanz verwenden. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis-Ausgabedateipfad verwenden. Erstellen Sie ein neues PdfSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Rändern, CSS usw. Es ist möglich, die Standardinstanz der PdfSaveOptions-Klasse zu verwenden. Verwenden Sie die ConvertEPUB()-Methode der statischen Converter-Klasse, um EPUB als PDF-Datei zu speichern. Sie müssen das EPUB-Quelldatum als Dateipfad oder Eingabestream sowie Url, eine PdfSaveOptions-Instanz und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die `configuration` verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt und zum Einrichten der Umgebungsparameter für die Anwendung verwendet wird. Online EPUB-zu-PDF-Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu PDF](https://products.aspose.app/html/en/conversion/epub-to-pdf) Konverter, der EPUB in PDF-Dateien mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub");  

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.pdf"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new PdfSaveOptions();   

// Starten Sie den Konvertierungsprozess
Converter.ConvertEPUB(sourcePath, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, PdfSaveOptions, ICreateStreamProvider) {#convertepub_12}

Konvertieren Sie die EPUB‑Quelle, die über eine URL bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces erzeugt wird.

```java
public static void ConvertEPUB(Url sourceUrl, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) Verwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`file permissions`](../../../com.aspose.html.rendering.pdf.encryption/pdfencryptioninfo/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. Siehe [Aspose Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [ICreateStreamProvider](https://apireference.aspose.com/svg/net/aspose.svg.io/icreatestreamprovider) Interfaces, das verwendet wird, um einen Ausgabestream zu erhalten. Siehe fortgeschrittenes Beispiel in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#output-stream-providers). |

## Hinweise

Wie man EPUB zu PDF konvertiert

EPUB ist ein E‑Book‑Dateiformat, das ein standardisiertes digitales Veröffentlichungsformat bereitstellt. Es wurde vom International Digital Publishing Forum ([IDPF](http://idpf.org/)) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt. Die Konvertierung von EPUB zu PDF ist häufig erforderlich, um die Vorteile des PDF‑Formats zu nutzen. Das PDF‑Dateiformat kann vollständig Informationen wie Text, Bilder, Hyperlinks, Formularfelder, Rich Media, Metadaten usw. enthalten. PDF‑Dateien können mit Adobe Acrobat Reader/Writer und den meisten modernen Browsern wie Chrome, Safari, Firefox geöffnet werden. Sie sind für den Druck optimiert und eignen sich ideal zur Erstellung physischer Kopien Ihrer Dokumente; Sie können zudem die Sicherheitseinstellungen für PDF konfigurieren.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und deren Durchführung mithilfe einer [`Converter`](../) Klasse, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB‑Converter‑PDF‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to PDF ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [PDF](https://docs.fileformat.com/pdf/) document using ConvertEPUB() methods of the Converter class and how to apply [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB zu PDF konvertieren

Um EPUB in das PDF-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB-Methode festlegen. Alternativ können wir einen Eingabestream oder eine Url-Objektinstanz verwenden. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis-Ausgabedateipfad verwenden. Erstellen Sie ein neues PdfSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Rändern, CSS usw. Es ist möglich, die Standardinstanz der PdfSaveOptions-Klasse zu verwenden. Verwenden Sie die ConvertEPUB()-Methode der statischen Converter-Klasse, um EPUB als PDF-Datei zu speichern. Sie müssen das EPUB-Quelldatum als Dateipfad oder Eingabestream sowie Url, eine PdfSaveOptions-Instanz und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die `configuration` verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt und zum Einrichten der Umgebungsparameter für die Anwendung verwendet wird. Online EPUB-zu-PDF-Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu PDF](https://products.aspose.app/html/en/conversion/epub-to-pdf) Konverter, der EPUB in PDF-Dateien mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;   
import com.aspose.html.saving;  
import com.aspose.html.converters; 
...
// Url basierend auf Eingabedateipfad erstellen
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.pdf"));

// Standard‑Optionen‑Instanz definieren
var options = new PdfSaveOptions();

// Konvertierungsprozess initiieren
Converter.ConvertEPUB(sourceUrl, options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Stream, Configuration, PdfSaveOptions, ICreateStreamProvider) {#convertepub_20}

Konvertieren Sie die EPUB-Quelle, die über einen Daten-Eingabestream bereitgestellt wird. Das Ergebnis ist Ausgabedaten, die durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet werden.

```java
public static void ConvertEPUB(Stream stream, Configuration configuration, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabestream als Konvertierungsquelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | PdfSaveOptions | Konvertierungsoptionen. Die Verwendung des [`PdfSaveOption`](../../../com.aspose.html.saving/pdfsaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. Siehe [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces, das verwendet wird, um einen Ausgabestream zu erhalten. Siehe fortgeschrittenes Beispiel in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#output-stream-providers). |

## Hinweise

Wie man EPUB zu PDF konvertiert

EPUB ist ein E‑Book‑Dateiformat, das ein standardisiertes digitales Veröffentlichungsformat bereitstellt. Es wurde vom International Digital Publishing Forum ([IDPF](http://idpf.org/)) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt. Die Konvertierung von EPUB zu PDF ist häufig erforderlich, um die Vorteile des PDF‑Formats zu nutzen. Das PDF‑Dateiformat kann vollständig Informationen wie Text, Bilder, Hyperlinks, Formularfelder, Rich Media, Metadaten usw. enthalten. PDF‑Dateien können mit Adobe Acrobat Reader/Writer und den meisten modernen Browsern wie Chrome, Safari, Firefox geöffnet werden. Sie sind für den Druck optimiert und eignen sich ideal zur Erstellung physischer Kopien Ihrer Dokumente; Sie können zudem die Sicherheitseinstellungen für PDF konfigurieren.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML-basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das [`com.aspose.html.converters`](../) Paket bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/) Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und deren Durchführung mithilfe einer [`Converter`](../) Klasse, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB‑Converter‑PDF‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to PDF ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [PDF](https://docs.fileformat.com/pdf/) document using ConvertEPUB() methods of the Converter class and how to apply [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB zu PDF konvertieren

Um EPUB in das PDF-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB-Methode festlegen. Alternativ können wir einen Eingabestream oder eine Url-Objektinstanz verwenden. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis-Ausgabedateipfad verwenden. Erstellen Sie ein neues PdfSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Rändern, CSS usw. Es ist möglich, die Standardinstanz der PdfSaveOptions-Klasse zu verwenden. Verwenden Sie die ConvertEPUB()-Methode der statischen Converter-Klasse, um EPUB als PDF-Datei zu speichern. Sie müssen das EPUB-Quelldatum als Dateipfad oder Eingabestream sowie Url, eine PdfSaveOptions-Instanz und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die `configuration` verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt und zum Einrichten der Umgebungsparameter für die Anwendung verwendet wird. Online EPUB-zu-PDF-Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu PDF](https://products.aspose.app/html/en/conversion/epub-to-pdf) Konverter, der EPUB in PDF-Dateien mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Vorhandene Datei zum Lesen als Stream öffnen
var inputStream = File.OpenRead(Path.Combine(InputFolder, "sample.epub"));  

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.pdf"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new PdfSaveOptions ();   

// Konvertierungsprozess mit Standard-Konfigurationsobjekt starten  
Converter.ConvertEPUB(inputStream, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(String, Configuration, PdfSaveOptions, ICreateStreamProvider) {#convertepub_36}

Konvertieren Sie die EPUB-Quelle, die über einen vollständigen Dateipfad bereitgestellt wird, zu PDF. Das Ergebnis sind Ausgabedaten, die durch die Implementierung der ICreateStreamProvider‑Schnittstelle gebildet werden.

```java
public static void ConvertEPUB(String sourcePath, Configuration configuration, 
    PdfSaveOptions options, ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Dateipfad der EPUB-Quelldatei. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| configuration | Configuration | Die Umgebungskonfiguration. Stellt das [Konfiguration](https://apireference.aspose.com/html/net/aspose.html/configuration) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | PdfSaveOptions | Konvertierungsoptionen. Die Verwendung des [PdfSaveOption](https://apireference.aspose.com/html/net/aspose.html.saving/pdfsaveoptions) Objekts ermöglicht es Ihnen, den Rendering-Prozess anzupassen; Sie können Seitenformat, Ränder, CSS usw. festlegen. Siehe die [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [ICreateStreamProvider](https://apireference.aspose.com/svg/net/aspose.svg.io/icreatestreamprovider) Interfaces, das verwendet wird, um einen Ausgabestream zu erhalten. Siehe fortgeschrittenes Beispiel in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#output-stream-providers). |

## Hinweise

Wie man EPUB zu PDF konvertiert

EPUB ist ein E‑Book‑Dateiformat, das ein standardisiertes digitales Veröffentlichungsformat bereitstellt. Es wurde vom International Digital Publishing Forum ([IDPF](http://idpf.org/)) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt. Die Konvertierung von EPUB zu PDF ist häufig erforderlich, um die Vorteile des PDF‑Formats zu nutzen. Das PDF‑Dateiformat kann vollständig Informationen wie Text, Bilder, Hyperlinks, Formularfelder, Rich Media, Metadaten usw. enthalten. PDF‑Dateien können mit Adobe Acrobat Reader/Writer und den meisten modernen Browsern wie Chrome, Safari, Firefox geöffnet werden. Sie sind für den Druck optimiert und eignen sich ideal zur Erstellung physischer Kopien Ihrer Dokumente; Sie können zudem die Sicherheitseinstellungen für PDF konfigurieren.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und deren Durchführung mithilfe einer [`Converter`](../) Klasse, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB‑Converter‑PDF‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to PDF ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [PDF](https://docs.fileformat.com/pdf/) document using ConvertEPUB() methods of the Converter class and how to apply [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB zu PDF konvertieren

Um EPUB in das PDF-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB-Methode festlegen. Alternativ können wir einen Eingabestream oder eine Url-Objektinstanz verwenden. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis-Ausgabedateipfad verwenden. Erstellen Sie ein neues PdfSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Rändern, CSS usw. Es ist möglich, die Standardinstanz der PdfSaveOptions-Klasse zu verwenden. Verwenden Sie die ConvertEPUB()-Methode der statischen Converter-Klasse, um EPUB als PDF-Datei zu speichern. Sie müssen das EPUB-Quelldatum als Dateipfad oder Eingabestream sowie Url, eine PdfSaveOptions-Instanz und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die `configuration` verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt und zum Einrichten der Umgebungsparameter für die Anwendung verwendet wird. Online EPUB-zu-PDF-Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu PDF](https://products.aspose.app/html/en/conversion/epub-to-pdf) Konverter, der EPUB in PDF-Dateien mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO; 
import com.aspose.html.io; 
import com.aspose.html.saving; 
import com.aspose.html.converters; 
...  
// Formular‑Quelldateipfad
var sourcePath = Path.Combine(InputFolder, "sample.epub");  

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.pdf"));  

// Erstellen Sie eine Instanz der Standardoptionen
var options = new PdfSaveOptions();   

// Konvertierungsprozess mit Standard-Konfigurationsobjekt starten 
Converter.ConvertEPUB(sourcePath, new Configuration(), options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertEPUB(Url, Configuration, PdfSaveOptions, ICreateStreamProvider) {#convertepub_4}

Konvertieren Sie die EPUB‑Quelle, die über eine URL bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces erzeugt wird.

```java
public static void ConvertEPUB(Url sourceUrl, Configuration configuration, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | EPUB‑Quell‑URL – liefert eine Objekt­darstellung eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungskonfiguration. Stellt das [Konfiguration](https://apireference.aspose.com/html/net/aspose.html/configuration) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | PdfSaveOptions | [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) Verwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen; Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`file permissions`](../../../com.aspose.html.rendering.pdf.encryption/pdfencryptioninfo/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. angeben. Siehe [Aspose Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [ICreateStreamProvider](https://apireference.aspose.com/svg/net/aspose.svg.io/icreatestreamprovider) Interfaces, das verwendet wird, um einen Ausgabestream zu erhalten. Siehe fortgeschrittenes Beispiel in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/#output-stream-providers). |

## Hinweise

Wie man EPUB zu PDF konvertiert

EPUB ist ein E‑Book‑Dateiformat, das ein standardisiertes digitales Veröffentlichungsformat bereitstellt. Es wurde vom International Digital Publishing Forum ([IDPF](http://idpf.org/)) erstellt und wird heute von vielen E‑Readern und Softwareanwendungen unterstützt. Die Konvertierung von EPUB zu PDF ist häufig erforderlich, um die Vorteile des PDF‑Formats zu nutzen. Das PDF‑Dateiformat kann vollständig Informationen wie Text, Bilder, Hyperlinks, Formularfelder, Rich Media, Metadaten usw. enthalten. PDF‑Dateien können mit Adobe Acrobat Reader/Writer und den meisten modernen Browsern wie Chrome, Safari, Firefox geöffnet werden. Sie sind für den Druck optimiert und eignen sich ideal zur Erstellung physischer Kopien Ihrer Dokumente; Sie können zudem die Sicherheitseinstellungen für PDF konfigurieren.

Das Hauptmerkmal von Aspose.HTML ist die Konvertierungsfunktion. EPUB ist ein offenes, XML‑basiertes Format für digitale Bücher und Publikationen, das auf Smartphones, Tablets und Computern angezeigt und gelesen werden kann. Das Paket com.aspose.html.converters bietet einfachen Zugriff auf Konvertierungsmethoden. Es stellt eine breite Palette von [EPUB](https://docs.fileformat.com/ebook/epub/)‑Konvertierungen in gängige Formate bereit, wie zum Beispiel [PDF](https://docs.fileformat.com/pdf/), [XPS](https://docs.fileformat.com/page-description-language/xps/), [DOCX](https://docs.fileformat.com/word-processing/docx/), [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [TIFF](https://docs.fileformat.com/image/tiff/) und [GIF](https://docs.fileformat.com/image/gif/).

Dieser Abschnitt liefert Informationen zur Liste der unterstützten EPUB‑Konvertierungsszenarien und deren Durchführung mithilfe einer [`Converter`](../) Klasse, die alle Low‑Level‑Konvertierungsoperationen in einer einzigen Klasse zusammenfasst, um sie komfortabel und einfach zu verwenden. Im EPUB‑Converter‑PDF‑Spezialleitfaden finden Sie den folgenden Artikel:

[Convert EPUB to PDF ](https://docs.aspose.com/html/net/converting-between-formats/epub-to-pdf/) - You learn how to convert an [EPUB](https://docs.fileformat.com/ebook/epub/) to [PDF](https://docs.fileformat.com/pdf/) document using ConvertEPUB() methods of the Converter class and how to apply [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) and [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) parameters.

EPUB zu PDF konvertieren

Um EPUB in das PDF-Dateiformat zu konvertieren, sollten Sie einige Schritte befolgen:

Öffnen Sie eine vorhandene EPUB-Datei. Als Beispiel können wir den Quelldateipfad als ersten Parameter der ConvertEPUB-Methode festlegen. Alternativ können wir einen Eingabestream oder eine Url-Objektinstanz verwenden. Verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des ICreateStreamProvider-Interfaces als Ausgabedatenpuffer. Wir können auch eine einfachere Alternative als Ergebnis-Ausgabedateipfad verwenden. Erstellen Sie ein neues PdfSaveOptions-Objekt mit einer Reihe bevorzugter Parameter wie Seitengröße, Rändern, CSS usw. Es ist möglich, die Standardinstanz der PdfSaveOptions-Klasse zu verwenden. Verwenden Sie die ConvertEPUB()-Methode der statischen Converter-Klasse, um EPUB als PDF-Datei zu speichern. Sie müssen das EPUB-Quelldatum als Dateipfad oder Eingabestream sowie Url, eine PdfSaveOptions-Instanz und den Ausgabedatenpuffer in beliebiger Form übergeben, um den Konvertierungsprozess zu starten. Sie können die `configuration` verwenden, die das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt darstellt und zum Einrichten der Umgebungsparameter für die Anwendung verwendet wird. Online EPUB-zu-PDF-Konverter

Aspose.HTML bietet einen kostenlosen Online-[EPUB zu PDF](https://products.aspose.app/html/en/conversion/epub-to-pdf) Konverter, der EPUB in PDF-Dateien mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters; 
...
// Url basierend auf Eingabedateipfad erstellen
var sourceUrl = new Url(Path.Combine(InputFolder, "sample.epub"));

// Verweisen Sie auf die Implementierung des ICreateStreamProvider-Interfaces
var sp = new FileCreateStreamProvider(Path.Combine(OutputFolder, "sample.pdf"));

// Standard‑Optionen‑Instanz definieren
var options = new PdfSaveOptions();

// Konvertierungsprozess mit Standard‑Konfigurationsobjekt initiieren
Converter.ConvertEPUB(sourceUrl, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)
