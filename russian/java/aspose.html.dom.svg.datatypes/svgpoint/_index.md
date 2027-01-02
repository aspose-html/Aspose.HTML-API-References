---
title: "Класс SVGPoint"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Класс com.aspose.html.dom.svg.datatypes.SVGPoint. Многие интерфейсы SVG DOM ссылаются на объекты класса SVGPoint. SVGPoint представляет собой пару координат x y. При использовании в матричных операциях SVGPoint рассматривается как вектор формы x y 1. Если объект SVGRect помечен как только для чтения, попытка изменить один из его атрибутов приведёт к выбросу исключения."
type: docs

url: /ru/java/com.aspose.html.dom.svg.datatypes/svgpoint/
---
## SVGPoint class

Во многих интерфейсах SVG DOM ссылки ведут к объектам класса SVGPoint. SVGPoint представляет пару координат (x, y). При использовании в матричных операциях SVGPoint рассматривается как вектор вида: [x] [y] [1] Если объект SVGRect объявлен только для чтения, попытка присвоить значение одному из его атрибутов приведет к выбросу исключения.

```java
public class SVGPoint : SVGValueType
```

## Свойства

| Имя | Описание |
| --- | --- |
| [X](../../com.aspose.html.dom.svg.datatypes/svgpoint/x/) { get; set; } | Координата X. |
| [Y](../../com.aspose.html.dom.svg.datatypes/svgpoint/y/) { get; set; } | The Y coordinate. |

## Методы

| Имя | Описание |
| --- | --- |
| [dispose](../../com.aspose.html.dom.svg.datatypes/svgvaluetype/dispose/)() | Освобождает неуправляемые и — при необходимости — управляемые ресурсы. |
| [getPlatformType](../../com.aspose.html.dom/domobject/getplatformtype/)() | Этот метод используется для получения объекта ECMAScript. |
| [matrixTransform](../../com.aspose.html.dom.svg.datatypes/svgpoint/matrixtransform/)(SVGMatrix) | Применяет преобразование матрицы 2x3 к этому объекту SVGPoint и возвращает новый, преобразованный объект SVGPoint: newpoint = matrix* thispoint |
| [toString](../../com.aspose.html.dom.svg.datatypes/svgpoint/toString/)() | Возвращает String, представляющий этот экземпляр. |

### См. также

* class [SVGValueType](../svgvaluetype/)
* package [com.aspose.html.dom.svg.datatypes](../../com.aspose.html.dom.svg.datatypes/)
* package [Aspose.HTML](../../)
