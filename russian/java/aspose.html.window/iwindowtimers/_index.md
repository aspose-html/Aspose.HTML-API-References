---
title: "Интерфейс IWindowTimers"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Интерфейс com.aspose.html.window.IWindowTimers. Позволяет разработчикам планировать обратные вызовы, основанные на таймерах"
type: docs

url: /ru/java/com.aspose.html.window/iwindowtimers/
---
## IWindowTimers interface

Позволяет авторам планировать обратные вызовы, основанные на таймерах.

```java
public interface IWindowTimers
```

## Методы

| Имя | Описание |
| --- | --- |
| [clearInterval](../../com.aspose.html.window/iwindowtimers/clearinterval/)(int) | Отменяет таймаут, установленный с помощью setInterval(), идентифицированный дескриптором handle |
| [clearTimeout](../../com.aspose.html.window/iwindowtimers/cleartimeout/)(int) | Отменяет таймаут, установленный с помощью setTimeout(), идентифицированный дескриптором handle. |
| [setInterval](../../com.aspose.html.window/iwindowtimers/setinterval/)(object, int, params object[]) | Планирует таймаут для выполнения обработчика каждые timeout миллисекунд. Все аргументы передаются напрямую обработчику. |
| [setTimeout](../../com.aspose.html.window/iwindowtimers/settimeout/)(object, int, params object[]) | Планирует таймаут для выполнения обработчика через timeout миллисекунд. Все аргументы передаются напрямую обработчику. |

### См. также

* package [com.aspose.html.window](../../com.aspose.html.window/)
* package [Aspose.HTML](../../)
