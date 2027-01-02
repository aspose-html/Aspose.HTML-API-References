---
title: "IDocumentEvent.CreateEvent"
second_title: "Referencia de la API de Aspose.HTML para Java"
description: "Método IDocumentEvent. El método createEvent se utiliza para crear Events cuando resulta inconveniente o innecesario que el usuario cree un Event por sí mismo."
type: docs

url: /es/java/com.aspose.html.dom.events/idocumentevent/createevent/
---
## IDocumentEvent.CreateEvent method

El método createEvent se utiliza para crear Events cuando resulta incómodo o innecesario que el usuario cree un Event por sí mismo.

```java
public Event CreateEvent(String eventType)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| eventType | Cadena | El parámetro eventType especifica el tipo de interfaz que se debe crear. Si la interfaz especificada es compatible con la implementación, este método devolverá una nueva instancia del tipo de interfaz solicitado. Si el evento debe despacharse mediante el método, se debe llamar al método apropiado después de la creación para inicializar los valores. El método se usa para crear eventos cuando resulta inconveniente o innecesario que el usuario los cree por sí mismo. En casos donde la implementación proporcionada es insuficiente, los usuarios pueden suministrar sus propias implementaciones para usar con el método. |

### Valor de retorno

Devuelve el evento recién creado del tipo de evento especificado.

### Excepciones

| excepción | condición |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: Se lanza si la implementación no soporta el tipo de interfaz solicitado. |

### Ver también

* class [Event](../../event/)
* interface [IDocumentEvent](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
