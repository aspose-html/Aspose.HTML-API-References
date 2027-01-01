---
title: "SVGGraphicsElement.GetScreenCTM"
second_title: "Aspose.HTML for Java API 참조"
description: "SVGGraphicsElement 메서드. 현재 사용자 단위에서 변환 행렬을 반환합니다(즉, transform 속성이 있으면 적용된 후) 이를 부모 사용자 에이전트가 픽셀로 인식하는 단위에 맞춥니다. 디스플레이 장치의 경우 이상적으로 물리적 화면 픽셀을 나타냅니다. 물리적 픽셀 크기를 알 수 없는 다른 장치나 환경에서는 CSS2 픽셀 정의와 유사한 알고리즘을 사용할 수 있습니다. 이 요소가 문서 트리에 연결되지 않은 경우 null이 반환된다는 점에 유의하십시오. 이 메서드는 getClientCTM이라는 이름이 더 적절했겠지만, 역사적 이유로 getScreenCTM이라는 이름을 유지합니다."
type: docs

url: /ko/java/com.aspose.html.dom.svg/svggraphicselement/getscreenctm/
---
## SVGGraphicsElement.GetScreenCTM method

현재 사용자 단위(‘transform’ 속성이 적용된 경우)에서 상위 사용자 에이전트가 인식하는 "픽셀"까지의 변환 행렬을 반환합니다. 디스플레이 장치의 경우 이는 이상적으로 물리적인 화면 픽셀을 나타냅니다. 물리적 픽셀 크기를 알 수 없는 다른 장치나 환경에서는 CSS2 정의의 "픽셀"과 유사한 알고리즘을 사용할 수 있습니다. 이 요소가 문서 트리에 연결되어 있지 않으면 null이 반환됩니다. 이 메서드는 getClientCTM이라는 이름이 더 적절했겠지만, 역사적 이유로 getScreenCTM이라는 이름이 유지됩니다.

```java
public SVGMatrix GetScreenCTM()
```

### 반환 값

주어진 변환 행렬을 정의하는 SVGMatrix 객체.

### 또 보기

* class [SVGMatrix](../../../com.aspose.html.dom.svg.datatypes/svgmatrix/)
* class [SVGGraphicsElement](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)
