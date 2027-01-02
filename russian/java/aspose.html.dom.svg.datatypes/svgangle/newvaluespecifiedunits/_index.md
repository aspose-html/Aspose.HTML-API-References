---
title: "SVGAngle.NewValueSpecifiedUnits"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод SVGAngle. Сбрасывает значение как число с соответствующим unitType, заменяя тем самым значения всех атрибутов объекта."
type: docs

url: /ru/java/com.aspose.html.dom.svg.datatypes/svgangle/newvaluespecifiedunits/
---
## SVGAngle.NewValueSpecifiedUnits method

Сбрасывает значение как число с соответствующим unitType, тем самым заменяя значения всех атрибутов объекта.

```java
public void NewValueSpecifiedUnits(ushort newUnitType, float valueInSpecifiedUnits)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| newUnitType | UInt16 | Тип единицы для значения (например, SVG_ANGLETYPE_DEG). |
| valueInSpecifiedUnits | Single | Значение угла. |

### Исключения

| исключение | условие |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | Код [`NOT_SUPPORTED_ERR`](../../../com.aspose.html.dom/domexception/not_supported_err/) Возникает, если unitType равен SVG_ANGLETYPE_UNKNOWN или не является допустимой константой типа единицы (одной из остальных констант SVG_ANGLETYPE_*, определённых в этом интерфейсе). |
| [dOMException](../../../com.aspose.html.dom/domexception/) | Код [`NO_MODIFICATION_ALLOWED_ERR`](../../../com.aspose.html.dom/domexception/no_modification_allowed_err/) Возникает, когда угол соответствует только для чтения атрибуту или когда сам объект только для чтения. |

### См. также

* class [SVGAngle](../)
* package [com.aspose.html.dom.svg.datatypes](../../../com.aspose.html.dom.svg.datatypes/)
* package [Aspose.HTML](../../../)
