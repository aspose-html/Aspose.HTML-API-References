---
title: "IFile Schnittstelle"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.io.IFile Schnittstelle. Ein File-Objekt ist ein Blob-Objekt mit einem Namensattribut, das ein String ist; es kann innerhalb der Webanwendung über einen Konstruktor erstellt werden oder ist ein Verweis auf eine Byte‑Sequenz einer Datei aus dem zugrunde liegenden Betriebssystem‑Dateisystem."
type: docs

url: /de/java/com.aspose.html.io/ifile/
---
## IFile interface

Ein File-Objekt ist ein Blob-Objekt mit einem name‑Attribut, das ein String ist; es kann innerhalb der Webanwendung über einen Konstruktor erstellt werden oder ist ein Verweis auf eine Byte‑Sequenz aus einer Datei des zugrunde liegenden (OS‑)Dateisystems.

```java
public interface IFile : IBlob
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [getLastModified](../../com.aspose.html.io/ifile/lastmodified/) Das Datum der letzten Änderung der Datei. Beim Abrufen, falls Benutzeragenten diese Information bereitstellen können, muss ein long long zurückgegeben werden, das die Zeit der letzten Änderung der Datei als Anzahl der Millisekunden seit dem Unix‑Epoch darstellt. |
| [getName](../../com.aspose.html.io/ifile/name/) Der Name der Datei. Beim Abrufen muss der Name der Datei als String zurückgegeben werden. |

### Siehe auch

* interface [IBlob](../iblob/)
* package [com.aspose.html.io](../../com.aspose.html.io/)
* package [Aspose.HTML](../../)
