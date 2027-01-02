---
title: "Sandbox-enum"
second_title: "Aspose.HTML för Java API-referens"
description: "com.aspose.html.Sandbox enum. En sandbox-flaggsats är en uppsättning av noll eller fler av följande flaggor som används för att begränsa de förmågor som potentiellt opålitliga resurser har"
type: docs

url: /sv/java/com.aspose.html/sandbox/
---
## Sandbox enumeration

En sandbox‑flaggsats är en samling av noll eller fler av följande flaggor, som används för att begränsa de funktioner som potentiellt opålitliga resurser har.

```java
[Flags]
public enum Sandbox
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| None | `0` | Ingen flagga är satt, varje sandbox-funktion accepteras |
| Navigation | `1` | Denna flagga förhindrar att innehåll navigerar i webbläsarkontexter som inte är den sandboxade webbläsarkontexten själv (eller webbläsarkontexter som är ytterligare nästlade i den), hjälpkontexter (som skyddas av flaggan för sandboxad hjälpnavigering definierad nedan), och toppnivåkontexten (som skyddas av flaggan för sandboxad toppnivånavigering definierad nedan). Om flaggan för sandboxad hjälpnavigering inte är satt, tillåter restriktionerna i vissa fall ändå popup-fönster (nya toppnivåkontexter) att öppnas. Dessa kontexter har alltid en tillåten sandboxad navigator, satt när kontexten skapades, vilket tillåter den kontext som skapade dem att faktiskt navigera dem. (Annars skulle flaggan för sandboxad navigering förhindra att de navigeras även om de öppnades.) |
| AuxiliaryNavigation | `2` | Denna flagga förhindrar att innehåll skapar nya hjälpkontexter, t.ex. genom att använda target-attributet eller metoden window.open(). |
| TopLevelNavigation | `4` | Denna flagga förhindrar att innehåll navigerar sin top‑nivå webbläsarkontext och förhindrar att innehåll stänger sin top‑nivå webbläsarkontext. När sandboxed top-level navigation browsing context flag inte är satt, kan innehåll navigera sin top‑nivå webbläsarkontext, men andra webbläsarkontexter är fortfarande skyddade av sandboxed navigation browsing context flag och eventuellt av sandboxed auxiliary navigation browsing context flag. |
| Plugins | `8` | Denna flagga förhindrar att innehåll instansierar plugins, oavsett om de används via embed‑elementet, object‑elementet, applet‑elementet eller genom navigering av ett inbäddat webbläsarkontext, såvida inte dessa plugins kan säkras. |
| Origin | `10` | Denna flagga tvingar innehåll till ett unikt ursprung, vilket förhindrar att det får åtkomst till annat innehåll från samma ursprung. |
| Forms | `20` | Denna flagga blockerar formulärinlämning. |
| PointerLock | `40` | Denna flagga inaktiverar Pointer Lock API. |
| Scripts | `80` | Denna flagga blockerar skriptkörning. |
| AutomaticFeatures | `100` | Denna flagga blockerar funktioner som triggas automatiskt, såsom automatisk uppspelning av en video eller automatisk fokusering av ett formulärfält. |
| Fullscreen | `200` | Denna flagga förhindrar att innehåll använder requestFullscreen()-metoden. |
| DocumentDomain | `400` | Denna flagga förhindrar att innehåll använder document.domain‑funktionen för att ändra det effektiva skriptursprunget. |
| Images | `800` | Denna flagga inaktiverar bildladdning. |

### Se även

* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
