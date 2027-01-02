---
title: "Element.AttachShadow"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод Element. Создаёт shadow root и присоединяет его к текущему элементу."
type: docs

url: /ru/java/com.aspose.html.dom/element/attachshadow/
---
## Element.AttachShadow method

Создаёт теневой корень и присоединяет его к текущему элементу.

```java
public ShadowRoot AttachShadow(ShadowRootMode mode)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| режим | ShadowRootMode | Режим, в котором будет создан shadow root. |

### Возвращаемое значение

Создан [`ShadowRoot`](../../shadowroot/).

### Исключения

| исключение | условие |
| --- | --- |
| Ошибка | NotSupportedError: Element не поддерживает shadow tree. |
| Ошибка | InvalidStateError: элемент уже имеет теневое дерево. |

### См. также

* class [ShadowRoot](../../shadowroot/)
* enum [ShadowRootMode](../../shadowrootmode/)
* class [Element](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
