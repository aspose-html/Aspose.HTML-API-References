---
title: "SVGListBase-1.RemoveItem"
second_title: "Aspose.HTML for Java API 참조"
description: "SVGListBase 메서드. 목록에서 기존 항목을 제거합니다."
type: docs

url: /ko/java/com.aspose.html.dom.svg.collections/svglistbase-1/removeitem/
---
## SVGListBase&lt;T&gt;.RemoveItem method

목록에서 기존 항목을 제거합니다.

```java
public T RemoveItem(ulong index)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| index | UInt64 | 제거할 항목의 인덱스입니다. 첫 번째 항목은 번호 0입니다. |

### 반환 값

제거된 항목입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | 코드 [`NO_MODIFICATION_ALLOWED_ERR`](../../../com.aspose.html.dom/domexception/no_modification_allowed_err/). 목록을 수정할 수 없을 때 발생합니다. |
| [dOMException](../../../com.aspose.html.dom/domexception/) | 코드 [`INDEX_SIZE_ERR`](../../../com.aspose.html.dom/domexception/index_size_err/). 인덱스 번호가 numberOfItems 이상인 경우 발생합니다. |

### 또 보기

* class [SVGListBase&lt;T&gt;](../)
* package [com.aspose.html.dom.svg.collections](../../../com.aspose.html.dom.svg.collections/)
* package [Aspose.HTML](../../../)
