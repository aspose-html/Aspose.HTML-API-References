---
title: "TypeInfo.IsDerivedFrom"
second_title: "Aspose.HTML voor Java API‑referentie"
description: "TypeInfo-methode. Deze methode geeft terug of er een afleiding bestaat tussen de referentietypedefinitie, d.w.z. de TypeInfo waarop de methode wordt aangeroepen, en de andere typedefinitie, d.w.z. degene die als parameter wordt doorgegeven."
type: docs

url: /nl/java/com.aspose.html.dom/typeinfo/isderivedfrom/
---
## TypeInfo.IsDerivedFrom method

Deze methode geeft terug of er een afleiding bestaat tussen de referentietype-definitie, d.w.z. de TypeInfo waarop de methode wordt aangeroepen, en de andere type-definitie, d.w.z. die welke als parameters wordt doorgegeven.

```java
public bool IsDerivedFrom(String typeNamespaceArg, String typeNameArg, ulong derivationMethod)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| typeNamespaceArg | String | het pakket van de andere typedefinitie |
| typeNameArg | String | de naam van de andere typedefinitie. |
| derivationMethod | UInt64 | het type afleiding en de voorwaarden die tussen twee types worden toegepast, zoals beschreven in de lijst met constanten die in deze interface wordt geleverd. |

### Retourwaarde

Als het schema van het document een DTD is of er geen schema aan het document is gekoppeld, zal deze methode altijd false retourneren. Als het schema van het document een XML‑Schema is, zal de methode true retourneren als de referentietypedefinitie is afgeleid van de andere typedefinitie volgens de afleidingsparameter. Als de waarde van de parameter 0 is (er is geen bit op 1 gezet voor de parameter derivationMethod), zal de methode true retourneren als de andere typedefinitie kan worden bereikt door recursief elke combinatie van {base type definition}, {item type definition} of {member type definitions} vanuit de referentietypedefinitie te doorlopen.

### Zie ook

* class [TypeInfo](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
