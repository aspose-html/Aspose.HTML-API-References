---
title: "Класс CSSPrimitiveValue"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "класс com.aspose.html.dom.css.CSSPrimitiveValue. Интерфейс CSSPrimitiveValue наследуется от интерфейса CSSValue и представляет текущее вычисленное значение свойства CSS."
type: docs

url: /ru/java/com.aspose.html.dom.css/cssprimitivevalue/
---
## CSSPrimitiveValue class

Интерфейс CSSPrimitiveValue наследуется от интерфейса CSSValue и представляет текущее вычисленное значение свойства CSS.

Примечание: Этот интерфейс был частью попытки создать типизированную модель объектов CSS. Эта попытка была отменена, и большинство браузеров её не реализуют.

```java
public abstract class CSSPrimitiveValue : CSSValue
```

## Свойства

| Имя | Описание |
| --- | --- |
| abstract [CSSText](../../com.aspose.html.dom.css/cssvalue/csstext/) { get; set; } | Свойство cssText интерфейса [`CSSValue`](../cssvalue/) представляет текущее вычисленное значение CSS‑свойства. |
| [getCSSValueType](../../com.aspose.html.dom.css/cssvalue/cssvaluetype/) Код, определяющий тип значения. |
| [getPrimitiveType](../../com.aspose.html.dom.css/cssprimitivevalue/primitivetype/) Тип значения, определённый константами, указанными выше. |

## Методы

| Имя | Описание |
| --- | --- |
| [equals](../../com.aspose.html.dom.css/cssvalue/equals/)(object) | Определяет, равен ли указанный объект этому экземпляру. |
| abstract [GetCounterValue](../../com.aspose.html.dom.css/cssprimitivevalue/getcountervalue/)() | Этот метод используется для получения значения Counter. Если данное CSS‑значение не содержит значения счётчика, генерируется DOMException. Изменение соответствующего свойства стиля можно выполнить с помощью интерфейса Counter. |
| abstract [GetFloatValue](../../com.aspose.html.dom.css/cssprimitivevalue/getfloatvalue/)(ushort) | Этот метод используется для получения значения с плавающей точкой в указанной единице измерения. Если данное CSS‑значение не содержит значения с плавающей точкой или не может быть преобразовано в указанную единицу, генерируется DOMException. |
| [getHashCode](../../com.aspose.html.dom.css/cssvalue/gethashcode/)() | Возвращает хеш-код для этого экземпляра. |
| abstract [GetIntValue](../../com.aspose.html.dom.css/cssprimitivevalue/getintvalue/)(ushort) | Этот метод используется для получения целочисленного значения в указанной единице измерения. Если данное CSS‑значение не содержит целого числа или не может быть преобразовано в указанную единицу, генерируется DOMException. |
| [getPlatformType](../../com.aspose.html.dom.css/cssvalue/getplatformtype/)() | Этот метод используется для получения типа ECMAScript‑объекта. |
| abstract [GetRectValue](../../com.aspose.html.dom.css/cssprimitivevalue/getrectvalue/)() | Этот метод используется для получения значения Rect. Если данное CSS‑значение не содержит значения rect, генерируется DOMException. Изменение соответствующего свойства стиля можно выполнить с помощью интерфейса Rect. |
| abstract [GetRGBColorValue](../../com.aspose.html.dom.css/cssprimitivevalue/getrgbcolorvalue/)() | Этот метод используется для получения цвета RGB. Если данное CSS‑значение не содержит значения цвета RGB, генерируется DOMException. Изменение соответствующего свойства стиля можно выполнить с помощью интерфейса RGBColor. |
| abstract [GetStringValue](../../com.aspose.html.dom.css/cssprimitivevalue/getStringvalue/)() | Этот метод используется для получения строкового значения. Если CSS‑значение не содержит строкового значения, генерируется DOMException. |
| abstract [SetFloatValue](../../com.aspose.html.dom.css/cssprimitivevalue/setfloatvalue/)(ushort, float) | Метод для установки значения с плавающей точкой в указанной единице измерения. Если свойство, к которому привязано это значение, не может принимать указанную единицу или значение с плавающей точкой, значение останется неизменным, и будет сгенерирован DOMException. |
| abstract [SetIntValue](../../com.aspose.html.dom.css/cssprimitivevalue/setintvalue/)(ushort, int) | Метод для установки целочисленного значения в указанной единице измерения. Если свойство, к которому привязано это значение, не может принимать указанную единицу или целое значение, значение останется неизменным, и будет сгенерирован DOMException. |
| abstract [SetStringValue](../../com.aspose.html.dom.css/cssprimitivevalue/setStringvalue/)(ushort, String) | Метод для установки строкового значения в указанной единице измерения. Если свойство, к которому привязано это значение, не может принимать указанную единицу или строковое значение, значение останется неизменным, и будет сгенерирован DOMException. |
| [toString](../../com.aspose.html.dom.css/cssvalue/toString/)() | Возвращает String, представляющий этот экземпляр. |

## Поля

| Имя | Описание |
| --- | --- |
| const [CSS_ATTR](../../com.aspose.html.dom.css/cssprimitivevalue/css_attr/) | Значение представляет собой функцию атрибута. Значение можно получить, используя метод getStringValue. |
| const [CSS_CH](../../com.aspose.html.dom.css/cssprimitivevalue/css_ch/) | Значение представляет собой длину (ch). Значение можно получить, используя метод getFloatValue. |
| const [CSS_CM](../../com.aspose.html.dom.css/cssprimitivevalue/css_cm/) | Значение представляет собой длину (cm). Значение можно получить, используя метод getFloatValue. |
| const [CSS_COUNTER](../../com.aspose.html.dom.css/cssprimitivevalue/css_counter/) | Значение представляет собой функцию counter или counters. Значение можно получить, используя метод GetCounterValue. |
| const [CSS_DEG](../../com.aspose.html.dom.css/cssprimitivevalue/css_deg/) | Значение представляет собой угол (deg). Значение можно получить, используя метод getFloatValue. |
| const [CSS_DIMENSION](../../com.aspose.html.dom.css/cssprimitivevalue/css_dimension/) | Значение представляет собой число с неизвестным измерением. Значение можно получить, используя метод getFloatValue. |
| const [CSS_DPCM](../../com.aspose.html.dom.css/cssprimitivevalue/css_dpcm/) | Значение представляет собой точек на сантиметр (dpcm). |
| const [CSS_DPI](../../com.aspose.html.dom.css/cssprimitivevalue/css_dpi/) | Значение представляет собой точек на дюйм (dpi). |
| const [CSS_DPPX](../../com.aspose.html.dom.css/cssprimitivevalue/css_dppx/) | Значение представляет собой точек на единицу ‘px’ (dppx). |
| const [CSS_EMS](../../com.aspose.html.dom.css/cssprimitivevalue/css_ems/) | Значение является длиной (ems). Значение можно получить, используя метод getFloatValue. |
| const [CSS_EXS](../../com.aspose.html.dom.css/cssprimitivevalue/css_exs/) | Значение является длиной (exs). Значение можно получить, используя метод getFloatValue. |
| const [CSS_GRAD](../../com.aspose.html.dom.css/cssprimitivevalue/css_grad/) | Значение является углом (grad). Значение можно получить, используя метод getFloatValue. |
| const [CSS_HZ](../../com.aspose.html.dom.css/cssprimitivevalue/css_hz/) | Значение является частотой (Hz). Значение можно получить, используя метод getFloatValue. |
| const [CSS_IDENT](../../com.aspose.html.dom.css/cssprimitivevalue/css_ident/) | Значение является идентификатором. Значение можно получить, используя метод getStringValue. |
| const [CSS_IN](../../com.aspose.html.dom.css/cssprimitivevalue/css_in/) | Значение является длиной (in). Значение можно получить, используя метод getFloatValue. |
| const [CSS_KHZ](../../com.aspose.html.dom.css/cssprimitivevalue/css_khz/) | Значение является частотой (kHz). Значение можно получить, используя метод getFloatValue. |
| const [CSS_MM](../../com.aspose.html.dom.css/cssprimitivevalue/css_mm/) | Значение является длиной (mm). Значение можно получить, используя метод getFloatValue. |
| const [CSS_MS](../../com.aspose.html.dom.css/cssprimitivevalue/css_ms/) | Значение является временем (ms). Значение можно получить, используя метод getFloatValue. |
| const [CSS_NUMBER](../../com.aspose.html.dom.css/cssprimitivevalue/css_number/) | Значение является простым числом. Значение можно получить, используя метод getFloatValue. |
| const [CSS_PC](../../com.aspose.html.dom.css/cssprimitivevalue/css_pc/) | Значение является длиной (pc). Значение можно получить, используя метод getFloatValue. |
| const [CSS_PERCENTAGE](../../com.aspose.html.dom.css/cssprimitivevalue/css_percentage/) | Значение является процентом. Значение можно получить, используя метод getFloatValue. |
| const [CSS_PT](../../com.aspose.html.dom.css/cssprimitivevalue/css_pt/) | Значение является длиной (pt). Значение можно получить, используя метод getFloatValue. |
| const [CSS_PX](../../com.aspose.html.dom.css/cssprimitivevalue/css_px/) | Значение является длиной (px). Значение можно получить, используя метод getFloatValue. |
| const [CSS_RAD](../../com.aspose.html.dom.css/cssprimitivevalue/css_rad/) | Значение является углом (rad). Значение можно получить, используя метод getFloatValue. |
| const [CSS_RECT](../../com.aspose.html.dom.css/cssprimitivevalue/css_rect/) | Значение является функцией rect. Значение можно получить, используя метод GetRectValue. |
| const [CSS_REM](../../com.aspose.html.dom.css/cssprimitivevalue/css_rem/) | Значение является длиной (rem). Значение можно получить, используя метод getFloatValue. |
| const [CSS_RGBCOLOR](../../com.aspose.html.dom.css/cssprimitivevalue/css_rgbcolor/) | Значение является цветом RGB. Значение можно получить, используя метод GetRGBColorValue. |
| const [CSS_S](../../com.aspose.html.dom.css/cssprimitivevalue/css_s/) | Значение является временем (s). Значение можно получить, используя метод getFloatValue. |
| const [CSS_STRING](../../com.aspose.html.dom.css/cssprimitivevalue/css_String/) | Значение является строкой STRING. Значение можно получить, используя метод getStringValue. |
| const [CSS_UNKNOWN](../../com.aspose.html.dom.css/cssprimitivevalue/css_unknown/) | Значение не является распознанным значением CSS2. Значение можно получить только, используя атрибут cssText. |
| const [CSS_URI](../../com.aspose.html.dom.css/cssprimitivevalue/css_uri/) | Значение является URI. Значение можно получить, используя метод getStringValue. |
| const [CSS_VH](../../com.aspose.html.dom.css/cssprimitivevalue/css_vh/) | Значение является процентом полной высоты области просмотра. |
| const [CSS_VMAX](../../com.aspose.html.dom.css/cssprimitivevalue/css_vmax/) | Значение является процентом ширины или высоты области просмотра, в зависимости от того, что больше. |
| const [CSS_VMIN](../../com.aspose.html.dom.css/cssprimitivevalue/css_vmin/) | Значение является процентом ширины или высоты области просмотра, в зависимости от того, что меньше. |
| const [CSS_VW](../../com.aspose.html.dom.css/cssprimitivevalue/css_vw/) | Значение представляет собой процент от полной ширины области просмотра. |

### См. также

* class [CSSValue](../cssvalue/)
* package [com.aspose.html.dom.css](../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../)
