---
title: "com.aspose.html.drawing"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Пакет com.aspose.html.drawing содержит объекты и интерфейсы для указания измерений и единиц, а также объекты атрибутов рисования, такие как кисти, цвета и шрифты"
type: docs

url: /ru/java/com.aspose.html.drawing/
---
Пакет **com.aspose.html.drawing** содержит объекты и интерфейсы для указания измерений и единиц, а также объекты атрибутов рисования, такие как кисти, цвета и шрифты.

## Класс

| Определяет BlockSyntaxDescriptor. | Описание |
| --- | --- |
| [Angle](./angle/) | Тип данных угол |
| [Color](./color/) | Класс Color позволяет задавать цвета в виде значений Red-Green-Blue (RGB), Hue-Saturation-Luminosity (HSL), Hue-Saturation-Value (HSV), Hue-Whiteness-Blackness (HWB), lightness-A-B (LAB), Luminance-Chroma-Hue (LCH), Cyan-Magenta-Yellow-Key (CMYK), Natural colors (NCOL) или по имени цвета. Также доступен альфа‑канал для указания прозрачности. |
| [Dimension](./dimension/) | Предоставляет базовый класс для измерений. Общий термин «dimension» относится к числу с прикреплённой единицей измерения и обозначается с помощью [`UnitType`](../com.aspose.html.drawing/unittype/). |
| [Frequency](./frequency/) | Единица «frequency». |
| [Length](./length/) | Представляет единицу измерения длины. |
| [LengthOrAuto](./lengthorauto/) | Представляет контейнер для хранения длины или единиц «auto». |
| [Margin](./margin/) | Представляет отступ страницы. |
| [Numeric](./numeric/) | Предоставляет базовый класс для числовых типов. |
| [Page](./page/) | Представляет объект страницы, используемый для настройки выводимой страницы. Значение по умолчанию для размера страницы — A4 (210×297 мм). |
| [Resolution](./resolution/) | Представляет единицу разрешения. |
| [Size](./size/) | Хранит значения, указывающие высоту и ширину. |
| [Time](./time/) | Представляет единицу времени. |
| [Unit](./unit/) | Предоставляет базовый класс для единиц измерения. |
| [UnitType](./unittype/) | Указывает единицу измерения. |
## Интерфейс

| Определяет интерфейс IBlockParsingContext. | Описание |
| --- | --- |
| [IBrush](./ibrush/) | Объявляет метод получения типа кисти. |
| [IColorComponents](./icolorcomponents/) | Объявляет метод и свойства для обработки цветовых компонентов. |
| [IDrawingFactory](./idrawingfactory/) | Представляет фабрику для создания объектов, связанных с рисованием. |
| [IGradientBrush](./igradientbrush/) | Объявляет методы получения общих свойств градиентных кистей. |
| [IInterpolationColor](./iinterpolationcolor/) | Объявляет методы получения цвета интерполяции. |
| [ILinearGradientBrush](./ilineargradientbrush/) | Определяет интерфейс кисти с линейным градиентом. |
| [IMatrix](./imatrix/) | Представляет матрицу, используемую для преобразований. |
| [ISolidBrush](./isolidbrush/) | Определяет интерфейс кисти одного цвета |
| [ITextureBrush](./itexturebrush/) | Определяет интерфейс кисти, использующей изображение для заполнения внутренней части фигуры. |
| [ITransformableBrush](./itransformablebrush/) | Объявляет методы получения матрицы преобразования и режима обтекания. |
| [ITrueTypeFont](./itruetypefont/) | Объявляет методы работы с шрифтом TrueType. |
## Перечисление

| Перечисление | Описание |
| --- | --- |
| [BrushType](./brushtype/) | Указывает тип кисти. |
| [ColorModel](./colormodel/) | Эта перечисление используется для выбора цветовой модели при работе с цветовыми компонентами. |
| [SpreadMode](./spreadmode/) | Указывает, как текстура или градиент повторяется, когда они меньше области заполнения. |
| [WebFontStyle](./webfontstyle/) | Указывает форматирование, применяемое к тексту. |
| [WebImageFormat](./webimageformat/) | Указывает поддерживаемые форматы изображений. |
| [WebMatrixOrder](./webmatrixorder/) | Указывает порядок применения преобразований матрицы. |
