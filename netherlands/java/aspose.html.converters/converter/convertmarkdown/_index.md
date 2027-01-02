---
title: "Converter.ConvertMarkdown"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "Converter-methode. Converteer MD-markdownbron die wordt gepresenteerd via een inputstream naar HTML. Het resultaat is een HTMLDocument dat kan worden opgeslagen via het uitvoerbestandspad."
type: docs

url: /nl/java/com.aspose.html.converters/converter/convertmarkdown/
---
## ConvertMarkdown(Stream, String) {#convertmarkdown}

Converteer MD (markdown)-bron die wordt gepresenteerd via een inputstream naar HTML. Het resultaat is [`HTMLDocument`](../../../com.aspose.html/htmldocument/) dat kan worden opgeslagen via het uitvoerbestandspad.

```java
public static HTMLDocument ConvertMarkdown(Stream stream, String baseUri)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | Stream | MD (Markdown)-conversie-invoergegevensstroom. |
| baseUri | String | De basis-URI van het document. Deze wordt gecombineerd met het huidige mappad om een absolute URL te vormen. |

### Retourwaarde

Nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als conversieresultaat dat kan worden opgeslagen via het uitvoerbestandspad.

## Opmerkingen

Markdown-converter

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

Conversiestappen

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

Conversiebron. Detecteer een bestaand lokaal MD‑bestand of maak een invoergegevensstroom als conversiebron. Conversieresultaat. U kunt direct [`HTMLDocument`](../../../com.aspose.html/htmldocument/) verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Gebruik de ConvertMarkdown()‑methode van de Converter‑klasse om MD op te slaan als een HTML‑resultaat. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Online MD‑converter

U bent misschien ook geïnteresseerd in een gratis online [MD naar HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) die MD naar HTML converteert met hoge kwaliteit, eenvoudig en snel. Upload gewoon, converteer uw bestanden en krijg resultaten binnen enkele seconden! U kunt ook andere online MD-converters bekijken: [MD naar PDF](https://products.aspose.app/html/en/conversion/md-to-pdf), [MD naar DOCX](https://products.aspose.app/html/en/conversion/md-to-docx), [MD naar XPS](https://products.aspose.app/html/en/conversion/md-to-xps) en geschikte [MD naar afbeelding converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");
       
      // Open bronbestand als stream
      using (var sourceStream = File.OpenRead(sourcePath))
      {
        // Start conversieproces
        var document = Converter.ConvertMarkdown(sourceStream, String.Empty);
         
        // Sla conversieresultaat op
        document.Save(resultPath);
      }





*InputFolder - user source folder path.



```

*OutputFolder - user output file path.

### Zie ook

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(Stream, String, Configuration) {#convertmarkdown_1}

Converteer MD (markdown)-bron die wordt gepresenteerd via een inputstream naar HTML. Het resultaat is [`HTMLDocument`](../../../com.aspose.html/htmldocument/) dat kan worden opgeslagen via het uitvoerbestandspad.

```java
public static HTMLDocument ConvertMarkdown(Stream stream, String baseUri, 
    Configuration configuration)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | Stream | MD (Markdown)-conversie-invoergegevensstroom. |
| baseUri | String | De basis-URI van het document. Deze wordt gecombineerd met het huidige mappad om een absolute URL te vormen. |
| configuration | Configuration | De configuratie van de omgeving. Vertegenwoordigt het [`configuration`](../../../com.aspose.html/configuration/) contextobject dat wordt gebruikt om de omgevingsinstellingen voor de applicatie in te stellen. |

### Retourwaarde

Nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als conversieresultaat dat kan worden opgeslagen via het uitvoerbestandspad.

## Opmerkingen

Markdown-converter

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

Conversiestappen

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

Conversiebron. Detecteer een bestaand lokaal MD‑bestand of maak een invoergegevensstroom als conversiebron. Conversieresultaat. U kunt direct [`HTMLDocument`](../../../com.aspose.html/htmldocument/) verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Gebruik de ConvertMarkdown()‑methode van de Converter‑klasse om MD op te slaan als een HTML‑resultaat. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Online MD‑converter

U bent misschien ook geïnteresseerd in een gratis online [MD naar HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) die MD naar HTML converteert met hoge kwaliteit, eenvoudig en snel. Upload gewoon, converteer uw bestanden en krijg resultaten binnen enkele seconden! U kunt ook andere online MD-converters bekijken: [MD naar PDF](https://products.aspose.app/html/en/conversion/md-to-pdf), [MD naar DOCX](https://products.aspose.app/html/en/conversion/md-to-docx), [MD naar XPS](https://products.aspose.app/html/en/conversion/md-to-xps) en geschikte [MD naar afbeelding converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Open bronbestand als stream
      using (var sourceStream = File.OpenRead(sourcePath))
      {
        // Start conversieproces met standaardconfiguratie
        var document = Converter.ConvertMarkdown(sourceStream, String.Empty, new Configuration());

        // Sla conversieresultaat op
        document.Save(resultPath);
      }





*InputFolder - user source folder path.

```

*OutputFolder - user output file path.

### Zie ook

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(Stream, String, String) {#convertmarkdown_5}

Converteer MD (markdown) bron gepresenteerd via invoerstroom naar html. Resultaat is html‑bestand gevormd door uitvoer‑bestandspad.

```java
public static void ConvertMarkdown(Stream stream, String baseUri, String outputPath)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | Stream | MD (Markdown)-conversie-invoergegevensstroom. |
| baseUri | String | De basis-URI van het document. Deze wordt gecombineerd met het huidige mappad om een absolute URL te vormen. |
| outputPath | String | Volledig html‑bestandspad als uitvoer van het conversieresultaat. |

## Opmerkingen

Markdown-converter

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

Conversiestappen

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

Conversiebron. Detecteer een bestaand lokaal MD‑bestand of maak een invoergegevensstroom als conversiebron. Conversieresultaat. U kunt direct [`HTMLDocument`](../../../com.aspose.html/htmldocument/) verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Gebruik de ConvertMarkdown()‑methode van de Converter‑klasse om MD op te slaan als een HTML‑resultaat. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Online MD‑converter

U bent misschien ook geïnteresseerd in een gratis online [MD naar HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) die MD naar HTML converteert met hoge kwaliteit, eenvoudig en snel. Upload gewoon, converteer uw bestanden en krijg resultaten binnen enkele seconden! U kunt ook andere online MD-converters bekijken: [MD naar PDF](https://products.aspose.app/html/en/conversion/md-to-pdf), [MD naar DOCX](https://products.aspose.app/html/en/conversion/md-to-docx), [MD naar XPS](https://products.aspose.app/html/en/conversion/md-to-xps) en geschikte [MD naar afbeelding converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Open bronbestand als stream
      using (var sourceStream = File.OpenRead(sourcePath))
      {
        // Start conversieproces
        Converter.ConvertMarkdown(sourceStream, String.Empty, resultPath);
      }





*InputFolder - user source folder path.

```

*OutputFolder - user output file path.

### Zie ook

* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(Stream, String, Configuration, String) {#convertmarkdown_4}

Converteer MD (markdown) bron gepresenteerd via invoerstroom naar html. Resultaat is html‑bestand gevormd door uitvoer‑bestandspad.

```java
public static void ConvertMarkdown(Stream stream, String baseUri, Configuration configuration, 
    String outputPath)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| stream | Stream | MD (Markdown)-conversie-invoergegevensstroom. |
| baseUri | String | De basis-URI van het document. Deze wordt gecombineerd met het huidige mappad om een absolute URL te vormen. |
| configuration | Configuration | De configuratie van de omgeving. Vertegenwoordigt het [`configuration`](../../../com.aspose.html/configuration/) contextobject dat wordt gebruikt om de omgevingsinstellingen voor de applicatie in te stellen. |
| outputPath | String | Volledig html‑bestandspad als uitvoer van het conversieresultaat. |

## Opmerkingen

Markdown-converter

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

Conversiestappen

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

Conversiebron. Detecteer een bestaand lokaal MD‑bestand of maak een invoergegevensstroom als conversiebron. Conversieresultaat. U kunt direct [`HTMLDocument`](../../../com.aspose.html/htmldocument/) verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Gebruik de ConvertMarkdown()‑methode van de Converter‑klasse om MD op te slaan als een HTML‑resultaat. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Online MD‑converter

U bent misschien ook geïnteresseerd in een gratis online [MD naar HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) die MD naar HTML converteert met hoge kwaliteit, eenvoudig en snel. Upload gewoon, converteer uw bestanden en krijg resultaten binnen enkele seconden! U kunt ook andere online MD-converters bekijken: [MD naar PDF](https://products.aspose.app/html/en/conversion/md-to-pdf), [MD naar DOCX](https://products.aspose.app/html/en/conversion/md-to-docx), [MD naar XPS](https://products.aspose.app/html/en/conversion/md-to-xps) en geschikte [MD naar afbeelding converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Open bronbestand als stream
      using (var sourceStream = File.OpenRead(sourcePath))
      {
        // Start conversieproces met standaardconfiguratie
        Converter.ConvertMarkdown(sourceStream, String.Empty, new Configuration(), resultPath);
      }
```

*InputFolder - user source folder path.

*OutputFolder - user output file path.

### Zie ook

* class [Configuration](../../../com.aspose.html/configuration/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(String) {#convertmarkdown_2}

Converteer MD (markdown) bron, opgegeven via volledig bestandspad, naar html. Resultaat is [`HTMLDocument`](../../../com.aspose.html/htmldocument/), dat kan worden opgeslagen via het uitvoerbestandspad.

```java
public static HTMLDocument ConvertMarkdown(String sourcePath)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourcePath | String | MD (Markdown) bron volledig bestandspad. |

### Retourwaarde

Nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als conversieresultaat dat kan worden opgeslagen via het uitvoerbestandspad.

## Opmerkingen

Markdown-converter

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

Conversiestappen

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

Conversiebron. Detecteer een bestaand lokaal MD‑bestand of maak een invoergegevensstroom als conversiebron. Conversieresultaat. U kunt direct [`HTMLDocument`](../../../com.aspose.html/htmldocument/) verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Gebruik de ConvertMarkdown()‑methode van de Converter‑klasse om MD op te slaan als een HTML‑resultaat. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Online MD‑converter

U bent misschien ook geïnteresseerd in een gratis online [MD naar HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) die MD naar HTML converteert met hoge kwaliteit, eenvoudig en snel. Upload gewoon, converteer uw bestanden en krijg resultaten binnen enkele seconden! U kunt ook andere online MD-converters bekijken: [MD naar PDF](https://products.aspose.app/html/en/conversion/md-to-pdf), [MD naar DOCX](https://products.aspose.app/html/en/conversion/md-to-docx), [MD naar XPS](https://products.aspose.app/html/en/conversion/md-to-xps) en geschikte [MD naar afbeelding converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Start conversieproces
      using (HTMLDocument document = Converter.ConvertMarkdown(sourcePath))
      {
        // Sla conversieresultaat op als lokaal bestand
        document.Save(resultPath);
      }
```

*InputFolder - user source template folder.

*OutputFolder - user output file path.

### Zie ook

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(String, Configuration) {#convertmarkdown_3}

Converteer MD (markdown) bron, opgegeven via volledig bestandspad, naar html. Resultaat is [`HTMLDocument`](../../../com.aspose.html/htmldocument/), dat kan worden opgeslagen via het uitvoerbestandspad.

```java
public static HTMLDocument ConvertMarkdown(String sourcePath, Configuration configuration)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourcePath | String | MD (Markdown) bron volledig bestandspad. |
| configuration | Configuration | De configuratie van de omgeving. Vertegenwoordigt het [`configuration`](../../../com.aspose.html/configuration/) contextobject dat wordt gebruikt om de omgevingsinstellingen voor de applicatie in te stellen. |

### Retourwaarde

Nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als conversieresultaat dat kan worden opgeslagen via het uitvoerbestandspad.

## Opmerkingen

Markdown-converter

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

Conversiestappen

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

Conversiebron. Detecteer een bestaand lokaal MD‑bestand of maak een invoergegevensstroom als conversiebron. Conversieresultaat. U kunt direct [`HTMLDocument`](../../../com.aspose.html/htmldocument/) verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Gebruik de ConvertMarkdown()‑methode van de Converter‑klasse om MD op te slaan als een HTML‑resultaat. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Online MD‑converter

U bent misschien ook geïnteresseerd in een gratis online [MD naar HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) die MD naar HTML converteert met hoge kwaliteit, eenvoudig en snel. Upload gewoon, converteer uw bestanden en krijg resultaten binnen enkele seconden! U kunt ook andere online MD-converters bekijken: [MD naar PDF](https://products.aspose.app/html/en/conversion/md-to-pdf), [MD naar DOCX](https://products.aspose.app/html/en/conversion/md-to-docx), [MD naar XPS](https://products.aspose.app/html/en/conversion/md-to-xps) en geschikte [MD naar afbeelding converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Start conversieproces met standaardconfiguratie
      using (HTMLDocument document = Converter.ConvertMarkdown(sourcePath, new Configuration()))
      {
        // Sla conversieresultaat op als lokaal bestand
        document.Save(resultPath);
      }
```

*InputFolder - user source template folder.

*OutputFolder - user output file path.

### Zie ook

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(String, String) {#convertmarkdown_7}

Converteer MD (markdown) bron gepresenteerd via volledig bestandspad naar html. Resultaat is html‑bestand gevormd door uitvoer‑bestandspad.

```java
public static void ConvertMarkdown(String sourcePath, String outputPath)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourcePath | String | Pad naar bron‑Markdown‑bestand. Het wordt gecombineerd met het huidige mappad om een absolute URL te vormen. |
| outputPath | String | Volledig html‑bestandspad als uitvoer van het conversieresultaat. |

## Opmerkingen

Markdown-converter

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

Conversiestappen

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

Conversiebron. Detecteer een bestaand lokaal MD‑bestand of maak een invoergegevensstroom als conversiebron. Conversieresultaat. U kunt direct [`HTMLDocument`](../../../com.aspose.html/htmldocument/) verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Gebruik de ConvertMarkdown()‑methode van de Converter‑klasse om MD op te slaan als een HTML‑resultaat. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Online MD‑converter

U bent misschien ook geïnteresseerd in een gratis online [MD naar HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) die MD naar HTML converteert met hoge kwaliteit, eenvoudig en snel. Upload gewoon, converteer uw bestanden en krijg resultaten binnen enkele seconden! U kunt ook andere online MD-converters bekijken: [MD naar PDF](https://products.aspose.app/html/en/conversion/md-to-pdf), [MD naar DOCX](https://products.aspose.app/html/en/conversion/md-to-docx), [MD naar XPS](https://products.aspose.app/html/en/conversion/md-to-xps) en geschikte [MD naar afbeelding converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Start conversieproces
      Converter.ConvertMarkdown(sourcePath, resultPath);
```

*InputFolder - user source template folder.

*OutputFolder - user output file path.

### Zie ook

* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertMarkdown(String, Configuration, String) {#convertmarkdown_6}

Converteer MD (markdown) bron gepresenteerd via volledig bestandspad naar html. Resultaat is html‑bestand gevormd door uitvoer‑bestandspad.

```java
public static void ConvertMarkdown(String sourcePath, Configuration configuration, 
    String outputPath)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourcePath | String | Pad naar bron‑Markdown‑bestand. Het wordt gecombineerd met het huidige mappad om een absolute URL te vormen. |
| configuration | Configuration | De configuratie van de omgeving. Vertegenwoordigt het [`configuration`](../../../com.aspose.html/configuration/) contextobject dat wordt gebruikt om de omgevingsinstellingen voor de applicatie in te stellen. |
| outputPath | String | Volledig html‑bestandspad als uitvoer van het conversieresultaat. |

## Opmerkingen

Markdown-converter

[MD](https://docs.fileformat.com/word-processing/md/) (Markdown) is a markup language with a plain-text-formatting syntax. Markdown is often used as a format for documentation and readme files since it allows writing in an easy-to-read and easy-to-write style. Its design allows it to be easily converted to many output formats, but initially it was created to convert only to HTML. Using the Aspose.HTML class library in your C# application, you can easily convert Markdown into an HTML file with just a few lines of code! Refer to [article](https://docs.aspose.com/html/net/converting-between-formats/markdown-converter/), where you find more information.

Conversiestappen

[`Converter`](../) class offers few ways to convert MD to html wherein you should follow one of simple scenarios consists of few steps:

Conversiebron. Detecteer een bestaand lokaal MD‑bestand of maak een invoergegevensstroom als conversiebron. Conversieresultaat. U kunt direct [`HTMLDocument`](../../../com.aspose.html/htmldocument/) verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Gebruik de ConvertMarkdown()‑methode van de Converter‑klasse om MD op te slaan als een HTML‑resultaat. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Online MD‑converter

U bent misschien ook geïnteresseerd in een gratis online [MD naar HTML Converter](https://products.aspose.app/html/en/conversion/md-to-html) die MD naar HTML converteert met hoge kwaliteit, eenvoudig en snel. Upload gewoon, converteer uw bestanden en krijg resultaten binnen enkele seconden! U kunt ook andere online MD-converters bekijken: [MD naar PDF](https://products.aspose.app/html/en/conversion/md-to-pdf), [MD naar DOCX](https://products.aspose.app/html/en/conversion/md-to-docx), [MD naar XPS](https://products.aspose.app/html/en/conversion/md-to-xps) en geschikte [MD naar afbeelding converters](https://docs.aspose.com/html/net/converting-between-formats/markdown-to-image/).

Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "simple.md");

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Start conversieproces met standaardconfiguratie
      Converter.ConvertMarkdown(sourcePath, new Configuration(), resultPath);
```

*InputFolder - user source template folder.

*OutputFolder - user output file path.

### Zie ook

* class [Configuration](../../../com.aspose.html/configuration/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)
