---
title: "Интерфейс IFile"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Интерфейс com.aspose.html.io.IFile. Объект File представляет собой объект Blob с атрибутом name, который является строкой; он может быть создан в веб‑приложении через конструктор или быть ссылкой на последовательность байтов из файла файловой системы ОС."
type: docs

url: /ru/java/com.aspose.html.io/ifile/
---
## IFile interface

Объект File — это объект Blob с атрибутом name, который является строкой; он может быть создан в веб‑приложении через конструктор или является ссылкой на последовательность байтов из файла файловой системы (ОС).

```java
public interface IFile : IBlob
```

## Свойства

| Имя | Описание |
| --- | --- |
| [getLastModified](../../com.aspose.html.io/ifile/lastmodified/) Последняя дата изменения файла. При получении, если пользовательские агенты могут предоставить эту информацию, метод должен вернуть значение типа long long, установленное во время последнего изменения файла в миллисекундах, прошедших с эпохи Unix. |
| [getName](../../com.aspose.html.io/ifile/name/) Имя файла. При получении метод должен вернуть имя файла в виде строки. |

### См. также

* interface [IBlob](../iblob/)
* package [com.aspose.html.io](../../com.aspose.html.io/)
* package [Aspose.HTML](../../)
