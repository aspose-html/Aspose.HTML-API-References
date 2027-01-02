---
title: "Converter.ConvertTemplate"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод Converter. Объединить источник шаблона, представленный HTMLDocument, с данными шаблона XML JSON. Результатом является html‑файл, сформированный по пути вывода."
type: docs

url: /ru/java/com.aspose.html.converters/converter/converttemplate/
---
## ConvertTemplate(HTMLDocument, TemplateData, TemplateLoadOptions, String) {#converttemplate_7}

Объединить источник шаблона, представленный [`HTMLDocument`](../../../com.aspose.html/htmldocument/), с данными шаблона (XML, JSON). Результатом является html‑файл, сформированный по пути вывода.

```java
public static void ConvertTemplate(HTMLDocument template, TemplateData data, 
    TemplateLoadOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| template | HTMLDocument | Объединение скелета источника, представленного [`HTMLDocument`](../../../com.aspose.html/htmldocument/). |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |
| outputPath | String | Полный путь к HTML‑файлу как результат вывода конвертации. |

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к файлу исходного скелета html формы
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");
      
      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();

      // Создать HTML‑документ в качестве источника конвертации
      var document = new HTMLDocument(sourcePath, new Configuration());

      // Инициировать процесс конвертации
      Converter.ConvertTemplate(document, templateData, options, resultPath);

      // Очистить ресурсы
      document.Dispose();





*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

```

*OutputFolder - user output file path.

### См. также

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(Url, TemplateData, TemplateLoadOptions, String) {#converttemplate_9}

Объединить шаблонный HTML‑источник, представленный по [`URL`](../../../com.aspose.html/url/), с данными шаблона (XML, JSON). Результатом будет HTML‑файл, сформированный по пути выходного файла.

```java
public static void ConvertTemplate(Url url, TemplateData data, TemplateLoadOptions options, 
    String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Объединение скелета HTML‑источника, представленного по [`URL`](../../../com.aspose.html/url/). |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |
| outputPath | String | Полный путь к HTML‑файлу как результат вывода конвертации. |

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создать URL скелетного HTML‑источника
      var sourceUrl = new Url(Path.Combine(InputFolder, "source.html"));

      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();

      // Инициировать процесс конвертации
      Converter.ConvertTemplate(sourceUrl, templateData, options, resultPath);





*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

```

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(Url, Configuration, TemplateData, TemplateLoadOptions, String) {#converttemplate_8}

Объединить шаблонный HTML‑источник, представленный по [`URL`](../../../com.aspose.html/url/), с данными шаблона (XML, JSON). Результатом будет HTML‑файл, сформированный по пути выходного файла.

```java
public static void ConvertTemplate(Url url, Configuration configuration, TemplateData data, 
    TemplateLoadOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Объединение скелета HTML‑источника, представленного по [`URL`](../../../com.aspose.html/url/). |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |
| outputPath | String | Полный путь к HTML‑файлу как результат вывода конвертации. |

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создать URL скелетного HTML‑источника
      var sourceUrl = new Url(Path.Combine(InputFolder, "source.html"));

      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertTemplate(sourceUrl, new Configuration(), templateData, options, resultPath);
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, TemplateData, TemplateLoadOptions, String) {#converttemplate_11}

Объединить HTML‑источник шаблона, указанный полным путем к файлу, с данными шаблона (XML, JSON). Результатом будет HTML‑файл, сформированный по указанному пути вывода.

```java
public static void ConvertTemplate(String sourcePath, TemplateData data, 
    TemplateLoadOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Объединение скелета HTML‑источника, представленного полным путем к файлу. |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |
| outputPath | String | Полный путь к HTML‑файлу как результат вывода конвертации. |

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к файлу исходного скелета html формы
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();

      // Инициировать процесс конвертации
      Converter.ConvertTemplate(sourcePath, templateData, options, resultPath);
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### См. также

* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, Configuration, TemplateData, TemplateLoadOptions, String) {#converttemplate_10}

Объединить HTML‑источник шаблона, указанный полным путем к файлу, с данными шаблона (XML, JSON). Результатом будет HTML‑файл, сформированный по указанному пути вывода.

```java
public static void ConvertTemplate(String sourcePath, Configuration configuration, 
    TemplateData data, TemplateLoadOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Объединение скелета HTML‑источника, представленного полным путем к файлу. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |
| outputPath | String | Полный путь к HTML‑файлу как результат вывода конвертации. |

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к файлу исходного скелета html формы
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertTemplate(sourcePath, new Configuration(), templateData, options, resultPath);
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, String, TemplateData, TemplateLoadOptions, String) {#converttemplate_13}

Объединить HTML‑источник шаблона, представленный встроенным содержимым, с данными шаблона (XML, JSON). Результатом будет HTML‑файл, сформированный по указанному пути вывода.

```java
public static void ConvertTemplate(String content, String baseUrl, TemplateData data, 
    TemplateLoadOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Объединение скелета HTML‑источника, представленного встроенным содержимым String. |
| baseUrl | String | Базовый URI HTML‑шаблона. Он будет объединён с путем текущего каталога для формирования абсолютного URL. |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |
| outputPath | String | Полный путь к HTML‑файлу как результат вывода конвертации. |

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
	  // Создать встроенное содержимое источника в качестве шаблона
      String templateContent =
        "<html>" + 
        "<body>" +
        "<div data_merge=\"{{#foreach Person}}\">" +
        "<p>{{Title}}</p>" +
        "<p>Name: {{Name}} Surname: {{Surname}}</p>" +
        "<p>Address:</p>" +
        "<p>{{Address.Number}}, {{Address.Street}} {{Address.City}}</p>" +
        "</div>" +
        "</body></html>";
       
      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Создать вывод как результат объединения 
      var resultFilePath = Path.Combine(OutputFolder, "result.html");

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();
	  
      // Инициировать процесс конвертации
      Converter.ConvertTemplate(templateContent, String.Empty, templateData, options, resultFilePath);

*TemplateFolder - user template data folder.
*OutputFolder - user output file path.

Below is sample data file to merge with source

<?xml version="1.0" encoding="utf-8" ?>
<Data>
	<Person>
	<Title>Title 1</Title>
	<Name>John</Name>
	<Surname>Smith</Surname>
	<Address>
		<Number>200</Number>
		<Street>Austin rd.</Street>
		<City>Dallas</City>
	</Address>
	</Person>
	<Person>
	<Title>Title 2</Title>
	<Name>Mike</Name>
	<Surname>Milbert</Surname>
	<Address>
		<Number>126</Number>
		<Street>First Avenue</Street>
		<City>Chicago</City>
	</Address>
	</Person>
</Data>
```

### См. также

* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, String, Configuration, TemplateData, TemplateLoadOptions, String) {#converttemplate_12}

Объединить HTML‑источник шаблона, представленный встроенным содержимым, с данными шаблона (XML, JSON). Результатом будет HTML‑файл, сформированный по указанному пути вывода.

```java
public static void ConvertTemplate(String content, String baseUrl, Configuration configuration, 
    TemplateData data, TemplateLoadOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Объединение скелета HTML‑источника, представленного встроенным содержимым String. |
| baseUrl | String | Базовый URI HTML‑шаблона. Он будет объединён с путем текущего каталога для формирования абсолютного URL. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |
| outputPath | String | Полный путь к HTML‑файлу как результат вывода конвертации. |

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
   // Создать встроенное содержимое источника в качестве шаблона
   String templateContent =
    "<html>" + 
    "<body>" +
    "<div data_merge=\"{{#foreach Person}}\">" +
    "<p>{{Title}}</p>" +
    "<p>Name: {{Name}} Surname: {{Surname}}</p>" +
    "<p>Address:</p>" +
    "<p>{{Address.Number}}, {{Address.Street}} {{Address.City}}</p>" +
    "</div>" +
    "</body></html>";
    
   // Путь к файлу данных шаблона формы xml (json)
   var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

   // Определить экземпляр объекта TemplateData
   var templateData = new TemplateData(templateDataPath);

   // Создать вывод как результат объединения 
   var resultFilePath = Path.Combine(OutputFolder, "result.html");

   // Определить экземпляр объекта конфигурации
   var configuration = new Configuration();

   // Определить объект TemplateLoadOptions по умолчанию
   var options = new TemplateLoadOptions();

   // Инициировать процесс конвертации с конфигурацией по умолчанию
   Converter.ConvertTemplate(templateContent, String.Empty,
        configuration, templateData, options, resultFilePath);
```

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

Ниже находится файл данных для объединения с источником в качестве шаблона

```java
<?xml version="1.0" encoding="utf-8" ?>
<Data>
	<Person>
	<Title>Title 1</Title>
	<Name>John</Name>
	<Surname>Smith</Surname>
	<Address>
		<Number>200</Number>
		<Street>Austin rd.</Street>
		<City>Dallas</City>
	</Address>
	</Person>
	<Person>
	<Title>Title 2</Title>
	<Name>Mike</Name>
	<Surname>Milbert</Surname>
	<Address>
		<Number>126</Number>
		<Street>First Avenue</Street>
		<City>Chicago</City>
	</Address>
	</Person>
</Data>
```

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(HTMLDocument, TemplateData, TemplateLoadOptions) {#converttemplate}

Объединить шаблонный источник, представленный [`HTMLDocument`](../../../com.aspose.html/htmldocument/), с данными шаблона (XML, JSON). Результатом будет новый сформированный HTMLDocument, который можно сохранить в файл.

```java
public static HTMLDocument ConvertTemplate(HTMLDocument template, TemplateData data, 
    TemplateLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| template | HTMLDocument | Объединение скелета источника, представленного [`HTMLDocument`](../../../com.aspose.html/htmldocument/). |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |

### Возвращаемое значение

Созданный [`HTMLDocument`](../../../com.aspose.html/htmldocument/) как результат конвертации, который можно сохранить по пути к выходному файлу.

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к файлу исходного скелета html формы
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();
      
      // Создать HTML‑документ в качестве источника конвертации
      using (var template = new HTMLDocument(sourcePath, new Configuration()))
      {
        // Инициировать процесс конвертации
        var document = Converter.ConvertTemplate(template, templateData, options);
         
        // Сохранить результат со связанными ресурсами
        document.Save(new Url(resultPath));
      }





*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

```

*OutputFolder - user output file path.

### См. также

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(Url, TemplateData, TemplateLoadOptions) {#converttemplate_2}

Объединить шаблонный HTML‑источник, представленный по [`URL`](../../../com.aspose.html/url/), с данными шаблона (XML, JSON). Результатом будет новый сформированный [`HTMLDocument`](../../../com.aspose.html/htmldocument/), который можно сохранить в файл.

```java
public static HTMLDocument ConvertTemplate(Url url, TemplateData data, TemplateLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Объединение скелета HTML‑источника, представленного по [`URL`](../../../com.aspose.html/url/). |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |

### Возвращаемое значение

Созданный [`HTMLDocument`](../../../com.aspose.html/htmldocument/) как результат конвертации, который можно сохранить по пути к выходному файлу.

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создать URL к файлу скелетного HTML‑источника
      var sourceUrl = new Url(Path.Combine(InputFolder, "source.html"));

      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();

      // Инициировать процесс конвертации
      using (var document = Converter.ConvertTemplate(sourceUrl, templateData, options))
      {
        // Сохранить результат со связанными ресурсами
        document.Save(new Url(resultPath));
      }
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### См. также

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Url](../../../com.aspose.html/url/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(Url, Configuration, TemplateData, TemplateLoadOptions) {#converttemplate_1}

Объединить шаблонный HTML‑источник, представленный по [`URL`](../../../com.aspose.html/url/), с данными шаблона (XML, JSON). Результатом будет новый сформированный [`HTMLDocument`](../../../com.aspose.html/htmldocument/), который можно сохранить в файл.

```java
public static HTMLDocument ConvertTemplate(Url url, Configuration configuration, TemplateData data, 
    TemplateLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Объединение скелета HTML‑источника, представленного по [`URL`](../../../com.aspose.html/url/). |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |

### Возвращаемое значение

Созданный [`HTMLDocument`](../../../com.aspose.html/htmldocument/) как результат конвертации, который можно сохранить по пути к выходному файлу.

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создать URL к файлу скелетного HTML‑источника
      var sourceUrl = new Url(Path.Combine(InputFolder, "source.html"));

      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      using (var document = Converter.ConvertTemplate(sourceUrl, new Configuration(), templateData, options))
      {
        // Сохранить результат со связанными ресурсами
        document.Save(new Url(resultPath));
      }
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### См. также

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, TemplateData, TemplateLoadOptions) {#converttemplate_4}

Объединить шаблонный HTML‑источник, представленный полным путем к файлу, с данными шаблона (XML, JSON). Результатом будет новый сформированный [`HTMLDocument`](../../../com.aspose.html/htmldocument/), который можно сохранить в файл.

```java
public static HTMLDocument ConvertTemplate(String sourcePath, TemplateData data, 
    TemplateLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Объединение скелета HTML‑источника, представленного полным путем к файлу. |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |

### Возвращаемое значение

Созданный [`HTMLDocument`](../../../com.aspose.html/htmldocument/) как результат конвертации, который можно сохранить по пути к выходному файлу.

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к файлу исходного скелета html формы
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();

      // Инициировать процесс конвертации
      using (var document = Converter.ConvertTemplate(sourcePath, templateData, options))
      {
        // Сохранить результат со связанными ресурсами
        document.Save(new Url(resultPath));
      }
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### См. также

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, Configuration, TemplateData, TemplateLoadOptions) {#converttemplate_3}

Объединить шаблонный HTML‑источник, представленный полным путем к файлу, с данными шаблона (XML, JSON). Результатом будет новый сформированный [`HTMLDocument`](../../../com.aspose.html/htmldocument/), который можно сохранить в файл.

```java
public static HTMLDocument ConvertTemplate(String sourcePath, Configuration configuration, 
    TemplateData data, TemplateLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Объединение скелета HTML‑источника, представленного полным путем к файлу. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |

### Возвращаемое значение

Созданный [`HTMLDocument`](../../../com.aspose.html/htmldocument/) как результат конвертации, который можно сохранить по пути к выходному файлу.

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к файлу исходного скелета html формы
      var sourcePath = Path.Combine(InputFolder, "source.html");

      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.html");

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      using (var document = Converter.ConvertTemplate(sourcePath, new Configuration(), templateData, options))
      {
        // Сохранить результат со связанными ресурсами
        document.Save(new Url(resultPath));
      }
```

*InputFolder - user source template folder.

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### См. также

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, String, TemplateData, TemplateLoadOptions) {#converttemplate_6}

Объединить шаблонный HTML‑источник, представленный встроенным содержимым, с данными шаблона (XML, JSON). Результатом будет новый сформированный [`HTMLDocument`](../../../com.aspose.html/htmldocument/), который можно сохранить в файл.

```java
public static HTMLDocument ConvertTemplate(String content, String baseUrl, TemplateData data, 
    TemplateLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Объединение скелета HTML‑источника, представленного встроенным содержимым String. |
| baseUrl | String | Базовый URI HTML‑шаблона. Он будет объединён с путем текущего каталога для формирования абсолютного URL. |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |

### Возвращаемое значение

Созданный [`HTMLDocument`](../../../com.aspose.html/htmldocument/) как результат конвертации, который можно сохранить по пути к выходному файлу.

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создать встроенное содержимое источника в качестве шаблона
      String templateContent =
        "<html>" +
        "<body>" +
        "<div data_merge=\"{{#foreach Person}}\">" +
        "<p>{{Title}}</p>" +
        "<p>Name: {{Name}} Surname: {{Surname}}</p>" +
        "<p>Address:</p>" +
        "<p>{{Address.Number}}, {{Address.Street}} {{Address.City}}</p>" +
        "</div>" +
        "</body></html>";

      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Создать вывод как результат объединения 
      var resultFilePath = Path.Combine(OutputFolder, "result.html");

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();

      // Инициировать процесс конвертации и сохранить результат
      using (var document = Converter.ConvertTemplate(
        templateContent, String.Empty,
        templateData,
        options))
      {
        document.Save(new Url(resultFilePath));
      }
```

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### См. также

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertTemplate(String, String, Configuration, TemplateData, TemplateLoadOptions) {#converttemplate_5}

Объединить шаблонный HTML‑источник, представленный встроенным содержимым, с данными шаблона (XML, JSON). Результатом будет новый сформированный [`HTMLDocument`](../../../com.aspose.html/htmldocument/), который можно сохранить в файл.

```java
public static HTMLDocument ConvertTemplate(String content, String baseUrl, 
    Configuration configuration, TemplateData data, TemplateLoadOptions options)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Объединение скелета HTML‑источника, представленного встроенным содержимым String. |
| baseUrl | String | Базовый URI HTML‑шаблона. Он будет объединён с путем текущего каталога для формирования абсолютного URL. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| данные | TemplateData | Данные шаблона для объединения — подстановка (XML, JSON). |
| options | TemplateLoadOptions | [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/) объектный экземпляр. Он используется для определения, совпадают ли имена шаблона и элементов данных, независимо от регистра (опции). |

### Возвращаемое значение

Созданный [`HTMLDocument`](../../../com.aspose.html/htmldocument/) как результат конвертации, который можно сохранить по пути к выходному файлу.

## Примечания

Объединитель шаблонов

Идея объединения шаблонов состоит в создании HTML‑документа на основе html‑шаблона и заполнении его данными из источника. Aspose.HTML предоставляет синтаксис встроенных выражений для работы с шаблонами и различными типами источников данных, такими как XML и JSON. См. [article](https://docs.aspose.com/html/net/converting-between-formats/html-template/), где вы можете найти дополнительную информацию об объединении шаблонов и использовании метода ConvertTemplate().

Шаги конвертации (объединения)

[`Converter`](../) class offers few ways to merge html source with template data wherein you should follow one of simple scenarios consists of few steps:

Источник шаблона. Определите источник HTML‑шаблона через файл, [`URL`](../../../com.aspose.html/url/), [`HTMLDocument`](../../../com.aspose.html/htmldocument/), объектный экземпляр или даже через встроенный контент. Результат конвертации. Вы можете получить непосредственно полученный HTMLDocument или определить путь выходного файла результата в зависимости от сигнатуры метода. Создайте экземпляр [`TemplateLoadOptions`](../../../com.aspose.html.loading/templateloadoptions/). Используйте метод ConvertTemplate() класса Converter для объединения шаблона с данными. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создать встроенное содержимое источника в качестве шаблона
      String templateContent =
        "<html>" + 
        "<body>" +
        "<div data_merge=\"{{#foreach Person}}\">" +
        "<p>{{Title}}</p>" +
        "<p>Name: {{Name}} Surname: {{Surname}}</p>" +
        "<p>Address:</p>" +
        "<p>{{Address.Number}}, {{Address.Street}} {{Address.City}}</p>" +
        "</div>" +
        "</body></html>";
       
      // Путь к файлу данных шаблона формы xml (json)
      var templateDataPath = Path.Combine(TemplateFolder, "templateData.xml");

      // Определить экземпляр объекта TemplateData
      var templateData = new TemplateData(templateDataPath);

      // Создать вывод как результат объединения 
      var resultFilePath = Path.Combine(OutputFolder, "result.html");

      // Определить экземпляр объекта конфигурации
      var configuration = new Configuration();

      // Определить объект TemplateLoadOptions по умолчанию
      var options = new TemplateLoadOptions();

      // Инициировать процесс конвертации и сохранить результат
      using (var document = Converter.ConvertTemplate(
        templateContent, String.Empty,
        configuration,
        templateData,
        options))
      {
        document.Save(new Url(resultFilePath));
      }
```

*TemplateFolder - user template data folder.

*OutputFolder - user output file path.

### См. также

* class [HTMLDocument](../../../com.aspose.html/htmldocument/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [TemplateData](../../templatedata/)
* class [TemplateLoadOptions](../../../com.aspose.html.loading/templateloadoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)
