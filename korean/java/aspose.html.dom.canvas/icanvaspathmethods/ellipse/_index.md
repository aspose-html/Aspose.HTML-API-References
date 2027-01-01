---
title: "ICanvasPathMethods.Ellipse"
second_title: "Aspose.HTML for Java API 참조"
description: "ICanvasPathMethods 메서드. 중심이 x y 위치에 있고 반경 radiusX와 radiusY인 타원을 경로에 추가합니다. 시작 각도 startAngle에서 시작하여 끝 각도 endAngle에서 끝나며, 주어진 방향에 따라 반시계 방향으로 진행하고 기본값은 시계 방향입니다."
type: docs

url: /ko/java/com.aspose.html.dom.canvas/icanvaspathmethods/ellipse/
---
## Ellipse(double, double, double, double, double, double, double) {#ellipse}

주어진 방향(반시계 방향, 기본값은 시계 방향)으로 (x, y) 위치를 중심으로 반경 radiusX와 radiusY인 타원을 추가합니다. 시작 각도는 startAngle, 종료 각도는 endAngle입니다.

```java
public void Ellipse(double x, double y, double radiusX, double radiusY, double rotation, 
    double startAngle, double endAngle)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| x | Double | 타원 중심 좌표의 x축입니다. |
| y | Double | 타원 중심 좌표의 y축입니다. |
| radiusX | Double | 타원의 장축 반경입니다. |
| radiusY | Double | 타원의 단축 반경입니다. |
| 회전 | Double | 이 타원의 회전이며, 라디안으로 표현됩니다. |
| startAngle | Double | 그려질 시작점으로, x축을 기준으로 측정하며 라디안으로 표현됩니다. |
| endAngle | Double | 그려질 끝 타원의 각도이며, 라디안으로 표현됩니다. |

### 또 보기

* interface [ICanvasPathMethods](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Ellipse(double, double, double, double, double, double, double, bool) {#ellipse_1}

주어진 방향(반시계 방향, 기본값은 시계 방향)으로 (x, y) 위치를 중심으로 반경 radiusX와 radiusY인 타원을 추가합니다. 시작 각도는 startAngle, 종료 각도는 endAngle입니다.

```java
public void Ellipse(double x, double y, double radiusX, double radiusY, double rotation, 
    double startAngle, double endAngle, bool anticlockwise)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| x | Double | 타원 중심 좌표의 x축입니다. |
| y | Double | 타원 중심 좌표의 y축입니다. |
| radiusX | Double | 타원의 장축 반경입니다. |
| radiusY | Double | 타원의 단축 반경입니다. |
| 회전 | Double | 이 타원의 회전이며, 라디안으로 표현됩니다. |
| startAngle | Double | 그려질 시작점으로, x축을 기준으로 측정하며 라디안으로 표현됩니다. |
| endAngle | Double | 그려질 끝 타원의 각도이며, 라디안으로 표현됩니다. |
| 반시계 방향 | Boolean | 옵션인 부울 값으로, true이면 타원을 반시계 방향(시계 반대 방향)으로 그리며, 그렇지 않으면 시계 방향으로 그립니다. |

### 또 보기

* interface [ICanvasPathMethods](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
