---
title: "XPathResultType enum"
second_title: "Aspose.HTML för Java API-referens"
description: "com.aspose.html.dom.xpath.XPathResultType enum. En osignerad kort som indikerar vilken typ av resultat detta är. Om en specifik typ anges så returneras resultatet som motsvarande typ med hjälp av XPath-typkonverteringar där det krävs och är möjligt."
type: docs

url: /sv/java/com.aspose.html.dom.xpath/xpathresulttype/
---
## XPathResultType enumeration

En osignerad short som indikerar vilken typ av resultat detta är. Om en specifik `type` anges, kommer resultatet att returneras som motsvarande typ, med XPath‑typkonverteringar där det krävs och är möjligt.

```java
public enum XPathResultType
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Any | `0` | Denna kod representerar ingen specifik typ. En utvärdering av ett XPath‑uttryck kommer aldrig att producera denna typ. Om denna typ begärs, returnerar utvärderingen vilken typ som naturligt resultat av utvärderingen av uttrycket. Om det naturliga resultatet är en nodmängd när `Any`-typen begärdes, är `UnorderedNodeIterator` alltid den resulterande typen. Alla andra representationer av en nodmängd måste begäras explicit. |
| Number | `1` | Resultatet är ett nummer enligt [XPath 1.0]. Dokumentändringar ogiltigförklarar inte numret, men kan innebära att en nyutvärdering inte ger samma nummer. |
| String | `2` | Resultatet är en String enligt [XPath 1.0]. Dokumentändringar ogiltigförklarar inte Stringen, men kan innebära att Stringen inte längre motsvarar det aktuella dokumentet. |
| Boolean | `3` | Resultatet är ett boolean enligt [XPath 1.0]. Dokumentändringar ogiltigförklarar inte boolean, men kan innebära att en nyutvärdering inte ger samma boolean. |
| UnorderedNodeIterator | `4` | Resultatet är en nodmängd enligt [XPath 1.0] som kommer att nås iterativt, vilket kanske inte ger noder i någon särskild ordning. Dokumentändringar ogiltigförklarar iterationen. Detta är standardtypen som returneras om resultatet är en nodmängd och `Any`type begärs. |
| OrderedNodeIterator | `5` | Resultatet är en nodmängd enligt [XPath 1.0] som kommer att nås iterativt, vilket ger dokumentordnade noder. Dokumentändringar ogiltigförklarar iterationen. |
| UnorderedNodeSnapshot | `6` | Resultatet är en nodmängd enligt [XPath 1.0] som kommer att nås som en ögonblicksbildlista av noder som kanske inte är i någon särskild ordning. Dokumentändringar ogiltigförklarar inte ögonblicksbilden men kan innebära att en nyutvärdering inte ger samma ögonblicksbild och att noderna i ögonblicksbilden kan ha ändrats, flyttats eller tagits bort från dokumentet. |
| OrderedNodeSnapshot | `7` | Resultatet är en noduppsättning enligt [XPath 1.0] som kommer att nås som en ögonblicksbildlista av noder som kommer att vara i originaldokumentordning. Dokumentändring ogiltigförklarar inte ögonblicksbilden men kan innebära att omvärdering inte ger samma ögonblicksbild och noder i ögonblicksbilden kan ha ändrats, flyttats eller tagits bort från dokumentet. |
| AnyUnorderedNode | `8` | Resultatet är en noduppsättning enligt [XPath 1.0] och kommer att nås som en enda nod, som kan vara `null` om noduppsättningen är tom. Dokumentändring ogiltigförklarar inte noden, men kan innebära att resultatnoden inte längre motsvarar det aktuella dokumentet. Detta är en bekvämlighet som möjliggör optimering eftersom implementeringen kan stoppa så snart någon nod i den resulterande uppsättningen har hittats. Om det finns mer än en nod i det faktiska resultatet, kan den returnerade enkelnoden kanske inte vara den första i dokumentordning. |
| FirstOrderedNode | `9` | Resultatet är en noduppsättning enligt [XPath 1.0] och kommer att nås som en enda nod, som kan vara `null` om noduppsättningen är tom. Dokumentändring ogiltigförklarar inte noden, men kan innebära att resultatnoden inte längre motsvarar det aktuella dokumentet. Detta är en bekvämlighet som möjliggör optimering eftersom implementeringen kan stoppa så snart den första noden i dokumentordning i den resulterande uppsättningen har hittats. Om det finns mer än en nod i det faktiska resultatet, kommer den returnerade enkelnoden att vara den första i dokumentordning. |

### Se även

* package [com.aspose.html.dom.xpath](../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../)
