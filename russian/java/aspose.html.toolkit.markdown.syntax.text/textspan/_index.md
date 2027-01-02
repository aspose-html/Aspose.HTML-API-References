---
title: "Структура TextSpan"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "com.aspose.html.toolkit.markdown.syntax.text.TextSpan структура. Представляет текстовый диапазон"
type: docs

url: /ru/java/com.aspose.html.toolkit.markdown.syntax.text/textspan/
---
## TextSpan structure

Представляет диапазон текста.

```java
public struct TextSpan : IComparable<TextSpan>, IEquatable<TextSpan>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [TextSpan](textspan/)(int, int) | Создать TextSpan |

## Свойства

| Имя | Описание |
| --- | --- |
| [getEnd](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/end/) Получить конечный индекс. |
| [getLength](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/length/) Получить длину. |
| [getStart](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/start/) Получить начальный индекс. |

## Методы

| Имя | Описание |
| --- | --- |
| static [Combine](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/combine/)(TextSpan, TextSpan) | Объединяет текстовые диапазоны |
| static [Create](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/create/)(int, int) | Создать TextSpan |
| static [CreateEmpty](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/createempty/#createempty)() | Создать пустой текстовый диапазон. |
| static [CreateEmpty](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/createempty/#createempty_1)(int) | Создать пустой TextSpan из начальной позиции. |
| static [CreateFromStartEnd](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/createfromstartend/)(int, int) | Создать TextSpan |
| [compareTo](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/compareto/)(TextSpan) | Сравнить с другим TextSpan |
| [equals](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/equals/#equals_1)(object) | Сравнить с другим объектом |
| [equals](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/equals/#equals)(TextSpan) | Сравнить с другим TextSpan |
| [getHashCode](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/gethashcode/)() | Получить HashCode |
| [isEmpty](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/isempty/)() | Возвращает true, если длина ==0. |
| [toString](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/toString/)() | Получить переопределение ToString() |
| [operator ==](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/op_equality/) |  |
| [operator !=](../../com.aspose.html.toolkit.markdown.syntax.text/textspan/op_inequality/) |  |

### См. также

* package [com.aspose.html.toolkit.markdown.syntax.text](../../com.aspose.html.toolkit.markdown.syntax.text/)
* package [Aspose.HTML](../../)
