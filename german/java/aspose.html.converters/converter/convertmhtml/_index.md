---
title: "Converter.ConvertMHTML"
second_title: "Aspose.HTML für Java API-Referenz"
description: "Converter‑Methode. Konvertieren Sie die MHTML‑Quelle, die über einen Eingabestream bereitgestellt wird. Das Ergebnis ist eine XPS‑Datei, die über den Ausgabepfad erstellt wird."
type: docs

url: /de/java/com.aspose.html.converters/converter/convertmhtml/
---
## ConvertMHTML(Stream, XpsSaveOptions, String) {#convertmhtml_31}

Konvertieren Sie die MHTML-Quelle, die durch einen Eingabe[Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-5.0) bereitgestellt wird. Ergebnis ist eine XPS-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Stream stream, XpsSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedaten‑Stream für mhtml (.mht). |
| options | XpsSaveOptions | Die Verwendung des [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| outputPath | Zeichenkette | Vollständiger XPS-Dateipfad als Ausgabe des Konvertierungsergebnisses. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu [XPS](https://docs.fileformat.com/page-description-language/xps/) wird häufig benötigt, um das XPS-Format für bestimmte Aufgaben zu nutzen. Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den XML Paper Specifications basieren und von Microsoft erstellt wurden.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/), in dem Sie Informationen darüber finden, wie Sie MHTML zu XPS mit den ConvertHTML()-Methoden der Klasse [`Converter`](../) konvertieren und wie Sie die Parameter [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu XPS konvertieren

Die Klasse Converter bietet einige MHTML-spezifische Konvertierungen zu XPS. Um MHTML zu XPS zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können ebenfalls [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als XPS‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑XPS‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-xps), der MHTML zu XPS mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // Formular‑Quelldateipfad
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // Standard‑XpsSaveOptions‑Objekt definieren
      var options = new XpsSaveOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, XpsSaveOptions, String) {#convertmhtml_47}

Konvertieren Sie die MHTML-Quelle, die über einen vollständigen Dateipfad bereitgestellt wird, in XPS. Ergebnis ist eine XPS-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(String sourcePath, XpsSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| options | XpsSaveOptions | Die Verwendung des [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| outputPath | Zeichenkette | Vollständiger XPS-Dateipfad als Ausgabe des Konvertierungsergebnisses. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu [XPS](https://docs.fileformat.com/page-description-language/xps/) wird häufig benötigt, um das XPS-Format für bestimmte Aufgaben zu nutzen. Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den XML Paper Specifications basieren und von Microsoft erstellt wurden.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/), in dem Sie Informationen darüber finden, wie Sie MHTML zu XPS mit den ConvertHTML()-Methoden der Klasse [`Converter`](../) konvertieren und wie Sie die Parameter [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu XPS konvertieren

Die Klasse Converter bietet einige MHTML-spezifische Konvertierungen zu XPS. Um MHTML zu XPS zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können ebenfalls [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als XPS‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑XPS‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-xps), der MHTML zu XPS mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
	// Formular‑Quelldateipfad
	var sourcePath = Path.Combine(InputFolder, "sample.mht");

	// Formular‑Ergebnisdateipfad
	var resultPath = Path.Combine(OutputFolder, "result.xps");

	// Standard‑XpsSaveOptions‑Objekt definieren
	var options = new XpsSaveOptions();

	// Konvertierungsprozess initiieren
	Converter.ConvertMHTML(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, XpsSaveOptions, String) {#convertmhtml_15}

Konvertieren Sie die MHTML-Quelle, die über eine URL bereitgestellt wird. Ergebnis ist eine XPS-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Url sourceUrl, XpsSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| options | XpsSaveOptions | Die Verwendung des [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| outputPath | Zeichenkette | Vollständiger XPS-Dateipfad als Ausgabe des Konvertierungsergebnisses. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu [XPS](https://docs.fileformat.com/page-description-language/xps/) wird häufig benötigt, um das XPS-Format für bestimmte Aufgaben zu nutzen. Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den XML Paper Specifications basieren und von Microsoft erstellt wurden.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/), in dem Sie Informationen darüber finden, wie Sie MHTML zu XPS mit den ConvertHTML()-Methoden der Klasse [`Converter`](../) konvertieren und wie Sie die Parameter [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu XPS konvertieren

Die Klasse Converter bietet einige MHTML-spezifische Konvertierungen zu XPS. Um MHTML zu XPS zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können ebenfalls [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als XPS‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑XPS‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-xps), der MHTML zu XPS mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
	// Formular‑Quelldateipfad
	var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

	// Formular‑Ergebnisdateipfad
	var resultPath = Path.Combine(OutputFolder, "result.xps");

	// Standard‑XpsSaveOptions‑Objekt definieren
	var options = new XpsSaveOptions();

	// Konvertierungsprozess initiieren
	Converter.ConvertMHTML(sourceUrl, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, XpsSaveOptions, String) {#convertmhtml_23}

Konvertieren Sie die MHTML-Quelle, die durch einen Eingabe[Stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) bereitgestellt wird. Ergebnis ist eine XPS-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, XpsSaveOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Konvertierungsquelle: mhtml (.mht) Datenstrom. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | XpsSaveOptions | Die Verwendung des [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| outputPath | Zeichenkette | Vollständiger XPS-Dateipfad als Ausgabe des Konvertierungsergebnisses. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu [XPS](https://docs.fileformat.com/page-description-language/xps/) wird häufig benötigt, um das XPS-Format für bestimmte Aufgaben zu nutzen. Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den XML Paper Specifications basieren und von Microsoft erstellt wurden.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/), in dem Sie Informationen darüber finden, wie Sie MHTML zu XPS mit den ConvertHTML()-Methoden der Klasse [`Converter`](../) konvertieren und wie Sie die Parameter [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu XPS konvertieren

Die Klasse Converter bietet einige MHTML-spezifische Konvertierungen zu XPS. Um MHTML zu XPS zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können ebenfalls [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als XPS‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑XPS‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-xps), der MHTML zu XPS mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // Formular‑Quelldateipfad
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // Standard‑XpsSaveOptions‑Objekt definieren
      var options = new XpsSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(File.OpenRead(sourcePath), new Configuration(), options, resultPath);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, Configuration, XpsSaveOptions, String) {#convertmhtml_39}

Konvertieren Sie die MHTML-Quelle, die über einen vollständigen Dateipfad bereitgestellt wird, in XPS. Ergebnis ist eine XPS-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    XpsSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | XpsSaveOptions | Die Verwendung des [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| outputPath | Zeichenkette | Vollständiger XPS-Dateipfad als Ausgabe des Konvertierungsergebnisses. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu [XPS](https://docs.fileformat.com/page-description-language/xps/) wird häufig benötigt, um das XPS-Format für bestimmte Aufgaben zu nutzen. Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den XML Paper Specifications basieren und von Microsoft erstellt wurden.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/), in dem Sie Informationen darüber finden, wie Sie MHTML zu XPS mit den ConvertHTML()-Methoden der Klasse [`Converter`](../) konvertieren und wie Sie die Parameter [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu XPS konvertieren

Die Klasse Converter bietet einige MHTML-spezifische Konvertierungen zu XPS. Um MHTML zu XPS zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können ebenfalls [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als XPS‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑XPS‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-xps), der MHTML zu XPS mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // Formular‑Quelldateipfad
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // Standard‑XpsSaveOptions‑Objekt definieren
      var options = new XpsSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, resultPath);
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

## ConvertMHTML(Url, Configuration, XpsSaveOptions, String) {#convertmhtml_7}

Konvertieren Sie die MHTML-Quelle, die über eine URL bereitgestellt wird. Ergebnis ist eine XPS-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, XpsSaveOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | XpsSaveOptions | Die Verwendung des [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| outputPath | Zeichenkette | Vollständiger XPS-Dateipfad als Ausgabe des Konvertierungsergebnisses. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu [XPS](https://docs.fileformat.com/page-description-language/xps/) wird häufig benötigt, um das XPS-Format für bestimmte Aufgaben zu nutzen. Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den XML Paper Specifications basieren und von Microsoft erstellt wurden.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/), in dem Sie Informationen darüber finden, wie Sie MHTML zu XPS mit den ConvertHTML()-Methoden der Klasse [`Converter`](../) konvertieren und wie Sie die Parameter [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu XPS konvertieren

Die Klasse Converter bietet einige MHTML-spezifische Konvertierungen zu XPS. Um MHTML zu XPS zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können ebenfalls [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als XPS‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑XPS‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-xps), der MHTML zu XPS mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;  
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // Formular‑Quelldateipfad
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // Standard‑XpsSaveOptions‑Objekt definieren
      var options = new XpsSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, resultPath);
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

## ConvertMHTML(Stream, XpsSaveOptions, ICreateStreamProvider) {#convertmhtml_30}

Konvertieren Sie die MHTML‑Quelle, die durch einen Eingabestream bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Stream stream, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Konvertierungsquelle: mhtml (.mht) Datenstrom. |
| options | XpsSaveOptions | Die Verwendung des [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu [XPS](https://docs.fileformat.com/page-description-language/xps/) wird häufig benötigt, um das XPS-Format für bestimmte Aufgaben zu nutzen. Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den XML Paper Specifications basieren und von Microsoft erstellt wurden.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/), in dem Sie Informationen darüber finden, wie Sie MHTML zu XPS mit den ConvertHTML()-Methoden der Klasse [`Converter`](../) konvertieren und wie Sie die Parameter [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu XPS konvertieren

Die Klasse Converter bietet einige MHTML-spezifische Konvertierungen zu XPS. Um MHTML zu XPS zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können ebenfalls [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als XPS‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑XPS‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-xps), der MHTML zu XPS mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Standard‑XpsSaveOptions‑Objekt definieren
      var options = new XpsSaveOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, XpsSaveOptions, ICreateStreamProvider) {#convertmhtml_46}

Konvertieren Sie die MHTML‑Quelle, die über einen vollständigen Dateipfad zu XPS bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(String sourcePath, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| options | XpsSaveOptions | Die Verwendung des [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| provider | ICreateStreamProvider | Bekannt (siehe [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) oder benutzerdefinierte [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/) Interface-Implementierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu [XPS](https://docs.fileformat.com/page-description-language/xps/) wird häufig benötigt, um das XPS-Format für bestimmte Aufgaben zu nutzen. Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den XML Paper Specifications basieren und von Microsoft erstellt wurden.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/), in dem Sie Informationen darüber finden, wie Sie MHTML zu XPS mit den ConvertHTML()-Methoden der Klasse [`Converter`](../) konvertieren und wie Sie die Parameter [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu XPS konvertieren

Die Klasse Converter bietet einige MHTML-spezifische Konvertierungen zu XPS. Um MHTML zu XPS zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können ebenfalls [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als XPS‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑XPS‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-xps), der MHTML zu XPS mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Standard‑XpsSaveOptions‑Objekt definieren
      var options = new XpsSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourcePath, options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, XpsSaveOptions, ICreateStreamProvider) {#convertmhtml_14}

Konvertieren Sie die MHTML‑Quelle, die über [`URL`](../../../com.aspose.html/url/) bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Url sourceUrl, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| options | XpsSaveOptions | Die Verwendung des [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu [XPS](https://docs.fileformat.com/page-description-language/xps/) wird häufig benötigt, um das XPS-Format für bestimmte Aufgaben zu nutzen. Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den XML Paper Specifications basieren und von Microsoft erstellt wurden.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/), in dem Sie Informationen darüber finden, wie Sie MHTML zu XPS mit den ConvertHTML()-Methoden der Klasse [`Converter`](../) konvertieren und wie Sie die Parameter [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu XPS konvertieren

Die Klasse Converter bietet einige MHTML-spezifische Konvertierungen zu XPS. Um MHTML zu XPS zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können ebenfalls [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als XPS‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑XPS‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-xps), der MHTML zu XPS mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Standard‑XpsSaveOptions‑Objekt definieren
      var options = new XpsSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourceUrl, options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, XpsSaveOptions, ICreateStreamProvider) {#convertmhtml_22}

Konvertieren Sie die MHTML‑Quelle, die durch einen Eingabestream bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Konvertierungsquelle: mhtml (.mht) Datenstrom. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | XpsSaveOptions | Die Verwendung des [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu [XPS](https://docs.fileformat.com/page-description-language/xps/) wird häufig benötigt, um das XPS-Format für bestimmte Aufgaben zu nutzen. Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den XML Paper Specifications basieren und von Microsoft erstellt wurden.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/), in dem Sie Informationen darüber finden, wie Sie MHTML zu XPS mit den ConvertHTML()-Methoden der Klasse [`Converter`](../) konvertieren und wie Sie die Parameter [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu XPS konvertieren

Die Klasse Converter bietet einige MHTML-spezifische Konvertierungen zu XPS. Um MHTML zu XPS zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können ebenfalls [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als XPS‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑XPS‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-xps), der MHTML zu XPS mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Standard‑XpsSaveOptions‑Objekt definieren
      var options = new XpsSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, Configuration, XpsSaveOptions, ICreateStreamProvider) {#convertmhtml_38}

Konvertieren Sie die MHTML‑Quelle, die über einen vollständigen Dateipfad zu XPS bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    XpsSaveOptions options, ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | XpsSaveOptions | Die Verwendung des [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| provider | ICreateStreamProvider | Bekannt (siehe [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) oder benutzerdefinierte [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/) Interface-Implementierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu [XPS](https://docs.fileformat.com/page-description-language/xps/) wird häufig benötigt, um das XPS-Format für bestimmte Aufgaben zu nutzen. Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den XML Paper Specifications basieren und von Microsoft erstellt wurden.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/), in dem Sie Informationen darüber finden, wie Sie MHTML zu XPS mit den ConvertHTML()-Methoden der Klasse [`Converter`](../) konvertieren und wie Sie die Parameter [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu XPS konvertieren

Die Klasse Converter bietet einige MHTML-spezifische Konvertierungen zu XPS. Um MHTML zu XPS zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können ebenfalls [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als XPS‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑XPS‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-xps), der MHTML zu XPS mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Standard‑XpsSaveOptions‑Objekt definieren
      var options = new XpsSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, sp);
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

## ConvertMHTML(Url, Configuration, XpsSaveOptions, ICreateStreamProvider) {#convertmhtml_6}

Konvertieren Sie die MHTML‑Quelle, die über eine URL bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | XpsSaveOptions | Die Verwendung des [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekts ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/#save-options). |
| provider | ICreateStreamProvider | Bekannt (siehe [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) oder benutzerdefinierte [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/) Interface-Implementierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu [XPS](https://docs.fileformat.com/page-description-language/xps/) wird häufig benötigt, um das XPS-Format für bestimmte Aufgaben zu nutzen. Eine XPS-Datei stellt Seitenlayout-Dateien dar, die auf den XML Paper Specifications basieren und von Microsoft erstellt wurden.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-xps/), in dem Sie Informationen darüber finden, wie Sie MHTML zu XPS mit den ConvertHTML()-Methoden der Klasse [`Converter`](../) konvertieren und wie Sie die Parameter [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu XPS konvertieren

Die Klasse Converter bietet einige MHTML-spezifische Konvertierungen zu XPS. Um MHTML zu XPS zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können ebenfalls [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als XPS‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑XPS‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-xps), der MHTML zu XPS mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Standard‑XpsSaveOptions‑Objekt definieren
      var options = new XpsSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, sp);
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

## ConvertMHTML(Stream, DocSaveOptions, String) {#convertmhtml_25}

Konvertieren Sie die MHTML-Quelle, die durch einen Eingabestream bereitgestellt wird. Ergebnis ist eine docx-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Stream stream, DocSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedatenstrom für die MHTML‑Konvertierung. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| outputPath | Zeichenkette | Vollständiger DOCX-Dateipfad als Ergebnis der Ausgabe‑Konvertierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu DOCX ist häufig erforderlich, um das [DOCX](https://docs.fileformat.com/word-processing/docx/) Format für bestimmte Aufgaben zu nutzen. DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Es kann eine breite Palette von Daten enthalten, darunter Text, Tabellen, Raster‑ und Vektorgrafiken, Video, Sounds und Diagramme. Dieses Format ist beliebt, weil es komplexe Formatierungsfunktionen unterstützt und den Benutzern eine Vielzahl von Möglichkeiten bietet, jede Art von Dokument zu erstellen.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) , wo Sie Informationen darüber finden, wie Sie MHTML zu DOCX mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in DOCX konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu DOCX. Um MHTML zu DOCX zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML‑Datei (.mht) oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard‑ oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)-Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/)-Objekt mit spezifischen oder Standard‑Einstellungen. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als DOCX‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑DOCX‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-docx) an, der MHTML mit hoher Qualität, einfach und schnell in DOCX konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // Standard‑DocSaveOptions‑Objekt definieren
      var options = new DocSaveOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, resultPath);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, DocSaveOptions, String) {#convertmhtml_41}

Konvertieren Sie die MHTML-Quelle, die über einen vollständigen Dateipfad bereitgestellt wird, in DOCX. Ergebnis ist eine docx-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(String sourcePath, DocSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Pfad der MHTML‑Quelldatei. Er wird mit dem aktuellen Verzeichnispfad kombiniert, um eine absolute URL zu bilden. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| outputPath | Zeichenkette | Vollständiger DOCX-Dateipfad als Ergebnis der Ausgabe‑Konvertierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu DOCX ist häufig erforderlich, um das [DOCX](https://docs.fileformat.com/word-processing/docx/) Format für bestimmte Aufgaben zu nutzen. DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Es kann eine breite Palette von Daten enthalten, darunter Text, Tabellen, Raster‑ und Vektorgrafiken, Video, Sounds und Diagramme. Dieses Format ist beliebt, weil es komplexe Formatierungsfunktionen unterstützt und den Benutzern eine Vielzahl von Möglichkeiten bietet, jede Art von Dokument zu erstellen.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) , wo Sie Informationen darüber finden, wie Sie MHTML zu DOCX mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in DOCX konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu DOCX. Um MHTML zu DOCX zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML‑Datei (.mht) oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard‑ oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)-Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/)-Objekt mit spezifischen oder Standard‑Einstellungen. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als DOCX‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑DOCX‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-docx) an, der MHTML mit hoher Qualität, einfach und schnell in DOCX konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // Standard‑DocSaveOptions‑Objekt definieren
      var options = new DocSaveOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, DocSaveOptions, String) {#convertmhtml_9}

Konvertieren Sie die MHTML-Quelle, die über eine URL bereitgestellt wird. Ergebnis ist eine docx-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Url sourceUrl, DocSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| outputPath | Zeichenkette | Vollständiger DOCX-Dateipfad als Ergebnis der Ausgabe‑Konvertierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu DOCX ist häufig erforderlich, um das [DOCX](https://docs.fileformat.com/word-processing/docx/) Format für bestimmte Aufgaben zu nutzen. DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Es kann eine breite Palette von Daten enthalten, darunter Text, Tabellen, Raster‑ und Vektorgrafiken, Video, Sounds und Diagramme. Dieses Format ist beliebt, weil es komplexe Formatierungsfunktionen unterstützt und den Benutzern eine Vielzahl von Möglichkeiten bietet, jede Art von Dokument zu erstellen.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) , wo Sie Informationen darüber finden, wie Sie MHTML zu DOCX mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in DOCX konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu DOCX. Um MHTML zu DOCX zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML‑Datei (.mht) oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard‑ oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)-Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/)-Objekt mit spezifischen oder Standard‑Einstellungen. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als DOCX‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑DOCX‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-docx) an, der MHTML mit hoher Qualität, einfach und schnell in DOCX konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // Standard‑DocSaveOptions‑Objekt definieren
      var options = new DocSaveOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourceUrl, options, resultPath);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, DocSaveOptions, String) {#convertmhtml_17}

Konvertieren Sie die MHTML-Quelle, die durch einen Eingabestream bereitgestellt wird. Ergebnis ist eine docx-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, DocSaveOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedatenstrom für die MHTML‑Konvertierung. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| outputPath | Zeichenkette | Vollständiger DOCX-Dateipfad als Ergebnis der Ausgabe‑Konvertierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu DOCX ist häufig erforderlich, um das [DOCX](https://docs.fileformat.com/word-processing/docx/) Format für bestimmte Aufgaben zu nutzen. DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Es kann eine breite Palette von Daten enthalten, darunter Text, Tabellen, Raster‑ und Vektorgrafiken, Video, Sounds und Diagramme. Dieses Format ist beliebt, weil es komplexe Formatierungsfunktionen unterstützt und den Benutzern eine Vielzahl von Möglichkeiten bietet, jede Art von Dokument zu erstellen.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) , wo Sie Informationen darüber finden, wie Sie MHTML zu DOCX mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in DOCX konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu DOCX. Um MHTML zu DOCX zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML‑Datei (.mht) oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard‑ oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)-Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/)-Objekt mit spezifischen oder Standard‑Einstellungen. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als DOCX‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑DOCX‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-docx) an, der MHTML mit hoher Qualität, einfach und schnell in DOCX konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // Standard‑DocSaveOptions‑Objekt definieren
      var options = new DocSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, resultPath);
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

## ConvertMHTML(String, Configuration, DocSaveOptions, String) {#convertmhtml_33}

Konvertieren Sie die MHTML-Quelle, die über einen vollständigen Dateipfad bereitgestellt wird, in DOCX. Ergebnis ist eine docx-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    DocSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| outputPath | Zeichenkette | Vollständiger DOCX-Dateipfad als Ergebnis der Ausgabe‑Konvertierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu DOCX ist häufig erforderlich, um das [DOCX](https://docs.fileformat.com/word-processing/docx/) Format für bestimmte Aufgaben zu nutzen. DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Es kann eine breite Palette von Daten enthalten, darunter Text, Tabellen, Raster‑ und Vektorgrafiken, Video, Sounds und Diagramme. Dieses Format ist beliebt, weil es komplexe Formatierungsfunktionen unterstützt und den Benutzern eine Vielzahl von Möglichkeiten bietet, jede Art von Dokument zu erstellen.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) , wo Sie Informationen darüber finden, wie Sie MHTML zu DOCX mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in DOCX konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu DOCX. Um MHTML zu DOCX zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML‑Datei (.mht) oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard‑ oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)-Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/)-Objekt mit spezifischen oder Standard‑Einstellungen. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als DOCX‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑DOCX‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-docx) an, der MHTML mit hoher Qualität, einfach und schnell in DOCX konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // Standard‑DocSaveOptions‑Objekt definieren
      var options = new DocSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, resultPath);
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

## ConvertMHTML(Url, Configuration, DocSaveOptions, String) {#convertmhtml_1}

Konvertieren Sie die MHTML‑Quelle, die durch [`URL`](../../../com.aspose.html/url/) dargestellt wird. Das Ergebnis ist eine DOCX‑Datei, die durch den Ausgabepfad gebildet wird.

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, DocSaveOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quelldokument [`URL`](../../../com.aspose.html/url/) – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| outputPath | Zeichenkette | Vollständiger DOCX-Dateipfad als Ergebnis der Ausgabe‑Konvertierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu DOCX ist häufig erforderlich, um das [DOCX](https://docs.fileformat.com/word-processing/docx/) Format für bestimmte Aufgaben zu nutzen. DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Es kann eine breite Palette von Daten enthalten, darunter Text, Tabellen, Raster‑ und Vektorgrafiken, Video, Sounds und Diagramme. Dieses Format ist beliebt, weil es komplexe Formatierungsfunktionen unterstützt und den Benutzern eine Vielzahl von Möglichkeiten bietet, jede Art von Dokument zu erstellen.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) , wo Sie Informationen darüber finden, wie Sie MHTML zu DOCX mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in DOCX konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu DOCX. Um MHTML zu DOCX zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML‑Datei (.mht) oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard‑ oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)-Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/)-Objekt mit spezifischen oder Standard‑Einstellungen. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als DOCX‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑DOCX‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-docx) an, der MHTML mit hoher Qualität, einfach und schnell in DOCX konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // Standard‑DocSaveOptions‑Objekt definieren
      var options = new DocSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, resultPath);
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

## ConvertMHTML(Stream, DocSaveOptions, ICreateStreamProvider) {#convertmhtml_24}

Konvertieren Sie die MHTML‑Quelle, die durch einen Eingabestream bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Stream stream, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedatenstrom für die MHTML‑Konvertierung. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu DOCX ist häufig erforderlich, um das [DOCX](https://docs.fileformat.com/word-processing/docx/) Format für bestimmte Aufgaben zu nutzen. DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Es kann eine breite Palette von Daten enthalten, darunter Text, Tabellen, Raster‑ und Vektorgrafiken, Video, Sounds und Diagramme. Dieses Format ist beliebt, weil es komplexe Formatierungsfunktionen unterstützt und den Benutzern eine Vielzahl von Möglichkeiten bietet, jede Art von Dokument zu erstellen.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) , wo Sie Informationen darüber finden, wie Sie MHTML zu DOCX mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in DOCX konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu DOCX. Um MHTML zu DOCX zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML‑Datei (.mht) oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard‑ oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)-Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/)-Objekt mit spezifischen oder Standard‑Einstellungen. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als DOCX‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑DOCX‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-docx) an, der MHTML mit hoher Qualität, einfach und schnell in DOCX konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Standard‑DocSaveOptions‑Objekt definieren
      var options = new DocSaveOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, sp);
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

## ConvertMHTML(String, DocSaveOptions, ICreateStreamProvider) {#convertmhtml_40}

Konvertieren Sie die MHTML‑Quelle, die durch einen vollständigen Dateipfad zu DOCX dargestellt wird. Das Ergebnis sind Ausgabedaten, die durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)-Interfaces gebildet werden.

```java
public static void ConvertMHTML(String sourcePath, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu DOCX ist häufig erforderlich, um das [DOCX](https://docs.fileformat.com/word-processing/docx/) Format für bestimmte Aufgaben zu nutzen. DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Es kann eine breite Palette von Daten enthalten, darunter Text, Tabellen, Raster‑ und Vektorgrafiken, Video, Sounds und Diagramme. Dieses Format ist beliebt, weil es komplexe Formatierungsfunktionen unterstützt und den Benutzern eine Vielzahl von Möglichkeiten bietet, jede Art von Dokument zu erstellen.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) , wo Sie Informationen darüber finden, wie Sie MHTML zu DOCX mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in DOCX konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu DOCX. Um MHTML zu DOCX zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML‑Datei (.mht) oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard‑ oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)-Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/)-Objekt mit spezifischen oder Standard‑Einstellungen. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als DOCX‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑DOCX‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-docx) an, der MHTML mit hoher Qualität, einfach und schnell in DOCX konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Standard‑DocSaveOptions‑Objekt definieren
      var options = new DocSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourcePath, options, sp);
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

## ConvertMHTML(Url, DocSaveOptions, ICreateStreamProvider) {#convertmhtml_8}

Konvertieren Sie die MHTML‑Quelle, die über eine URL bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Url sourceUrl, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quelldokument [`URL`](../../../com.aspose.html/url/) – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| provider | ICreateStreamProvider | Bekannt (siehe [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) oder benutzerdefinierte [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/) Interface-Implementierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu DOCX ist häufig erforderlich, um das [DOCX](https://docs.fileformat.com/word-processing/docx/) Format für bestimmte Aufgaben zu nutzen. DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Es kann eine breite Palette von Daten enthalten, darunter Text, Tabellen, Raster‑ und Vektorgrafiken, Video, Sounds und Diagramme. Dieses Format ist beliebt, weil es komplexe Formatierungsfunktionen unterstützt und den Benutzern eine Vielzahl von Möglichkeiten bietet, jede Art von Dokument zu erstellen.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) , wo Sie Informationen darüber finden, wie Sie MHTML zu DOCX mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in DOCX konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu DOCX. Um MHTML zu DOCX zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML‑Datei (.mht) oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard‑ oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)-Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/)-Objekt mit spezifischen oder Standard‑Einstellungen. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als DOCX‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑DOCX‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-docx) an, der MHTML mit hoher Qualität, einfach und schnell in DOCX konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Standard‑DocSaveOptions‑Objekt definieren
      var options = new DocSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourceUrl, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, DocSaveOptions, ICreateStreamProvider) {#convertmhtml_16}

Konvertieren Sie die MHTML‑Quelle, die durch einen Eingabestream bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedatenstrom für die MHTML‑Konvertierung. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| provider | ICreateStreamProvider | Bekannt (siehe [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) oder benutzerdefinierte [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/) Interface-Implementierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu DOCX ist häufig erforderlich, um das [DOCX](https://docs.fileformat.com/word-processing/docx/) Format für bestimmte Aufgaben zu nutzen. DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Es kann eine breite Palette von Daten enthalten, darunter Text, Tabellen, Raster‑ und Vektorgrafiken, Video, Sounds und Diagramme. Dieses Format ist beliebt, weil es komplexe Formatierungsfunktionen unterstützt und den Benutzern eine Vielzahl von Möglichkeiten bietet, jede Art von Dokument zu erstellen.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) , wo Sie Informationen darüber finden, wie Sie MHTML zu DOCX mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in DOCX konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu DOCX. Um MHTML zu DOCX zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML‑Datei (.mht) oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard‑ oder benutzerdefinierten Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)-Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/)-Objekt mit spezifischen oder Standard‑Einstellungen. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als DOCX‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑DOCX‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-docx) an, der MHTML mit hoher Qualität, einfach und schnell in DOCX konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Standard‑DocSaveOptions‑Objekt definieren
      var options = new DocSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, sp);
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

## ConvertMHTML(String, Configuration, DocSaveOptions, ICreateStreamProvider) {#convertmhtml_32}

Konvertieren Sie die MHTML‑Quelle, die durch einen vollständigen Dateipfad zu DOCX dargestellt wird. Das Ergebnis sind Ausgabedaten, die durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/)-Interfaces gebildet werden.

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    DocSaveOptions options, ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu DOCX ist häufig erforderlich, um das [DOCX](https://docs.fileformat.com/word-processing/docx/) Format für bestimmte Aufgaben zu nutzen. DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Es kann eine breite Palette von Daten enthalten, darunter Text, Tabellen, Raster‑ und Vektorgrafiken, Video, Sounds und Diagramme. Dieses Format ist beliebt, weil es komplexe Formatierungsfunktionen unterstützt und den Benutzern eine Vielzahl von Möglichkeiten bietet, jede Art von Dokument zu erstellen.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) , wo Sie Informationen darüber finden, wie Sie MHTML zu DOCX mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in DOCX konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu DOCX. Um MHTML zu DOCX zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfigurationen als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als DOCX‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑DOCX‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-docx) an, der MHTML mit hoher Qualität, einfach und schnell in DOCX konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Standard‑DocSaveOptions‑Objekt definieren
      var options = new DocSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, sp);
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

## ConvertMHTML(Url, Configuration, DocSaveOptions, ICreateStreamProvider) {#convertmhtml}

Konvertieren Sie die MHTML‑Quelle, die über [`URL`](../../../com.aspose.html/url/) bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quelldokument [`URL`](../../../com.aspose.html/url/) – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | DocSaveOptions | [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objektverwendung ermöglicht es Ihnen, den Rendering-Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose-Dokumentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu DOCX ist häufig erforderlich, um das [DOCX](https://docs.fileformat.com/word-processing/docx/) Format für bestimmte Aufgaben zu nutzen. DOCX ist ein bekanntes Format für Microsoft‑Word‑Dokumente. Es kann eine breite Palette von Daten enthalten, darunter Text, Tabellen, Raster‑ und Vektorgrafiken, Video, Sounds und Diagramme. Dieses Format ist beliebt, weil es komplexe Formatierungsfunktionen unterstützt und den Benutzern eine Vielzahl von Möglichkeiten bietet, jede Art von Dokument zu erstellen.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-docx/) , wo Sie Informationen darüber finden, wie Sie MHTML zu DOCX mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in DOCX konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu DOCX. Um MHTML zu DOCX zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Konvertierungsquelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces als Ausgabedatenpuffer. Erstellen Sie ein neues [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfigurationen als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als DOCX‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario.

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑DOCX‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-docx) an, der MHTML mit hoher Qualität, einfach und schnell in DOCX konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Standard‑DocSaveOptions‑Objekt definieren
      var options = new DocSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, sp);
```

*InputFolder - user source folder path.

*OutputFolder - user output folder path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, PdfSaveOptions, String) {#convertmhtml_29}

Konvertieren Sie die MHTML-Quelle, die durch einen Eingabestream bereitgestellt wird. Ergebnis ist eine PDF-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Stream stream, PdfSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedatenstrom für die MHTML‑Konvertierung. |
| options | PdfSaveOptions | `PdfSaveOptions`-Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| outputPath | Zeichenkette | Vollständiger PDF-Dateipfad als Ergebnis der Ausgabe-Konvertierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu PDF ist häufig erforderlich, um das [PDF](https://docs.fileformat.com/pdf/)-Format für bestimmte Aufgaben zu nutzen. PDF bietet viele Vorteile, die andere Dateien nicht haben. Zum Beispiel unterstützen viele Programme und Apps PDF‑Dokumente; PDF‑Dateien sind für den Druck optimiert und eignen sich ideal zum Erstellen physischer Kopien Ihrer Dokumente; Sie können die Sicherheitseinstellungen für PDF‑Dateien konfigurieren – Drucken, Bearbeiten, elektronische Signatur usw. deaktivieren.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/), wo Sie Informationen darüber finden, wie Sie MHTML zu PDF mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu PDF konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu PDF. Um MHTML zu PDF zu konvertieren, sollten Sie einem der einfachen Szenarien folgen, die aus wenigen Schritten bestehen:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte URL als Konvertierungsquelle. Sie können auch einen standardmäßigen oder benutzerdefinierten spezifischen [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) als Ausgabedatenpuffer. Erstellen Sie ein neues Objekt [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) mit spezifischen oder Standard‑Einstellungen. Sie können außerdem [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als PDF‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario des Benutzers. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑PDF‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf), der MHTML mit hoher Qualität, einfach und schnell in PDF konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // Definieren Sie das Standard‑PdfSaveOptions‑Objekt
      var options = new PdfSaveOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, PdfSaveOptions, String) {#convertmhtml_45}

Konvertieren Sie die MHTML-Quelle, die über einen vollständigen Dateipfad bereitgestellt wird, in PDF. Ergebnis ist eine PDF-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(String sourcePath, PdfSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| options | PdfSaveOptions | `PdfSaveOptions`-Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| outputPath | Zeichenkette | Vollständiger PDF-Dateipfad als Ergebnis der Ausgabe-Konvertierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu PDF ist häufig erforderlich, um das [PDF](https://docs.fileformat.com/pdf/)-Format für bestimmte Aufgaben zu nutzen. PDF bietet viele Vorteile, die andere Dateien nicht haben. Zum Beispiel unterstützen viele Programme und Apps PDF‑Dokumente; PDF‑Dateien sind für den Druck optimiert und eignen sich ideal zum Erstellen physischer Kopien Ihrer Dokumente; Sie können die Sicherheitseinstellungen für PDF‑Dateien konfigurieren – Drucken, Bearbeiten, elektronische Signatur usw. deaktivieren.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/), wo Sie Informationen darüber finden, wie Sie MHTML zu PDF mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu PDF konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu PDF. Um MHTML zu PDF zu konvertieren, sollten Sie einem der einfachen Szenarien folgen, die aus wenigen Schritten bestehen:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte URL als Konvertierungsquelle. Sie können auch einen standardmäßigen oder benutzerdefinierten spezifischen [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) als Ausgabedatenpuffer. Erstellen Sie ein neues Objekt [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als PDF‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario des Benutzers. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑PDF‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf), der MHTML mit hoher Qualität, einfach und schnell in PDF konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // Definieren Sie das Standard‑PdfSaveOptions‑Objekt
      var options = new PdfSaveOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, PdfSaveOptions, String) {#convertmhtml_13}

Konvertieren Sie die MHTML-Quelle, die über eine URL bereitgestellt wird. Ergebnis ist eine PDF-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Url sourceUrl, PdfSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| options | PdfSaveOptions | `PdfSaveOptions`-Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| outputPath | Zeichenkette | Vollständiger PDF-Dateipfad als Ergebnis der Ausgabe-Konvertierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu PDF ist häufig erforderlich, um das [PDF](https://docs.fileformat.com/pdf/)-Format für bestimmte Aufgaben zu nutzen. PDF bietet viele Vorteile, die andere Dateien nicht haben. Zum Beispiel unterstützen viele Programme und Apps PDF‑Dokumente; PDF‑Dateien sind für den Druck optimiert und eignen sich ideal zum Erstellen physischer Kopien Ihrer Dokumente; Sie können die Sicherheitseinstellungen für PDF‑Dateien konfigurieren – Drucken, Bearbeiten, elektronische Signatur usw. deaktivieren.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/), wo Sie Informationen darüber finden, wie Sie MHTML zu PDF mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu PDF konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu PDF. Um MHTML zu PDF zu konvertieren, sollten Sie einem der einfachen Szenarien folgen, die aus wenigen Schritten bestehen:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte URL als Konvertierungsquelle. Sie können auch einen standardmäßigen oder benutzerdefinierten spezifischen [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) als Ausgabedatenpuffer. Erstellen Sie ein neues Objekt [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als PDF‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario des Benutzers. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑PDF‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf), der MHTML mit hoher Qualität, einfach und schnell in PDF konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // Definieren Sie das Standard‑PdfSaveOptions‑Objekt
      var options = new PdfSaveOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourceUrl, options, resultPath);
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

## ConvertMHTML(Stream, Configuration, PdfSaveOptions, String) {#convertmhtml_21}

Konvertieren Sie die MHTML-Quelle, die durch einen Eingabestream bereitgestellt wird. Ergebnis ist eine PDF-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, PdfSaveOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedatenstrom für die MHTML‑Konvertierung. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | PdfSaveOptions | `PdfSaveOptions`-Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| outputPath | Zeichenkette | Vollständiger PDF-Dateipfad als Ergebnis der Ausgabe-Konvertierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu PDF ist häufig erforderlich, um das [PDF](https://docs.fileformat.com/pdf/)-Format für bestimmte Aufgaben zu nutzen. PDF bietet viele Vorteile, die andere Dateien nicht haben. Zum Beispiel unterstützen viele Programme und Apps PDF‑Dokumente; PDF‑Dateien sind für den Druck optimiert und eignen sich ideal zum Erstellen physischer Kopien Ihrer Dokumente; Sie können die Sicherheitseinstellungen für PDF‑Dateien konfigurieren – Drucken, Bearbeiten, elektronische Signatur usw. deaktivieren.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/), wo Sie Informationen darüber finden, wie Sie MHTML zu PDF mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu PDF konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu PDF. Um MHTML zu PDF zu konvertieren, sollten Sie einem der einfachen Szenarien folgen, die aus wenigen Schritten bestehen:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte URL als Konvertierungsquelle. Sie können auch einen standardmäßigen oder benutzerdefinierten spezifischen [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) als Ausgabedatenpuffer. Erstellen Sie ein neues Objekt [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als PDF‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario des Benutzers. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑PDF‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf), der MHTML mit hoher Qualität, einfach und schnell in PDF konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // Definieren Sie das Standard‑PdfSaveOptions‑Objekt
      var options = new PdfSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, Configuration, PdfSaveOptions, String) {#convertmhtml_37}

Konvertieren Sie die MHTML-Quelle, die über einen vollständigen Dateipfad bereitgestellt wird, in PDF. Ergebnis ist eine PDF-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    PdfSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Pfad der MHTML‑Quelldatei. Er wird mit dem aktuellen Verzeichnispfad kombiniert, um eine absolute URL zu bilden. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | PdfSaveOptions | `PdfSaveOptions`-Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| outputPath | Zeichenkette | Vollständiger PDF-Dateipfad als Ergebnis der Ausgabe-Konvertierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu PDF ist häufig erforderlich, um das [PDF](https://docs.fileformat.com/pdf/)-Format für bestimmte Aufgaben zu nutzen. PDF bietet viele Vorteile, die andere Dateien nicht haben. Zum Beispiel unterstützen viele Programme und Apps PDF‑Dokumente; PDF‑Dateien sind für den Druck optimiert und eignen sich ideal zum Erstellen physischer Kopien Ihrer Dokumente; Sie können die Sicherheitseinstellungen für PDF‑Dateien konfigurieren – Drucken, Bearbeiten, elektronische Signatur usw. deaktivieren.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/), wo Sie Informationen darüber finden, wie Sie MHTML zu PDF mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu PDF konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu PDF. Um MHTML zu PDF zu konvertieren, sollten Sie einem der einfachen Szenarien folgen, die aus wenigen Schritten bestehen:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte URL als Konvertierungsquelle. Sie können auch einen standardmäßigen oder benutzerdefinierten spezifischen [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) als Ausgabedatenpuffer. Erstellen Sie ein neues Objekt [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als PDF‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario des Benutzers. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑PDF‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf), der MHTML mit hoher Qualität, einfach und schnell in PDF konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // Definieren Sie das Standard‑PdfSaveOptions‑Objekt
      var options = new PdfSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, Configuration, PdfSaveOptions, String) {#convertmhtml_5}

Konvertieren Sie die MHTML-Quelle, die über eine URL bereitgestellt wird. Ergebnis ist eine PDF-Datei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, PdfSaveOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | PdfSaveOptions | `PdfSaveOptions`-Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| outputPath | Zeichenkette | Vollständiger PDF-Dateipfad als Ergebnis der Ausgabe-Konvertierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu PDF ist häufig erforderlich, um das [PDF](https://docs.fileformat.com/pdf/)-Format für bestimmte Aufgaben zu nutzen. PDF bietet viele Vorteile, die andere Dateien nicht haben. Zum Beispiel unterstützen viele Programme und Apps PDF‑Dokumente; PDF‑Dateien sind für den Druck optimiert und eignen sich ideal zum Erstellen physischer Kopien Ihrer Dokumente; Sie können die Sicherheitseinstellungen für PDF‑Dateien konfigurieren – Drucken, Bearbeiten, elektronische Signatur usw. deaktivieren.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/), wo Sie Informationen darüber finden, wie Sie MHTML zu PDF mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu PDF konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu PDF. Um MHTML zu PDF zu konvertieren, sollten Sie einem der einfachen Szenarien folgen, die aus wenigen Schritten bestehen:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte URL als Konvertierungsquelle. Sie können auch einen standardmäßigen oder benutzerdefinierten spezifischen [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) als Ausgabedatenpuffer. Erstellen Sie ein neues Objekt [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als PDF‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario des Benutzers. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑PDF‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf), der MHTML mit hoher Qualität, einfach und schnell in PDF konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // Definieren Sie das Standard‑PdfSaveOptions‑Objekt
      var options = new PdfSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, PdfSaveOptions, ICreateStreamProvider) {#convertmhtml_28}

Konvertieren Sie die MHTML‑Quelle, die durch einen Eingabestream bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Stream stream, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedatenstrom für die MHTML‑Konvertierung. |
| options | PdfSaveOptions | `PdfSaveOptions`-Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Bekannt (siehe [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) oder benutzerdefinierte [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/) Interface-Implementierung. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu PDF ist häufig erforderlich, um das [PDF](https://docs.fileformat.com/pdf/)-Format für bestimmte Aufgaben zu nutzen. PDF bietet viele Vorteile, die andere Dateien nicht haben. Zum Beispiel unterstützen viele Programme und Apps PDF‑Dokumente; PDF‑Dateien sind für den Druck optimiert und eignen sich ideal zum Erstellen physischer Kopien Ihrer Dokumente; Sie können die Sicherheitseinstellungen für PDF‑Dateien konfigurieren – Drucken, Bearbeiten, elektronische Signatur usw. deaktivieren.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/), wo Sie Informationen darüber finden, wie Sie MHTML zu PDF mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu PDF konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu PDF. Um MHTML zu PDF zu konvertieren, sollten Sie einem der einfachen Szenarien folgen, die aus wenigen Schritten bestehen:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte URL als Konvertierungsquelle. Sie können auch einen standardmäßigen oder benutzerdefinierten spezifischen [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) als Ausgabedatenpuffer. Erstellen Sie ein neues Objekt [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als PDF‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario des Benutzers. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑PDF‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf), der MHTML mit hoher Qualität, einfach und schnell in PDF konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Definieren Sie das Standard‑PdfSaveOptions‑Objekt
      var options = new PdfSaveOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, sp);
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

## ConvertMHTML(String, PdfSaveOptions, ICreateStreamProvider) {#convertmhtml_44}

Konvertieren Sie die MHTML‑Quelle, die durch einen vollständigen Dateipfad angegeben ist, in PDF. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) erzeugt wird.

```java
public static void ConvertMHTML(String sourcePath, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Pfad der MHTML‑Quelldatei. Er wird mit dem aktuellen Verzeichnispfad kombiniert, um eine absolute URL zu bilden. |
| options | PdfSaveOptions | `PdfSaveOptions`-Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu PDF ist häufig erforderlich, um das [PDF](https://docs.fileformat.com/pdf/)-Format für bestimmte Aufgaben zu nutzen. PDF bietet viele Vorteile, die andere Dateien nicht haben. Zum Beispiel unterstützen viele Programme und Apps PDF‑Dokumente; PDF‑Dateien sind für den Druck optimiert und eignen sich ideal zum Erstellen physischer Kopien Ihrer Dokumente; Sie können die Sicherheitseinstellungen für PDF‑Dateien konfigurieren – Drucken, Bearbeiten, elektronische Signatur usw. deaktivieren.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/), wo Sie Informationen darüber finden, wie Sie MHTML zu PDF mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu PDF konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu PDF. Um MHTML zu PDF zu konvertieren, sollten Sie einem der einfachen Szenarien folgen, die aus wenigen Schritten bestehen:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte URL als Konvertierungsquelle. Sie können auch einen standardmäßigen oder benutzerdefinierten spezifischen [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) als Ausgabedatenpuffer. Erstellen Sie ein neues Objekt [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als PDF‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario des Benutzers. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑PDF‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf), der MHTML mit hoher Qualität, einfach und schnell in PDF konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Definieren Sie das Standard‑PdfSaveOptions‑Objekt
      var options = new PdfSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourcePath, options, sp);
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

## ConvertMHTML(Url, PdfSaveOptions, ICreateStreamProvider) {#convertmhtml_12}

Konvertieren Sie die MHTML‑Quelle, die über eine URL bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Url sourceUrl, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| options | PdfSaveOptions | `PdfSaveOptions`-Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu PDF ist häufig erforderlich, um das [PDF](https://docs.fileformat.com/pdf/)-Format für bestimmte Aufgaben zu nutzen. PDF bietet viele Vorteile, die andere Dateien nicht haben. Zum Beispiel unterstützen viele Programme und Apps PDF‑Dokumente; PDF‑Dateien sind für den Druck optimiert und eignen sich ideal zum Erstellen physischer Kopien Ihrer Dokumente; Sie können die Sicherheitseinstellungen für PDF‑Dateien konfigurieren – Drucken, Bearbeiten, elektronische Signatur usw. deaktivieren.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/), wo Sie Informationen darüber finden, wie Sie MHTML zu PDF mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu PDF konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu PDF. Um MHTML zu PDF zu konvertieren, sollten Sie einem der einfachen Szenarien folgen, die aus wenigen Schritten bestehen:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte URL als Konvertierungsquelle. Sie können auch einen standardmäßigen oder benutzerdefinierten spezifischen [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) als Ausgabedatenpuffer. Erstellen Sie ein neues Objekt [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als PDF‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario des Benutzers. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑PDF‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf), der MHTML mit hoher Qualität, einfach und schnell in PDF konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Definieren Sie das Standard‑PdfSaveOptions‑Objekt
      var options = new PdfSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourceUrl, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, PdfSaveOptions, ICreateStreamProvider) {#convertmhtml_20}

Konvertieren Sie die MHTML‑Quelle, die durch einen Eingabestream bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedatenstrom für die MHTML‑Konvertierung. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | PdfSaveOptions | `PdfSaveOptions`-Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu PDF ist häufig erforderlich, um das [PDF](https://docs.fileformat.com/pdf/)-Format für bestimmte Aufgaben zu nutzen. PDF bietet viele Vorteile, die andere Dateien nicht haben. Zum Beispiel unterstützen viele Programme und Apps PDF‑Dokumente; PDF‑Dateien sind für den Druck optimiert und eignen sich ideal zum Erstellen physischer Kopien Ihrer Dokumente; Sie können die Sicherheitseinstellungen für PDF‑Dateien konfigurieren – Drucken, Bearbeiten, elektronische Signatur usw. deaktivieren.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/), wo Sie Informationen darüber finden, wie Sie MHTML zu PDF mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu PDF konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu PDF. Um MHTML zu PDF zu konvertieren, sollten Sie einem der einfachen Szenarien folgen, die aus wenigen Schritten bestehen:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte URL als Konvertierungsquelle. Sie können auch einen standardmäßigen oder benutzerdefinierten spezifischen [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) als Ausgabedatenpuffer. Erstellen Sie ein neues Objekt [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als PDF‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario des Benutzers. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑PDF‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf), der MHTML mit hoher Qualität, einfach und schnell in PDF konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Definieren Sie das Standard‑PdfSaveOptions‑Objekt
      var options = new PdfSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, sp);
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

## ConvertMHTML(String, Configuration, PdfSaveOptions, ICreateStreamProvider) {#convertmhtml_36}

Konvertieren Sie die MHTML‑Quelle, die durch einen vollständigen Dateipfad angegeben ist, in PDF. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) erzeugt wird.

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    PdfSaveOptions options, ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | PdfSaveOptions | `PdfSaveOptions`-Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu PDF ist häufig erforderlich, um das [PDF](https://docs.fileformat.com/pdf/)-Format für bestimmte Aufgaben zu nutzen. PDF bietet viele Vorteile, die andere Dateien nicht haben. Zum Beispiel unterstützen viele Programme und Apps PDF‑Dokumente; PDF‑Dateien sind für den Druck optimiert und eignen sich ideal zum Erstellen physischer Kopien Ihrer Dokumente; Sie können die Sicherheitseinstellungen für PDF‑Dateien konfigurieren – Drucken, Bearbeiten, elektronische Signatur usw. deaktivieren.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/), wo Sie Informationen darüber finden, wie Sie MHTML zu PDF mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu PDF konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu PDF. Um MHTML zu PDF zu konvertieren, sollten Sie einem der einfachen Szenarien folgen, die aus wenigen Schritten bestehen:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte URL als Konvertierungsquelle. Sie können auch einen standardmäßigen oder benutzerdefinierten spezifischen [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) als Ausgabedatenpuffer. Erstellen Sie ein neues Objekt [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als PDF‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario des Benutzers. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑PDF‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf), der MHTML mit hoher Qualität, einfach und schnell in PDF konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Definieren Sie das Standard‑PdfSaveOptions‑Objekt
      var options = new PdfSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, sp);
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

## ConvertMHTML(Url, Configuration, PdfSaveOptions, ICreateStreamProvider) {#convertmhtml_4}

Konvertieren Sie die MHTML‑Quelle, die über [`URL`](../../../com.aspose.html/url/) bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | PdfSaveOptions | `PdfSaveOptions`-Objektnutzung ermöglicht es Ihnen, den Rendering‑Prozess anzupassen. Weitere Informationen finden Sie in der [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Die Konvertierung von MHTML zu PDF ist häufig erforderlich, um das [PDF](https://docs.fileformat.com/pdf/)-Format für bestimmte Aufgaben zu nutzen. PDF bietet viele Vorteile, die andere Dateien nicht haben. Zum Beispiel unterstützen viele Programme und Apps PDF‑Dokumente; PDF‑Dateien sind für den Druck optimiert und eignen sich ideal zum Erstellen physischer Kopien Ihrer Dokumente; Sie können die Sicherheitseinstellungen für PDF‑Dateien konfigurieren – Drucken, Bearbeiten, elektronische Signatur usw. deaktivieren.

Siehe den [Artikel](https://docs.aspose.com/html/net/converting-between-formats/mhtml-to-pdf/), wo Sie Informationen darüber finden, wie Sie MHTML zu PDF mit den ConvertMHTML()-Methoden der [`Converter`](../)-Klasse konvertieren und wie Sie die Parameter [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML zu PDF konvertieren

Die Converter‑Klasse bietet einige MHTML‑spezifische Konvertierungen zu PDF. Um MHTML zu PDF zu konvertieren, sollten Sie einem der einfachen Szenarien folgen, die aus wenigen Schritten bestehen:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte URL als Konvertierungsquelle. Sie können auch einen standardmäßigen oder benutzerdefinierten spezifischen [stream](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=net-6.0) als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabedateipfad des Ergebnisses oder verwenden Sie eine bekannte oder benutzerdefinierte Implementierung der Schnittstelle [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) als Ausgabedatenpuffer. Erstellen Sie ein neues Objekt [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) mit spezifischen oder Standard‑Einstellungen. Sie können außerdem Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die Methode ConvertMHTML() der Klasse Converter, um MHTML als PDF‑Ergebnis mit drei oder mehr Parametern zu speichern, abhängig vom Anwendungsszenario des Benutzers. Online‑MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online‑[MHTML‑zu‑PDF‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-pdf), der MHTML mit hoher Qualität, einfach und schnell in PDF konvertiert. Laden Sie einfach Ihre Dateien hoch, konvertieren Sie sie und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Definieren Sie das Standard‑PdfSaveOptions‑Objekt
      var options = new PdfSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, sp);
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

---

## ConvertMHTML(Stream, ImageSaveOptions, String) {#convertmhtml_27}

Konvertieren Sie die MHTML-Quelle, die durch einen Eingabestream bereitgestellt wird, in ein Bild. Ergebnis ist eine Bilddatei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Stream stream, ImageSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedatenstrom für die MHTML‑Konvertierung. |
| options | ImageSaveOptions | Die Verwendung des [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| outputPath | Zeichenkette | Vollständiger Bilddateipfad als Ergebnis der Konvertierung. |

## Hinweise

MHTML‑Konverter

Dateien mit der Erweiterung [MHTML](https://docs.fileformat.com/web/mhtml/) stellen ein Webseitensicherungsformat dar, das von verschiedenen Anwendungen erstellt werden kann. Das Format ist als Archivformat bekannt, weil es den HTML‑Code der Webseite und zugehörige Ressourcen in einer einzigen Datei speichert. Zu diesen Ressourcen gehören alles, was mit der Webseite verknüpft ist, wie Bilder, Applets, Animationen, Audiodateien usw. MHTML‑Dateien können in einer Vielzahl von Anwendungen wie Internet Explorer und Microsoft Word geöffnet werden. Die tatsächlichen Spezifikationen des Formats sind im Detail in [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557) beschrieben.

Beziehen Sie sich auf den Artikel, in dem Sie Informationen darüber finden, wie Sie MHTML mit den ConvertMHTML()-Methoden der Klasse Converter in Bilder verschiedener Formate konvertieren und wie Sie die Parameter [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in Bild konvertieren

Die Converter-Klasse bietet einige MHTML-spezifische Konvertierungen zu Bildern. Unterstützte Formate sind [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) und [TIFF](https://docs.fileformat.com/image/tiff/). Um MHTML in ein Bild zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Das Standard‑Bildformat ist PNG. Sie können auch eine Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als Bildresultat mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑JPEG‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) der MHTML in eine JPEG‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach hoch, konvertieren Sie Ihre Dateien und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.jpg");

      // Definieren Sie das Standard‑ImageSaveOptions‑Objekt
      var options = new ImageSaveOptions(ImageFormat.Jpeg);

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, ImageSaveOptions, String) {#convertmhtml_43}

Konvertieren Sie die MHTML-Quelle, die über einen vollständigen Dateipfad bereitgestellt wird. Ergebnis ist eine Bilddatei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(String sourcePath, ImageSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| options | ImageSaveOptions | Die Verwendung des [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| outputPath | Zeichenkette | Vollständiger Bilddateipfad als Ergebnis der Konvertierung. |

## Hinweise

MHTML‑Konverter

Dateien mit der Erweiterung [MHTML](https://docs.fileformat.com/web/mhtml/) stellen ein Webseitensicherungsformat dar, das von verschiedenen Anwendungen erstellt werden kann. Das Format ist als Archivformat bekannt, weil es den HTML‑Code der Webseite und zugehörige Ressourcen in einer einzigen Datei speichert. Zu diesen Ressourcen gehören alles, was mit der Webseite verknüpft ist, wie Bilder, Applets, Animationen, Audiodateien usw. MHTML‑Dateien können in einer Vielzahl von Anwendungen wie Internet Explorer und Microsoft Word geöffnet werden. Die tatsächlichen Spezifikationen des Formats sind im Detail in [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557) beschrieben.

Beziehen Sie sich auf den Artikel, in dem Sie Informationen darüber finden, wie Sie MHTML mit den ConvertMHTML()-Methoden der Klasse Converter in Bilder verschiedener Formate konvertieren und wie Sie die Parameter [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in Bild konvertieren

Die Converter-Klasse bietet einige MHTML-spezifische Konvertierungen zu Bildern. Unterstützte Formate sind [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) und [TIFF](https://docs.fileformat.com/image/tiff/). Um MHTML in ein Bild zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Das Standard‑Bildformat ist PNG. Sie können auch eine Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als Bildresultat mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑JPEG‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) der MHTML in eine JPEG‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach hoch, konvertieren Sie Ihre Dateien und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.jpg");

      // Definieren Sie das Standard‑ImageSaveOptions‑Objekt
      var options = new ImageSaveOptions(ImageFormat.Jpeg);

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, ImageSaveOptions, String) {#convertmhtml_11}

Konvertieren Sie die MHTML-Quelle, die über eine URL bereitgestellt wird. Ergebnis ist eine Bilddatei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Url sourceUrl, ImageSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| options | ImageSaveOptions | Die Verwendung des [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| outputPath | Zeichenkette | Vollständiger Bilddateipfad als Ergebnis der Konvertierung. |

## Hinweise

MHTML‑Konverter

Dateien mit der Erweiterung [MHTML](https://docs.fileformat.com/web/mhtml/) stellen ein Webseitensicherungsformat dar, das von verschiedenen Anwendungen erstellt werden kann. Das Format ist als Archivformat bekannt, weil es den HTML‑Code der Webseite und zugehörige Ressourcen in einer einzigen Datei speichert. Zu diesen Ressourcen gehören alles, was mit der Webseite verknüpft ist, wie Bilder, Applets, Animationen, Audiodateien usw. MHTML‑Dateien können in einer Vielzahl von Anwendungen wie Internet Explorer und Microsoft Word geöffnet werden. Die tatsächlichen Spezifikationen des Formats sind im Detail in [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557) beschrieben.

Beziehen Sie sich auf den Artikel, in dem Sie Informationen darüber finden, wie Sie MHTML mit den ConvertMHTML()-Methoden der Klasse Converter in Bilder verschiedener Formate konvertieren und wie Sie die Parameter [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in Bild konvertieren

Die Converter-Klasse bietet einige MHTML-spezifische Konvertierungen zu Bildern. Unterstützte Formate sind [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) und [TIFF](https://docs.fileformat.com/image/tiff/). Um MHTML in ein Bild zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Das Standard‑Bildformat ist PNG. Sie können auch eine Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als Bildresultat mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑JPEG‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) der MHTML in eine JPEG‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach hoch, konvertieren Sie Ihre Dateien und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.jpg");

      // Definieren Sie das Standard‑ImageSaveOptions‑Objekt
      var options = new ImageSaveOptions(ImageFormat.Jpeg);

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourceUrl, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, ImageSaveOptions, String) {#convertmhtml_19}

Konvertieren Sie die MHTML-Quelle, die durch einen Eingabestream bereitgestellt wird, in ein Bild. Ergebnis ist eine Bilddatei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, 
    ImageSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedatenstrom für die MHTML‑Konvertierung. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | ImageSaveOptions | Die Verwendung des [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| outputPath | Zeichenkette | Vollständiger Bilddateipfad als Ergebnis der Konvertierung. |

## Hinweise

MHTML‑Konverter

Dateien mit der Erweiterung [MHTML](https://docs.fileformat.com/web/mhtml/) stellen ein Webseitensicherungsformat dar, das von verschiedenen Anwendungen erstellt werden kann. Das Format ist als Archivformat bekannt, weil es den HTML‑Code der Webseite und zugehörige Ressourcen in einer einzigen Datei speichert. Zu diesen Ressourcen gehören alles, was mit der Webseite verknüpft ist, wie Bilder, Applets, Animationen, Audiodateien usw. MHTML‑Dateien können in einer Vielzahl von Anwendungen wie Internet Explorer und Microsoft Word geöffnet werden. Die tatsächlichen Spezifikationen des Formats sind im Detail in [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557) beschrieben.

Beziehen Sie sich auf den Artikel, in dem Sie Informationen darüber finden, wie Sie MHTML mit den ConvertMHTML()-Methoden der Klasse Converter in Bilder verschiedener Formate konvertieren und wie Sie die Parameter [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in Bild konvertieren

Die Converter-Klasse bietet einige MHTML-spezifische Konvertierungen zu Bildern. Unterstützte Formate sind [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) und [TIFF](https://docs.fileformat.com/image/tiff/). Um MHTML in ein Bild zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Das Standard‑Bildformat ist PNG. Sie können auch eine Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als Bildresultat mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑JPEG‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) der MHTML in eine JPEG‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach hoch, konvertieren Sie Ihre Dateien und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.png");

      // Definieren Sie das Standard‑ImageSaveOptions‑Objekt
      var options = new ImageSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, resultPath);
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

## ConvertMHTML(String, Configuration, ImageSaveOptions, String) {#convertmhtml_35}

Konvertieren Sie die MHTML-Quelle, die über einen vollständigen Dateipfad bereitgestellt wird. Ergebnis ist eine Bilddatei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    ImageSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | ImageSaveOptions | Die Verwendung des [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| outputPath | Zeichenkette | Vollständiger Bilddateipfad als Ergebnis der Konvertierung. |

## Hinweise

MHTML‑Konverter

Dateien mit der Erweiterung [MHTML](https://docs.fileformat.com/web/mhtml/) stellen ein Webseitensicherungsformat dar, das von verschiedenen Anwendungen erstellt werden kann. Das Format ist als Archivformat bekannt, weil es den HTML‑Code der Webseite und zugehörige Ressourcen in einer einzigen Datei speichert. Zu diesen Ressourcen gehören alles, was mit der Webseite verknüpft ist, wie Bilder, Applets, Animationen, Audiodateien usw. MHTML‑Dateien können in einer Vielzahl von Anwendungen wie Internet Explorer und Microsoft Word geöffnet werden. Die tatsächlichen Spezifikationen des Formats sind im Detail in [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557) beschrieben.

Beziehen Sie sich auf den Artikel, in dem Sie Informationen darüber finden, wie Sie MHTML mit den ConvertMHTML()-Methoden der Klasse Converter in Bilder verschiedener Formate konvertieren und wie Sie die Parameter [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in Bild konvertieren

Die Converter-Klasse bietet einige MHTML-spezifische Konvertierungen zu Bildern. Unterstützte Formate sind [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) und [TIFF](https://docs.fileformat.com/image/tiff/). Um MHTML in ein Bild zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Das Standard‑Bildformat ist PNG. Sie können auch eine Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als Bildresultat mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑JPEG‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) der MHTML in eine JPEG‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach hoch, konvertieren Sie Ihre Dateien und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.png");

      // Definieren Sie das Standard‑ImageSaveOptions‑Objekt
      var options = new ImageSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, resultPath);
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

## ConvertMHTML(Url, Configuration, ImageSaveOptions, String) {#convertmhtml_3}

Konvertieren Sie die MHTML-Quelle, die über eine URL bereitgestellt wird. Ergebnis ist eine Bilddatei, die durch den Ausgabepfad erstellt wird.

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, 
    ImageSaveOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | ImageSaveOptions | Die Verwendung des [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| outputPath | Zeichenkette | Vollständiger Bilddateipfad als Ergebnis der Konvertierung. |

## Hinweise

MHTML‑Konverter

Dateien mit der Erweiterung [MHTML](https://docs.fileformat.com/web/mhtml/) stellen ein Webseitensicherungsformat dar, das von verschiedenen Anwendungen erstellt werden kann. Das Format ist als Archivformat bekannt, weil es den HTML‑Code der Webseite und zugehörige Ressourcen in einer einzigen Datei speichert. Zu diesen Ressourcen gehören alles, was mit der Webseite verknüpft ist, wie Bilder, Applets, Animationen, Audiodateien usw. MHTML‑Dateien können in einer Vielzahl von Anwendungen wie Internet Explorer und Microsoft Word geöffnet werden. Die tatsächlichen Spezifikationen des Formats sind im Detail in [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557) beschrieben.

Beziehen Sie sich auf den Artikel, in dem Sie Informationen darüber finden, wie Sie MHTML mit den ConvertMHTML()-Methoden der Klasse Converter in Bilder verschiedener Formate konvertieren und wie Sie die Parameter [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in Bild konvertieren

Die Converter-Klasse bietet einige MHTML-spezifische Konvertierungen zu Bildern. Unterstützte Formate sind [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) und [TIFF](https://docs.fileformat.com/image/tiff/). Um MHTML in ein Bild zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Das Standard‑Bildformat ist PNG. Sie können auch eine Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als Bildresultat mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑JPEG‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) der MHTML in eine JPEG‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach hoch, konvertieren Sie Ihre Dateien und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.png");

      // Definieren Sie das Standard‑ImageSaveOptions‑Objekt
      var options = new ImageSaveOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, resultPath);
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

## ConvertMHTML(Stream, ImageSaveOptions, ICreateStreamProvider) {#convertmhtml_26}

Konvertieren Sie die MHTML‑Quelle, die durch einen Eingabestream bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Stream stream, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedatenstrom für die MHTML‑Konvertierung. |
| options | ImageSaveOptions | Die Verwendung des [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Dateien mit der Erweiterung [MHTML](https://docs.fileformat.com/web/mhtml/) stellen ein Webseitensicherungsformat dar, das von verschiedenen Anwendungen erstellt werden kann. Das Format ist als Archivformat bekannt, weil es den HTML‑Code der Webseite und zugehörige Ressourcen in einer einzigen Datei speichert. Zu diesen Ressourcen gehören alles, was mit der Webseite verknüpft ist, wie Bilder, Applets, Animationen, Audiodateien usw. MHTML‑Dateien können in einer Vielzahl von Anwendungen wie Internet Explorer und Microsoft Word geöffnet werden. Die tatsächlichen Spezifikationen des Formats sind im Detail in [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557) beschrieben.

Beziehen Sie sich auf den Artikel, in dem Sie Informationen darüber finden, wie Sie MHTML mit den ConvertMHTML()-Methoden der Klasse Converter in Bilder verschiedener Formate konvertieren und wie Sie die Parameter [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in Bild konvertieren

Die Converter-Klasse bietet einige MHTML-spezifische Konvertierungen zu Bildern. Unterstützte Formate sind [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) und [TIFF](https://docs.fileformat.com/image/tiff/). Um MHTML in ein Bild zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Das Standard‑Bildformat ist PNG. Sie können auch eine Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als Bildresultat mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑JPEG‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) der MHTML in eine JPEG‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach hoch, konvertieren Sie Ihre Dateien und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Definieren Sie das Standard‑ImageSaveOptions‑Objekt
      var options = new ImageSaveOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(String, ImageSaveOptions, ICreateStreamProvider) {#convertmhtml_42}

Konvertieren Sie die MHTML‑Quelle, die durch einen vollständigen Dateipfad angegeben ist, in ein Bild. Das Ergebnis ist ein Ausgabedatenstrom, der durch die [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung erzeugt wird.

```java
public static void ConvertMHTML(String sourcePath, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| options | ImageSaveOptions | Die Verwendung des [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| provider | ICreateStreamProvider | Bekannt (siehe [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) oder benutzerdefinierte [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/) Interface-Implementierung. |

## Hinweise

MHTML‑Konverter

Dateien mit der Erweiterung [MHTML](https://docs.fileformat.com/web/mhtml/) stellen ein Webseitensicherungsformat dar, das von verschiedenen Anwendungen erstellt werden kann. Das Format ist als Archivformat bekannt, weil es den HTML‑Code der Webseite und zugehörige Ressourcen in einer einzigen Datei speichert. Zu diesen Ressourcen gehören alles, was mit der Webseite verknüpft ist, wie Bilder, Applets, Animationen, Audiodateien usw. MHTML‑Dateien können in einer Vielzahl von Anwendungen wie Internet Explorer und Microsoft Word geöffnet werden. Die tatsächlichen Spezifikationen des Formats sind im Detail in [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557) beschrieben.

Beziehen Sie sich auf den Artikel, in dem Sie Informationen darüber finden, wie Sie MHTML mit den ConvertMHTML()-Methoden der Klasse Converter in Bilder verschiedener Formate konvertieren und wie Sie die Parameter [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in Bild konvertieren

Die Converter-Klasse bietet einige MHTML-spezifische Konvertierungen zu Bildern. Unterstützte Formate sind [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) und [TIFF](https://docs.fileformat.com/image/tiff/). Um MHTML in ein Bild zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Das Standard‑Bildformat ist PNG. Sie können auch eine Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als Bildresultat mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑JPEG‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) der MHTML in eine JPEG‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach hoch, konvertieren Sie Ihre Dateien und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Definieren Sie das Standard‑ImageSaveOptions‑Objekt
      var options = new ImageSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourcePath, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Url, ImageSaveOptions, ICreateStreamProvider) {#convertmhtml_10}

Konvertieren Sie die MHTML‑Quelle, die über eine URL bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Url sourceUrl, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| options | ImageSaveOptions | Die Verwendung des [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| provider | ICreateStreamProvider | Bekannt (siehe [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) oder benutzerdefinierte [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/) Interface-Implementierung. |

## Hinweise

MHTML‑Konverter

Dateien mit der Erweiterung [MHTML](https://docs.fileformat.com/web/mhtml/) stellen ein Webseitensicherungsformat dar, das von verschiedenen Anwendungen erstellt werden kann. Das Format ist als Archivformat bekannt, weil es den HTML‑Code der Webseite und zugehörige Ressourcen in einer einzigen Datei speichert. Zu diesen Ressourcen gehören alles, was mit der Webseite verknüpft ist, wie Bilder, Applets, Animationen, Audiodateien usw. MHTML‑Dateien können in einer Vielzahl von Anwendungen wie Internet Explorer und Microsoft Word geöffnet werden. Die tatsächlichen Spezifikationen des Formats sind im Detail in [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557) beschrieben.

Beziehen Sie sich auf den Artikel, in dem Sie Informationen darüber finden, wie Sie MHTML mit den ConvertMHTML()-Methoden der Klasse Converter in Bilder verschiedener Formate konvertieren und wie Sie die Parameter [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in Bild konvertieren

Die Converter-Klasse bietet einige MHTML-spezifische Konvertierungen zu Bildern. Unterstützte Formate sind [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) und [TIFF](https://docs.fileformat.com/image/tiff/). Um MHTML in ein Bild zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Das Standard‑Bildformat ist PNG. Sie können auch eine Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als Bildresultat mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑JPEG‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) der MHTML in eine JPEG‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach hoch, konvertieren Sie Ihre Dateien und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Definieren Sie das Standard‑ImageSaveOptions‑Objekt
      var options = new ImageSaveOptions(ImageFormat.Tiff);

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(sourceUrl, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMHTML(Stream, Configuration, ImageSaveOptions, ICreateStreamProvider) {#convertmhtml_18}

Konvertieren Sie die MHTML‑Quelle, die durch einen Eingabestream bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Stream stream, Configuration configuration, 
    ImageSaveOptions options, ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Strom | Strom | Eingabedatenstrom für die MHTML‑Konvertierung. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | ImageSaveOptions | Die Verwendung des [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Dateien mit der Erweiterung [MHTML](https://docs.fileformat.com/web/mhtml/) stellen ein Webseitensicherungsformat dar, das von verschiedenen Anwendungen erstellt werden kann. Das Format ist als Archivformat bekannt, weil es den HTML‑Code der Webseite und zugehörige Ressourcen in einer einzigen Datei speichert. Zu diesen Ressourcen gehören alles, was mit der Webseite verknüpft ist, wie Bilder, Applets, Animationen, Audiodateien usw. MHTML‑Dateien können in einer Vielzahl von Anwendungen wie Internet Explorer und Microsoft Word geöffnet werden. Die tatsächlichen Spezifikationen des Formats sind im Detail in [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557) beschrieben.

Beziehen Sie sich auf den Artikel, in dem Sie Informationen darüber finden, wie Sie MHTML mit den ConvertMHTML()-Methoden der Klasse Converter in Bilder verschiedener Formate konvertieren und wie Sie die Parameter [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in Bild konvertieren

Die Converter-Klasse bietet einige MHTML-spezifische Konvertierungen zu Bildern. Unterstützte Formate sind [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) und [TIFF](https://docs.fileformat.com/image/tiff/). Um MHTML in ein Bild zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Das Standard‑Bildformat ist PNG. Sie können auch eine Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als Bildresultat mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑JPEG‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) der MHTML in eine JPEG‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach hoch, konvertieren Sie Ihre Dateien und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Definieren Sie das Standard‑ImageSaveOptions‑Objekt
      var options = new ImageSaveOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertMHTML(System.IO.File.OpenRead(sourcePath), new Configuration(), options, sp);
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

## ConvertMHTML(String, Configuration, ImageSaveOptions, ICreateStreamProvider) {#convertmhtml_34}

Konvertieren Sie die MHTML‑Quelle, die durch einen vollständigen Dateipfad angegeben ist, in ein Bild. Das Ergebnis ist ein Ausgabedatenstrom, der durch die [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung erzeugt wird.

```java
public static void ConvertMHTML(String sourcePath, Configuration configuration, 
    ImageSaveOptions options, ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Vollständiger Dateipfad der MHTML‑Quelle. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | ImageSaveOptions | Die Verwendung des [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| provider | ICreateStreamProvider | Implementierung der [` interface`](../../../com.aspose.html.io/icreatestreamprovider/), die verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Dateien mit der Erweiterung [MHTML](https://docs.fileformat.com/web/mhtml/) stellen ein Webseitensicherungsformat dar, das von verschiedenen Anwendungen erstellt werden kann. Das Format ist als Archivformat bekannt, weil es den HTML‑Code der Webseite und zugehörige Ressourcen in einer einzigen Datei speichert. Zu diesen Ressourcen gehören alles, was mit der Webseite verknüpft ist, wie Bilder, Applets, Animationen, Audiodateien usw. MHTML‑Dateien können in einer Vielzahl von Anwendungen wie Internet Explorer und Microsoft Word geöffnet werden. Die tatsächlichen Spezifikationen des Formats sind im Detail in [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557) beschrieben.

Beziehen Sie sich auf den Artikel, in dem Sie Informationen darüber finden, wie Sie MHTML mit den ConvertMHTML()-Methoden der Klasse Converter in Bilder verschiedener Formate konvertieren und wie Sie die Parameter [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in Bild konvertieren

Die Converter-Klasse bietet einige MHTML-spezifische Konvertierungen zu Bildern. Unterstützte Formate sind [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) und [TIFF](https://docs.fileformat.com/image/tiff/). Um MHTML in ein Bild zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Das Standard‑Bildformat ist PNG. Sie können auch eine Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als Bildresultat mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑JPEG‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) der MHTML in eine JPEG‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach hoch, konvertieren Sie Ihre Dateien und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourcePath = Path.Combine(InputFolder, "sample.mht");

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Definieren Sie das Standard‑ImageSaveOptions‑Objekt
      var options = new ImageSaveOptions();

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourcePath, new Configuration(), options, sp);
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

## ConvertMHTML(Url, Configuration, ImageSaveOptions, ICreateStreamProvider) {#convertmhtml_2}

Konvertieren Sie die MHTML‑Quelle, die über eine URL bereitgestellt wird. Das Ergebnis ist ein Ausgabedatenstrom, der durch die Implementierung des [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Interfaces gebildet wird.

```java
public static void ConvertMHTML(Url sourceUrl, Configuration configuration, 
    ImageSaveOptions options, ICreateStreamProvider provider)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceUrl | Url | MHTML‑Quell-Dokument‑URL – liefert eine Objektrepräsentation eines universellen Identifikators (URL). |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| options | ImageSaveOptions | Die Verwendung des [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/)‑Objekts ermöglicht es Ihnen, den Rendering‑Prozess zu optimieren. Sie können die [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/) usw. festlegen. |
| provider | ICreateStreamProvider | Implementierung des [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), das verwendet wird, um einen Ausgabestream zu erhalten. |

## Hinweise

MHTML‑Konverter

Dateien mit der Erweiterung [MHTML](https://docs.fileformat.com/web/mhtml/) stellen ein Webseitensicherungsformat dar, das von verschiedenen Anwendungen erstellt werden kann. Das Format ist als Archivformat bekannt, weil es den HTML‑Code der Webseite und zugehörige Ressourcen in einer einzigen Datei speichert. Zu diesen Ressourcen gehören alles, was mit der Webseite verknüpft ist, wie Bilder, Applets, Animationen, Audiodateien usw. MHTML‑Dateien können in einer Vielzahl von Anwendungen wie Internet Explorer und Microsoft Word geöffnet werden. Die tatsächlichen Spezifikationen des Formats sind im Detail in [RFC 2557](https://datatracker.ietf.org/doc/html/rfc2557) beschrieben.

Beziehen Sie sich auf den Artikel, in dem Sie Informationen darüber finden, wie Sie MHTML mit den ConvertMHTML()-Methoden der Klasse Converter in Bilder verschiedener Formate konvertieren und wie Sie die Parameter [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) und [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) anwenden.

MHTML in Bild konvertieren

Die Converter-Klasse bietet einige MHTML-spezifische Konvertierungen zu Bildern. Unterstützte Formate sind [JPEG](https://docs.fileformat.com/image/jpeg/), [PNG](https://docs.fileformat.com/image/png/), [BMP](https://docs.fileformat.com/image/bmp/), [GIF](https://docs.fileformat.com/image/gif/) und [TIFF](https://docs.fileformat.com/image/tiff/). Um MHTML in ein Bild zu konvertieren, sollten Sie einem einfachen Szenario folgen, das aus wenigen Schritten besteht:

Konvertierungsquelle. Erkennen Sie eine vorhandene lokale MHTML (.mht)-Datei oder eine entfernte [`Url`](../../../com.aspose.html/url/) als Konvertierungsquelle. Sie können auch einen Standard- oder benutzerdefinierten spezifischen Stream als Quelle verwenden. Konvertierungsergebnis. Definieren Sie den Ausgabepfad der Ergebnisdatei oder verwenden Sie eine bekannte oder benutzerdefinierte [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) Schnittstellenimplementierung als Ausgabedatenpuffer. Erstellen Sie ein neues [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) Objekt mit spezifischen oder Standard‑Einstellungen. Das Standard‑Bildformat ist PNG. Sie können auch eine Konfiguration als Optionsparameter hinzufügen. Verwenden Sie die ConvertMHTML()-Methode der Converter‑Klasse, um MHTML als Bildresultat mit drei oder mehr Parametern zu speichern, abhängig vom Benutzerszenario. Online MHTML‑Konverter

Aspose.HTML bietet einen kostenlosen Online-[MHTML‑zu‑JPEG‑Konverter](https://products.aspose.app/html/en/conversion/mhtml-to-jpg) der MHTML in eine JPEG‑Datei mit hoher Qualität, einfach und schnell konvertiert. Laden Sie einfach hoch, konvertieren Sie Ihre Dateien und erhalten Sie die Ergebnisse in wenigen Sekunden!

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
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.mht"));

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result");

      // Definieren Sie das Standard‑ImageSaveOptions‑Objekt
      var options = new ImageSaveOptions(ImageFormat.Bmp);

      // Verwende eine Implementierung von ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertMHTML(sourceUrl, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)
