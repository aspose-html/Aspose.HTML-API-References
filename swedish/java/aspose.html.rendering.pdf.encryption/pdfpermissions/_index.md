---
title: "PdfPermissions Enum"
second_title: "Aspose.HTML för Java API-referens"
description: "com.aspose.html.rendering.pdf.encryption.PdfPermissions enum. Denna enum representerar användarbehörigheter för en pdf"
type: docs

url: /sv/java/com.aspose.html.rendering.pdf.encryption/pdfpermissions/
---
## PdfPermissions enumeration

Denna enum representerar användarens behörigheter för en pdf.

```java
[Flags]
public enum PdfPermissions
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| PrintDocument | `4` | (Security handlers of revision 2) Skriv ut dokumentet. (Security handlers of revision 3 or greater) Skriv ut dokumentet (möjligen inte på högsta kvalitet, beroende på om PrintingQuality också är satt). |
| ModifyContent | `8` | Modifiera dokumentets innehåll genom operationer som inte styrs av ModifyTextAnnotations, FillForm och 11. |
| ExtractContent | `10` | Security handlers of revision 2) Kopiera eller på annat sätt extrahera text och grafik från dokumentet, inklusive att extrahera text och grafik (i stöd för tillgänglighet för användare med funktionsnedsättningar eller för andra ändamål). (Security handlers of revision 3 or greater) Kopiera eller på annat sätt extrahera text och grafik från dokumentet genom operationer som inte styrs av ExtractContentWithDisabilities. |
| ModifyTextAnnotations | `20` | Lägg till eller ändra textanteckningar, fyll i interaktiva formulärfält och, om ModifyContent också är satt, skapa eller ändra interaktiva formulärfält (inklusive signaturfält). |
| FillForm | `100` | (Security handlers of revision 3 or greater) Fyll i befintliga interaktiva formulärfält (inklusive signaturfält), även om ModifyTextAnnotations är avmarkerad. |
| ExtractContentWithDisabilities | `200` | (Security handlers of revision 3 or greater) Extrahera text och grafik (i stöd för tillgänglighet för användare med funktionsnedsättningar eller för andra ändamål). |
| AssembleDocument | `400` | (Security handlers of revision 3 or greater) Sätt ihop dokumentet (infoga, rotera eller ta bort sidor och skapa bokmärken eller miniatyrbilder), även om ModifyContent är avmarkerad. |
| PrintingQuality | `800` | (Security handlers of revision 3 or greater) Skriv ut dokumentet till en representation från vilken en trogen digital kopia av PDF‑innehållet kan genereras. När denna bit är avmarkerad (och bit 3 är satt) begränsas utskriften till en låg‑nivå representation av utseendet, möjligen med försämrad kvalitet. |

### Se även

* package [com.aspose.html.rendering.pdf.encryption](../../com.aspose.html.rendering.pdf.encryption/)
* package [Aspose.HTML](../../)
