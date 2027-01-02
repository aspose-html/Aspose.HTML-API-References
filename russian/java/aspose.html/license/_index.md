---
title: "License Класс"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "com.aspose.html.License class. Предоставляет методы лицензирования компонента"
type: docs

url: /ru/java/com.aspose.html/license/
---
## License class

Предоставляет методы для лицензирования компонента.

```java
public class License
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [License](license/)() | Инициализирует новый экземпляр этого класса. |

## Методы

| Имя | Описание |
| --- | --- |
| [setLicense](../../com.aspose.html/license/setlicense/#setlicense)(Stream) | Лицензирует компонент. |
| [setLicense](../../com.aspose.html/license/setlicense/#setlicense_1)(String) | Лицензирует компонент. |

## Примеры

В этом примере будет предпринята попытка найти файл лицензии с именем MyLicense.lic в папке, содержащей компонент, в папке, содержащей вызывающую сборку, в папке входной сборки и затем во встроенных ресурсах вызывающей сборки.

```java
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");
```

файл jar компонента:

```java
License license = new License();
license.setLicense("MyLicense.lic");
```

### См. также

* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
