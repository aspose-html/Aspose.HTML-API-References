---
title: "TypeInfo.IsDerivedFrom"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Метод TypeInfo. Этот метод возвращает, существует ли наследование между определением ссылочного типа, т.е. TypeInfo, на котором вызывается метод, и другим определением типа, т.е. переданным в параметрах."
type: docs

url: /ru/java/com.aspose.html.dom/typeinfo/isderivedfrom/
---
## TypeInfo.IsDerivedFrom method

Этот метод возвращает, существует ли производное отношение между определением ссылочного типа, т.е. TypeInfo, на котором вызывается метод, и другим определением типа, т.е. переданным в качестве параметра.

```java
public bool IsDerivedFrom(String typeNamespaceArg, String typeNameArg, ulong derivationMethod)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| typeNamespaceArg | String | пакет другого определения типа |
| typeNameArg | String | имя другого определения типа. |
| derivationMethod | UInt64 | тип наследования и условия, применяемые между двумя типами, как описано в списке констант, предоставленном в этом интерфейсе. |

### Возвращаемое значение

Если схема документа является DTD или к документу не привязана схема, этот метод всегда возвращает false. Если схема документа является XML Schema, метод вернёт true, если определение ссылочного типа наследуется от другого определения типа в соответствии с параметром derivationMethod. Если значение параметра равно 0 (ни один бит не установлен в 1 для параметра derivationMethod), метод вернёт true, если другое определение типа может быть достигнуто рекурсивным обходом любой комбинации {base type definition}, {item type definition} или {member type definitions} из определения ссылочного типа.

### См. также

* class [TypeInfo](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
