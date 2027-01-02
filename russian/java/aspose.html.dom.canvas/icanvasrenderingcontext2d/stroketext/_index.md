---
title: "ICanvasRenderingContext2D.StrokeText"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод ICanvasRenderingContext2D. Рисует обводку заданного текста в указанной позиции x y."
type: docs

url: /ru/java/com.aspose.html.dom.canvas/icanvasrenderingcontext2d/stroketext/
---
## StrokeText(String, double, double) {#stroketext}

Отрисовывает (делает штрихи) заданный текст в указанной позиции (x, y).

```java
public void StrokeText(String text, double x, double y)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| текст | String | Текст, который будет нарисован с использованием текущих значений шрифта, textAlign, textBaseline и direction. |
| x | Double | Ось x координаты начальной точки текста. |
| y | Double | Ось y координаты начальной точки текста. |

### См. также

* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## StrokeText(String, double, double, double?) {#stroketext_1}

Отрисовывает (делает штрихи) заданный текст в указанной позиции (x, y).

```java
public void StrokeText(String text, double x, double y, double? maxWidth)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| текст | String | Текст, который будет нарисован с использованием текущих значений шрифта, textAlign, textBaseline и direction. |
| x | Double | Ось x координаты начальной точки текста. |
| y | Double | Ось y координаты начальной точки текста. |
| maxWidth | Nullable`1 | Максимальная ширина для отрисовки. Если указано, и вычисленная ширина строки превышает эту ширину, шрифт корректируется, чтобы использовать более горизонтально сжатый шрифт (если такой доступен, либо если его можно синтезировать, масштабируя текущий шрифт по горизонтали) или более мелкий шрифт. |

### См. также

* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
