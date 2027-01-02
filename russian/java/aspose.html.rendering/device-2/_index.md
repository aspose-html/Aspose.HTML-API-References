---
title: "Класс DeviceTGraphicContextTRenderingOptions"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "com.aspose.html.rendering.Device2TGraphicContextTRenderingOptions class. Представляет базовый класс для реализации конкретных рендеринговых устройств"
type: docs

url: /ru/java/com.aspose.html.rendering/device-2/
---
## Device&lt;TGraphicContext,TRenderingOptions&gt; class

Представляет базовый класс для реализации конкретных рендеринговых устройств.

```java
public abstract class Device<TGraphicContext, TRenderingOptions> : Device, IDevice
    where TGraphicContext : GraphicContext, new()
    where TRenderingOptions : RenderingOptions
```

| Параметр | Описание |
| --- | --- |
| TGraphicContext | Графический контекст, содержащий текущие параметры управления графикой |
| TRenderingOptions | Параметры рендеринга |

## Свойства

| Имя | Описание |
| --- | --- |
| [getGraphicContext](../../com.aspose.html.rendering/device-2/graphiccontext/) Получает графический контекст |
| [getOptions](../../com.aspose.html.rendering/device-2/options/) Получает параметры рендеринга. |

## Методы

| Имя | Описание |
| --- | --- |
| [addRect](../../com.aspose.html.rendering/device-2/addrect/)(RectangleF) | Добавляет прямоугольник к текущему пути как завершённый подпуть. |
| [beginDocument](../../com.aspose.html.rendering/device-2/begindocument/)(Document) | Начинает рендеринг документа. |
| [beginElement](../../com.aspose.html.rendering/device-2/beginelement/)(Element, RectangleF) | Начинает рендеринг узла. |
| [beginPage](../../com.aspose.html.rendering/device-2/beginpage/)(SizeF) | Начинает рендеринг новой страницы. |
| [clip](../../com.aspose.html.rendering/device-2/clip/)(FillRule) | Модифицирует текущий путь отсечения, пересекающий его с текущим путем, используя FillRule для определения области заполнения. Этот метод завершает текущий путь. |
| [closePath](../../com.aspose.html.rendering/device-2/closepath/)() | Закрывает текущий подпуть, добавляя прямой отрезок от текущей точки к начальной точке подпути. Если текущий подпуть уже закрыт, \"ClosePath\" ничего не делает. Этот оператор завершает текущий подпуть. Добавление другого отрезка к текущему пути начинает новый подпуть, даже если новый отрезок начинается в конечной точке, достигнутой методом \"ClosePath\". |
| [cubicBezierTo](../../com.aspose.html.rendering/device-2/cubicbezierto/)(PointF, PointF, PointF) | Добавляет кубическую кривую Безье к текущему пути. Кривая проходит от текущей точки к точке pt2, используя pt1 и pt2 в качестве контрольных точек Безье. Новая текущая точка — pt3. |
| [dispose](../../com.aspose.html.rendering/device-2/dispose/)() | Выполняет задачи, определённые приложением, связанные с освобождением, выпуском или сбросом неуправляемых ресурсов. |
| [drawImage](../../com.aspose.html.rendering/device-2/drawimage/)(byte[], WebImageFormat, RectangleF) | Рисует указанное изображение. |
| [endDocument](../../com.aspose.html.rendering/device-2/enddocument/)() | Завершает отрисовку документа. |
| [endElement](../../com.aspose.html.rendering/device-2/endelement/)(Element) | Завершает рендеринг узла. |
| [endPage](../../com.aspose.html.rendering/device-2/endpage/)() | Завершает рендеринг текущей страницы. |
| [fill](../../com.aspose.html.rendering/device-2/fill/)(FillRule) | Заполняет всю область, ограниченную текущим путем. Если путь состоит из нескольких несвязанных подпутей, он заполняет внутренности всех подпутей совместно. Этот метод завершает текущий путь. |
| [fillText](../../com.aspose.html.rendering/device-2/filltext/)(String, PointF) | Заполняет указанный текст String в указанном месте. |
| [flush](../../com.aspose.html.rendering/device-2/flush/)() | Сбрасывает все данные в поток вывода. |
| [lineTo](../../com.aspose.html.rendering/device-2/lineto/)(PointF) | Добавляет прямой отрезок линии от текущей точки к точке (pt). Новая текущая точка — pt. |
| [moveTo](../../com.aspose.html.rendering/device-2/moveto/)(PointF) | Начинает новый подпуть, перемещая текущую точку к координатам параметра pt, без создания соединительного отрезка. Если предыдущий метод построения пути в текущем пути также был \"MoveTo\", новый \"MoveTo\" переопределяет его; никаких следов предыдущей операции \"MoveTo\" в пути не остаётся. |
| [restoreGraphicContext](../../com.aspose.html.rendering/device-2/restoregraphiccontext/)() | Восстанавливает весь графический контекст до его прежнего значения, извлекая его из стека. |
| [saveGraphicContext](../../com.aspose.html.rendering/device-2/savegraphiccontext/)() | Помещает копию всего графического контекста в стек. |
| [stroke](../../com.aspose.html.rendering/device-2/stroke/)() | Обводит линию вдоль текущего пути. Обводимая линия следует каждому прямому или изогнутому сегменту пути, центрируясь на сегменте со сторонами, параллельными ему. Каждый подпуть пути обрабатывается отдельно. Этот метод завершает текущий путь. |
| [strokeAndFill](../../com.aspose.html.rendering/device-2/strokeandfill/)(FillRule) | Обводит и заполняет текущий путь. Этот метод завершает текущий путь. |
| [strokeText](../../com.aspose.html.rendering/device-2/stroketext/)(String, PointF) | Обводит указанный текст String в указанном месте. |

## Другие члены

| Имя | Описание |
| --- | --- |
| class [DeviceConfiguration&lt;TGraphicContext,TRenderingOptions&gt;](../../com.aspose.html.rendering/device-2.deviceconfiguration-2) |  |
| enum [PageWritingStrategy&lt;TGraphicContext,TRenderingOptions&gt;](../../com.aspose.html.rendering/device-2.pagewritingstrategy-2) | Указывает типы стратегий записи страниц в выходные потоки. |

### См. также

* class [Device](../device/)
* interface [IDevice](../idevice/)
* class [GraphicContext](../graphiccontext/)
* class [RenderingOptions](../renderingoptions/)
* package [com.aspose.html.rendering](../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../)
