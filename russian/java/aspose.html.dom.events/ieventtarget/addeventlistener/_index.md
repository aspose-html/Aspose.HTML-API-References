---
title: "IEventTarget.AddEventListener"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод IEventTarget. Метод EventTarget addEventListener устанавливает функцию, которая будет вызываться каждый раз, когда указанное событие доставляется целевому объекту."
type: docs

url: /ru/java/com.aspose.html.dom.events/ieventtarget/addeventlistener/
---
## AddEventListener(String, IEventListener) {#addeventlistener}

Метод EventTarget addEventListener() настраивает функцию, которая будет вызываться каждый раз, когда указанное событие доставляется к цели.

Общими целевыми объектами являются Element, Document и Window, но целевым может быть любой объект, поддерживающий события (например, XMLHttpRequest).

```java
public void AddEventListener(String type, IEventListener listener)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| type | String | Регистрозависимая строка, представляющая тип события, на которое нужно подписаться. |
| обработчик | IEventListener | Принимает интерфейс, реализованный пользователем, который содержит методы, вызываемые при возникновении события. |

## Примечания

Если EventListener добавлен к объекту во время обработки события, он не будет сработан текущими действиями, но может быть вызван на более позднем этапе потока событий, например на фазе всплытия. Если несколько одинаковых Event Listener зарегистрированы на одном объекте с одинаковыми параметрами, дублирующие экземпляры отбрасываются. Они не вызывают двойного вызова и, поскольку отбрасываются, их не требуется удалять с помощью метода.

### См. также

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)

---

## AddEventListener(String, IEventListener, bool) {#addeventlistener_1}

Метод EventTarget addEventListener() настраивает функцию, которая будет вызываться каждый раз, когда указанное событие доставляется к цели.

Общими целевыми объектами являются Element, Document и Window, но целевым может быть любой объект, поддерживающий события (например, XMLHttpRequest).

```java
public void AddEventListener(String type, IEventListener listener, bool useCapture)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| type | String | Регистрозависимая строка, представляющая тип события, на которое нужно подписаться. |
| обработчик | IEventListener | Принимает интерфейс, реализованный пользователем, который содержит методы, вызываемые при возникновении события. |
| useCapture | Boolean | Если значение true, useCapture указывает, что пользователь хочет инициировать захват. После инициации захвата все события указанного типа будут отправлены зарегистрированным слушателям до того, как будут отправлены любым Event Targets, находящимся ниже их в дереве. События, всплывающие вверх по дереву, не вызовут назначенный слушатель, использующий захват. |

## Примечания

Если EventListener добавлен к объекту во время обработки события, он не будет сработан текущими действиями, но может быть вызван на более позднем этапе потока событий, например на фазе всплытия. Если несколько одинаковых Event Listener зарегистрированы на одном объекте с одинаковыми параметрами, дублирующие экземпляры отбрасываются. Они не вызывают двойного вызова и, поскольку отбрасываются, их не требуется удалять с помощью метода.

### См. также

* interface [IEventListener](../../ieventlistener/)
* interface [IEventTarget](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
