---
title: "ICSS2Properties.Display"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "Свойство ICSS2Properties. Значения этого свойства имеют следующие значения"
type: docs

url: /ru/java/com.aspose.html.dom.css/icss2properties/display/
---
## ICSS2Properties.Display property

Значения этого свойства имеют следующие значения:

block — Это значение заставляет элемент генерировать основной блочный контейнер. inline — Это значение заставляет элемент генерировать один или несколько встроенных контейнеров. list-item — Это значение заставляет элемент (например, LI в HTML) генерировать основной блочный контейнер и встроенный контейнер списка. Для получения информации о списках и примеров форматирования списков см. раздел о [lists](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#lists). marker — Это значение объявляет [generated content](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html) перед или после контейнера как маркер. Это значение следует использовать только с псевдоэлементами [:before и :after](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#before-after-content), прикреплёнными к блочным элементам. В остальных случаях значение интерпретируется как «inline». См. раздел о [markers](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#markers) для получения дополнительной информации. none — Это значение заставляет элемент не генерировать никаких контейнеров в [formatting structure](https://www.w3.org/TR/1998/REC-CSS2-19980512/intro.html#formatting-structure) (т.е. элемент не влияет на раскладку). Вложенные элементы также не генерируют контейнеры; это поведение нельзя переопределить, задав свойство ['display'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-display) у вложенных элементов. Обратите внимание, что значение display «none» не создаёт невидимый контейнер; оно не создаёт контейнер вообще. CSS содержит механизмы, позволяющие элементу генерировать контейнеры в структуре форматирования, которые влияют на форматирование, но сами не видимы. См. раздел о [visibility](https://www.w3.org/TR/1998/REC-CSS2-19980512/visufx.html#visibility) для подробностей. run-in и compact — Эти значения создают либо блочные, либо встроенные контейнеры в зависимости от контекста. Свойства применяются к контейнерам run-in и compact в зависимости от их окончательного статуса (встроенный уровень или блочный уровень). Например, свойство ['white-space'](https://www.w3.org/TR/1998/REC-CSS2-19980512/text.html#propdef-white-space) применяется только если контейнер становится блочным. table, inline-table, table-row-group, [table-column](https://www.w3.org/TR/1998/REC-CSS2-19980512/tables.html#value-def-table-column), table-column-group, table-header-group, table-footer-group, table-row, table-cell и table-caption — Эти значения заставляют элемент вести себя как элемент таблицы (с учётом ограничений, описанных в главе о [tables](https://www.w3.org/TR/1998/REC-CSS2-19980512/tables.html)).

```java
public String Display { get; set; }
```

### Возвращаемое значение

свойство display

### См. также

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
