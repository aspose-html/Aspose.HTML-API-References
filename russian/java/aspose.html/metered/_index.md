---
title: "Класс Metered"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Класс com.aspose.html.Metered. Предоставляет методы для установки метрированного ключа"
type: docs

url: /ru/java/com.aspose.html/metered/
---
## Metered class

Предоставляет методы для установки измеряемого ключа.

```java
public class Metered
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Metered](metered/)() | Инициализирует новый экземпляр этого класса. |

## Методы

| Имя | Описание |
| --- | --- |
| [setMeteredKey](../../com.aspose.html/metered/setmeteredkey/)(String, String) | Устанавливает публичный и приватный ключ для измеряемой лицензии. Если вы приобретаете измеряемую лицензию, при запуске приложения следует вызвать этот API, обычно этого достаточно. Однако если постоянно не удаётся загрузить данные о потреблении и проходит более 24 часов, лицензия будет переведена в статус оценки; чтобы избежать этого, следует регулярно проверять статус лицензии, и если он находится в статусе оценки, вызвать этот API снова. |
| static [GetConsumptionCredit](../../com.aspose.html/metered/getconsumptioncredit/)() | Получает кредит потребления |
| static [GetConsumptionQuantity](../../com.aspose.html/metered/getconsumptionquantity/)() | Получает размер файла потребления |
| static [IsMeteredLicensed](../../com.aspose.html/metered/ismeteredlicensed/)() | Проверить, лицензирована ли измеряемая лицензия |

## Примеры

В этом примере будет предпринята попытка установить публичный и приватный ключ измеряемой лицензии

```java
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

файл jar компонента:

```java
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### См. также

* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
