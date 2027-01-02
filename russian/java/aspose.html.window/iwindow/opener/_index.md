---
title: "IWindow.Opener"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Свойство IWindow. Атрибут opener IDL объекта Window при чтении должен возвращать объект WindowProxy контекста просмотра, из которого был создан текущий контекст просмотра (его открывающий контекст), если такой существует, доступен и текущий контекст просмотра не отказался от своего открывателя; в противном случае он должен возвращать null. При установке, если новое значение равно null, текущий контекст просмотра должен отказаться от своего открывателя; если новое значение отличное от null, пользовательский агент должен вызвать внутренний метод DefineOwnProperty объекта Window, передавая имя свойства opener в качестве ключа свойства и дескриптор свойства Value value Writable true Enumerable true Configurable true, где value — новое значение."
type: docs

url: /ru/java/com.aspose.html.window/iwindow/opener/
---
## IWindow.Opener property

IDL‑атрибут opener у объекта Window при чтении должен возвращать объект WindowProxy контекста просмотра, из которого был создан текущий контекст просмотра (его открывающий контекст), если такой существует, если он ещё доступен и если текущий контекст просмотра не отказался от своего opener; в противном случае он должен возвращать null. При установке, если новое значение равно null, то текущий контекст просмотра должен отказаться от своего opener; если новое значение отличается от null, то пользовательский агент должен вызвать внутренний метод [[DefineOwnProperty]] объекта Window, передавая имя свойства "opener" в качестве ключа свойства и дескриптор свойства { [[Value]]: value, [[Writable]]: true, [[Enumerable]]: true, [[Configurable]]: true }, где value — новое значение.

```java
public IWindow Opener { get; }
```

### Property Value

Открывающий.

### См. также

* interface [IWindow](../)
* package [com.aspose.html.window](../../../com.aspose.html.window/)
* package [Aspose.HTML](../../../)
