---
title: "Converter.ConvertTemplate"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "Converter‑methode. Voeg sjabloonbron, gepresenteerd door HTMLDocument, samen met sjabloongegevens XML JSON. Resultaat is een html‑bestand gevormd door het uitvoerpad"
type: docs

url: /nl/java/com.aspose.html.converters/converter/converttemplate/
---
## ConvertTemplate(HTMLDocument, TemplateData, TemplateLoadOptions, String) {#converttemplate_7}

Voeg sjabloonbron, gepresenteerd door [`HTMLDocument`](../../../com.aspose.html/htmldocument/), samen met sjabloongegevens (XML, JSON). Resultaat is een html‑bestand gevormd door het uitvoerpad.

```java
public static void ConvertTemplate(HTMLDocument template, TemplateData data, 
    TemplateLoadOptions options, String outputPath)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| template | HTMLDocument | Samenvoegen van bron‑skelet gepresenteerd door [`HTMLDocument`](../../../com.aspose.html/htmldocument/). |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |
| outputPath | String | Volledig html‑bestandspad als uitvoer van het conversieresultaat. |

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier‑skelet html‑bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");
      
      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();

      // Stel HTML-document in als conversiebron
      var document = new HTMLDocument(sourcePath, new Configuration());

      // Start conversieproces
      Converter.ConvertTemplate(document, templateData, options, resultPath);

      // Wis bronnen
      document.Dispose();





*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

```

*OutputFolder - user output file path.

### Zie ook

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(Url, TemplateData, TemplateLoadOptions, String) {#converttemplate_9}

Voeg de sjabloon-HTML-bron gepresenteerd door [`URL`](../../../com.aspose.html/url/) samen met sjabloongegevens (XML, JSON). Het resultaat is een html-bestand gevormd door het uitvoerbestandspad.

```java
public static void ConvertTemplate(Url url, TemplateData data, TemplateLoadOptions options, 
    String outputPath)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| url | Url | Samenvoegen van HTML-bronskelet gepresenteerd door [`URL`](../../../com.aspose.html/url/). |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |
| outputPath | String | Volledig html‑bestandspad als uitvoer van het conversieresultaat. |

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Stel skelet-HTML-bron-URL in
      var sourceUrl = new Url(Path.Combine(InputFolder, "source.html"));

      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();

      // Start conversieproces
      Converter.ConvertTemplate(sourceUrl, templateData, options, resultPath);





*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

```

*OutputFolder - user output file path.

### Zie ook

* class [Url](../../../com.aspose.html/url/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(Url, Configuration, TemplateData, TemplateLoadOptions, String) {#converttemplate_8}

Voeg de sjabloon-HTML-bron gepresenteerd door [`URL`](../../../com.aspose.html/url/) samen met sjabloongegevens (XML, JSON). Het resultaat is een html-bestand gevormd door het uitvoerbestandspad.

```java
public static void ConvertTemplate(Url url, Configuration configuration, TemplateData data, 
    TemplateLoadOptions options, String outputPath)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| url | Url | Samenvoegen van HTML-bronskelet gepresenteerd door [`URL`](../../../com.aspose.html/url/). |
| configuration | Configuration | De configuratie van de omgeving. Vertegenwoordigt het [`configuration`](../../../com.aspose.html/configuration/) contextobject dat wordt gebruikt om de omgevingsinstellingen voor de applicatie in te stellen. |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |
| outputPath | String | Volledig html‑bestandspad als uitvoer van het conversieresultaat. |

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Stel skelet-HTML-bron-URL in
      var sourceUrl = new Url(Path.Combine(InputFolder, "source.html"));

      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();

      // Start conversieproces met standaardconfiguratie
      Converter.ConvertTemplate(sourceUrl, new Configuration(), templateData, options, resultPath);
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Zie ook

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, TemplateData, TemplateLoadOptions, String) {#converttemplate_11}

Voeg de sjabloon‑HTML‑bron samen die wordt gepresenteerd via een volledig bestandspad met sjabloongegevens (XML, JSON). Het resultaat is een html‑bestand dat wordt aangemaakt via het uitvoer‑bestandspad.

```java
public static void ConvertTemplate(String sourcePath, TemplateData data, 
    TemplateLoadOptions options, String outputPath)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourcePath | String | Samenvoegen van HTML-bronskelet gepresenteerd door volledig bestandspad. |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |
| outputPath | String | Volledig html‑bestandspad als uitvoer van het conversieresultaat. |

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier‑skelet html‑bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();

      // Start conversieproces
      Converter.ConvertTemplate(sourcePath, templateData, options, resultPath);
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Zie ook

* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, Configuration, TemplateData, TemplateLoadOptions, String) {#converttemplate_10}

Voeg de sjabloon‑HTML‑bron samen die wordt gepresenteerd via een volledig bestandspad met sjabloongegevens (XML, JSON). Het resultaat is een html‑bestand dat wordt aangemaakt via het uitvoer‑bestandspad.

```java
public static void ConvertTemplate(String sourcePath, Configuration configuration, 
    TemplateData data, TemplateLoadOptions options, String outputPath)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourcePath | String | Samenvoegen van HTML-bronskelet gepresenteerd door volledig bestandspad. |
| configuration | Configuration | De configuratie van de omgeving. Vertegenwoordigt het [`configuration`](../../../com.aspose.html/configuration/) contextobject dat wordt gebruikt om de omgevingsinstellingen voor de applicatie in te stellen. |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |
| outputPath | String | Volledig html‑bestandspad als uitvoer van het conversieresultaat. |

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier‑skelet html‑bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();

      // Start conversieproces met standaardconfiguratie
      Converter.ConvertTemplate(sourcePath, new Configuration(), templateData, options, resultPath);
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Zie ook

* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, String, TemplateData, TemplateLoadOptions, String) {#converttemplate_13}

Voeg de sjabloon‑HTML‑bron samen die wordt gepresenteerd via inline‑inhoud met sjabloongegevens (XML, JSON). Het resultaat is een html‑bestand dat wordt aangemaakt via het uitvoer‑bestandspad.

```java
public static void ConvertTemplate(String content, String baseUrl, TemplateData data, 
    TemplateLoadOptions options, String outputPath)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| content | String | Samenvoegen van HTML-bronskelet gepresenteerd door inline String-inhoud. |
| baseUrl | String | Basis-URI van de html-sjabloon. Deze wordt gecombineerd met het huidige mappad om een absolute URL te vormen. |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |
| outputPath | String | Volledig html‑bestandspad als uitvoer van het conversieresultaat. |

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
	  // Stel inline broninhoud in als sjabloon.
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
       
      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Stel uitvoer in als samenvoegresultaat
      var resultFilePath = Path.Combine(OutputFolder, "result.html");

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();
	  
      // Start conversieproces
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

### Zie ook

* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, String, Configuration, TemplateData, TemplateLoadOptions, String) {#converttemplate_12}

Voeg de sjabloon‑HTML‑bron samen die wordt gepresenteerd via inline‑inhoud met sjabloongegevens (XML, JSON). Het resultaat is een html‑bestand dat wordt aangemaakt via het uitvoer‑bestandspad.

```java
public static void ConvertTemplate(String content, String baseUrl, Configuration configuration, 
    TemplateData data, TemplateLoadOptions options, String outputPath)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| content | String | Samenvoegen van HTML-bronskelet gepresenteerd door inline String-inhoud. |
| baseUrl | String | Basis-URI van de html-sjabloon. Deze wordt gecombineerd met het huidige mappad om een absolute URL te vormen. |
| configuration | Configuration | De configuratie van de omgeving. Vertegenwoordigt het [`configuration`](../../../com.aspose.html/configuration/) contextobject dat wordt gebruikt om de omgevingsinstellingen voor de applicatie in te stellen. |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |
| outputPath | String | Volledig html‑bestandspad als uitvoer van het conversieresultaat. |

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
   // Stel inline broninhoud in als sjabloon.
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
    
   // Formulier xml (json) sjabloongegevens bestandspad
   var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

   // Definieer een instantie van het TemplateData-object
   var templateData = new TemplateData(templateDataPath);

   // Stel uitvoer in als samenvoegresultaat
   var resultFilePath = Path.Combine(OutputFolder, "result.html");

   // Definieer een instantie van het configuratie-object
   var configuration = new Configuration();

   // Definieer een standaard TemplateLoadOptions-object
   var options = new TemplateLoadOptions();

   // Start conversieproces met standaardconfiguratie
   Converter.ConvertTemplate(templateContent, String.Empty,
        configuration, templateData, options, resultFilePath);
```

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

Hieronder staat het gegevensbestand om te combineren met de bron als sjabloon.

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

### Zie ook

* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(HTMLDocument, TemplateData, TemplateLoadOptions) {#converttemplate}

Voeg de sjabloonbron gepresenteerd door [`HTMLDocument`](../../../com.aspose.html/htmldocument/) samen met sjabloongegevens (XML, JSON). Het resultaat is een nieuw gevormd HTMLDocument dat als bestand kan worden opgeslagen.

```java
public static HTMLDocument ConvertTemplate(HTMLDocument template, TemplateData data, 
    TemplateLoadOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| template | HTMLDocument | Samenvoegen van bron‑skelet gepresenteerd door [`HTMLDocument`](../../../com.aspose.html/htmldocument/). |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |

### Retourwaarde

Nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als conversieresultaat dat kan worden opgeslagen via het uitvoerbestandspad.

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier‑skelet html‑bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();
      
      // Stel HTML-document in als conversiebron
      using (var template = new HTMLDocument(sourcePath, new Configuration()))
      {
        // Start conversieproces
        var document = Converter.ConvertTemplate(template, templateData, options);
         
        // Sla resultaat op met gekoppelde bronnen
        document.Save(new Url(resultPath));
      }





*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

```

*OutputFolder - user output file path.

### Zie ook

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(Url, TemplateData, TemplateLoadOptions) {#converttemplate_2}

Voeg de sjabloon-HTML-bron gepresenteerd door [`URL`](../../../com.aspose.html/url/) samen met sjabloongegevens (XML, JSON). Het resultaat is een nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) dat als bestand kan worden opgeslagen.

```java
public static HTMLDocument ConvertTemplate(Url url, TemplateData data, TemplateLoadOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| url | Url | Samenvoegen van HTML-bronskelet gepresenteerd door [`URL`](../../../com.aspose.html/url/). |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |

### Retourwaarde

Nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als conversieresultaat dat kan worden opgeslagen via het uitvoerbestandspad.

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Stel URL in naar skelet-html-bronbestand.
      var sourceUrl = new Url(Path.Combine(InputFolder, "source.html"));

      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();

      // Start conversieproces
      using (var document = Converter.ConvertTemplate(sourceUrl, templateData, options))
      {
        // Sla resultaat op met gekoppelde bronnen
        document.Save(new Url(resultPath));
      }
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Zie ook

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Url](../../../com.aspose.html/url/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(Url, Configuration, TemplateData, TemplateLoadOptions) {#converttemplate_1}

Voeg de sjabloon-HTML-bron gepresenteerd door [`URL`](../../../com.aspose.html/url/) samen met sjabloongegevens (XML, JSON). Het resultaat is een nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) dat als bestand kan worden opgeslagen.

```java
public static HTMLDocument ConvertTemplate(Url url, Configuration configuration, TemplateData data, 
    TemplateLoadOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| url | Url | Samenvoegen van HTML-bronskelet gepresenteerd door [`URL`](../../../com.aspose.html/url/). |
| configuration | Configuration | De configuratie van de omgeving. Vertegenwoordigt het [`configuration`](../../../com.aspose.html/configuration/) contextobject dat wordt gebruikt om de omgevingsinstellingen voor de applicatie in te stellen. |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |

### Retourwaarde

Nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als conversieresultaat dat kan worden opgeslagen via het uitvoerbestandspad.

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Stel URL in naar skelet-html-bronbestand.
      var sourceUrl = new Url(Path.Combine(InputFolder, "source.html"));

      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();

      // Start conversieproces met standaardconfiguratie
      using (var document = Converter.ConvertTemplate(sourceUrl, new Configuration(), templateData, options))
      {
        // Sla resultaat op met gekoppelde bronnen
        document.Save(new Url(resultPath));
      }
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Zie ook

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

Voeg de sjabloon-HTML-bron gepresenteerd door volledig bestandspad samen met sjabloongegevens (XML, JSON). Het resultaat is een nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) dat als bestand kan worden opgeslagen.

```java
public static HTMLDocument ConvertTemplate(String sourcePath, TemplateData data, 
    TemplateLoadOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourcePath | String | Samenvoegen van HTML-bronskelet gepresenteerd door volledig bestandspad. |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |

### Retourwaarde

Nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als conversieresultaat dat kan worden opgeslagen via het uitvoerbestandspad.

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier‑skelet html‑bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();

      // Start conversieproces
      using (var document = Converter.ConvertTemplate(sourcePath, templateData, options))
      {
        // Sla resultaat op met gekoppelde bronnen
        document.Save(new Url(resultPath));
      }
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Zie ook

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, Configuration, TemplateData, TemplateLoadOptions) {#converttemplate_3}

Voeg de sjabloon-HTML-bron gepresenteerd door volledig bestandspad samen met sjabloongegevens (XML, JSON). Het resultaat is een nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) dat als bestand kan worden opgeslagen.

```java
public static HTMLDocument ConvertTemplate(String sourcePath, Configuration configuration, 
    TemplateData data, TemplateLoadOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| sourcePath | String | Samenvoegen van HTML-bronskelet gepresenteerd door volledig bestandspad. |
| configuration | Configuration | De configuratie van de omgeving. Vertegenwoordigt het [`configuration`](../../../com.aspose.html/configuration/) contextobject dat wordt gebruikt om de omgevingsinstellingen voor de applicatie in te stellen. |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |

### Retourwaarde

Nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als conversieresultaat dat kan worden opgeslagen via het uitvoerbestandspad.

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Formulier‑skelet html‑bronbestandspad
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Formuleer resultaatbestandspad
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();

      // Start conversieproces met standaardconfiguratie
      using (var document = Converter.ConvertTemplate(sourcePath, new Configuration(), templateData, options))
      {
        // Sla resultaat op met gekoppelde bronnen
        document.Save(new Url(resultPath));
      }
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### Zie ook

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, String, TemplateData, TemplateLoadOptions) {#converttemplate_6}

Voeg de sjabloon-HTML-bron gepresenteerd door inline-inhoud samen met sjabloongegevens (XML, JSON). Het resultaat is een nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) dat als bestand kan worden opgeslagen.

```java
public static HTMLDocument ConvertTemplate(String content, String baseUrl, TemplateData data, 
    TemplateLoadOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| content | String | Samenvoegen van HTML-bronskelet gepresenteerd door inline String-inhoud. |
| baseUrl | String | Basis-URI van de html-sjabloon. Deze wordt gecombineerd met het huidige mappad om een absolute URL te vormen. |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |

### Retourwaarde

Nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als conversieresultaat dat kan worden opgeslagen via het uitvoerbestandspad.

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Stel inline broninhoud in als sjabloon.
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

      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Stel uitvoer in als samenvoegresultaat
      var resultFilePath = Path.Combine(OutputFolder, "result.html");

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();

      // Start conversieproces en sla resultaat op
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

### Zie ook

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, String, Configuration, TemplateData, TemplateLoadOptions) {#converttemplate_5}

Voeg de sjabloon-HTML-bron gepresenteerd door inline-inhoud samen met sjabloongegevens (XML, JSON). Het resultaat is een nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) dat als bestand kan worden opgeslagen.

```java
public static HTMLDocument ConvertTemplate(String content, String baseUrl, 
    Configuration configuration, TemplateData data, TemplateLoadOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| content | String | Samenvoegen van HTML-bronskelet gepresenteerd door inline String-inhoud. |
| baseUrl | String | Basis-URI van de html-sjabloon. Deze wordt gecombineerd met het huidige mappad om een absolute URL te vormen. |
| configuration | Configuration | De configuratie van de omgeving. Vertegenwoordigt het [`configuration`](../../../com.aspose.html/configuration/) contextobject dat wordt gebruikt om de omgevingsinstellingen voor de applicatie in te stellen. |
| gegevens | TemplateData | Sjabloongegevens voor samenvoegen - substitutie (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) objectinstantie. Het wordt gebruikt om te bepalen of de sjabloon- en gegevensitemnamen overeenkomen, ongeacht hoofdlettergebruik (opties). |

### Retourwaarde

Nieuw gevormd [`HTMLDocument`](../../../com.aspose.html/htmldocument/) als conversieresultaat dat kan worden opgeslagen via het uitvoerbestandspad.

## Opmerkingen

Sjabloon-samenvoeger

Het idee van sjabloonsamenvoeging is om een HTML‑document te maken op basis van een html‑sjabloon en dit te vullen vanuit een gegevensbron. Aspose.HTML biedt de inline‑expressiesyntaxis om met sjablonen en verschillende soorten gegevensbronnen, zoals XML en JSON, te werken. Zie [artikel](https://docs.aspose.com/html/net/converting-between-formats/html-template/) waar u meer informatie kunt vinden over sjabloonsamenvoeging en het gebruik van de ConvertTemplate()-methode.

Conversie (samenvoegen) stappen

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Sjabloonbron. Definieer HTML‑sjabloonbron via een bestand, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/) objectinstantie of zelfs via inline‑inhoud. Conversieresultaat. U kunt direct het resulterende HTMLDocument verkrijgen of het uitvoerpad voor het resultaat definiëren, afhankelijk van de methode‑handtekening. Maak een instantie van [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Gebruik de ConvertTemplate()-methode van de Converter‑klasse om het sjabloon met gegevens te samenvoegen. U kunt ook [`configuration`](../../../com.aspose.html/configuration/) toevoegen als optionele parameter. Broncode

U kunt de volledige voorbeelden en gegevensbestanden downloaden van [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Voorbeelden

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Stel inline broninhoud in als sjabloon.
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
       
      // Formulier xml (json) sjabloongegevens bestandspad
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Definieer een instantie van het TemplateData-object
      var templateData = new TemplateData(templateDataPath);

      // Stel uitvoer in als samenvoegresultaat
      var resultFilePath = Path.Combine(OutputFolder, "result.html");

      // Definieer een instantie van het configuratie-object
      var configuration = new Configuration();

      // Definieer een standaard TemplateLoadOptions-object
      var options = new TemplateLoadOptions();

      // Start conversieproces en sla resultaat op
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

### Zie ook

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)
