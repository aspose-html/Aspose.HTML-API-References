---
title: "Classe DocDevice.DocGraphicContext"
second_title: "Référence de l'API Aspose.HTML pour Java"
description: "Classe com.aspose.html.rendering.doc.DocDeviceDocGraphicContext. Contient les paramètres de contrôle graphique actuels pour le DocDevice. Ces paramètres définissent le cadre global dans lequel les opérateurs graphiques s'exécutent"
type: docs

url: /fr/java/com.aspose.html.rendering.doc/docdevice.docgraphiccontext/
---
## DocDevice.DocGraphicContext class

Contient les paramètres de contrôle graphique actuels pour le DocDevice. Ces paramètres définissent le cadre global dans lequel les opérateurs graphiques s'exécutent.

```java
public class DocGraphicContext : GraphicContext
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [docGraphicContext](../../com.aspose.html.rendering.doc/docdevice.docgraphiccontext/.ctor)() | Le constructeur par défaut. |

## Propriétés

| Nom | Description |
| --- | --- |
| [characterSpacing](../../com.aspose.html.rendering/graphiccontext/characterspacing/) { get; set; } | Définit ou obtient l'espacement des caractères. |
| [fillBrush](../../com.aspose.html.rendering/graphiccontext/fillbrush/) { get; set; } | Définit ou obtient l'objet pinceau utilisé pour remplir l'intérieur des tracés. |
| [font](../../com.aspose.html.rendering/graphiccontext/font/) { get; set; } | Définit ou obtient l'objet police TrueType utilisé pour le rendu du texte. |
| [fontSize](../../com.aspose.html.rendering/graphiccontext/fontsize/) { get; set; } | Définit ou obtient la taille de la police du texte. |
| [fontStyle](../../com.aspose.html.rendering/graphiccontext/fontstyle/) { get; set; } | Définit ou obtient le style de la police du texte. |
| [lineCap](../../com.aspose.html.rendering/graphiccontext/linecap/) { get; set; } | Définit ou obtient le code spécifiant la forme des extrémités pour tout tracé ouvert qui est contourné. |
| [lineDashOffset](../../com.aspose.html.rendering/graphiccontext/linedashoffset/) { get; set; } | Définit ou obtient le décalage de phase du motif de tirets de ligne actuel. |
| [lineDashPattern](../../com.aspose.html.rendering/graphiccontext/linedashpattern/) { get; set; } | Définit ou obtient la description du motif de tirets à utiliser lorsque les tracés sont contournés. |
| [lineJoin](../../com.aspose.html.rendering/graphiccontext/linejoin/) { get; set; } | Définit ou obtient le code spécifiant la forme des jointures entre les segments connectés d'un tracé contourné. |
| [lineWidth](../../com.aspose.html.rendering/graphiccontext/linewidth/) { get; set; } | Définit ou obtient l'épaisseur des tracés à contourner. |
| [miterLimit](../../com.aspose.html.rendering/graphiccontext/miterlimit/) { get; set; } | Définit ou obtient la longueur maximale des jointures en onglet pour les tracés contournés. Ce paramètre limite la longueur des « pointes » produites lorsque des segments de ligne se rejoignent à des angles aigus. |
| [strokeBrush](../../com.aspose.html.rendering/graphiccontext/strokebrush/) { get; set; } | Définit ou obtient l'objet pinceau utilisé pour les tracés contournés. |
| [getTextInfo](../../com.aspose.html.rendering/graphiccontext/textinfo/) Obtient un objet [`TextInfo`](../../com.aspose.html.rendering/textinfo/) qui contient des informations sur le texte rendu. |
| [transformationMatrix](../../com.aspose.html.rendering.doc/docdevice.docgraphiccontext/transformationmatrix) { get; set; } | Définit ou obtient la matrice de transformation. |

## Méthodes

| Nom | Description |
| --- | --- |
| [clone](../../com.aspose.html.rendering.doc/docdevice.docgraphiccontext/clone)() | Crée une nouvelle instance d'une classe [`GraphicContext`](../../com.aspose.html.rendering/graphiccontext/) avec les mêmes valeurs de propriétés qu'une instance existante. |
| [transform](../../com.aspose.html.rendering.doc/docdevice.docgraphiccontext/transform)(IMatrix) | Modifie la matrice de transformation actuelle en multipliant par la matrice spécifiée. |

### Voir aussi

* class [GraphicContext](../../com.aspose.html.rendering/graphiccontext/)
* class [DocDevice](../docdevice/)
* package [com.aspose.html.rendering.doc](../../com.aspose.html.rendering.doc/)
* package [Aspose.HTML](../../)
