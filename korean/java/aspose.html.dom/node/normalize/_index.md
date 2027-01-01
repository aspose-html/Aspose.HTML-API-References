---
title: "Node.Normalize"
second_title: "Aspose.HTML for Java API 참조"
description: "Node 메서드. 이 Node 아래의 하위 트리 전체 깊이에 있는 모든 Text 노드(속성 노드 포함)를 구조(예: elements, comments, processing instructions, CDATA sections, entity references)만 남고 Text 노드가 인접하거나 비어 있지 않은 형태의 정상 형태로 변환합니다. 이를 통해 문서를 저장하고 다시 로드한 경우와 동일한 DOM 뷰를 보장할 수 있으며, 특정 문서 트리 구조에 의존하는 XPointer 조회와 같은 작업에 유용합니다. Node.ownerDocument에 연결된 DOMConfiguration 객체의 normalize-characters 매개변수가 true인 경우, 이 메서드는 Text 노드의 문자도 완전히 정규화합니다."
type: docs

url: /ko/java/com.aspose.html.dom/node/normalize/
---
## Node.Normalize method

모든 [`Text`](../../text/) 노드를 이 Node 아래의 하위 트리 전체 깊이에(속성 노드 포함) "정상" 형태로 변환합니다. 여기서 구조(예: [`elements`](../../element/), [`comments`](../../comment/), [`processing instructions`](../../processinginstruction/), [`CDATA sections`](../../cdatasection/), 그리고 [`entity references`](../../entityreference/))만이 [`Text`](../../text/) 노드들을 구분하며, 인접한 Text 노드나 빈 Text 노드가 존재하지 않습니다. 이를 통해 문서를 저장하고 다시 로드한 경우와 동일한 DOM 뷰를 보장할 수 있으며, 특정 문서 트리 구조에 의존하는 (예: XPointer [XPointer] 조회) 작업에 유용합니다. [`DOMConfiguration`](../../../com.aspose.html/configuration/) 객체의 "normalize-characters" 매개변수가 [`Node.ownerDocument`](../ownerdocument/)에 연결되어 true인 경우, 이 메서드는 Text 노드의 문자도 완전히 정규화합니다.

```java
public void Normalize()
```

### 또 보기

* class [Node](../)
* package [com.aspose.html.dom](../../../com.aspose.html.dom/)
* package [Aspose.HTML](../../../)
