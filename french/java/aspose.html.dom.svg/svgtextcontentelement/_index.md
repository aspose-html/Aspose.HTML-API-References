---
title: "Classe SVGTextContentElement"
second_title: "Référence de l'API Aspose.HTML pour Java"
description: "com.aspose.html.dom.svg.SVGTextContentElement class. Le SVGTextContentElement est hérité par diverses interfaces liées au texte telles que SVGTextElement SVGTSpanElement SVGTRefElement SVGAltGlyphElement et SVGTextPathElement. Pour les méthodes de cette interface qui font référence à un indice de caractère ou à un nombre de caractères, ces références doivent être interprétées comme un indice d'une unité de code UTF-16 ou un nombre d'unités de code UTF-16 respectivement. Ceci est fait pour rester compatible avec DOM Level 2 Core où les méthodes de l'interface CharacterData utilisent des unités de code UTF-16 comme indices et comptes dans les données de caractères. Ainsi, par exemple, si le contenu texte d'un élément texte est un seul caractère hors du BMP tel que U10000, alors appeler getNumberOfChars sur cet élément renverra 2 puisque deux unités de code UTF-16 sont nécessaires, la paire de substituts utilisée pour représenter ce caractère unique."
type: docs

url: /fr/java/com.aspose.html.dom.svg/svgtextcontentelement/
---
## SVGTextContentElement class

L'interface SVGTextContentElement est héritée par diverses interfaces liées au texte, telles que SVGTextElement, SVGTSpanElement, SVGTRefElement, SVGAltGlyphElement et SVGTextPathElement. Pour les méthodes de cette interface qui font référence à un indice de caractère ou à un nombre de caractères, ces références doivent être interprétées comme un indice d'une unité de code UTF-16 ou un nombre d'unités de code UTF-16, respectivement. Cela garantit la cohérence avec DOM Level 2 Core, où les méthodes de l'interface CharacterData utilisent les unités de code UTF-16 comme indices et comptes dans les données de caractères. Ainsi, par exemple, si le contenu texte d'un élément ‘text’ est un seul caractère hors BMP, tel que U+10000, alors appeler getNumberOfChars sur cet élément renverra 2 puisque deux unités de code UTF-16 (la paire de substitution) sont utilisées pour représenter ce caractère.

```java
public class SVGTextContentElement : SVGGraphicsElement
```

## Propriétés

| Nom | Description |
| --- | --- |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) Une NamedNodeMap contenant les attributs de ce nœud (s'il s'agit d'un Élément) ou null sinon. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) La propriété en lecture seule baseURI de l'interface Node renvoie l'URL de base absolue du document contenant le nœud. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) Retourne le nombre actuel de nœuds d'élément qui sont enfants de cet élément. 0 si cet élément n'a aucun nœud enfant de type nodeType 1. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) La propriété en lecture seule childNodes de l'interface Node renvoie une [`NodeList`](../../com.aspose.html.collections/nodelist/) en direct des nœuds enfants de l'élément donné où le premier nœud enfant a l'index 0. Les nœuds enfants comprennent les éléments, le texte et les commentaires. |
| [getChildren](../../com.aspose.html.dom/element/children/) Retourne les éléments enfants de l'élément actuel. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) Retourne un DOMTokenList en direct qui contient les jetons obtenus à partir de l'analyse de l'attribut "class". |
| [getClassName](../../com.aspose.html.dom.svg/svgelement/classname/) Correspond à l'attribut ‘class’ de l'élément donné. |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
| [getFarthestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/farthestviewportelement/) L'élément ancêtre ‘svg’ le plus éloigné. Null si l'élément actuel est l'élément svg le plus externe. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) La propriété en lecture seule firstChild de l'interface [`Node`](../../com.aspose.html.dom/node/) renvoie le premier enfant du nœud dans l'arbre, ou null si le nœud n'a aucun enfant. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) Retourne le premier nœud d'élément enfant de cet élément. null si cet élément n'a aucun élément enfant. |
[getId]
[setId] The value of the ‘id’ attribute on the given element, or the empty String if ‘id’ is not present. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) La propriété en lecture seule lastChild de l'interface [`Node`](../../com.aspose.html.dom/node/) renvoie le dernier enfant du nœud. Si son parent est un élément, alors l'enfant est généralement un nœud d'élément, un nœud de texte ou un nœud de commentaire. Elle renvoie null s'il n'y a aucun élément enfant. |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) Retourne le dernier nœud d'élément enfant de cet élément. null si cet élément n'a aucun élément enfant. |
| [getLengthAdjust](../../com.aspose.html.dom.svg/svgtextcontentelement/lengthadjust/) Correspond à l'attribut ‘lengthAdjust’ sur l'élément donné. La valeur doit être l'une des constantes d'ajustement de longueur définies sur cette interface. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) Retourne la partie locale du nom qualifié de ce nœud. Pour les nœuds de tout type autre que ELEMENT_NODE et ATTRIBUTE_NODE ainsi que les nœuds créés avec une méthode du niveau DOM 1, comme Document.createElement(), cela renvoie toujours null. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) L'URI du package de ce nœud, ou null s'il n'est pas spécifié. |
| [getNearestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/nearestviewportelement/) L'élément qui a établi le viewport actuel. Souvent, l'élément ‘svg’ ancêtre le plus proche. Null si l'élément actuel est l'élément svg le plus externe. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) Retourne le nœud d'élément frère suivant de cet élément. null si cet élément n'a aucun nœud frère d'élément qui le suit dans l'arbre du document. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) La propriété en lecture seule nextSibling de l'interface [`Node`](../../com.aspose.html.dom/node/) renvoie le nœud immédiatement suivant celui spécifié dans les [`childNodes`](../../com.aspose.html.dom/node/childnodes/) de leur parent, ou renvoie null si le nœud spécifié est le dernier enfant de l'élément parent. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) Le nom de ce nœud, selon son type. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) Un code représentant le type de l'objet sous-jacent. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | La propriété nodeValue de l'interface [`Node `](../../com.aspose.html.dom/node/) renvoie ou définit la valeur du nœud actuel. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) La propriété en lecture seule ownerDocument de l'interface Node renvoie l'objet document de niveau supérieur du nœud. |
| [getOwnerSVGElement](../../com.aspose.html.dom.svg/svgelement/ownersvgelement/) L'élément ‘svg’ ancêtre le plus proche. Null si l'élément donné est l'élément svg le plus externe. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) La propriété en lecture seule parentElement de l'interface [`Node`](../../com.aspose.html.dom/node/) renvoie le parent [`Element`](../../com.aspose.html.dom/element/) du nœud DOM, ou null si le nœud n'a pas de parent ou si son parent n'est pas un élément DOM. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) La propriété en lecture seule parentNode de l'interface Node renvoie le parent du nœud spécifié dans l'arbre DOM. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) Le préfixe de package de ce nœud, ou null s'il n'est pas spécifié. Lorsqu'il est défini à null, le définir n'a aucun effet |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) Renvoie le nœud élément frère précédent de cet élément. null si cet élément n'a aucun nœud frère élément qui le précède dans l'arbre du document. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) La propriété en lecture seule previousSibling de l'interface [`Node`](../../com.aspose.html.dom/node/) renvoie le nœud immédiatement précédent celui spécifié dans la liste [`childNodes`](../../com.aspose.html.dom/node/firstchild/) de son parent, ou null si le nœud spécifié est le premier de cette liste. |
| [getRequiredExtensions](../../com.aspose.html.dom.svg/svggraphicselement/requiredextensions/) Correspond à l'attribut ‘requiredExtensions’ sur l'élément donné. |
| [getRequiredFeatures](../../com.aspose.html.dom.svg/svggraphicselement/requiredfeatures/) Correspond à l'attribut ‘requiredFeatures’ sur l'élément donné. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) Renvoie le shadowRoot stocké sur cet élément ou null s'il est fermé. |
| [getStyle](../../com.aspose.html.dom.svg/svgelement/style/) Correspond à l'attribut ‘style’ de l'élément donné. Si l'agent utilisateur ne prend pas en charge le style avec CSS, cet attribut doit toujours avoir la valeur null. |
| [getSystemLanguage](../../com.aspose.html.dom.svg/svggraphicselement/systemlanguage/) Correspond à l'attribut ‘systemLanguage’ sur l'élément donné. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) Le nom de l'élément. |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | Cet attribut renvoie le contenu texte de ce nœud et de ses descendants. Lorsqu'il est défini à null, le définir n'a aucun effet. Lors de la définition, tous les enfants éventuels de ce nœud sont supprimés et, si la nouvelle chaîne n'est pas vide ou null, elle est remplacée par un seul nœud Text contenant la chaîne à laquelle cet attribut est assigné. |
| [getTextLength](../../com.aspose.html.dom.svg/svgtextcontentelement/textlength/) Correspond à l'attribut ‘textLength’ sur l'élément donné. |
| [getTransform](../../com.aspose.html.dom.svg/svggraphicselement/transform/) Correspond à l'attribut ‘transform’ sur l'élément donné. |
| [getViewportElement](../../com.aspose.html.dom.svg/svgelement/viewportelement/) L'élément qui a établi le viewport actuel. Souvent, l'élément ‘svg’ ancêtre le plus proche. Null si l'élément donné est l'élément svg le plus externe. |

## Méthodes

| Nom | Description |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | La méthode addEventListener() de l'interface [`EventTarget `](../../com.aspose.html.dom/eventtarget/) configure une fonction qui sera appelée chaque fois que l'événement spécifié est délivré à la cible. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | La méthode addEventListener() de l'interface [EventTarget ](T:com.aspose.html.dom.EventTarget) configure une fonction qui sera appelée chaque fois que l'événement spécifié est livré à la cible. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | La méthode addEventListener() de l'interface [EventTarget ](T:com.aspose.html.dom.EventTarget) configure une fonction qui sera appelée chaque fois que l'événement spécifié est livré à la cible. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | La méthode appendChild() de l'interface Node ajoute un nœud à la fin de la liste des enfants d'un nœud parent spécifié. Si l'enfant fourni est une référence à un nœud existant dans le document, appendChild() le déplace de sa position actuelle vers la nouvelle position (il n'est pas nécessaire de supprimer le nœud de son nœud parent avant de l'ajouter à un autre nœud). |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | Crée une racine d'ombre et l'attache à l'élément actuel. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | La méthode cloneNode() de l'interface Node renvoie un duplicata du nœud sur lequel cette méthode a été appelée. Son paramètre détermine si le sous‑arbre contenu dans un nœud est également cloné ou non. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | La méthode cloneNode() de l'interface Node renvoie un duplicata du nœud sur lequel cette méthode a été appelée. Son paramètre détermine si le sous‑arbre contenu dans un nœud est également cloné ou non. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Déclenche un Event sur le [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) spécifié, (synchroniquement) en invoquant les EventListeners concernés dans l'ordre approprié. Les règles normales de traitement des événements (y compris les phases de capture et de bouillonnement optionnelles) s'appliquent également aux événements déclenchés manuellement avec [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Effectue les tâches définies par l'application associées à la libération, la remise ou la réinitialisation des ressources non gérées. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | Récupère la valeur d'un attribut par son nom. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | Renvoie les noms d'attributs de l'élément sous forme de tableau de chaînes. Si l'élément n'a aucun attribut, il renvoie un tableau vide. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | Récupère un nœud d'attribut par son nom. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | Récupère un nœud Attr par nom local et URI de package. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | Récupère la valeur d'un attribut par nom local et URI de package. |
| [getBBox](../../com.aspose.html.dom.svg/svggraphicselement/getbbox/)() | Renvoie la boîte englobante précise dans l'espace utilisateur actuel (c’est‑à‑dire après l'application de l'attribut ‘transform’, le cas échéant) sur la géométrie de tous les éléments graphiques contenus, excluant le tracé, le découpage, le masquage et les effets de filtre). Notez que getBBox doit renvoyer la boîte englobante réelle au moment où la méthode est appelée, même si l'élément n'a pas encore été rendu. |
| [getComputedTextLength](../../com.aspose.html.dom.svg/svgtextcontentelement/getcomputedtextlength/)() | La somme totale de toutes les valeurs d'avance provenant du rendu de tous les caractères de cet élément, y compris la valeur d'avance sur les glyphes (horizontale ou verticale), l'effet des propriétés ‘kerning’, ‘letter-spacing’ et ‘word-spacing’ ainsi que les ajustements dus aux attributs ‘dx’ et ‘dy’ sur les éléments ‘tspan’. Pour les environnements sans rendu, l'agent utilisateur doit faire des hypothèses raisonnables sur les métriques des glyphes. |
| [getCTM](../../com.aspose.html.dom.svg/svggraphicselement/getctm/)() | Renvoie la matrice de transformation des unités utilisateur actuelles (c’est‑à‑dire après l'application de l'attribut ‘transform’, le cas échéant) vers le système de coordonnées du viewport pour le nearestViewportElement. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | Renvoie l'objet [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) contenant tous les éléments à l'intérieur de [`element`](../../com.aspose.html.dom/element/) qui possèdent toutes les classes spécifiées dans l'argument. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | Renvoie l'objet [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) contenant tous les [`elements`](../../com.aspose.html.dom/element/) avec un nom de balise donné, dans l'ordre du document. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | Renvoie l'objet [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) contenant tous les [`elements`](../../com.aspose.html.dom/element/) avec un nom local et une chaîne d'URI de package donnés, dans l'ordre du document. |
| [getNumberOfChars](../../com.aspose.html.dom.svg/svgtextcontentelement/getnumberofchars/)() | Renvoie le nombre total de caractères disponibles pour le rendu dans l'élément actuel, incluant les caractères référencés par la référence ‘tref’, qu'ils soient rendus ou non. En pratique, cela équivaut à la longueur de l'attribut Node::textContent du DOM Niveau 3 Core ([DOM3], section 1.4), si cet attribut développe également les éléments ‘tref’. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Cette méthode est utilisée pour récupérer l'objet ECMAScript. |
| [getScreenCTM](../../com.aspose.html.dom.svg/svggraphicselement/getscreenctm/)() | Renvoie la matrice de transformation des unités utilisateur actuelles (c’est‑à‑dire après l'application de l'attribut ‘transform’, le cas échéant) vers la notion de "pixel" du parent de l'agent utilisateur. Pour les appareils d'affichage, cela représente idéalement un pixel physique d'écran. Pour d'autres appareils ou environnements où la taille physique des pixels n'est pas connue, un algorithme similaire à la définition CSS2 d'un "pixel" peut être utilisé à la place. Notez que null est renvoyé si cet élément n'est pas intégré à l'arbre du document. Cette méthode aurait pu être nommée plus justement getClientCTM, mais le nom getScreenCTM est conservé pour des raisons historiques. |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | Renvoie true lorsqu'un attribut avec le nom donné est spécifié sur cet élément ou possède une valeur par défaut, sinon false. |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | Renvoie true lorsqu'un attribut avec le nom local et l'URI de package donnés est spécifié sur cet élément ou possède une valeur par défaut, sinon false. |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | Renvoie si ce nœud (s'il s'agit d'un élément) possède des attributs. |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | La méthode hasChildNodes() de l'interface Node renvoie une valeur booléenne indiquant si le [`Node`](../../com.aspose.html.dom/node/) donné possède des nœuds enfants ou non. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | La méthode insertBefore() de l'interface Node insère un nœud avant un nœud de référence en tant qu'enfant d'un nœud parent spécifié. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | La méthode isDefaultNamespace() de l'interface Node accepte un URI de package en argument. Elle renvoie une valeur booléenne qui est true si le package est le package par défaut sur le nœud donné et false sinon. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | La méthode isEqualNode() de l'interface [`Node`](../../com.aspose.html.dom/node/) teste si deux nœuds sont égaux. Deux nœuds sont égaux lorsqu'ils ont le même type, les mêmes caractéristiques définissant (pour les éléments, cela inclut leur ID, le nombre d'enfants, etc.), leurs attributs correspondent, etc. L'ensemble spécifique de points de données qui doivent correspondre varie selon les types des nœuds. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | La méthode isSameNode() de l'interface Node est un alias hérité de l'opérateur d'égalité stricte ===. Autrement dit, elle teste si deux nœuds sont identiques (en d'autres termes, s'ils font référence au même objet). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | La méthode lookupNamespaceURI() de l'interface Node prend un préfixe en paramètre et renvoie l'URI de package qui lui est associé sur le nœud donné si trouvé (et null sinon). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | La méthode lookupPrefix() de l'interface Node renvoie une String contenant le préfixe pour un URI de package donné, si présent, et null sinon. Lorsque plusieurs préfixes sont possibles, le premier préfixe est renvoyé. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Place tous les nœuds [`Text`](../../com.aspose.html.dom/text/) à la profondeur maximale du sous‑arbre sous ce Node, y compris les nœuds d'attribut, dans une forme « normale » où seule la structure (par ex., [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), et [`entity references`](../../com.aspose.html.dom/entityreference/)) sépare les nœuds [`Text`](../../com.aspose.html.dom/text/), c’est‑à‑dire qu’il n’y a ni nœuds Text adjacents ni nœuds Text vides. Cela peut être utilisé pour garantir que la vue DOM d’un document est identique à celle obtenue après l’avoir enregistré et rechargé, et est utile lorsque des opérations (telles que les recherches XPointer [XPointer]) qui dépendent d’une structure d’arbre de document particulière doivent être utilisées. Si le paramètre "normalize-characters" de l’objet [`DOMConfiguration`](../../com.aspose.html/configuration/) attaché au [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) est vrai, cette méthode normalisera également complètement les caractères des nœuds Text. |
| [querySelector](../../com.aspose.html.dom/element/queryselector/)(String) | Renvoie le premier Element du document qui correspond au sélecteur |
| [querySelectorAll](../../com.aspose.html.dom/element/queryselectorall/)(String) | Renvoie une NodeList de tous les Elements du document qui correspondent au sélecteur |
| [remove](../../com.aspose.html.dom/element/remove/)() | Supprime cette instance. |
| [removeAttribute](../../com.aspose.html.dom/element/removeattribute/)(String) | Supprime un attribut par son nom. |
| [removeAttributeNode](../../com.aspose.html.dom/element/removeattributenode/)(Attr) | Supprime le nœud d'attribut spécifié. |
| [removeAttributeNS](../../com.aspose.html.dom/element/removeattributens/)(String, String) | Supprime un attribut par son nom local et l'URI du package. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | La méthode removeChild() de l'interface Node supprime un nœud enfant du DOM et renvoie le nœud supprimé. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Cette méthode permet de supprimer des écouteurs d'événements de la cible d'événement. Si un écouteur est retiré d'une cible pendant qu'il traite un événement, il ne sera pas déclenché par les actions en cours. Les écouteurs d'événements ne peuvent jamais être invoqués après avoir été supprimés. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Cette méthode permet de supprimer des écouteurs d'événements de la cible d'événement. Si un écouteur est retiré d'une cible pendant qu'il traite un événement, il ne sera pas déclenché par les actions en cours. Les écouteurs d'événements ne peuvent jamais être invoqués après avoir été supprimés. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Cette méthode permet de supprimer des écouteurs d'événements de la cible d'événement. Si un écouteur est retiré d'une cible pendant qu'il traite un événement, il ne sera pas déclenché par les actions en cours. Les écouteurs d'événements ne peuvent jamais être invoqués après avoir été supprimés. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Remplace le nœud enfant oldChild par newChild dans la liste des enfants, et renvoie le nœud oldChild. Si newChild est un objet [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/), oldChild est remplacé par tous les enfants du [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/), qui sont insérés dans le même ordre. Si newChild est déjà présent dans l'arbre, il est d'abord supprimé. |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | Ajoute un nouvel attribut. Si un attribut portant ce nom est déjà présent dans l'élément, sa valeur est remplacée par celle du paramètre value. |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | Ajoute un nouveau nœud d'attribut. Si un attribut portant ce nom (nodeName) est déjà présent dans l'élément, il est remplacé par le nouveau. |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | Ajoute un nouvel attribut. Si un attribut portant ce nom local et cet URI de package est déjà présent dans l'élément, il est remplacé par le nouveau. |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | Ajoute un nouvel attribut. Si un attribut avec le même nom local et le même URI de package est déjà présent sur l'élément, son préfixe est remplacé par la partie préfixe du qualifiedName, et sa valeur est remplacée par le paramètre value. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | Si le paramètre force n'est pas fourni, il « bascule » qualifiedName, le supprimant s'il est présent et l'ajoutant s'il ne l'est pas. Si force est vrai, il ajoute qualifiedName. Si force est faux, il supprime qualifiedName. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | Si le paramètre force n'est pas fourni, il « bascule » qualifiedName, le supprimant s'il est présent et l'ajoutant s'il ne l'est pas. Si force est vrai, il ajoute qualifiedName. Si force est faux, il supprime qualifiedName. |
| [toString](../../com.aspose.html.dom/node/toString/)() | Renvoie une chaîne qui représente cette instance. |

## Champs

| Nom | Description |
| --- | --- |
| const [LENGTHADJUST_SPACING](../../com.aspose.html.dom.svg/svgtextcontentelement/lengthadjust_spacing/) | Correspond à la valeur 'spacing'. |
| const [LENGTHADJUST_SPACINGANDGLYPHS](../../com.aspose.html.dom.svg/svgtextcontentelement/lengthadjust_spacingandglyphs/) | Correspond à la valeur 'spacingAndGlyphs'. |
| const [LENGTHADJUST_UNKNOWN](../../com.aspose.html.dom.svg/svgtextcontentelement/lengthadjust_unknown/) | L'énumération a été définie sur une valeur qui n'est pas l'un des types prédéfinis. Il est invalide de tenter de définir une nouvelle valeur de ce type ou de tenter de changer une valeur existante vers ce type. |

### Voir aussi

* class [SVGElement](../svgelement/)
* class [SVGGraphicsElement](../svggraphicselement/)
* package [com.aspose.html.dom.svg](../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../)
