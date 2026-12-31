---
title: "Converter.ConvertTemplate"
second_title: "Aspose.HTML für Java API-Referenz"
description: "Converter-Methode. Führt die Vorlagenquelle, die durch HTMLDocument bereitgestellt wird, mit den Vorlagendaten XML JSON zusammen. Das Ergebnis ist eine HTML-Datei, die über den Ausgabedateipfad erstellt wird."
type: docs

url: /de/java/com.aspose.html.converters/converter/converttemplate/
---
## ConvertTemplate(HTMLDocument, TemplateData, TemplateLoadOptions, String) {#converttemplate_7}

Führen Sie die Vorlagenquelle, die durch [`HTMLDocument`](../../../com.aspose.html/htmldocument/) bereitgestellt wird, mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist eine HTML-Datei, die über den Ausgabedateipfad erstellt wird.

```java
public static void ConvertTemplate(HTMLDocument template, TemplateData data, 
    TemplateLoadOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| template | HTMLDocument | Zusammenführen des Quellgerüsts, das durch [`HTMLDocument`](../../../com.aspose.html/htmldocument/) bereitgestellt wird. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |
| outputPath | Zeichenkette | Vollständiger HTML-Dateipfad als Ausgabekonvertierungsergebnis. |

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formular‑Skelett‑HTML‑Quelldateipfad
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");
      
      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();

      // Formular‑HTML‑Dokument als Konvertierungsquelle
      var document = new HTMLDocument(sourcePath, new Configuration());

      // Konvertierungsprozess initiieren
      Converter.ConvertTemplate(document, templateData, options, resultPath);

      // Ressourcen freigeben
      document.Dispose();





*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

```

*OutputFolder - user output file path.

### Siehe auch

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(Url, TemplateData, TemplateLoadOptions, String) {#converttemplate_9}

Fügen Sie die durch [`URL`](../../../com.aspose.html/url/) bereitgestellte HTML‑Vorlagenquelle mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist eine HTML‑Datei, die über den Ausgabepfad erstellt wird.

```java
public static void ConvertTemplate(Url url, TemplateData data, TemplateLoadOptions options, 
    String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| url | Url | Zusammenführen des HTML‑Quell‑Skeletts, das durch [`URL`](../../../com.aspose.html/url/) bereitgestellt wird. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |
| outputPath | Zeichenkette | Vollständiger HTML-Dateipfad als Ausgabekonvertierungsergebnis. |

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formular‑Skelett‑HTML‑Quell‑URL
      var sourceUrl = new Url(Path.Combine(InputFolder, "source.html"));

      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertTemplate(sourceUrl, templateData, options, resultPath);





*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

```

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(Url, Configuration, TemplateData, TemplateLoadOptions, String) {#converttemplate_8}

Fügen Sie die durch [`URL`](../../../com.aspose.html/url/) bereitgestellte HTML‑Vorlagenquelle mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist eine HTML‑Datei, die über den Ausgabepfad erstellt wird.

```java
public static void ConvertTemplate(Url url, Configuration configuration, TemplateData data, 
    TemplateLoadOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| url | Url | Zusammenführen des HTML‑Quell‑Skeletts, das durch [`URL`](../../../com.aspose.html/url/) bereitgestellt wird. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |
| outputPath | Zeichenkette | Vollständiger HTML-Dateipfad als Ausgabekonvertierungsergebnis. |

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formular‑Skelett‑HTML‑Quell‑URL
      var sourceUrl = new Url(Path.Combine(InputFolder, "source.html"));

      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertTemplate(sourceUrl, new Configuration(), templateData, options, resultPath);
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Siehe auch

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, TemplateData, TemplateLoadOptions, String) {#converttemplate_11}

Füge die HTML-Vorlagenquelle, die über einen vollständigen Dateipfad bereitgestellt wird, mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist eine HTML-Datei, die über den Ausgabepfad erstellt wird.

```java
public static void ConvertTemplate(String sourcePath, TemplateData data, 
    TemplateLoadOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Zusammenführen des HTML‑Quell‑Skeletts, das über den vollständigen Dateipfad bereitgestellt wird. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |
| outputPath | Zeichenkette | Vollständiger HTML-Dateipfad als Ausgabekonvertierungsergebnis. |

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formular‑Skelett‑HTML‑Quelldateipfad
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();

      // Konvertierungsprozess initiieren
      Converter.ConvertTemplate(sourcePath, templateData, options, resultPath);
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Siehe auch

* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, Configuration, TemplateData, TemplateLoadOptions, String) {#converttemplate_10}

Füge die HTML-Vorlagenquelle, die über einen vollständigen Dateipfad bereitgestellt wird, mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist eine HTML-Datei, die über den Ausgabepfad erstellt wird.

```java
public static void ConvertTemplate(String sourcePath, Configuration configuration, 
    TemplateData data, TemplateLoadOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Zusammenführen des HTML‑Quell‑Skeletts, das über den vollständigen Dateipfad bereitgestellt wird. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |
| outputPath | Zeichenkette | Vollständiger HTML-Dateipfad als Ausgabekonvertierungsergebnis. |

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formular‑Skelett‑HTML‑Quelldateipfad
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      Converter.ConvertTemplate(sourcePath, new Configuration(), templateData, options, resultPath);
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, String, TemplateData, TemplateLoadOptions, String) {#converttemplate_13}

Füge die HTML-Vorlagenquelle, die durch Inline-Inhalt bereitgestellt wird, mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist eine HTML-Datei, die über den Ausgabepfad erstellt wird.

```java
public static void ConvertTemplate(String content, String baseUrl, TemplateData data, 
    TemplateLoadOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Inhalt | Zeichenkette | Zusammenführen des HTML‑Quell‑Skeletts, das durch Inline‑String‑Inhalt bereitgestellt wird. |
| baseUrl | Zeichenkette | Basis‑URI der HTML‑Vorlage. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |
| outputPath | Zeichenkette | Vollständiger HTML-Dateipfad als Ausgabekonvertierungsergebnis. |

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
	  // Formular‑Inline‑Quellinhalt als Vorlage
      String templateContent =
        "<html>" + 
        "<body>" +
        "<div data_merge=\"{{#foreach Person}}\">" +
        "<p>{{Title}}</p>" +
        "<p>Name: {{Name}} Surname: {{Surname}}</p>" +
        "<p>Address:</p>" +
        "<p>{{Address.Number}}, {{Address.Street}} {{Address.City}}</p>" +
        "</div>" +
        "</body></html>";
       
      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formularausgabe als Zusammenführungsergebnis
      var resultFilePath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();
	  
      // Konvertierungsprozess initiieren
      Converter.ConvertTemplate(templateContent, String.Empty, templateData, options, resultFilePath);

*TemplateFolder - user template data folder.
*OutputFolder - user output file path.

Below is sample data file to merge with source

<?xml version="1.0" encoding="utf-8" ?>
<Data>
	<Person>
	<Title>Title 1</Title>
	<Name>John</Name>
	<Surname>Smith</Surname>
	<Address>
		<Number>200</Number>
		<Street>Austin rd.</Street>
		<City>Dallas</City>
	</Address>
	</Person>
	<Person>
	<Title>Title 2</Title>
	<Name>Mike</Name>
	<Surname>Milbert</Surname>
	<Address>
		<Number>126</Number>
		<Street>First Avenue</Street>
		<City>Chicago</City>
	</Address>
	</Person>
</Data>
```

### Siehe auch

* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, String, Configuration, TemplateData, TemplateLoadOptions, String) {#converttemplate_12}

Füge die HTML-Vorlagenquelle, die durch Inline-Inhalt bereitgestellt wird, mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist eine HTML-Datei, die über den Ausgabepfad erstellt wird.

```java
public static void ConvertTemplate(String content, String baseUrl, Configuration configuration, 
    TemplateData data, TemplateLoadOptions options, String outputPath)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Inhalt | Zeichenkette | Zusammenführen des HTML‑Quell‑Skeletts, das durch Inline‑String‑Inhalt bereitgestellt wird. |
| baseUrl | Zeichenkette | Basis‑URI der HTML‑Vorlage. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |
| outputPath | Zeichenkette | Vollständiger HTML-Dateipfad als Ausgabekonvertierungsergebnis. |

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
   // Formular‑Inline‑Quellinhalt als Vorlage
   String templateContent =
    "<html>" + 
    "<body>" +
    "<div data_merge=\"{{#foreach Person}}\">" +
    "<p>{{Title}}</p>" +
    "<p>Name: {{Name}} Surname: {{Surname}}</p>" +
    "<p>Address:</p>" +
    "<p>{{Address.Number}}, {{Address.Street}} {{Address.City}}</p>" +
    "</div>" +
    "</body></html>";
    
   // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
   var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

   // Definieren Sie die Objektinstanz von TemplateData
   var templateData = new TemplateData(templateDataPath);

   // Formularausgabe als Zusammenführungsergebnis
   var resultFilePath = Path.Combine(OutputFolder, "result.html");

   // Definieren Sie die Objektinstanz von configuration
   var configuration = new Configuration();

   // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
   var options = new TemplateLoadOptions();

   // Konvertierungsprozess mit Standard‑Konfiguration initiieren
   Converter.ConvertTemplate(templateContent, String.Empty,
        configuration, templateData, options, resultFilePath);
```

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

Unten ist die Datendatei, die mit der Quelle als Vorlage zusammengeführt werden soll.

```java
<?xml version="1.0" encoding="utf-8" ?>
<Data>
	<Person>
	<Title>Title 1</Title>
	<Name>John</Name>
	<Surname>Smith</Surname>
	<Address>
		<Number>200</Number>
		<Street>Austin rd.</Street>
		<City>Dallas</City>
	</Address>
	</Person>
	<Person>
	<Title>Title 2</Title>
	<Name>Mike</Name>
	<Surname>Milbert</Surname>
	<Address>
		<Number>126</Number>
		<Street>First Avenue</Street>
		<City>Chicago</City>
	</Address>
	</Person>
</Data>
```

### Siehe auch

* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(HTMLDocument, TemplateData, TemplateLoadOptions) {#converttemplate}

Fügen Sie die durch [`HTMLDocument`](../../../com.aspose.html/htmldocument/) bereitgestellte Vorlagenquelle mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist ein neu erstelltes HTMLDocument, das als Datei gespeichert werden kann.

```java
public static HTMLDocument ConvertTemplate(HTMLDocument template, TemplateData data, 
    TemplateLoadOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| template | HTMLDocument | Zusammenführen des Quellgerüsts, das durch [`HTMLDocument`](../../../com.aspose.html/htmldocument/) bereitgestellt wird. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |

### Rückgabewert

Neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als Konvertierungsergebnis, das über den Ausgabedateipfad gespeichert werden kann.

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formular‑Skelett‑HTML‑Quelldateipfad
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();
      
      // Formular‑HTML‑Dokument als Konvertierungsquelle
      using (var template = new HTMLDocument(sourcePath, new Configuration()))
      {
        // Konvertierungsprozess initiieren
        var document = Converter.ConvertTemplate(template, templateData, options);
         
        // Ergebnis mit verknüpften Ressourcen speichern
        document.Save(new Url(resultPath));
      }





*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

```

*OutputFolder - user output file path.

### Siehe auch

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(Url, TemplateData, TemplateLoadOptions) {#converttemplate_2}

Fügen Sie die durch [`URL`](../../../com.aspose.html/url/) bereitgestellte HTML‑Vorlagenquelle mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist ein neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) , das als Datei gespeichert werden kann.

```java
public static HTMLDocument ConvertTemplate(Url url, TemplateData data, TemplateLoadOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| url | Url | Zusammenführen des HTML‑Quell‑Skeletts, das durch [`URL`](../../../com.aspose.html/url/) bereitgestellt wird. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |

### Rückgabewert

Neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als Konvertierungsergebnis, das über den Ausgabedateipfad gespeichert werden kann.

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formular‑URL zur Skelett‑HTML‑Quell‑Datei
      var sourceUrl = new Url(Path.Combine(InputFolder, "source.html"));

      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();

      // Konvertierungsprozess initiieren
      using (var document = Converter.ConvertTemplate(sourceUrl, templateData, options))
      {
        // Ergebnis mit verknüpften Ressourcen speichern
        document.Save(new Url(resultPath));
      }
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Siehe auch

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Url](../../../com.aspose.html/url/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(Url, Configuration, TemplateData, TemplateLoadOptions) {#converttemplate_1}

Fügen Sie die durch [`URL`](../../../com.aspose.html/url/) bereitgestellte HTML‑Vorlagenquelle mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist ein neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) , das als Datei gespeichert werden kann.

```java
public static HTMLDocument ConvertTemplate(Url url, Configuration configuration, TemplateData data, 
    TemplateLoadOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| url | Url | Zusammenführen des HTML‑Quell‑Skeletts, das durch [`URL`](../../../com.aspose.html/url/) bereitgestellt wird. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |

### Rückgabewert

Neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als Konvertierungsergebnis, das über den Ausgabedateipfad gespeichert werden kann.

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formular‑URL zur Skelett‑HTML‑Quell‑Datei
      var sourceUrl = new Url(Path.Combine(InputFolder, "source.html"));

      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      using (var document = Converter.ConvertTemplate(sourceUrl, new Configuration(), templateData, options))
      {
        // Ergebnis mit verknüpften Ressourcen speichern
        document.Save(new Url(resultPath));
      }
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Siehe auch

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, TemplateData, TemplateLoadOptions) {#converttemplate_4}

Fügen Sie die durch den vollständigen Dateipfad bereitgestellte HTML‑Vorlagenquelle mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist ein neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) , das als Datei gespeichert werden kann.

```java
public static HTMLDocument ConvertTemplate(String sourcePath, TemplateData data, 
    TemplateLoadOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Zusammenführen des HTML‑Quell‑Skeletts, das über den vollständigen Dateipfad bereitgestellt wird. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |

### Rückgabewert

Neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als Konvertierungsergebnis, das über den Ausgabedateipfad gespeichert werden kann.

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formular‑Skelett‑HTML‑Quelldateipfad
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();

      // Konvertierungsprozess initiieren
      using (var document = Converter.ConvertTemplate(sourcePath, templateData, options))
      {
        // Ergebnis mit verknüpften Ressourcen speichern
        document.Save(new Url(resultPath));
      }
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Siehe auch

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, Configuration, TemplateData, TemplateLoadOptions) {#converttemplate_3}

Fügen Sie die durch den vollständigen Dateipfad bereitgestellte HTML‑Vorlagenquelle mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist ein neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) , das als Datei gespeichert werden kann.

```java
public static HTMLDocument ConvertTemplate(String sourcePath, Configuration configuration, 
    TemplateData data, TemplateLoadOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourcePath | Zeichenkette | Zusammenführen des HTML‑Quell‑Skeletts, das über den vollständigen Dateipfad bereitgestellt wird. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |

### Rückgabewert

Neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als Konvertierungsergebnis, das über den Ausgabedateipfad gespeichert werden kann.

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formular‑Skelett‑HTML‑Quelldateipfad
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formular‑Ergebnisdateipfad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();

      // Konvertierungsprozess mit Standard‑Konfiguration initiieren
      using (var document = Converter.ConvertTemplate(sourcePath, new Configuration(), templateData, options))
      {
        // Ergebnis mit verknüpften Ressourcen speichern
        document.Save(new Url(resultPath));
      }
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Siehe auch

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, String, TemplateData, TemplateLoadOptions) {#converttemplate_6}

Fügen Sie die durch Inline‑Inhalt bereitgestellte HTML‑Vorlagenquelle mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist ein neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) , das als Datei gespeichert werden kann.

```java
public static HTMLDocument ConvertTemplate(String content, String baseUrl, TemplateData data, 
    TemplateLoadOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Inhalt | Zeichenkette | Zusammenführen des HTML‑Quell‑Skeletts, das durch Inline‑String‑Inhalt bereitgestellt wird. |
| baseUrl | Zeichenkette | Basis‑URI der HTML‑Vorlage. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |

### Rückgabewert

Neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als Konvertierungsergebnis, das über den Ausgabedateipfad gespeichert werden kann.

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formular‑Inline‑Quellinhalt als Vorlage
      String templateContent =
        "<html>" +
        "<body>" +
        "<div data_merge=\"{{#foreach Person}}\">" +
        "<p>{{Title}}</p>" +
        "<p>Name: {{Name}} Surname: {{Surname}}</p>" +
        "<p>Address:</p>" +
        "<p>{{Address.Number}}, {{Address.Street}} {{Address.City}}</p>" +
        "</div>" +
        "</body></html>";

      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formularausgabe als Zusammenführungsergebnis
      var resultFilePath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();

      // Konvertierungsprozess starten und Ergebnis speichern
      using (var document = Converter.ConvertTemplate(
        templateContent, String.Empty,
        templateData,
        options))
      {
        document.Save(new Url(resultFilePath));
      }
```

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Siehe auch

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, String, Configuration, TemplateData, TemplateLoadOptions) {#converttemplate_5}

Fügen Sie die durch Inline‑Inhalt bereitgestellte HTML‑Vorlagenquelle mit den Vorlagendaten (XML, JSON) zusammen. Das Ergebnis ist ein neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) , das als Datei gespeichert werden kann.

```java
public static HTMLDocument ConvertTemplate(String content, String baseUrl, 
    Configuration configuration, TemplateData data, TemplateLoadOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Inhalt | Zeichenkette | Zusammenführen des HTML‑Quell‑Skeletts, das durch Inline‑String‑Inhalt bereitgestellt wird. |
| baseUrl | Zeichenkette | Basis‑URI der HTML‑Vorlage. Er wird mit dem Pfad des aktuellen Verzeichnisses kombiniert, um eine absolute URL zu bilden. |
| configuration | Configuration | Die Umgebungs‑Konfiguration. Stellt das [`configuration`](../../../com.aspose.html/configuration/) Kontextobjekt dar, das verwendet wird, um die Umgebungseinstellungen für die Anwendung einzurichten. |
| Daten | TemplateData | Vorlagendaten zum Zusammenführen – Substitution (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) Objektinstanz. Sie wird verwendet, um zu bestimmen, ob die Vorlagen- und Datenelementnamen übereinstimmen, unabhängig von Groß-/Kleinschreibung (Optionen). |

### Rückgabewert

Neu erstelltes [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als Konvertierungsergebnis, das über den Ausgabedateipfad gespeichert werden kann.

## Hinweise

Vorlagenzusammenführung

Die Idee des Vorlagenzusammenführens besteht darin, ein HTML-Dokument basierend auf einer HTML-Vorlage zu erstellen und es aus einer Datenquelle zu füllen. Aspose.HTML bietet die Syntax für Inline-Ausdrücke, um mit Vorlagen und verschiedenen Datenquellentypen wie XML und JSON zu arbeiten. Siehe [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), wo Sie weitere Informationen zum Vorlagenzusammenführen und zur Verwendung der Methode ConvertTemplate() finden.

Konvertierungs‑ (Zusammenführungs‑) Schritte

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Vorlagenquelle. Definieren Sie die HTML‑Vorlagenquelle per Datei, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) Objektinstanz oder sogar per Inline‑Inhalt. Konvertergebnis. Sie können das resultierende HTMLDocument direkt erhalten oder den Ausgabepfad der Ergebnisdatei abhängig von der Methodensignatur festlegen. Instanz von [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) erstellen. Verwenden Sie die Methode ConvertTemplate() der Klasse Converter, um die Vorlage mit Daten zu verbinden. Sie können auch [`configuration`](../../../com.aspose.html/configuration/) als Optionsparameter hinzufügen. Quellcode

Sie können die vollständigen Beispiele und Datendateien von [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net) herunterladen.

## Beispiele

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formular‑Inline‑Quellinhalt als Vorlage
      String templateContent =
        "<html>" + 
        "<body>" +
        "<div data_merge=\"{{#foreach Person}}\">" +
        "<p>{{Title}}</p>" +
        "<p>Name: {{Name}} Surname: {{Surname}}</p>" +
        "<p>Address:</p>" +
        "<p>{{Address.Number}}, {{Address.Street}} {{Address.City}}</p>" +
        "</div>" +
        "</body></html>";
       
      // Formular‑XML‑(JSON)‑Vorlagendaten‑Dateipfad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieren Sie die Objektinstanz von TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Formularausgabe als Zusammenführungsergebnis
      var resultFilePath = Path.Combine(OutputFolder, "result.html");

      // Definieren Sie die Objektinstanz von configuration
      var configuration = new Configuration();

      // Definieren Sie das Standard‑Objekt von TemplateLoadOptions
      var options = new TemplateLoadOptions();

      // Konvertierungsprozess starten und Ergebnis speichern
      using (var document = Converter.ConvertTemplate(
        templateContent, String.Empty,
        configuration,
        templateData,
        options))
      {
        document.Save(new Url(resultFilePath));
      }
```

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Siehe auch

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)
