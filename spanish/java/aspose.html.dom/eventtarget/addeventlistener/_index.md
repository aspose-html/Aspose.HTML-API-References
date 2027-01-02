---
title: "EventTarget.AddEventListener"
second_title: "Referencia de la API de Aspose.HTML para Java"
description: "Método de EventTarget. El método addEventListener de la interfaz EventTarget configura una función que será llamada siempre que el evento especificado sea entregado al objetivo"
type: docs

url: /es/java/com.aspose.html.dom/eventtarget/addeventlistener/
---
## AddEventListener(String, DOMEventHandler, bool) {#addeventlistener}

El método addEventListener() de la interfaz [EventTarget ](T:com.aspose.html.dom.EventTarget) configura una función que será llamada cada vez que el evento especificado se entregue al objetivo.

Funciona añadiendo una función, o un objeto que implemente [EventListener](T:com.aspose.html.dom.events.IEventListener), a la lista de escuchadores de eventos para el tipo de evento especificado en el EventTarget en el que se llama. Si la función o el objeto ya están en la lista de escuchadores de eventos para este objetivo, no se añaden una segunda vez.

```java
public void AddEventListener(String type, DOMEventHandler handler, bool useCapture)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| type | Cadena | El tipo de evento para el cual el usuario se está registrando |
| manejador | DOMEventHandler | Acepta un manejador que será llamado cuando ocurra el evento. |
| useCapture | Boolean | Si es true, useCapture indica que el usuario desea iniciar la captura. Después de iniciar la captura, todos los eventos del tipo especificado se despacharán a los registrados antes de ser despachados a cualquier Event Target debajo de ellos en el árbol. Los eventos que están burbujeando hacia arriba a través del árbol no activarán a un designado para usar captura. |

## Observaciones

Si un listener se agrega a un objetivo mientras está procesando un evento, no se activará por las acciones actuales pero puede activarse en una etapa posterior del flujo de eventos, como la fase de burbujeo. Si varios Event Listeners idénticos están registrados en el mismo objetivo con los mismos parámetros, las instancias duplicadas se descartan. No hacen que el listener sea llamado dos veces y, como se descartan, no es necesario eliminarlos con el método.

### Ver también

* delegate [DOMEventHandler](../../../com.aspose.html.dom.events/domeventhandler/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener) {#addeventlistener_1}

El método addEventListener() de la interfaz [`EventTarget `](../) configura una función que será llamada siempre que el evento especificado sea entregado al objetivo.

Funciona añadiendo una función, o un objeto que implemente [`EventListener`](../../../com.aspose.html.dom.events/ieventlistener/), a la lista de escuchadores de eventos para el tipo de evento especificado en el EventTarget en el que se llama. Si la función o el objeto ya están en la lista de escuchadores de eventos para este objetivo, no se añaden una segunda vez.

```java
public void AddEventListener(String type, IEventListener listener)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| type | Cadena | El tipo de evento para el cual el usuario se está registrando |
| listener | IEventListener | Acepta una interfaz implementada por el usuario que contiene los métodos que se llamarán cuando ocurra el evento. |

## Observaciones

Si un listener se agrega a un objetivo mientras está procesando un evento, no se activará por las acciones actuales pero puede activarse en una etapa posterior del flujo de eventos, como la fase de burbujeo. Si varios Event Listeners idénticos están registrados en el mismo objetivo con los mismos parámetros, las instancias duplicadas se descartan. No hacen que el listener sea llamado dos veces y, como se descartan, no es necesario eliminarlos con el método.

### Ver también

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener, bool) {#addeventlistener_2}

El método addEventListener() de la interfaz [EventTarget ](T:com.aspose.html.dom.EventTarget) configura una función que será llamada cada vez que el evento especificado se entregue al objetivo.

Funciona añadiendo una función, o un objeto que implemente [EventListener](T:com.aspose.html.dom.events.IEventListener), a la lista de escuchadores de eventos para el tipo de evento especificado en el EventTarget en el que se llama. Si la función o el objeto ya están en la lista de escuchadores de eventos para este objetivo, no se añaden una segunda vez.

```java
public void AddEventListener(String type, IEventListener listener, bool useCapture)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| type | Cadena | El tipo de evento para el cual el usuario se está registrando |
| listener | IEventListener | Acepta una interfaz implementada por el usuario que contiene los métodos que se llamarán cuando ocurra el evento. |
| useCapture | Boolean | Si es true, useCapture indica que el usuario desea iniciar la captura. Después de iniciar la captura, todos los eventos del tipo especificado se despacharán a los registrados antes de ser despachados a cualquier Event Target debajo de ellos en el árbol. Los eventos que están burbujeando hacia arriba a través del árbol no activarán a un designado para usar captura. |

## Observaciones

Si un listener se agrega a un objetivo mientras está procesando un evento, no se activará por las acciones actuales pero puede activarse en una etapa posterior del flujo de eventos, como la fase de burbujeo. Si varios Event Listeners idénticos están registrados en el mismo objetivo con los mismos parámetros, las instancias duplicadas se descartan. No hacen que el listener sea llamado dos veces y, como se descartan, no es necesario eliminarlos con el método.

### Ver también

* interface [IEventListener](../../../com.aspose.html.dom.events/ieventlistener/)
* class [EventTarget](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
