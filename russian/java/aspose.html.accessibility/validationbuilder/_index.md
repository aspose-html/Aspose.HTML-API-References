---
title: "Класс ValidationBuilder"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Класс com.aspose.html.accessibility.ValidationBuilder. Класс ValidationBuilder предоставляет конкретные реализации шагов конфигурации. Определяет методы и настройки для класса ValidationSettings"
type: docs

url: /ru/java/com.aspose.html.accessibility/validationbuilder/
---
## ValidationBuilder class

Класс ValidationBuilder предоставляет конкретные реализации шагов конфигурации. Определяет методы и настройки для класса ValidationSettings.

```java
public class ValidationBuilder
```

## Свойства

| Имя | Описание |
| --- | --- |
| static [getAll](../../com.aspose.html.accessibility/validationbuilder/all/) Включает настройки всех уровней и всех технологий |
| static [getDefault](../../com.aspose.html.accessibility/validationbuilder/default/) Настройки по умолчанию: используется только General технологии и уровень критерия Lowest |
| static [getNone](../../com.aspose.html.accessibility/validationbuilder/none/) Настройки None — параметры не указаны. |

## Методы

| Имя | Описание |
| --- | --- |
| [allLevels](../../com.aspose.html.accessibility/validationbuilder/alllevels/)() | Метод, который устанавливает все уровни критериев. И указывает, что документ будет проверяться согласно критериям всех трёх уровней. |
| [allTechnologies](../../com.aspose.html.accessibility/validationbuilder/alltechnologies/)() | Метод, который устанавливает все технологии для проверки критерия |
| [setHTMLTags](../../com.aspose.html.accessibility/validationbuilder/sethtmltags/)(params String[]) | Список html‑тегов для проверки. Если теги не указаны явно, массив тегов пуст, и проверка проходит по всем. |
| [useCSS](../../com.aspose.html.accessibility/validationbuilder/usecss/)() | Метод, который включает технологии CSS в набор правил |
| [useFailures](../../com.aspose.html.accessibility/validationbuilder/usefailures/)() | Метод, который включает Failures в набор правил |
| [useGeneral](../../com.aspose.html.accessibility/validationbuilder/usegeneral/)() | Метод, который включает General технологии в набор правил |
| [useHighestLevel](../../com.aspose.html.accessibility/validationbuilder/usehighestlevel/)() | Использовать высший уровень AAA критерия в правилах |
| [useHTML](../../com.aspose.html.accessibility/validationbuilder/usehtml/)() | Метод, который включает технологии HTML в набор правил |
| [useLowestLevel](../../com.aspose.html.accessibility/validationbuilder/uselowestlevel/)() | Использовать наименьший уровень A критерия в правилах |
| [useMiddleLevel](../../com.aspose.html.accessibility/validationbuilder/usemiddlelevel/)() | Использовать средний уровень AA критерия в правилах |
| [useScript](../../com.aspose.html.accessibility/validationbuilder/usescript/)() | Метод, включающий технологии ClientSideScript в набор правил |

### См. также

* package [com.aspose.html.accessibility](../../com.aspose.html.accessibility/)
* package [Aspose.HTML](../../)
