---
title: "ICSSCharsetRule Gränssnitt"
second_title: "Aspose.HTML för Java API-referens"
description: "com.aspose.html.dom.css.ICSSCharsetRule-gränssnitt. CSSCharsetRule-gränssnittet representerar en teckenuppsättningsregel i en CSS-stilmall. Värdet för attributet encoding påverkar inte kodningen av textdata i DOM-objekten; denna kodning är alltid UTF-16. Efter att en stilmall har laddats är värdet för attributet encoding det värde som finns i teckenuppsättningsregeln. Om det inte fanns någon teckenuppsättning i det ursprungliga dokumentet skapas ingen CSSCharsetRule. Värdet för attributet encoding kan också användas som en ledtråd för kodningen som används vid serialisering av stilmallen."
type: docs

url: /sv/java/com.aspose.html.dom.css/icsscharsetrule/
---
## ICSSCharsetRule interface

CSSCharsetRule‑gränssnittet representerar en @charset‑regel i ett CSS‑formatark. Värdet på attributet encoding påverkar inte kodningen av textdata i DOM‑objekten; denna kodning är alltid UTF-16. Efter att ett formatark har lästs in är värdet på attributet encoding det värde som finns i @charset‑regeln. Om det inte fanns någon @charset i det ursprungliga dokumentet skapas ingen CSSCharsetRule. Värdet på attributet encoding kan också användas som en ledtråd för den kodning som används vid serialisering av formatarket.

```java
public interface ICSSCharsetRule : ICSSRule
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
[getEncoding]
[setEncoding] The encoding information associated with the current stylesheet used in this @charset rule. |

### Se även

* interface [ICSSRule](../icssrule/)
* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
