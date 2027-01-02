---
title: "Интерфейс ICSSValueList"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Интерфейс com.aspose.html.dom.css.ICSSValueList. Интерфейс CSSValueList наследуется от интерфейса CSSValue и предоставляет абстракцию упорядоченной коллекции CSS‑значений."
type: docs

url: /ru/java/com.aspose.html.dom.css/icssvaluelist/
---
## ICSSValueList interface

Интерфейс CSSValueList наследуется от интерфейса [`CSSValue`](../cssvalue/) и предоставляет абстракцию упорядоченной коллекции CSS‑значений.

Некоторые свойства допускают пустой список в своей синтаксисе. В этом случае такие свойства используют идентификатор none. Таким образом, пустой список означает, что свойство имеет значение none.

Элементы CSSValueList доступны через целочисленный индекс, начиная с 0.

```java
public interface ICSSValueList
```

## Свойства

| Имя | Описание |
| --- | --- |
| [getItem](../../com.aspose.html.dom.css/icssvaluelist/item/) Этот метод используется для получения CSSValue по порядковому индексу. Порядок в этой коллекции соответствует порядку значений в CSS‑свойстве стиля. Если индекс больше или равен количеству значений в списке, метод возвращает null. |
| [getLength](../../com.aspose.html.dom.css/icssvaluelist/length/) Свойство length только для чтения интерфейса CSSValueList представляет количество CSSValues в списке. Диапазон допустимых значений индексов — от 0 до length‑1 включительно. |

## Примечания

This интерфейс был частью попытки создать типизированную модель объектов CSS. Эта попытка была прекращена, и большинство браузеров её не реализуют.

Чтобы достичь вашей цели, вы можете использовать:

не типизированную [CSS Object Model](https://drafts.csswg.org/cssom/), широко поддерживаемую, или современный [CSS Typed Object Model API](https://drafts.css-houdini.org/css-typed-om/#stylevalue-objects), менее поддерживаемый и считающийся экспериментальным.

### См. также

* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
