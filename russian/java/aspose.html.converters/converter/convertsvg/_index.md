---
title: "Converter.ConvertSVG"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод Converter. Преобразовать SVG‑источник, представленный SVGDocument. Результатом являются выходные данные, сформированные реализацией интерфейса ICreateStreamProvider."
type: docs

url: /ru/java/com.aspose.html.converters/converter/convertsvg/
---
## ConvertSVG(SVGDocument, XpsSaveOptions, ICreateStreamProvider) {#convertsvg_6}

Преобразовать SVG‑источник, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(SVGDocument document, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| document | SVGDocument | Источник преобразования, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). |
| options | XpsSaveOptions | Использование объекта [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/#save-options). |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "simple.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Сформировать документ SVG в качестве источника преобразования
      using (var document = new SVGDocument(sourcePath, new Configuration()))
      {
			// Инициировать процесс конвертации с конфигурацией по умолчанию
			Converter.ConvertSVG(document, options, sp);
      }
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [SVGDocument](../../../com.aspose.html.dom.svg/svgdocument/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, XpsSaveOptions, ICreateStreamProvider) {#convertsvg_22}

Преобразовать SVG‑источник, представленный [`URL`](../../../com.aspose.html/url/). Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(Url url, XpsSaveOptions options, ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| options | XpsSaveOptions | [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) объект позволяет настроить процесс рендеринга. |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // Путь к исходному файлу формы
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourceUrl, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, Configuration, XpsSaveOptions, ICreateStreamProvider) {#convertsvg_14}

Преобразовать SVG‑источник, представленный [`URL`](../../../com.aspose.html/url/). Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(Url url, Configuration configuration, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | XpsSaveOptions | Использование объекта [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/#save-options). |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // Путь к исходному файлу формы
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourceUrl, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, XpsSaveOptions, ICreateStreamProvider) {#convertsvg_38}

Преобразовать SVG‑источник, представленный полным путём к файлу, в XPS. Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(String sourcePath, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| options | XpsSaveOptions | [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) объект позволяет настроить процесс рендеринга. |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "simple.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourcePath, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, Configuration, XpsSaveOptions, ICreateStreamProvider) {#convertsvg_30}

Преобразовать SVG‑источник, представленный полным путём к файлу, в XPS. Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(String sourcePath, Configuration configuration, 
    XpsSaveOptions options, ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | XpsSaveOptions | Использование объекта [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/#save-options). |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourcePath, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, XpsSaveOptions, ICreateStreamProvider) {#convertsvg_54}

Преобразовать SVG‑источник, представленный встроенным содержимым, в XPS. Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(String content, String baseUri, XpsSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| options | XpsSaveOptions | [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) объект позволяет настроить процесс рендеринга. |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(content, String.Empty, options, sp);
```

*OutputFolder - user output file path.

### См. также

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, Configuration, XpsSaveOptions, ICreateStreamProvider) {#convertsvg_46}

Преобразовать SVG‑источник, представленный встроенным содержимым, в XPS. Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(String content, String baseUri, Configuration configuration, 
    XpsSaveOptions options, ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | XpsSaveOptions | Использование объекта [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/#save-options). |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(content, String.Empty, new Configuration(), options, sp);
```

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(SVGDocument, DocSaveOptions, String) {#convertsvg_1}

Преобразовать SVG‑источник, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). Результатом является файл docx, сформированный путем к выходному файлу.

```java
public static void ConvertSVG(SVGDocument source, DocSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| source | SVGDocument | Источник преобразования, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| outputPath | String | Полный путь к файлу docx в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "simple.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Сформировать документ SVG в качестве источника преобразования
      using (var document = new SVGDocument(sourcePath, new Configuration()))
      {
        // Инициировать процесс конвертации с конфигурацией по умолчанию
        Converter.ConvertSVG(document, options, resultPath);
      }
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [SVGDocument](../../../com.aspose.html.dom.svg/svgdocument/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, DocSaveOptions, String) {#convertsvg_17}

Преобразуйте источник SVG, представленный через [`URL`](../../../com.aspose.html/url/). Результатом будет файл docx, сформированный по пути к файлу вывода.

```java
public static void ConvertSVG(Url url, DocSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| outputPath | String | Полный путь к файлу docx в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourceUrl, options, resultPath);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, Configuration, DocSaveOptions, String) {#convertsvg_9}

Преобразуйте источник SVG, представленный через [`URL`](../../../com.aspose.html/url/). Результатом будет файл docx, сформированный по пути к файлу вывода.

```java
public static void ConvertSVG(Url url, Configuration configuration, DocSaveOptions options, 
    String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| outputPath | String | Полный путь к файлу docx в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourceUrl, new Configuration(), options, resultPath);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, DocSaveOptions, String) {#convertsvg_33}

Преобразовать источник SVG, представленный полным путем к файлу, в DOCX. Результат — docx‑файл, сформированный по пути выходного файла.

```java
public static void ConvertSVG(String sourcePath, DocSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| outputPath | String | Полный путь к файлу docx в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourcePath, options, resultPath);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### См. также

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, Configuration, DocSaveOptions, String) {#convertsvg_25}

Преобразовать источник SVG, представленный полным путем к файлу, в DOCX. Результат — docx‑файл, сформированный по пути выходного файла.

```java
public static void ConvertSVG(String sourcePath, Configuration configuration, 
    DocSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| outputPath | String | Полный путь к файлу docx в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourcePath, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, DocSaveOptions, String) {#convertsvg_49}

Преобразовать SVG‑источник, представленный встроенным содержимым. Результат — файл DOCX, созданный по пути вывода.

```java
public static void ConvertSVG(String content, String baseUri, DocSaveOptions options, 
    String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| outputPath | String | Полный путь к файлу docx в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Формировать встроенное SVG‑содержимое
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(content, String.Empty, options, resultPath);
```

*OutputFolder - user output file path.

### См. также

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, Configuration, DocSaveOptions, String) {#convertsvg_41}

Преобразовать SVG‑источник, представленный встроенным содержимым. Результат — файл DOCX, созданный по пути вывода.

```java
public static void ConvertSVG(String content, String baseUri, Configuration configuration, 
    DocSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| outputPath | String | Полный путь к файлу docx в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Формировать встроенное SVG‑содержимое
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.docx");

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(content, String.Empty, new Configuration(), options, resultPath);
```

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(SVGDocument, DocSaveOptions, ICreateStreamProvider) {#convertsvg}

Преобразовать SVG‑источник, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(SVGDocument document, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| document | SVGDocument | Источник преобразования, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "simple.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Сформировать документ SVG в качестве источника преобразования
      using (var document = new SVGDocument(sourcePath, new Configuration()))
      {
        // Инициировать процесс конвертации с конфигурацией по умолчанию
        Converter.ConvertSVG(document, options, sp);
      }
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [SVGDocument](../../../com.aspose.html.dom.svg/svgdocument/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, DocSaveOptions, ICreateStreamProvider) {#convertsvg_16}

Преобразовать SVG‑источник, представленный [`URL`](../../../com.aspose.html/url/). Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(Url url, DocSaveOptions options, ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourceUrl, options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, Configuration, DocSaveOptions, ICreateStreamProvider) {#convertsvg_8}

Преобразуйте источник SVG, представленный через [`URL`](../../../com.aspose.html/url/). Результатом будет файл docx, сформированный по пути к файлу вывода.

```java
public static void ConvertSVG(Url url, Configuration configuration, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourceUrl, new Configuration(), options, sp);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, DocSaveOptions, ICreateStreamProvider) {#convertsvg_32}

Преобразуйте источник SVG, представленный полным путем к файлу, в DOCX. Результатом будут данные вывода, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(String sourcePath, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourcePath, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, Configuration, DocSaveOptions, ICreateStreamProvider) {#convertsvg_24}

Преобразуйте источник SVG, представленный полным путем к файлу, в DOCX. Результатом будут данные вывода, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(String sourcePath, Configuration configuration, 
    DocSaveOptions options, ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourcePath, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, DocSaveOptions, ICreateStreamProvider) {#convertsvg_48}

Преобразуйте источник SVG, представленный встроенным содержимым, в DOCX. Результатом будут данные вывода, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(String content, String baseUri, DocSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(content, String.Empty, options, sp);
```

*OutputFolder - user output file path.

### См. также

* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, Configuration, DocSaveOptions, ICreateStreamProvider) {#convertsvg_40}

Преобразуйте источник SVG, представленный встроенным содержимым, в DOCX. Результатом будут данные вывода, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(String content, String baseUri, Configuration configuration, 
    DocSaveOptions options, ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | DocSaveOptions | Использование объекта [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/#convert-svg-to-docx-using-docsaveoptions). |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-docx/) где вы найдете информацию о том, как преобразовать SVG в [DOCX](https://docs.fileformat.com/word-processing/docx/) используя методы ConvertSVG() класса Converter и как применить параметры [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в DOCX

Класс Converter предлагает несколько специализированных преобразований SVG в DOCX. Чтобы преобразовать SVG в DOCX, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете задать [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к файлу вывода результата или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера данных вывода. Создайте новый объект [`DocSaveOptions`](../../../com.aspose.html.saving/docsaveoptions/) с конкретными или настройками по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опций. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат DOCX с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to DOCX Converter](https://products.aspose.app/svg/en/conversion/svg), который преобразует SVG в DOCX с высоким качеством, быстро и просто. Просто загрузите, конвертируйте свои файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Укажите объект DocSaveOptions по умолчанию
      var options = new DocSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(content, String.Empty, new Configuration(), options, sp);
```

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [DocSaveOptions](../../../com.aspose.html.saving/docsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(SVGDocument, PdfSaveOptions, String) {#convertsvg_5}

Преобразуйте источник SVG, представленный через [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/), в PDF. Результатом будет файл pdf, сформированный по пути к файлу вывода.

```java
public static void ConvertSVG(SVGDocument source, PdfSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| source | SVGDocument | Источник преобразования, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| outputPath | String | Полный путь к PDF‑файлу в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "simple.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Сформировать документ SVG в качестве источника преобразования
      using (var document = new SVGDocument(sourcePath, new Configuration()))
      {
        // Инициировать процесс конвертации с конфигурацией по умолчанию
        Converter.ConvertSVG(document, options, resultPath);
      }
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [SVGDocument](../../../com.aspose.html.dom.svg/svgdocument/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, PdfSaveOptions, String) {#convertsvg_21}

Конвертировать SVG‑источник, представленный [`URL`](../../../com.aspose.html/url/). Результатом является PDF‑файл, сформированный по пути к выходному файлу.

```java
public static void ConvertSVG(Url url, PdfSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| outputPath | String | Полный путь к PDF‑файлу в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourceUrl, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, Configuration, PdfSaveOptions, String) {#convertsvg_13}

Конвертировать SVG‑источник, представленный [`URL`](../../../com.aspose.html/url/). Результатом является PDF‑файл, сформированный по пути к выходному файлу.

```java
public static void ConvertSVG(Url url, Configuration configuration, PdfSaveOptions options, 
    String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| outputPath | String | Полный путь к PDF‑файлу в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourceUrl, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, PdfSaveOptions, String) {#convertsvg_37}

Преобразовать SVG‑источник, указанный полным путем к файлу, в PDF. Результат — файл PDF, созданный по пути вывода.

```java
public static void ConvertSVG(String sourcePath, PdfSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| outputPath | String | Полный путь к PDF‑файлу в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, Configuration, PdfSaveOptions, String) {#convertsvg_29}

Преобразовать SVG‑источник, указанный полным путем к файлу, в PDF. Результат — файл PDF, созданный по пути вывода.

```java
public static void ConvertSVG(String sourcePath, Configuration configuration, 
    PdfSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| outputPath | String | Полный путь к PDF‑файлу в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourcePath, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, PdfSaveOptions, String) {#convertsvg_53}

Преобразовать SVG‑источник, представленный встроенным содержимым, в PDF. Результат — файл PDF, созданный по пути вывода.

```java
public static void ConvertSVG(String content, String baseUri, PdfSaveOptions options, 
    String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| outputPath | String | Полный путь к PDF‑файлу в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Формировать встроенное SVG‑содержимое
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(content, String.Empty, options, resultPath);
```

*OutputFolder - user output file path.

### См. также

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, Configuration, PdfSaveOptions, String) {#convertsvg_45}

Преобразовать SVG‑источник, представленный встроенным содержимым, в PDF. Результат — файл PDF, созданный по пути вывода.

```java
public static void ConvertSVG(String content, String baseUri, Configuration configuration, 
    PdfSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| outputPath | String | Полный путь к PDF‑файлу в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Формировать встроенное SVG‑содержимое
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.pdf");

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(content, String.Empty, new Configuration(), options, resultPath);
```

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(SVGDocument, PdfSaveOptions, ICreateStreamProvider) {#convertsvg_4}

Конвертировать SVG‑источник, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в PDF. Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(SVGDocument document, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| document | SVGDocument | Источник преобразования, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "simple.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Сформировать документ SVG в качестве источника преобразования
      using (var document = new SVGDocument(sourcePath, new Configuration()))
      {
        // Инициировать процесс конвертации с конфигурацией по умолчанию
        Converter.ConvertSVG(document, options, sp);
      }
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [SVGDocument](../../../com.aspose.html.dom.svg/svgdocument/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, PdfSaveOptions, ICreateStreamProvider) {#convertsvg_20}

Преобразовать SVG‑источник, представленный [`URL`](../../../com.aspose.html/url/). Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(Url url, PdfSaveOptions options, ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourceUrl, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, Configuration, PdfSaveOptions, ICreateStreamProvider) {#convertsvg_12}

Преобразовать SVG‑источник, представленный [`URL`](../../../com.aspose.html/url/). Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(Url url, Configuration configuration, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourceUrl, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, PdfSaveOptions, ICreateStreamProvider) {#convertsvg_36}

Конвертировать SVG‑источник, представленный полным путём к файлу, в PDF. Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(String sourcePath, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourcePath, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, Configuration, PdfSaveOptions, ICreateStreamProvider) {#convertsvg_28}

Конвертировать SVG‑источник, представленный полным путём к файлу, в PDF. Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(String sourcePath, Configuration configuration, 
    PdfSaveOptions options, ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourcePath, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, PdfSaveOptions, ICreateStreamProvider) {#convertsvg_52}

Конвертировать SVG‑источник, представленный встроенным содержимым, в PDF. Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(String content, String baseUri, PdfSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(content, String.Empty, options, sp);
```

*OutputFolder - user output file path.

### См. также

* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, Configuration, PdfSaveOptions, ICreateStreamProvider) {#convertsvg_44}

Конвертировать SVG‑источник, представленный встроенным содержимым, в PDF. Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(String content, String baseUri, Configuration configuration, 
    PdfSaveOptions options, ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | PdfSaveOptions | Использование объекта [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/#save-options). |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [article](https://docs.aspose.com/html/net/converting-between-formats/svg-to-pdf/), где вы найдете информацию о том, как преобразовать SVG в PDF с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в PDF

Класс Converter предлагает несколько специализированных преобразований SVG в PDF. Чтобы преобразовать SVG в PDF, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`PdfSaveOptions`](../../../com.aspose.html.saving/pdfsaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в PDF‑результат с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to PDF Converter](https://products.aspose.app/svg/en/conversion/svg-to-pdf), который преобразует SVG в PDF с высоким качеством, легко и быстро. Просто загрузите, конвертируйте ваши файлы и получите результаты за несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Определить объект PdfSaveOptions по умолчанию
      var options = new PdfSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(content, String.Empty, new Configuration(), options, sp);
```

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [PdfSaveOptions](../../../com.aspose.html.saving/pdfsaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(SVGDocument, ImageSaveOptions, String) {#convertsvg_3}

Конвертировать SVG‑источник, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). Результатом является файл изображения, сформированный по пути к выходному файлу.

```java
public static void ConvertSVG(SVGDocument source, ImageSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| source | SVGDocument | Источник преобразования, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| outputPath | String | Полный путь к файлу изображения в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "simple.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions();

      // Сформировать документ SVG в качестве источника преобразования
      using (var document = new SVGDocument(sourcePath, new Configuration()))
      {
        // Инициировать процесс конвертации с конфигурацией по умолчанию
        Converter.ConvertSVG(document, options, resultPath);
      }
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [SVGDocument](../../../com.aspose.html.dom.svg/svgdocument/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, ImageSaveOptions, String) {#convertsvg_19}

Преобразуйте SVG‑источник, представленный через [`URL`](../../../com.aspose.html/url/). Результатом будет файл изображения, сформированный по указанному пути вывода.

```java
public static void ConvertSVG(Url url, ImageSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| outputPath | String | Полный путь к файлу изображения в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.jpg");

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions(ImageFormat.Jpeg);

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourceUrl, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, Configuration, ImageSaveOptions, String) {#convertsvg_11}

Преобразуйте SVG‑источник, представленный через [`URL`](../../../com.aspose.html/url/). Результатом будет файл изображения, сформированный по указанному пути вывода.

```java
public static void ConvertSVG(Url url, Configuration configuration, ImageSaveOptions options, 
    String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| outputPath | String | Полный путь к файлу изображения в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.png");

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourceUrl, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, ImageSaveOptions, String) {#convertsvg_35}

Преобразовать SVG‑источник, указанный полным путем к файлу, в изображение. Результат — файл изображения, созданный по пути вывода.

```java
public static void ConvertSVG(String sourcePath, ImageSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| outputPath | String | Полный путь к файлу изображения в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.jpg");

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions(ImageFormat.Jpeg);

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, Configuration, ImageSaveOptions, String) {#convertsvg_27}

Преобразовать SVG‑источник, указанный полным путем к файлу, в изображение. Результат — файл изображения, созданный по пути вывода.

```java
public static void ConvertSVG(String sourcePath, Configuration configuration, 
    ImageSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| outputPath | String | Полный путь к файлу изображения в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.png");

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourcePath, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, ImageSaveOptions, String) {#convertsvg_51}

Преобразовать SVG‑источник, представленный встроенным содержимым, в изображение. Результат — файл изображения, созданный по пути вывода.

```java
public static void ConvertSVG(String content, String baseUri, ImageSaveOptions options, 
    String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| outputPath | String | Полный путь к файлу изображения в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Формировать встроенное SVG‑содержимое
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.png");

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(content, String.Empty, options, resultPath);
```

*OutputFolder - user output file path.

### См. также

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, Configuration, ImageSaveOptions, String) {#convertsvg_43}

Преобразовать SVG‑источник, представленный встроенным содержимым, в изображение. Результат — файл изображения, созданный по пути вывода.

```java
public static void ConvertSVG(String content, String baseUri, Configuration configuration, 
    ImageSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| outputPath | String | Полный путь к файлу изображения в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Формировать встроенное SVG‑содержимое
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.jpg");

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions(ImageFormat.Jpeg);

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(content, String.Empty, new Configuration(), options, resultPath);
```

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(SVGDocument, ImageSaveOptions, ICreateStreamProvider) {#convertsvg_2}

Преобразовать SVG‑источник, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(SVGDocument document, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| document | SVGDocument | Источник преобразования, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "simple.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Сформировать документ SVG в качестве источника преобразования
      using (var document = new SVGDocument(sourcePath, new Configuration()))
      {
        // Инициировать процесс конвертации
        Converter.ConvertSVG(document, options, sp);
      }
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [SVGDocument](../../../com.aspose.html.dom.svg/svgdocument/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, ImageSaveOptions, ICreateStreamProvider) {#convertsvg_18}

Преобразовать SVG‑источник, представленный [`URL`](../../../com.aspose.html/url/). Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(Url url, ImageSaveOptions options, ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions(ImageFormat.Bmp);

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourceUrl, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, Configuration, ImageSaveOptions, ICreateStreamProvider) {#convertsvg_10}

Преобразовать SVG‑источник, представленный [`URL`](../../../com.aspose.html/url/). Результатом являются выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) .

```java
public static void ConvertSVG(Url url, Configuration configuration, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourceUrl, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, ImageSaveOptions, ICreateStreamProvider) {#convertsvg_34}

Преобразуйте SVG‑источник, представленный полным путём к файлу, в изображение. Результатом будут выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(String sourcePath, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions();

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourcePath, options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, Configuration, ImageSaveOptions, ICreateStreamProvider) {#convertsvg_26}

Преобразуйте SVG‑источник, представленный полным путём к файлу, в изображение. Результатом будут выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(String sourcePath, Configuration configuration, 
    ImageSaveOptions options, ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions(ImageFormat.Tiff);

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourcePath, new Configuration(), options, sp);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, ImageSaveOptions, ICreateStreamProvider) {#convertsvg_50}

Преобразуйте SVG‑источник, представленный встроенным содержимым, в изображение. Результатом будут выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(String content, String baseUri, ImageSaveOptions options, 
    ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| provider | ICreateStreamProvider | Известно (см. [`FileCreateStreamProvider`](../../../com.aspose.html.io/filecreatestreamprovider/)) или пользовательская реализация интерфейса [`ICreateStreamP﻿rovider`](../../../com.aspose.html.io/icreatestreamprovider/). |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(content, String.Empty, options, sp);
```

*OutputFolder - user output file path.

### См. также

* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, Configuration, ImageSaveOptions, ICreateStreamProvider) {#convertsvg_42}

Преобразуйте SVG‑источник, представленный встроенным содержимым, в изображение. Результатом будут выходные данные, сформированные реализацией интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

```java
public static void ConvertSVG(String content, String baseUri, Configuration configuration, 
    ImageSaveOptions options, ICreateStreamProvider provider)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | ImageSaveOptions | [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) использование объекта позволяет настроить процесс рендеринга. Вы можете указать [`page size`](../../../com.aspose.html.rendering/renderingoptions/pagesetup/), [`margins`](../../../com.aspose.html.drawing/page/margin/), [`CSS media-type`](../../../com.aspose.html.rendering/mediatype/), и т.д. |
| provider | ICreateStreamProvider | Реализация [`interface`](../../../com.aspose.html.io/icreatestreamprovider/), которая будет использоваться для получения выходного потока. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

Обратитесь к [статья](https://docs.aspose.com/html/net/converting-between-formats/svg-to-jpg/), где вы найдёте информацию о том, как конвертировать SVG в JPG с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/). Другие популярные статьи о форматах изображений: [конвертация SVG в PNG](https://docs.aspose.com/html/net/converting-between-formats/svg-to-png/), [конвертация SVG в BMP](https://docs.aspose.com/html/net/converting-between-formats/svg-to-bmp/), [конвертация SVG в GIF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-gif/) и [конвертация SVG в TIFF](https://docs.aspose.com/html/net/converting-between-formats/svg-to-tiff/).

Конвертировать SVG в изображение

Класс Converter предлагает несколько специфических для SVG конвертаций в изображение в популярных форматах. Чтобы конвертировать SVG в изображение, вам следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник конвертации. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника конвертации. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) как источник конвертации или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат конвертации. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`ImageSaveOptions`](../../../com.aspose.html.saving/imagesaveoptions/) с конкретными или значениями по умолчанию. Обратите внимание, что формат изображения по умолчанию — PNG. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG в виде изображения с тремя или более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн [SVG to JPG Converter](https://products.aspose.app/svg/en/conversion/svg-to-jpg), который преобразует SVG в JPG с высоким качеством, просто и быстро. Просто загрузите, конвертируйте файлы и получите результаты за несколько секунд!

Другие популярные конвертеры изображений для разных форматов можно найти здесь: [SVG to PNG Converter](https://products.aspose.app/svg/en/conversion/svg-to-png), [SVG to BMP Converter](https://products.aspose.app/svg/en/conversion/svg-to-bmp), [SVG to GIF Converter](https://products.aspose.app/svg/en/conversion/svg-to-gif) и [SVG to TIFF Converter](https://products.aspose.app/svg/en/conversion/svg-to-tiff).

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO; 
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Использовать одну из реализаций ICreateStreamProvider
      ICreateStreamProvider sp = new FileCreateStreamProvider(resultPath);

      // Определите объект ImageSaveOptions по умолчанию
      var options = new ImageSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(content, String.Empty, new Configuration(), options, sp);
```

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [ImageSaveOptions](../../../com.aspose.html.saving/imagesaveoptions/)
* interface [ICreateStreamProvider](../../../com.aspose.html.io/icreatestreamprovider/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(SVGDocument, XpsSaveOptions, String) {#convertsvg_7}

Преобразуйте SVG‑источник, представленный через [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). Результатом будет файл XPS, сформированный по пути выходного файла.

```java
public static void ConvertSVG(SVGDocument source, XpsSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| source | SVGDocument | Источник преобразования, представленный [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/). |
| options | XpsSaveOptions | Использование объекта [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/#save-options). |
| outputPath | String | Полный путь к файлу xps в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "simple.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result");

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Сформировать документ SVG в качестве источника преобразования
      using (var document = new SVGDocument(sourcePath, new Configuration()))
      {
		// Инициировать процесс конвертации с конфигурацией по умолчанию
		Converter.ConvertSVG(document, options, resultPath);
      }
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [SVGDocument](../../../com.aspose.html.dom.svg/svgdocument/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, XpsSaveOptions, String) {#convertsvg_23}

Преобразуйте SVG‑источник, представленный через [`URL`](../../../com.aspose.html/url/). Результатом будет файл XPS, сформированный по пути выходного файла.

```java
public static void ConvertSVG(Url url, XpsSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| options | XpsSaveOptions | Использование объекта [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/#save-options). |
| outputPath | String | Полный путь к файлу xps в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте URL на основе входного пути к файлу
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourceUrl, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(Url, Configuration, XpsSaveOptions, String) {#convertsvg_15}

Преобразуйте SVG‑источник, представленный через [`URL`](../../../com.aspose.html/url/). Результатом будет файл XPS, сформированный по пути выходного файла.

```java
public static void ConvertSVG(Url url, Configuration configuration, XpsSaveOptions options, 
    String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| url | Url | Документ‑источник SVG [`URL`](../../../com.aspose.html/url/) — предоставляет объектное представление универсального идентификатора (URL). |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | XpsSaveOptions | Использование объекта [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/#save-options). |
| outputPath | String | Полный путь к файлу xps в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
...
      // Создайте Url на основе пути входного файла
      var sourceUrl = new Url(Path.Combine(InputFolder, "sample.svg"));

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourceUrl, new Configuration(), options, resultPath);





*InputFolder - user source file path.

```

*OutputFolder - user output file path.

### См. также

* class [Url](../../../com.aspose.html/url/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, XpsSaveOptions, String) {#convertsvg_39}

Преобразовать SVG‑источник, указанный полным путем к файлу, в XPS. Результат — файл XPS, созданный по пути вывода.

```java
public static void ConvertSVG(String sourcePath, XpsSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| options | XpsSaveOptions | [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) объект позволяет настроить процесс рендеринга. |
| outputPath | String | Полный путь к файлу xps в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(sourcePath, options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, Configuration, XpsSaveOptions, String) {#convertsvg_31}

Преобразовать SVG‑источник, указанный полным путем к файлу, в XPS. Результат — файл XPS, созданный по пути вывода.

```java
public static void ConvertSVG(String sourcePath, Configuration configuration, 
    XpsSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourcePath | String | Полный путь к файлу SVG‑источника. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | XpsSaveOptions | Использование объекта [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/#save-options). |
| outputPath | String | Полный путь к файлу xps в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // Путь к исходному файлу формы
      var sourcePath = Path.Combine(InputFolder, "sample.svg");

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(sourcePath, new Configuration(), options, resultPath);
```

*InputFolder - user source file path.

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, XpsSaveOptions, String) {#convertsvg_55}

Преобразовать SVG‑источник, представленный встроенным содержимым, в XPS. Результат — файл XPS, созданный по пути вывода.

```java
public static void ConvertSVG(String content, String baseUri, XpsSaveOptions options, 
    String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| options | XpsSaveOptions | [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) объект позволяет настроить процесс рендеринга. |
| outputPath | String | Полный путь к файлу xps в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // Формировать встроенное SVG‑содержимое
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Инициировать процесс конвертации
      Converter.ConvertSVG(content, String.Empty, options, resultPath);
```

*OutputFolder - user output file path.

### См. также

* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)

---

## ConvertSVG(String, String, Configuration, XpsSaveOptions, String) {#convertsvg_47}

Преобразовать SVG‑источник, представленный встроенным содержимым, в XPS. Результат — файл XPS, созданный по пути вывода.

```java
public static void ConvertSVG(String content, String baseUri, Configuration configuration, 
    XpsSaveOptions options, String outputPath)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| content | String | Строка в качестве встроенного SVG‑содержимого. |
| baseUri | String | Базовый URI документа. Он будет объединён с путём текущего каталога для формирования абсолютного URL. |
| configuration | Configuration | Конфигурация среды. Представляет объект контекста [`configuration`](../../../com.aspose.html/configuration/) который используется для настройки параметров среды для приложения. |
| options | XpsSaveOptions | Использование объекта [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) позволяет настроить процесс рендеринга. Для получения дополнительной информации см. [Aspose Documentation](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/#save-options). |
| outputPath | String | Полный путь к файлу xps в качестве результата конвертации. |

## Примечания

Конвертер SVG

[SVG](https://docs.fileformat.com/page-description-language/svg/) files are Scalable Vector Graphics Files that use XML based text format for describing the appearance of an image. The word Scalable refers to the fact that SVG can be scaled to different sizes without losing any quality. A text-based description of such files makes them independent of resolution. It is one of the most used formats for website building and print graphics to achieve scalability.

[XPS](https://docs.fileformat.com/page-description-language/xps/) is a document storage and viewing format developed by Microsoft. An XPS file has a set of advantages that support security features, such as digital signatures to provide greater document security and more.

Обратитесь к [статье](https://docs.aspose.com/html/net/converting-between-formats/svg-to-xps/) где вы найдете информацию о том, как преобразовать SVG в XPS с помощью методов ConvertSVG() класса [`Converter`](../) и как применить параметры [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) и [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/).

Преобразовать SVG в XPS

Класс Converter предлагает несколько специфических для SVG преобразований в XPS. Чтобы преобразовать SVG в XPS, следует выполнить один из простых сценариев, состоящий из нескольких шагов:

Источник преобразования. Обнаружьте существующий локальный файл SVG или удалённый [`Url`](../../../com.aspose.html/url/) в качестве источника преобразования. Вы также можете определить [`SVGDocument`](../../../com.aspose.html.dom.svg/svgdocument/) в качестве источника преобразования или даже использовать встроенное SVG‑содержимое, представленное строковым источником. Результат преобразования. Укажите путь к выходному файлу или используйте известную или пользовательскую реализацию интерфейса [`ICreateStreamProvider`](../../../com.aspose.html.io/icreatestreamprovider/) в качестве буфера выходных данных. Создайте новый объект [`XpsSaveOptions`](../../../com.aspose.html.saving/xpssaveoptions/) с конкретными или значениями по умолчанию. Вы также можете добавить [`configuration`](../../../com.aspose.html/configuration/) в качестве параметра опции. Используйте метод ConvertSVG() класса Converter, чтобы сохранить SVG как результат XPS с тремя и более параметрами в зависимости от сценария пользователя. Онлайн‑конвертер SVG

Aspose.HTML предлагает бесплатный онлайн‑инструмент [SVG to XPS Converter](https://products.aspose.app/svg/en/conversion/svg-to-xps) который преобразует SVG в XPS с высоким качеством, быстро и просто. Просто загрузите, преобразуйте файлы и получите результаты через несколько секунд!

Исходный код

Вы можете скачать полные примеры и файлы данных с [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation/tree/main/content/tests-net).

## Примеры

```java
import System.IO;
import com.aspose.html.io;
import com.aspose.html.saving;  
import com.aspose.html.converters;  
... 
      // Формировать встроенное SVG‑содержимое
      var content = @"<svg xmlns=""http://www.w3.org/2000/svg"" width=""100"" height=""100"">
        <circle cx=""50"" cy=""50"" r=""40"" stroke=""green"" stroke-width=""4"" fill=""yellow"" />
        </svg>";

      // Сформировать путь к результирующему файлу
      var resultPath = Path.Combine(OutputFolder, "result.xps");

      // Определить объект XpsSaveOptions по умолчанию
      var options = new XpsSaveOptions();

      // Инициировать процесс конвертации с конфигурацией по умолчанию
      Converter.ConvertSVG(content, String.Empty, new Configuration(), options, resultPath);
```

*OutputFolder - user output file path.

### См. также

* class [Configuration](../../../com.aspose.html/configuration/)
* class [XpsSaveOptions](../../../com.aspose.html.saving/xpssaveoptions/)
* class [Converter](../)
* package [com.aspose.html.converters](../../../com.aspose.html.converters/)
* package [Aspose.HTML](../../../)
