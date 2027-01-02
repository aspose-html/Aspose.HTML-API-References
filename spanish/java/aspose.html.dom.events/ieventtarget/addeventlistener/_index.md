---
title: "IEventTarget.AddEventListener"
second_title: "Referencia de la API de Aspose.HTML para Java"
description: "Método IEventTarget. El método addEventListener del EventTarget configura una función que será llamada cada vez que el evento especificado se entregue al objetivo."
type: docs

url: /es/java/com.aspose.html.dom.events/ieventtarget/addeventlistener/
---
## AddEventListener(String, IEventListener) {#addeventlistener}

El método addEventListener() de EventTarget configura una función que será llamada siempre que el evento especificado se entregue al objetivo.

Los objetivos comunes son Element, Document y Window, pero el objetivo puede ser cualquier objeto que admita eventos (como XMLHttpRequest).

```java
public void AddEventListener(String type, IEventListener listener)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| type | Cadena | Una cadena sensible a mayúsculas y minúsculas que representa el tipo de evento al que se desea escuchar. |
| listener | IEventListener | Acepta una interfaz implementada por el usuario que contiene los métodos que se llamarán cuando ocurra el evento. |

## Observaciones

Si un listener se agrega a un objetivo mientras está procesando un evento, no se activará por las acciones actuales pero puede activarse en una etapa posterior del flujo de eventos, como la fase de burbujeo. Si varios Event Listeners idénticos están registrados en el mismo objetivo con los mismos parámetros, las instancias duplicadas se descartan. No hacen que el listener sea llamado dos veces y, como se descartan, no es necesario eliminarlos con el método.

### Ver también

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener, bool) {#addeventlistener_1}

El método addEventListener() de EventTarget configura una función que será llamada siempre que el evento especificado se entregue al objetivo.

Los objetivos comunes son Element, Document y Window, pero el objetivo puede ser cualquier objeto que admita eventos (como XMLHttpRequest).

```java
public void AddEventListener(String type, IEventListener listener, bool useCapture)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| type | Cadena | Una cadena sensible a mayúsculas y minúsculas que representa el tipo de evento al que se desea escuchar. |
| listener | IEventListener | Acepta una interfaz implementada por el usuario que contiene los métodos que se llamarán cuando ocurra el evento. |
| useCapture | Boolean | Si es true, useCapture indica que el usuario desea iniciar la captura. Después de iniciar la captura, todos los eventos del tipo especificado se despacharán a los registrados antes de ser despachados a cualquier Event Target debajo de ellos en el árbol. Los eventos que están burbujeando hacia arriba a través del árbol no activarán a un designado para usar captura. |

## Observaciones

Si un listener se agrega a un objetivo mientras está procesando un evento, no se activará por las acciones actuales pero puede activarse en una etapa posterior del flujo de eventos, como la fase de burbujeo. Si varios Event Listeners idénticos están registrados en el mismo objetivo con los mismos parámetros, las instancias duplicadas se descartan. No hacen que el listener sea llamado dos veces y, como se descartan, no es necesario eliminarlos con el método.

### Ver también

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
