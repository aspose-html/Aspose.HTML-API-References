---
title: "NodeList 클래스"
second_title: "Aspose.HTML for Java API 참조"
description: "com.aspose.html.collections.NodeList 클래스. NodeList는 컬렉션이 어떻게 구현되는지를 정의하거나 제한하지 않고 노드의 순서가 있는 컬렉션에 대한 추상화를 제공합니다."
type: docs

url: /ko/java/com.aspose.html.collections/nodelist/
---
## NodeList class

NodeList는 노드의 순서가 있는 컬렉션에 대한 추상화를 제공하지만, 이 컬렉션이 어떻게 구현되는지는 정의하거나 제한하지 않습니다.

```java
public abstract class NodeList : DOMObject, IEnumerable<Node>
```

## 속성

| 이름 | 설명 |
| --- | --- |
| abstract [getItem](../../com.aspose.html.collections/nodelist/item/) 메서드는 컬렉션에서 인덱스 번째 항목을 반환합니다. 인덱스가 리스트의 노드 수보다 크거나 같으면 null을 반환합니다. |
| abstract [getLength](../../com.aspose.html.collections/nodelist/length/) 리스트에 있는 노드 수입니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| abstract [GetEnumerator](../../com.aspose.html.collections/nodelist/getenumerator/)() | 컬렉션을 순회하는 열거자를 반환합니다. |
| [getPlatformType](../../com.aspose.html.collections/nodelist/getplatformtype/)() | 이 메서드는 ECMAScript 객체 유형을 검색하는 데 사용됩니다. |

### 또 보기

* class [DOMObject](../../com.aspose.html.dom/domobject/)
* class [Node](../../com.aspose.html.dom/node/)
* package [com.aspose.html.collections](../../com.aspose.html.collections/)
* package [Aspose.HTML](../../)
