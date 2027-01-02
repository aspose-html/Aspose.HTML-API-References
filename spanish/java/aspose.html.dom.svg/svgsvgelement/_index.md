---
title: "SVGSVGElement Clase"
second_title: "Referencia de la API de Aspose.HTML para Java"
description: "com.aspose.html.dom.svg.SVGSVGElement class. Una definición clave de interfaz es la interfaz SVGSVGElement, que es la interfaz que corresponde al elemento svg. Esta interfaz contiene varios métodos utilitarios diversos y de uso frecuente, como operaciones de matrices y la capacidad de controlar el tiempo de redibujado en dispositivos de renderizado visual."
type: docs

url: /es/java/com.aspose.html.dom.svg/svgsvgelement/
---
## SVGSVGElement class

Una definición de interfaz clave es la interfaz SVGSVGElement, que es la interfaz que corresponde al elemento ‘svg’. Esta interfaz contiene varios métodos utilitarios diversos y de uso frecuente, como operaciones de matrices y la capacidad de controlar el tiempo de redibujado en dispositivos de renderizado visual.

```java
public class SVGSVGElement : SVGGraphicsElement, IDocumentEvent, ISVGFitToViewBox, ISVGZoomAndPan
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [getAttributes](../../com.aspose.html.dom/element/attributes/) Un NamedNodeMap que contiene los atributos de este nodo (si es un Element) o null en caso contrario. |
| [getBaseURI](../../com.aspose.html.dom/node/baseuri/) La propiedad de solo lectura baseURI de la interfaz Node devuelve la URL base absoluta del documento que contiene el nodo. |
| [getChildElementCount](../../com.aspose.html.dom/element/childelementcount/) Devuelve el número actual de nodos de elemento que son hijos de este elemento. 0 si este elemento no tiene nodos hijos de tipo nodeType 1. |
| [getChildNodes](../../com.aspose.html.dom/node/childnodes/) La propiedad de solo lectura childNodes de la interfaz Node devuelve una [`NodeList`](../../com.aspose.html.collections/nodelist/) en vivo de los nodos hijos del elemento dado, donde el primer nodo hijo tiene el índice 0. Los nodos hijos incluyen elementos, texto y comentarios. |
| [getChildren](../../com.aspose.html.dom/element/children/) Devuelve los elementos hijos del elemento actual. |
| [getClassList](../../com.aspose.html.dom/element/classlist/) Devuelve una DOMTokenList en vivo que contiene los tokens obtenidos al analizar el atributo "class". |
| [getClassName](../../com.aspose.html.dom.svg/svgelement/classname/) Corresponde al atributo ‘class’ del elemento dado. |
[getClassName]
[setClassName] The class attribute of the element. This attribute has been renamed due to conflicts with the "class" keyword exposed by many languages. See the class attribute definition in HTML 4.01. |
[getCurrentScale]
[setCurrentScale] On an outermost svg element, this attribute indicates the current scale factor relative to the initial view to take into account user magnification and panning operations, as described under Magnification and panning. DOM attributes currentScale and currentTranslate are equivalent to the 2x3 matrix [a b c d e f] = [currentScale 0 0 currentScale currentTranslate.x currentTranslate.y]. If "magnification" is enabled (i.e., zoomAndPan="magnify"), then the effect is as if an extra transformation were placed at the outermost level on the SVG document fragment (i.e., outside the outermost svg element). When accessed on an ‘svg’ element that is not an outermost svg element, it is undefined what behavior this attribute has. |
| [getCurrentTranslate](../../com.aspose.html.dom.svg/svgsvgelement/currenttranslate/) En un elemento svg externo, el factor de traducción correspondiente que tiene en cuenta la \"magnificación\" del usuario. Cuando se accede a un elemento ‘svg’ que no es el svg externo, es indefinido qué comportamiento tiene este atributo. |
| [getFarthestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/farthestviewportelement/) El elemento ancestro ‘svg’ más lejano. Nulo si el elemento actual es el elemento svg más externo. |
| [getFirstChild](../../com.aspose.html.dom/node/firstchild/) La propiedad de solo lectura firstChild de la interfaz [`Node`](../../com.aspose.html.dom/node/) devuelve el primer hijo del nodo en el árbol, o null si el nodo no tiene hijos. |
| [getFirstElementChild](../../com.aspose.html.dom/element/firstelementchild/) Devuelve el primer nodo elemento hijo de este elemento. null si este elemento no tiene elementos hijos. |
| [getHeight](../../com.aspose.html.dom.svg/svgsvgelement/height/) Corresponde al atributo ‘height’ en el elemento ‘svg’ dado. |
[getId]
[setId] The value of the ‘id’ attribute on the given element, or the empty String if ‘id’ is not present. |
[getInnerHTML]
[setInnerHTML] Returns a fragment of HTML or XML that represents the element's contents. Can be set, to replace the contents of the element with nodes parsed from the given String. |
| [getLastChild](../../com.aspose.html.dom/node/lastchild/) La propiedad de solo lectura lastChild de la interfaz [`Node`](../../com.aspose.html.dom/node/) devuelve el último hijo del nodo. Si su padre es un elemento, entonces el hijo suele ser un nodo de elemento, un nodo de texto o un nodo de comentario. Devuelve null si no hay elementos hijos |
| [getLastElementChild](../../com.aspose.html.dom/element/lastelementchild/) Devuelve el último nodo elemento hijo de este elemento. null si este elemento no tiene elementos hijos. |
| [getLocalName](../../com.aspose.html.dom/element/localname/) Devuelve la parte local del nombre calificado de este nodo. Para nodos de cualquier tipo que no sea ELEMENT_NODE o ATTRIBUTE_NODE y nodos creados con un método del DOM Level 1, como Document.createElement(), esto siempre es null. |
| [getNamespaceURI](../../com.aspose.html.dom/element/packageuri/) El URI del paquete de este nodo, o null si no está especificado. |
| [getNearestViewportElement](../../com.aspose.html.dom.svg/svggraphicselement/nearestviewportelement/) El elemento que estableció la ventana gráfica actual. A menudo, el elemento ‘svg’ ancestro más cercano. Nulo si el elemento actual es el elemento svg más externo. |
| [getNextElementSibling](../../com.aspose.html.dom/element/nextelementsibling/) Devuelve el siguiente nodo elemento hermano de este elemento. null si este elemento no tiene nodos hermanos de elemento que lo sigan en el árbol del documento. |
| [getNextSibling](../../com.aspose.html.dom/node/nextsibling/) La propiedad de solo lectura nextSibling de la interfaz [`Node`](../../com.aspose.html.dom/node/) devuelve el nodo que sigue inmediatamente al especificado en los [`childNodes`](../../com.aspose.html.dom/node/childnodes/) de su padre, o devuelve null si el nodo especificado es el último hijo del elemento padre. |
| [getNodeName](../../com.aspose.html.dom/element/nodename/) El nombre de este nodo, dependiendo de su tipo. |
| [getNodeType](../../com.aspose.html.dom/element/nodetype/) Un código que representa el tipo del objeto subyacente. |
| [nodeValue](../../com.aspose.html.dom/node/nodevalue/) { get; set; } | La propiedad nodeValue de la interfaz [`Node `](../../com.aspose.html.dom/node/) devuelve o establece el valor del nodo actual. |
[getOuterHTML]
[setOuterHTML] Returns a fragment of HTML or XML that represents the element and its contents. Can be set, to replace the element with nodes parsed from the given String. |
| [getOwnerDocument](../../com.aspose.html.dom/node/ownerdocument/) La propiedad de solo lectura ownerDocument de la interfaz Node devuelve el objeto de documento de nivel superior del nodo. |
| [getOwnerSVGElement](../../com.aspose.html.dom.svg/svgelement/ownersvgelement/) El elemento ‘svg’ ancestro más cercano. Null si el elemento dado es el elemento svg más externo. |
| [getParentElement](../../com.aspose.html.dom/node/parentelement/) La propiedad de solo lectura parentElement de la interfaz [`Node`](../../com.aspose.html.dom/node/) devuelve el [`Element`](../../com.aspose.html.dom/element/) padre del nodo DOM, o null si el nodo no tiene padre o su padre no es un Element del DOM. |
| [getParentNode](../../com.aspose.html.dom/node/parentnode/) La propiedad de solo lectura parentNode de la interfaz Node devuelve el padre del nodo especificado en el árbol DOM. |
| [getPrefix](../../com.aspose.html.dom/element/prefix/) El prefijo de paquete de este nodo, o null si no está especificado. Cuando se define como null, establecerlo no tiene efecto. |
| [getPreserveAspectRatio](../../com.aspose.html.dom.svg/svgsvgelement/preserveaspectratio/) Corresponde al atributo ‘preserveAspectRatio’ en el elemento dado. |
| [getPreviousElementSibling](../../com.aspose.html.dom/element/previouselementsibling/) Devuelve el nodo elemento hermano anterior de este elemento. null si este elemento no tiene nodos hermanos de elemento que lo precedan en el árbol del documento. |
| [getPreviousSibling](../../com.aspose.html.dom/node/previoussibling/) La propiedad de solo lectura previousSibling de la interfaz [`Node`](../../com.aspose.html.dom/node/) devuelve el nodo que precede inmediatamente al especificado en la lista de [`childNodes`](../../com.aspose.html.dom/node/firstchild/) de su padre, o null si el nodo especificado es el primero en esa lista. |
| [getRequiredExtensions](../../com.aspose.html.dom.svg/svggraphicselement/requiredextensions/) Corresponde al atributo ‘requiredExtensions’ en el elemento dado. |
| [getRequiredFeatures](../../com.aspose.html.dom.svg/svggraphicselement/requiredfeatures/) Corresponde al atributo ‘requiredFeatures’ en el elemento dado. |
| [getShadowRoot](../../com.aspose.html.dom/element/shadowroot/) Devuelve shadowRoot almacenado en este elemento o null si está cerrado. |
| [getStyle](../../com.aspose.html.dom.svg/svgelement/style/) Corresponde al atributo ‘style’ del elemento dado. Si el agente de usuario no soporta estilos con CSS, entonces este atributo siempre debe tener el valor null. |
| [getSystemLanguage](../../com.aspose.html.dom.svg/svggraphicselement/systemlanguage/) Corresponde al atributo ‘systemLanguage’ en el elemento dado. |
| [getTagName](../../com.aspose.html.dom/element/tagname/) El nombre del elemento. |
| [textContent](../../com.aspose.html.dom/element/textcontent/) { get; set; } | Este atributo devuelve el contenido de texto de este nodo y sus descendientes. Cuando se define como null, establecerlo no tiene efecto. Al establecerlo, cualquier hijo posible que pueda tener este nodo se elimina y, si la nueva cadena no está vacía o es null, se reemplaza por un único nodo Text que contiene la cadena a la que se establece este atributo. |
| [getTransform](../../com.aspose.html.dom.svg/svggraphicselement/transform/) Corresponde al atributo ‘transform’ en el elemento dado. |
| [getViewBox](../../com.aspose.html.dom.svg/svgsvgelement/viewbox/) Corresponde al atributo ‘viewBox’ en el elemento dado. |
| [getViewportElement](../../com.aspose.html.dom.svg/svgelement/viewportelement/) El elemento que estableció la ventana gráfica actual. A menudo, el elemento ‘svg’ ancestro más cercano. Null si el elemento dado es el elemento svg más externo. |
| [getWidth](../../com.aspose.html.dom.svg/svgsvgelement/width/) Corresponde al atributo ‘width’ en el elemento ‘svg’ dado. |
| [X](../../com.aspose.html.dom.svg/svgsvgelement/x/) { get; } | Corresponde al atributo ‘x’ en el elemento ‘svg’ dado. |
| [Y](../../com.aspose.html.dom.svg/svgsvgelement/y/) { get; } | Corresponde al atributo ‘y’ en el elemento ‘svg’ dado. |
[getZoomAndPan]
[setZoomAndPan] Corresponds to attribute ‘zoomAndPan’ on the given element. The value must be one of the SVG_ZOOMANDPAN_* constants defined on this interface. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener) | El método addEventListener() de la interfaz [`EventTarget `](../../com.aspose.html.dom/eventtarget/) configura una función que será llamada siempre que el evento especificado se entregue al objetivo. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, DOMEventHandler, bool) | El método addEventListener() de la interfaz [EventTarget ](T:com.aspose.html.dom.EventTarget) configura una función que será llamada cada vez que el evento especificado se entregue al objetivo. |
| [addEventListener](../../com.aspose.html.dom/eventtarget/addeventlistener/)(String, IEventListener, bool) | El método addEventListener() de la interfaz [EventTarget ](T:com.aspose.html.dom.EventTarget) configura una función que será llamada cada vez que el evento especificado se entregue al objetivo. |
| [animationsPaused](../../com.aspose.html.dom.svg/svgsvgelement/animationspaused/)() | Devuelve true si este fragmento de documento SVG está en estado pausado. |
| [appendChild](../../com.aspose.html.dom/node/appendchild/)(Node) | El método appendChild() de la interfaz Node agrega un nodo al final de la lista de hijos de un nodo padre especificado. Si el hijo proporcionado es una referencia a un nodo existente en el documento, appendChild() lo mueve de su posición actual a la nueva posición (no es necesario eliminar el nodo de su nodo padre antes de añadirlo a otro nodo). |
| [attachShadow](../../com.aspose.html.dom/element/attachshadow/)(ShadowRootMode) | Crea una raíz sombra y la adjunta al elemento actual. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)() | El método cloneNode() de la interfaz Node devuelve un duplicado del nodo sobre el cual se llamó este método. Su parámetro controla si el subárbol contenido en un nodo también se clona o no. |
| [cloneNode](../../com.aspose.html.dom/node/clonenode/)(bool) | El método cloneNode() de la interfaz Node devuelve un duplicado del nodo sobre el cual se llamó este método. Su parámetro controla si el subárbol contenido en un nodo también se clona o no. |
| [createEvent](../../com.aspose.html.dom.svg/svgsvgelement/createevent/)(String) | Crea un [`Event`](../../com.aspose.html.dom.events/event/) de un tipo compatible con la implementación. |
| [createSVGAngle](../../com.aspose.html.dom.svg/svgsvgelement/createsvgangle/)() | Crea un objeto SVGAngle fuera de cualquier árbol de documentos. El objeto se inicializa con el valor 0 grados (sin unidades). |
| [createSVGLength](../../com.aspose.html.dom.svg/svgsvgelement/createsvglength/)() | Crea un objeto SVGLength fuera de cualquier árbol de documentos. El objeto se inicializa con el valor de 0 unidades de usuario. |
| [createSVGMatrix](../../com.aspose.html.dom.svg/svgsvgelement/createsvgmatrix/)() | Crea un objeto SVGMatrix fuera de cualquier árbol de documentos. El objeto se inicializa con la matriz identidad. |
| [createSVGNumber](../../com.aspose.html.dom.svg/svgsvgelement/createsvgnumber/)() | Crea un objeto SVGNumber fuera de cualquier árbol de documentos. El objeto se inicializa con un valor de cero. |
| [createSVGPoint](../../com.aspose.html.dom.svg/svgsvgelement/createsvgpoint/)() | Crea un objeto SVGPoint fuera de cualquier árbol de documentos. El objeto se inicializa en el punto (0,0) del sistema de coordenadas del usuario. |
| [createSVGRect](../../com.aspose.html.dom.svg/svgsvgelement/createsvgrect/)() | Crea un objeto SVGRect fuera de cualquier árbol de documentos. El objeto se inicializa de modo que todos los valores se establecen en 0 unidades de usuario. |
| [createSVGTransform](../../com.aspose.html.dom.svg/svgsvgelement/createsvgtransform/)() | Crea un objeto SVGTransform fuera de cualquier árbol de documentos. El objeto se inicializa con una transformación de matriz identidad (SVG_TRANSFORM_MATRIX). |
| [createSVGTransformFromMatrix](../../com.aspose.html.dom.svg/svgsvgelement/createsvgtransformfrommatrix/)(SVGMatrix) | Crea un objeto SVGTransform fuera de cualquier árbol de documentos. El objeto se inicializa con la transformación de matriz proporcionada (es decir, SVG_TRANSFORM_MATRIX). Los valores de la matriz de parámetro se copian, el parámetro matrix no se adopta como SVGTransform::matrix. |
| [dispatchEvent](../../com.aspose.html.dom/eventtarget/dispatchevent/)(Event) | Envía un Event al [`EventTarget`](../../com.aspose.html.dom.events/ieventtarget/) especificado, (de forma sincrónica) invocando los EventListeners afectados en el orden apropiado. Las reglas normales de procesamiento de eventos (incluyendo la fase de captura y la fase de burbujeo opcional) también se aplican a los eventos enviados manualmente con [`dispatchEvent()`](../../com.aspose.html.dom.events/ieventtarget/dispatchevent/). |
| [dispose](../../com.aspose.html.dom/eventtarget/dispose/)() | Realiza tareas definidas por la aplicación asociadas con la liberación, el descarte o el reinicio de recursos no administrados. |
| [getAttribute](../../com.aspose.html.dom/element/getattribute/)(String) | Obtiene el valor de un atributo por nombre. |
| [getAttributeNames](../../com.aspose.html.dom/element/getattributenames/)() | Devuelve los nombres de los atributos del elemento como una matriz de cadenas. Si el elemento no tiene atributos, devuelve una matriz vacía. |
| [getAttributeNode](../../com.aspose.html.dom/element/getattributenode/)(String) | Obtiene un nodo de atributo por nombre. |
| [getAttributeNodeNS](../../com.aspose.html.dom/element/getattributenodens/)(String, String) | Obtiene un nodo Attr por nombre local y URI del paquete. |
| [getAttributeNS](../../com.aspose.html.dom/element/getattributens/)(String, String) | Obtiene el valor de un atributo por nombre local y URI del paquete. |
| [getBBox](../../com.aspose.html.dom.svg/svggraphicselement/getbbox/)() | Devuelve el cuadro delimitador ajustado en el espacio de usuario actual (es decir, después de aplicar el atributo ‘transform’, si lo hay) sobre la geometría de todos los elementos gráficos contenidos, excluyendo trazado, recorte, enmascarado y efectos de filtro). Tenga en cuenta que getBBox debe devolver el cuadro delimitador real en el momento en que se llamó al método, incluso si el elemento aún no se ha renderizado. |
| [getCTM](../../com.aspose.html.dom.svg/svggraphicselement/getctm/)() | Devuelve la matriz de transformación desde las unidades de usuario actuales (es decir, después de aplicar el atributo ‘transform’, si lo hay) al sistema de coordenadas de la ventana gráfica para el nearestViewportElement. |
| [getCurrentTime](../../com.aspose.html.dom.svg/svgsvgelement/getcurrenttime/)() | Devuelve el tiempo actual en segundos relativo al tiempo de inicio del fragmento de documento SVG actual. Si getCurrentTime se llama antes de que la línea de tiempo del documento haya comenzado (por ejemplo, mediante un script que se ejecuta en un elemento ‘script’ antes de que se despache el evento SVGLoad del documento), entonces se devuelve 0. |
| [getElementById](../../com.aspose.html.dom.svg/svgsvgelement/getelementbyid/)(String) | Busca en este fragmento de documento SVG (es decir, la búsqueda se restringe a un subconjunto del árbol del documento) un Element cuyo id es proporcionado por elementId. Si se encuentra un Element, se devuelve ese Element. Si no existe tal elemento, devuelve null. El comportamiento no está definido si más de un elemento tiene este id. |
| [getElementsByClassName](../../com.aspose.html.dom/element/getelementsbyclassname/)(String) | Devuelve un objeto [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) que contiene todos los elementos dentro de [`element`](../../com.aspose.html.dom/element/) que tienen todas las clases especificadas en el argumento. |
| [getElementsByTagName](../../com.aspose.html.dom/element/getelementsbytagname/)(String) | Devuelve un objeto [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) que contiene todos los [`elements`](../../com.aspose.html.dom/element/) con un nombre de etiqueta dado, en orden del documento. |
| [getElementsByTagNameNS](../../com.aspose.html.dom/element/getelementsbytagnamens/)(String, String) | Devuelve un objeto [`HTMLCollection`](../../com.aspose.html.collections/htmlcollection/) que contiene todos los [`elements`](../../com.aspose.html.dom/element/) con un nombre local y una cadena URI del paquete dados, en orden del documento. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Este método se utiliza para recuperar el objeto ECMAScript. |
| [getScreenCTM](../../com.aspose.html.dom.svg/svggraphicselement/getscreenctm/)() | Devuelve la matriz de transformación desde las unidades de usuario actuales (es decir, después de aplicar el atributo ‘transform’, si lo hay) al aviso del agente de usuario padre de un "pixel". Para dispositivos de visualización, idealmente esto representa un píxel físico de pantalla. Para otros dispositivos o entornos donde no se conocen los tamaños físicos de los píxeles, se puede usar un algoritmo similar a la definición CSS2 de un "pixel". Tenga en cuenta que se devuelve null si este elemento no está conectado al árbol del documento. Este método habría sido más apropiadamente llamado getClientCTM, pero se mantiene el nombre getScreenCTM por razones históricas. |
| [hasAttribute](../../com.aspose.html.dom/element/hasattribute/)(String) | Devuelve true cuando un atributo con un nombre dado está especificado en este elemento o tiene un valor predeterminado, false en caso contrario. |
| [hasAttributeNS](../../com.aspose.html.dom/element/hasattributens/)(String, String) | Devuelve true cuando un atributo con un nombre local y URI del paquete dados está especificado en este elemento o tiene un valor predeterminado, false en caso contrario. |
| [hasAttributes](../../com.aspose.html.dom/element/hasattributes/)() | Devuelve si este nodo (si es un elemento) tiene algún atributo |
| [hasChildNodes](../../com.aspose.html.dom/node/haschildnodes/)() | El método hasChildNodes() de la interfaz Node devuelve un valor booleano que indica si el [`Node`](../../com.aspose.html.dom/node/) dado tiene nodos hijos o no. |
| [insertBefore](../../com.aspose.html.dom/node/insertbefore/)(Node, Node) | El método insertBefore() de la interfaz Node inserta un nodo antes de un nodo de referencia como hijo de un nodo padre especificado. |
| [isDefaultNamespace](../../com.aspose.html.dom/node/isdefaultpackage/)(String) | El método isDefaultNamespace() de la interfaz Node acepta una URI de paquete como argumento. Devuelve un valor booleano que es true si el paquete es el paquete predeterminado en el nodo dado y false en caso contrario. |
| [isEqualNode](../../com.aspose.html.dom/node/isequalnode/)(Node) | El método isEqualNode() de la interfaz [`Node`](../../com.aspose.html.dom/node/) verifica si dos nodos son iguales. Dos nodos son iguales cuando tienen el mismo tipo, características definitorias (para los elementos, esto sería su ID, número de hijos, etc.), sus atributos coinciden, y así sucesivamente. El conjunto específico de datos que deben coincidir varía según los tipos de los nodos. |
| [isSameNode](../../com.aspose.html.dom/node/issamenode/)(Node) | El método isSameNode() de la interfaz Node es un alias heredado del operador de igualdad estricta ===. Es decir, verifica si dos nodos son el mismo (en otras palabras, si hacen referencia al mismo objeto). |
| [lookupNamespaceURI](../../com.aspose.html.dom/node/lookuppackageuri/)(String) | El método lookupNamespaceURI() de la interfaz Node recibe un prefijo como parámetro y devuelve la URI del paquete asociada a él en el nodo dado si se encuentra (y null si no). |
| [lookupPrefix](../../com.aspose.html.dom/node/lookupprefix/)(String) | El método lookupPrefix() de la interfaz Node devuelve una cadena (String) que contiene el prefijo para una URI de paquete dada, si está presente, y null si no lo está. Cuando hay varios prefijos posibles, se devuelve el primer prefijo. |
| [normalize](../../com.aspose.html.dom/node/normalize/)() | Coloca todos los nodos [`Text`](../../com.aspose.html.dom/text/) en toda la profundidad del subárbol bajo este Node, incluidos los nodos de atributo, en una forma "normal" donde solo la estructura (p. ej., [`elements`](../../com.aspose.html.dom/element/), [`comments`](../../com.aspose.html.dom/comment/), [`processing instructions`](../../com.aspose.html.dom/processinginstruction/), [`CDATA sections`](../../com.aspose.html.dom/cdatasection/), y [`entity references`](../../com.aspose.html.dom/entityreference/)) separa los nodos [`Text`](../../com.aspose.html.dom/text/) , es decir, no hay nodos Text adyacentes ni nodos Text vacíos. Esto puede usarse para asegurar que la vista DOM de un documento sea la misma que si se hubiera guardado y recargado, y es útil cuando se van a usar operaciones (como búsquedas XPointer [XPointer]) que dependen de una estructura de árbol de documento particular. Si el parámetro "normalize-characters" del objeto [`DOMConfiguration`](../../com.aspose.html/configuration/) adjunto al [`Node.ownerDocument`](../../com.aspose.html.dom/node/ownerdocument/) es true, este método también normalizará completamente los caracteres de los nodos Text. |
| [pauseAnimations](../../com.aspose.html.dom.svg/svgsvgelement/pauseanimations/)() | Suspende (es decir, pausa) todas las animaciones en ejecución que están definidas dentro del fragmento de documento SVG correspondiente a este elemento ‘svg’, haciendo que el reloj de animación correspondiente a este fragmento de documento se detenga hasta que se reanude. |
| [querySelector](../../com.aspose.html.dom/element/queryselector/)(String) | Devuelve el primer Element en el documento que coincide con el selector. |
| [querySelectorAll](../../com.aspose.html.dom/element/queryselectorall/)(String) | Devuelve una NodeList de todos los Elements en el documento que coinciden con el selector. |
| [remove](../../com.aspose.html.dom/element/remove/)() | Elimina esta instancia. |
| [removeAttribute](../../com.aspose.html.dom/element/removeattribute/)(String) | Elimina un atributo por nombre. |
| [removeAttributeNode](../../com.aspose.html.dom/element/removeattributenode/)(Attr) | Elimina el nodo de atributo especificado. |
| [removeAttributeNS](../../com.aspose.html.dom/element/removeattributens/)(String, String) | Elimina un atributo por nombre local y URI de paquete. |
| [removeChild](../../com.aspose.html.dom/node/removechild/)(Node) | El método removeChild() de la interfaz Node elimina un nodo hijo del DOM y devuelve el nodo eliminado. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener) | Este método permite la eliminación de listeners de eventos del objetivo del evento. Si un listener se elimina del objetivo mientras está procesando un evento, no se activará por las acciones actuales. Los listeners de eventos nunca pueden invocarse después de haber sido eliminados. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, DOMEventHandler, bool) | Este método permite la eliminación de listeners de eventos del objetivo del evento. Si un listener se elimina del objetivo mientras está procesando un evento, no se activará por las acciones actuales. Los listeners de eventos nunca pueden invocarse después de haber sido eliminados. |
| [removeEventListener](../../com.aspose.html.dom/eventtarget/removeeventlistener/)(String, IEventListener, bool) | Este método permite la eliminación de listeners de eventos del objetivo del evento. Si un listener se elimina del objetivo mientras está procesando un evento, no se activará por las acciones actuales. Los listeners de eventos nunca pueden invocarse después de haber sido eliminados. |
| [replaceChild](../../com.aspose.html.dom/node/replacechild/)(Node, Node) | Reemplaza el nodo hijo oldChild con newChild en la lista de hijos y devuelve el nodo oldChild. Si newChild es un objeto [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/), oldChild es reemplazado por todos los hijos del [`DocumentFragment`](../../com.aspose.html.dom/documentfragment/), que se insertan en el mismo orden. Si newChild ya está en el árbol, se elimina primero. |
| [setAttribute](../../com.aspose.html.dom/element/setattribute/)(String, String) | Agrega un nuevo atributo. Si ya existe un atributo con ese nombre en el elemento, su valor se cambia al del parámetro value. |
| [setAttributeNode](../../com.aspose.html.dom/element/setattributenode/)(Attr) | Agrega un nuevo nodo de atributo. Si ya existe un atributo con ese nombre (nodeName) en el elemento, se reemplaza por el nuevo. |
| [setAttributeNodeNS](../../com.aspose.html.dom/element/setattributenodens/)(Attr) | Agrega un nuevo atributo. Si ya existe un atributo con ese nombre local y esa URI de paquete en el elemento, se reemplaza por el nuevo. |
| [setAttributeNS](../../com.aspose.html.dom/element/setattributens/)(String, String, String) | Agrega un nuevo atributo. Si ya existe un atributo con el mismo nombre local y URI de paquete en el elemento, su prefijo se cambia a la parte de prefijo del qualifiedName, y su valor se cambia al parámetro value. |
| [setCurrentTime](../../com.aspose.html.dom.svg/svgsvgelement/setcurrenttime/)(float) | Ajusta el reloj de este fragmento de documento SVG, estableciendo un nuevo tiempo actual. Si setCurrentTime se llama antes de que la línea de tiempo del documento haya comenzado (por ejemplo, mediante un script que se ejecuta en un elemento ‘script’ antes de que se despache el evento SVGLoad del documento), entonces el valor de segundos en la última invocación del método indica el tiempo al que el documento buscará una vez que la línea de tiempo del documento haya comenzado. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String) | Si no se proporciona force, "alterna" qualifiedName, eliminándolo si está presente y añadiéndolo si no lo está. Si force es true, se añade qualifiedName. Si force es false, se elimina qualifiedName. |
| [toggleAttribute](../../com.aspose.html.dom/element/toggleattribute/)(String, bool) | Si no se proporciona force, "alterna" qualifiedName, eliminándolo si está presente y añadiéndolo si no lo está. Si force es true, se añade qualifiedName. Si force es false, se elimina qualifiedName. |
| [toString](../../com.aspose.html.dom/node/toString/)() | Devuelve una String que representa esta instancia. |
| [unpauseAnimations](../../com.aspose.html.dom.svg/svgsvgelement/unpauseanimations/)() | Reanuda (es decir, despausa) las animaciones en ejecución que están definidas dentro del fragmento de documento SVG, haciendo que el reloj de animación continúe desde el momento en que fue suspendido. |

### Ver también

* class [SVGGraphicsElement](../svggraphicselement/)
* interface [ISVGFitToViewBox](../isvgfittoviewbox/)
* interface [IDocumentEvent](../../com.aspose.html.dom.events/idocumentevent/)
* interface [IViewCSS](../../com.aspose.html.dom.css/iviewcss/)
* interface [IDocumentCSS](../../com.aspose.html.dom.css/idocumentcss/)
* interface [ISVGZoomAndPan](../isvgzoomandpan/)
* package [com.aspose.html.dom.svg](../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../)
