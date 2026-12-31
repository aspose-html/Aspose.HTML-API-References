---
title: "IBlob Schnittstelle"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.io.IBlob Schnittstelle. Ein Blob-Objekt bezieht sich auf eine Byte‑Sequenz und hat ein Größenattribut, das die Gesamtzahl der Bytes in der Sequenz angibt, sowie ein Typ‑Attribut, das ein ASCII‑kodierter String in Kleinbuchstaben ist und den Medientyp der Byte‑Sequenz darstellt."
type: docs

url: /de/java/com.aspose.html.io/iblob/
---
## IBlob interface

Ein Blob-Objekt verweist auf eine Byte‑Sequenz und besitzt ein size‑Attribut, das die Gesamtzahl der Bytes in der Byte‑Sequenz angibt, sowie ein type‑Attribut, das ein ASCII‑kodierter String in Kleinbuchstaben ist und den Medientyp der Byte‑Sequenz darstellt.

```java
public interface IBlob
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [getSize](../../com.aspose.html.io/iblob/size/) Gibt die Größe der Byte‑Sequenz in Bytes zurück. Beim Abrufen müssen konforme Benutzeragenten die Gesamtzahl der Bytes zurückgeben, die von einem FileReader‑ oder FileReaderSync‑Objekt gelesen werden können, oder 0, wenn der Blob keine zu lesenden Bytes enthält. |
| [getType](../../com.aspose.html.io/iblob/type/) Der ASCII‑kodierte String in Kleinbuchstaben, der den Medientyp des Blob darstellt. Beim Abrufen müssen Benutzeragenten den Typ eines Blob als ASCII‑kodierten String in Kleinbuchstaben zurückgeben, sodass er nach der Umwandlung in eine Byte‑Sequenz ein parsbarer MIME‑Typ ist, oder den leeren String – 0 Bytes – wenn der Typ nicht bestimmt werden kann. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [slice](../../com.aspose.html.io/iblob/slice/)(ulong, ulong, String) | Gibt ein neues Blob‑Objekt zurück, dessen Bytes vom optionalen Start‑Parameter bis (aber ohne) den optionalen End‑Parameter reichen, und mit einem Typ‑Attribut, das den Wert des optionalen contentType‑Parameters enthält. |

### Siehe auch

* package [com.aspose.html.io](../../com.aspose.html.io/)
* package [Aspose.HTML](../../)
