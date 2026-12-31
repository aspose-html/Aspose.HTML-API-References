---
title: "Interface ITrueTypeFont"
second_title: "Référence de l'API Aspose.HTML pour Java"
description: "Interface com.aspose.html.drawing.ITrueTypeFont. Déclare les méthodes pour travailler avec les polices TrueType."
type: docs

url: /fr/java/com.aspose.html.drawing/itruetypefont/
---
## ITrueTypeFont interface

Déclare des méthodes pour travailler avec la police TrueType.

```java
public interface ITrueTypeFont
```

## Propriétés

| Nom | Description |
| --- | --- |
| [getDataSize](../../com.aspose.html.drawing/itruetypefont/datasize/) Renvoie la taille des données de police en octets |
| [getFamilyName](../../com.aspose.html.drawing/itruetypefont/familyname/) Obtient le nom de la famille de police. |
| [getFullFontName](../../com.aspose.html.drawing/itruetypefont/fullfontname/) Ceci doit être une combinaison de "FamilyName" et "SubFamilyName". Exception : si la police est "Regular" comme indiqué dans "SubFamilyName", alors utilisez uniquement le nom de famille contenu dans "FamilyName". Une exception à la définition ci‑dessus du nom complet de police concerne les chaînes de la plateforme Microsoft pour les polices CFF OpenType : dans ce cas, la chaîne du nom complet de police doit être identique au FontName PostScript dans l’INDEX Name du CFF. |
| [getSubFamilyName](../../com.aspose.html.drawing/itruetypefont/subfamilyname/) Le nom de sous‑famille de police distingue la police dans un groupe portant le même nom de famille de police. Cela est censé couvrir le style (italic, oblique) et le poids (light, bold, black, etc.). Une police sans différences particulières de poids ou de style (par ex. poids moyen, non italique et bit fsSelection 6 activé) doit avoir la String "Regular" stockée à cet emplacement. |

## Méthodes

| Nom | Description |
| --- | --- |
| [getAscent](../../com.aspose.html.drawing/itruetypefont/getascent/)(float) | Renvoie l’ascension, en points. |
| [getData](../../com.aspose.html.drawing/itruetypefont/getdata/)() | Ouvre le flux contenant les données de police. L’appelant est responsable de la libération du flux. |
| [getDescent](../../com.aspose.html.drawing/itruetypefont/getdescent/)(float) | Renvoie la descente, en points. |

### Voir aussi

* package [com.aspose.html.drawing](../../com.aspose.html.drawing/)
* package [Aspose.HTML](../../)
