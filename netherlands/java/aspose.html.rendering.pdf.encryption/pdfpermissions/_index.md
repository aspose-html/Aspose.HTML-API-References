---
title: "PdfPermissions Enum"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "com.aspose.html.rendering.pdf.encryption.PdfPermissions enum. Deze enum vertegenwoordigt gebruikersrechten voor een pdf"
type: docs

url: /nl/java/com.aspose.html.rendering.pdf.encryption/pdfpermissions/
---
## PdfPermissions enumeration

Deze enum vertegenwoordigt de gebruikersrechten voor een pdf.

```java
[Flags]
public enum PdfPermissions
```

### Waarden

| Naam | Waarde | Beschrijving |
| --- | --- | --- |
| PrintDocument | `4` | (Security handlers of revision 2) Print het document. (Security handlers of revision 3 or greater) Print het document (mogelijk niet op het hoogste kwaliteitsniveau, afhankelijk van of PrintingQuality ook is ingesteld). |
| ModifyContent | `8` | Wijzig de inhoud van het document door bewerkingen die niet worden gecontroleerd door ModifyTextAnnotations, FillForm en 11. |
| ExtractContent | `10` | (Security handlers of revision 2) Kopieer of extraheer tekst en grafische elementen uit het document, inclusief het extraheren van tekst en grafische elementen (ter ondersteuning van toegankelijkheid voor gebruikers met een beperking of voor andere doeleinden). (Security handlers of revision 3 or greater) Kopieer of extraheer tekst en grafische elementen uit het document door bewerkingen die niet worden gecontroleerd door ExtractContentWithDisabilities. |
| ModifyTextAnnotations | `20` | Voeg tekstannotaties toe of wijzig ze, vul interactieve formuliervelden in, en, als ModifyContent ook is ingesteld, maak of wijzig interactieve formuliervelden (inclusief handtekeningvelden). |
| FillForm | `100` | (Security handlers of revision 3 or greater) Vul bestaande interactieve formuliervelden in (inclusief handtekeningvelden), zelfs als ModifyTextAnnotations is uitgeschakeld. |
| ExtractContentWithDisabilities | `200` | (Security handlers of revision 3 or greater) Extraheer tekst en grafische elementen (ter ondersteuning van toegankelijkheid voor gebruikers met een beperking of voor andere doeleinden). |
| AssembleDocument | `400` | (Security handlers of revision 3 or greater) Assembleer het document (voeg pagina's in, roteer of verwijder ze en maak bladwijzers of miniatuurafbeeldingen), zelfs als ModifyContent is uitgeschakeld. |
| PrintingQuality | `800` | (Beveiligingshandlers van revisie 3 of hoger) Print het document naar een representatie waaruit een getrouwe digitale kopie van de PDF-inhoud kan worden gegenereerd. Wanneer dit bit is uitgeschakeld (en bit 3 is ingesteld), is afdrukken beperkt tot een low‑level representatie van het uiterlijk, mogelijk van verminderde kwaliteit. |

### Zie ook

* package [com.aspose.html.rendering.pdf.encryption](../../com.aspose.html.rendering.pdf.encryption/)
* package [Aspose.HTML](../../)
