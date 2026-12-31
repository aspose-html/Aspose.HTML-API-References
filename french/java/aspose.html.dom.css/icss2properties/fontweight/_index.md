---
title: "ICSS2Properties.FontWeight"
second_title: "Référence de l'API Aspose.HTML pour Java"
description: "Propriété ICSS2Properties. La propriété font-weight spécifie le poids de la police. Les valeurs ont les significations suivantes"
type: docs

url: /fr/java/com.aspose.html.dom.css/icss2properties/fontweight/
---
## ICSS2Properties.FontWeight property

La propriété 'font-weight' spécifie le poids de la police. Les valeurs ont les significations suivantes :

100 à 900 - Ces valeurs forment une séquence ordonnée, où chaque nombre indique un poids au moins aussi sombre que son prédécesseur. normal - Identique à '400'. bold - Identique à '700'. bolder - Spécifie le poids suivant attribué à une police plus sombre que celle héritée. S'il n'existe pas de tel poids, cela se traduit simplement par la prochaine valeur numérique plus sombre (et la police reste inchangée), sauf si la valeur héritée était '900', auquel cas le poids résultant est également '900'. lighter - Spécifie le poids suivant attribué à une police plus claire que celle héritée. S'il n'existe pas de tel poids, cela se traduit simplement par la prochaine valeur numérique plus claire (et la police reste inchangée), sauf si la valeur héritée était '100', auquel cas le poids résultant est également '100'.

```java
public String FontWeight { get; set; }
```

### Valeur de retour

propriété font-weight

### Voir aussi

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
