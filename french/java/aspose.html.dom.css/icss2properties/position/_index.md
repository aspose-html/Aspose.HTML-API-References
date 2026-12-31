---
title: "ICSS2Properties.Position"
second_title: "Référence de l'API Aspose.HTML pour Java"
description: "Propriété ICSS2Properties. Les valeurs de cette propriété ont les significations suivantes"
type: docs

url: /fr/java/com.aspose.html.dom.css/icss2properties/position/
---
## ICSS2Properties.Position property

Les valeurs de cette propriété ont les significations suivantes :

static - La boîte est une boîte normale, disposée selon le [flux normal](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#normal-flow). Les propriétés ['left'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-left) et ['top'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-top) ne s'appliquent pas.relative - La position de la boîte est calculée selon le [flux normal](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#normal-flow) (cela s'appelle la position dans le flux normal). Ensuite la boîte est décalée [relatif](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#relative-positioning) par rapport à sa position normale. Lorsqu'une boîte B est positionnée relativement, la position de la boîte suivante est calculée comme si B n'était pas décalée.absolute - La position de la boîte (et éventuellement sa taille) est spécifiée avec les propriétés ['left'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-left), ['right'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-right), ['top'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-top) et ['bottom'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-bottom). Ces propriétés spécifient des décalages par rapport au [bloc conteneur](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#containing-block) de la boîte. Les boîtes positionnées absolument sont retirées du flux normal. Cela signifie qu'elles n'ont aucun impact sur la mise en page des frères et sœurs suivants. De plus, bien que les boîtes [absolument positionnées](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#absolutely-positioned) aient des marges, elles ne [s'effondrent](https://www.w3.org/TR/1998/REC-CSS2-19980512/box.html#collapsing-margins) avec aucune autre marge.fixed - La position de la boîte est calculée selon le modèle 'absolute', mais en plus, la boîte est [fixe](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#fixed-positioning) par rapport à une référence. Dans le cas des [médias continus](https://www.w3.org/TR/1998/REC-CSS2-19980512/media.html#continuous-media-group), la boîte est fixe par rapport à la [fenêtre d'affichage](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#viewport) (et ne bouge pas lors du défilement). Dans le cas des [médias paginés](https://www.w3.org/TR/1998/REC-CSS2-19980512/media.html#paged-media-group), la boîte est fixe par rapport à la page, même si cette page est vue à travers une [fenêtre d'affichage](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#viewport) (dans le cas d'un aperçu avant impression, par exemple). Les auteurs peuvent souhaiter spécifier 'fixed' de manière dépendante du média.

```java
public String Position { get; set; }
```

### Valeur de retour

propriété position

### Voir aussi

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
