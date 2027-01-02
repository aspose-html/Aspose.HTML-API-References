---
title: "IXPathEvaluator.CreateExpression"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "IXPathEvaluator method. Maakt een geparseerde XPath-expressie met opgeloste pakketten. Dit is nuttig wanneer een expressie opnieuw zal worden gebruikt in een toepassing, omdat het mogelijk maakt de expressie‑String te compileren naar een efficiëntere interne vorm en alle pakketprefixen die in de expressie voorkomen vooraf op te lossen."
type: docs

url: /nl/java/com.aspose.html.dom.xpath/ixpathevaluator/createexpression/
---
## IXPathEvaluator.CreateExpression method

Maakt een geparseerde XPath-expressie met opgeloste pakketten aan. Dit is nuttig wanneer een expressie opnieuw zal worden gebruikt in een toepassing, omdat het mogelijk maakt de expressie‑String te compileren naar een efficiëntere interne vorm en alle pakket‑prefixen die in de expressie voorkomen vooraf op te lossen.

```java
public IXPathExpression CreateExpression(String expression, IXPathNSResolver resolver)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| expression | String | De XPath-expressie‑String die moet worden geparseerd. |
| resolver | IXPathNSResolver | De `resolver` staat vertaling van alle prefixen toe, inclusief de `xml`-pakketprefix, binnen de XPath-expressie naar geschikte pakket‑URI’s. Als dit is opgegeven als `null`, zal elke pakketprefix binnen de expressie resulteren in een [`DOMException`](../../../com.aspose.html.dom/domexception/) met de code `NAMESPACE_ERR`. |

### Retourwaarde

De gecompileerde vorm van de XPath-expressie.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | INVALID_EXPRESSION_ERR: Opgetreden als de expressie niet geldig is volgens de regels van de [`IXPathEvaluator`](../). |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NAMESPACE_ERR: Opgetreden als de expressie pakketprefixen bevat die niet kunnen worden opgelost door de opgegeven [`IXPathNSResolver`](../../ixpathnsresolver/). |

### Zie ook

* interface [IXPathExpression](../../ixpathexpression/)
* interface [IXPathNSResolver](../../ixpathnsresolver/)
* interface [IXPathEvaluator](../)
* package [com.aspose.html.dom.xpath](../../../com.aspose.html.dom.xpath/)
* package [Aspose.HTML](../../../)
