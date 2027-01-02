---
title: "ICanvasRenderingContext2D.PutImageData"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод ICanvasRenderingContext2D. Рисует данные из переданного объекта ImageData на битмапе. Если указан «грязный» прямоугольник, рисуются только пиксели из этого прямоугольника. Этот метод не зависит от матрицы преобразования canvas."
type: docs

url: /ru/java/com.aspose.html.dom.canvas/icanvasrenderingcontext2d/putimagedata/
---
## PutImageData(IImageData, double, double) {#putimagedata}

Рисует данные из указанного объекта ImageData на битмапе. Если предоставлен «грязный» прямоугольник, рисуются только пиксели из этого прямоугольника. Этот метод не зависит от матрицы преобразования холста.

```java
public void PutImageData(IImageData imagedata, double dx, double dy)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| imagedata | IImageData | Объект ImageData, содержащий массив значений пикселей. |
| dx | Double | Горизонтальное положение (координата x), в котором размещать данные изображения на целевом холсте. |
| dy | Double | Вертикальное положение (координата y), в котором размещать данные изображения на целевом холсте. |

### См. также

* interface [IImageData](../../iimagedata/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## PutImageData(IImageData, double, double, double, double, double, double) {#putimagedata_1}

Рисует данные из указанного объекта ImageData на битмапе. Если предоставлен «грязный» прямоугольник, рисуются только пиксели из этого прямоугольника. Этот метод не зависит от матрицы преобразования холста.

```java
public void PutImageData(IImageData imagedata, double dx, double dy, double dirtyX, double dirtyY, 
    double dirtyWidth, double dirtyHeight)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| imagedata | IImageData | Объект ImageData, содержащий массив значений пикселей. |
| dx | Double | Горизонтальное положение (координата x), в котором размещать данные изображения на целевом холсте. |
| dy | Double | Вертикальное положение (координата y), в котором размещать данные изображения на целевом холсте. |
| dirtyX | Double | Горизонтальное положение (координата x). Координата x левого верхнего угла ваших данных изображения. По умолчанию 0. |
| dirtyY | Double | Вертикальное положение (координата y). Координата y левого верхнего угла ваших данных изображения. По умолчанию 0. |
| dirtyWidth | Double | Ширина прямоугольника, который будет отрисован. По умолчанию равна ширине данных изображения. |
| dirtyHeight | Double | Высота прямоугольника, который будет отрисован. По умолчанию равна высоте данных изображения. |

### См. также

* interface [IImageData](../../iimagedata/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
