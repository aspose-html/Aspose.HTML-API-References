---
title: "Node.RemoveChild"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод Node. Метод removeChild интерфейса Node удаляет дочерний узел из DOM и возвращает удалённый узел"
type: docs

url: /ru/java/com.aspose.html.dom/node/removechild/
---
## Node.RemoveChild method

Метод removeChild() интерфейса Node удаляет дочерний узел из DOM и возвращает удалённый узел.

Примечание: Пока сохраняется ссылка на удалённый дочерний узел, он продолжает существовать в памяти, но более не является частью DOM. Его можно повторно использовать позже в коде. Если возвращаемое значение removeChild() не сохраняется и нет других ссылок, объект будет автоматически удалён из памяти через короткое время.

```java
public Node RemoveChild(Node child)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| child | Node | Узел [`Node`](../), который будет удалён из DOM. |

### Возвращаемое значение

В отличие от [`Node.cloneNode()`](../clonenode/) возвращаемое значение сохраняет связанные с ним объекты [`EventListener`](../../../com.aspose.html.dom.events/ieventlistener/).

### См. также

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
