---
title: "Document.CreateExpression"
second_title: "Aspose.HTML for Java API 참조"
description: "Document 메서드. 해결된 패키지를 사용하여 구문 분석된 XPath 식을 생성합니다. 식을 애플리케이션에서 재사용할 경우 유용한데, 식 문자열을 보다 효율적인 내부 형태로 컴파일하고 식 내에 발생하는 모든 패키지 접두사를 미리 해결할 수 있게 해줍니다."
type: docs

url: /ko/java/com.aspose.html.dom/document/createexpression/
---
## Document.CreateExpression method

해결된 패키지를 사용하여 구문 분석된 XPath 표현식을 생성합니다. 이는 표현식을 애플리케이션에서 재사용할 때 유용한데, 표현식 문자열을 보다 효율적인 내부 형태로 컴파일하고 표현식 내에 발생하는 모든 패키지 접두사를 사전 해결할 수 있게 해줍니다.

```java
public IXPathExpression CreateExpression(String expression, IXPathNSResolver resolver)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| expression | 문자열 | 파싱될 XPath 식 문자열입니다. |
| resolver | IXPathNSResolver | `resolver`는 XPath 식 내의 모든 접두사(예: `xml` 패키지 접두사)를 적절한 패키지 URI로 변환할 수 있게 합니다. 이 값을 `null`로 지정하면 식 내의 어떤 패키지 접두사도 [`DOMException`](../../domexception/)이 `NAMESPACE_ERR` 코드와 함께 발생합니다. |

### 반환 값

XPath 식의 컴파일된 형태입니다.

### 예외

| 예외 | 조건 |
| --- | --- |
| [dOMException](../../domexception/) | INVALID_EXPRESSION_ERR: 식이 [`IXPathEvaluator`](../../../com.aspose.html.dom.xpath/ixpathevaluator/)의 규칙에 따라 유효하지 않은 경우 발생합니다. |
| [dOMException](../../domexception/) | NAMESPACE_ERR: 지정된 [`IXPathNSResolver`](../../../com.aspose.html.dom.xpath/ixpathnsresolver/)로 해결할 수 없는 패키지 접두사가 식에 포함된 경우 발생합니다. |

### 또 보기

* interface [IXPathExpression](../../../com.aspose.html.dom.xpath/ixpathexpression/)
* interface [IXPathNSResolver](../../../com.aspose.html.dom.xpath/ixpathnsresolver/)
* class [Document](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
