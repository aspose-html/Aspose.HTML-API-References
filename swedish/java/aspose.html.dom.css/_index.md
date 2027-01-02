---
title: "com.aspose.html.dom.css"
second_title: "Aspose.HTML för Java API-referens"
description: "Tillhandahåller gränssnitt för DOM Level 2 Style Specification. Cascading Style Sheets (CSS) är ett stilmallspråk som tillåter författare och användare att bifoga stil, t.ex. typsnitt och avstånd, till strukturerade dokument, t.ex. HTML-dokument och XML-applikationer. Det stöder mediespecifika stilmallar så att författare kan anpassa presentationen av sina dokument för visuella webbläsare, ljudenheter, skrivare, brailleskrivare, handhållna enheter etc. Det stödjer också innehållspositionering, tabelllayoutfunktioner för internationalisering och vissa egenskaper relaterade till användargränssnitt. Genom att separera dokumentens presentationsstil från dokumentens innehåll förenklar CSS webbpublicering och webbplatsunderhåll."
type: docs

url: /sv/java/com.aspose.html.dom.css/
---
Tillhandahåller gränssnitt för DOM Level 2 Style Specification. Cascading Style Sheets (CSS) är ett stilmallspråk som gör det möjligt för författare och användare att bifoga stil (t.ex. teckensnitt och avstånd) till strukturerade dokument (t.ex. HTML-dokument och XML-applikationer). Det stödjer mediespecifika stilmallar så att författare kan anpassa presentationen av sina dokument för visuella webbläsare, ljudenheter, skrivare, braille-enheter, handhållna enheter osv. Det stödjer också innehållspositionering, tabelllayout, funktioner för internationalisering och vissa egenskaper relaterade till användargränssnitt. Genom att separera dokumentens presentationsstil från dokumentens innehåll förenklar CSS webbpublicering och webbplatsunderhåll.

## Klasser

| Klass | Beskrivning |
| --- | --- |
| [Counter](./counter/) | Counter‑gränssnittet används för att representera vilket räknare‑ eller räknarfunktion‑värde som helst. Detta gränssnitt speglar värdena i den underliggande stil‑egenskapen. |
| [CSSPrimitiveValue](./cssprimitivevalue/) | CSSPrimitiveValue‑gränssnittet ärver från CSSValue‑gränssnittet och representerar det aktuella beräknade värdet för en CSS‑egenskap. |
| [CSSValue](./cssvalue/) | Representerar ett enkelt eller ett komplext värde. Ett CSSValue‑objekt förekommer endast i samband med en CSS‑egenskap. |
| [CSSValueList](./cssvaluelist/) | CSSValueList‑gränssnittet tillhandahåller abstraktionen av en ordnad samling av CSS‑värden. |
| [Rect](./rect/) | Rect‑gränssnittet används för att representera vilket rektangelvärde som helst. Detta gränssnitt speglar värdena i den underliggande stil‑egenskapen. Därför modifierar ändringar som görs på [`CSSPrimitiveValue`](../com.aspose.html.dom.css/cssprimitivevalue/)‑objekten stil‑egenskapen. |
| [RGBColor](./rgbcolor/) | RGBColor‑gränssnittet används för att representera vilket RGB‑färgvärde som helst. Detta gränssnitt speglar värdena i den underliggande stil‑egenskapen. Därför modifierar ändringar som görs på CSSPrimitiveValue‑objekten stil‑egenskapen. |
## Gränssnitt

| Gränssnitt | Beskrivning |
| --- | --- |
| [ICSS2Properties](./icss2properties/) | CSS2Properties‑gränssnittet representerar en bekvämlighetsmekanism för att hämta och sätta egenskaper inom en [`CSSStyleDeclaration`](../com.aspose.html.dom.css/icssstyledeclaration/). Attributen i detta gränssnitt motsvarar alla egenskaper som specificeras i CSS2. Att hämta ett attribut från detta gränssnitt är ekvivalent med att anropa getPropertyValue‑metoden på [`CSSStyleDeclaration`](../com.aspose.html.dom.css/icssstyledeclaration/)‑gränssnittet. Att sätta ett attribut i detta gränssnitt är ekvivalent med att anropa setProperty‑metoden på [`CSSStyleDeclaration`](../com.aspose.html.dom.css/icssstyledeclaration/)‑gränssnittet. |
| [ICSSCharsetRule](./icsscharsetrule/) | CSSCharsetRule‑gränssnittet representerar en @charset‑regel i ett CSS‑formatark. Värdet på attributet encoding påverkar inte kodningen av textdata i DOM‑objekten; denna kodning är alltid UTF-16. Efter att ett formatark har lästs in är värdet på attributet encoding det värde som finns i @charset‑regeln. Om det inte fanns någon @charset i det ursprungliga dokumentet skapas ingen CSSCharsetRule. Värdet på attributet encoding kan också användas som en ledtråd för den kodning som används vid serialisering av formatarket. |
| [ICSSCounterStyleRule](./icsscounterstylerule/) | CSSCounterStyleRule‑gränssnittet representerar en @counter-style‑at‑regel som tillåter författare att definiera en anpassad räknarstil. |
| [ICSSFontFaceRule](./icssfontfacerule/) | CSSFontFaceRule‑gränssnittet representerar en @font-face‑regel i ett CSS‑formatark. @font-face‑regeln används för att hålla en uppsättning teckensnittsbeskrivningar. |
| [ICSSImportRule](./icssimportrule/) | CSSImportRule‑gränssnittet representerar en @import‑regel i ett CSS‑formatark. @import‑regeln används för att importera stilregler från andra formatark. |
| [ICSSKeyframeRule](./icsskeyframerule/) | [`CSSKeyframeRule`](../com.aspose.html.dom.css/icsskeyframerule/)‑gränssnittet beskriver ett objekt som representerar en uppsättning stilar för en given nyckelram. Det motsvarar innehållet i en enskild nyckelram av en @keyframes‑at‑regel. |
| [ICSSKeyframesRule](./icsskeyframesrule/) | name‑egenskapen i CSSKeyframeRule‑gränssnittet hämtar och sätter namnet på animationen som används av egenskapen animation-name. |
| [ICSSMarginRule](./icssmarginrule/) | CSSMarginRule‑gränssnittet representerar en marginal‑at‑regel (t.ex. @top-left) i en @page‑at‑regel. |
| [ICSSMediaRule](./icssmediarule/) | CSSMediaRule‑gränssnittet representerar en @media‑regel i ett CSS‑formatark. En @media‑regel kan användas för att avgränsa stilregler för specifika mediatyper. |
| [ICSSPageRule](./icsspagerule/) | CSSPageRule‑gränssnittet representerar en @page‑regel i ett CSS‑formatark. @page‑regeln används för att ange dimensioner, orientering, marginaler osv. för en sidlåda för sidindelat media. |
| [ICSSRule](./icssrule/) | CSSRule‑gränssnittet är det abstrakta basgränssnittet för alla typer av CSS‑satser. Detta inkluderar både regeluppsättningar och at‑regler. En implementation förväntas bevara alla regler som specificerats i ett CSS‑formatark, även om regeln inte känns igen av parsern. Oidentifierade regler representeras med hjälp av gränssnittet. |
| [ICSSRuleList](./icssrulelist/) | Ett CSSRuleList representerar en ordnad samling av skrivskyddade [`CSSRule`](../com.aspose.html.dom.css/icssrule/)‑objekt. |
| [ICSSStyleDeclaration](./icssstyledeclaration/) | CSSStyleDeclaration‑gränssnittet representerar ett objekt som är ett CSS‑deklarationsblock, och exponerar stilinformation samt olika stilrelaterade metoder och egenskaper. |
| [ICSSStyleRule](./icssstylerule/) | CSSStyleRule‑gränssnittet representerar en enskild CSS‑stilsregel. selectorText‑attributet, vid läsning, måste returnera resultatet av serialiseringen av den associerade gruppen av selektorer. |
| [ICSSStyleSheet](./icssstylesheet/) | CSSStyleSheet‑gränssnittet representerar ett enskilt CSS‑formatark, och låter dig inspektera och ändra listan med regler som finns i formatarket. Det ärver egenskaper och metoder från sin förälder, [`IStyleSheet`](../com.aspose.html.dom.css/istylesheet/). |
| [ICSSUnknownRule](./icssunknownrule/) | CSSUnknownRule‑gränssnittet representerar en at‑regel som inte stöds av denna användaragent. |
| [ICSSValueList](./icssvaluelist/) | CSSValueList‑gränssnittet härstammar från [`CSSValue`](../com.aspose.html.dom.css/cssvalue/)‑gränssnittet och tillhandahåller abstraktionen av en ordnad samling av CSS‑värden. |
| [IDocumentCSS](./idocumentcss/) | Detta gränssnitt representerar ett dokument med en CSS‑vy. |
| [IDocumentStyle](./idocumentstyle/) | DocumentStyle-gränssnittet tillhandahåller en mekanism för att hämta de stilark som är inbäddade i ett dokument. Förväntningen är att en instans av DocumentStyle-gränssnittet kan erhållas genom att använda bindningsspecifika kastmetoder på en instans av Document-gränssnittet. |
| [IElementCSSInlineStyle](./ielementcssinlinestyle/) | Inbäddad stilinformation som är knuten till element exponeras via style-attributet. Detta representerar innehållet i STYLE-attributet för HTML-element (eller element i andra scheman eller DTD:er som använder STYLE-attributet på samma sätt). Förväntningen är att en instans av ElementCSSInlineStyle-gränssnittet kan erhållas genom att använda bindningsspecifika kastmetoder på en instans av Element-gränssnittet när elementet stödjer inbäddad CSS-stilinformation. |
| [ILinkStyle](./ilinkstyle/) | LinkStyle-gränssnittet tillhandahåller en mekanism för att ett stilark kan hämtas från den nod som ansvarar för att länka in det i ett dokument. En instans av LinkStyle-gränssnittet kan erhållas genom att använda bindningsspecifika kastmetoder på en instans av en länknod (HTMLLinkElement, |
| [IMediaList](./imedialist/) | MediaList-gränssnittet ger en abstraktion av en ordnad samling av media, utan att definiera eller begränsa hur denna samling implementeras. En tom lista är densamma som en lista som innehåller mediet "all". |
| [IStyleSheet](./istylesheet/) | StyleSheet-gränssnittet är det abstrakta basgränssnittet för alla typer av stilark. Det representerar ett enskilt stilark som är associerat med ett strukturerat dokument. I HTML representerar StyleSheet-gränssnittet antingen ett externt stilark, inkluderat via HTML LINK-elementet, eller ett inbäddat STYLE-element. I XML representerar detta gränssnitt ett externt stilark, inkluderat via en stilarksbehandlingsinstruktion. CSS-stilark kommer dessutom att implementera det mer specialiserade [`CSSStyleSheet`](../com.aspose.html.dom.css/icssstylesheet/)‑gränssnittet. |
| [IStyleSheetList](./istylesheetlist/) | StyleSheetList-gränssnittet representerar en lista av [`CSSStyleSheet`](../com.aspose.html.dom.css/icssstylesheet/)‑objekt. En instans av detta objekt kan returneras av [`Document.styleSheets`](../com.aspose.html.dom/document/stylesheets/). |
| [IViewCSS](./iviewcss/) | IViewCSS-gränssnittet representerar en utökning av Window‑objektet som ger åtkomst till värdena för alla CSS‑egenskaper hos ett element. |
## Uppräkning

| Uppräkning | Beskrivning |
| --- | --- |
| [CSSEngineMode](./cssenginemode/) | Anger CSSEngine‑läge. Värden har följande betydelse: |
