---
title: "ICanvasPathMethods.Arc"
second_title: "Aspose.HTML for Java API 참조"
description: "ICanvasPathMethods 메서드. 중심이 x y 위치에 있고 반경 r인 호를 경로에 추가합니다. 시작 각도 startAngle에서 시작하여 끝 각도 endAngle에서 끝나며, 주어진 방향에 따라 반시계 방향으로 진행하고 기본값은 시계 방향입니다."
type: docs

url: /ko/java/com.aspose.html.dom.canvas/icanvaspathmethods/arc/
---
## Arc(double, double, double, double, double) {#arc}

주어진 방향(반시계 방향, 기본값은 시계 방향)으로 (x, y) 위치를 중심으로 반경 r인 호를 추가합니다. 시작 각도는 startAngle, 종료 각도는 endAngle입니다.

```java
public void Arc(double x, double y, double radius, double startAngle, double endAngle)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| x | Double | 호의 중심의 x 좌표입니다. |
| y | Double | 호의 중심의 y 좌표입니다. |
| radius | Double | 호의 반경. |
| startAngle | Double | 호가 시작되는 각도이며, 양의 x축을 기준으로 시계 방향으로 측정하고 라디안으로 표현됩니다. |
| endAngle | Double | 호가 끝나는 각도이며, 양의 x축을 기준으로 시계 방향으로 측정하고 라디안으로 표현됩니다. |

### 또 보기

* interface [ICanvasPathMethods](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Arc(double, double, double, double, double, bool) {#arc_1}

주어진 방향(반시계 방향, 기본값은 시계 방향)으로 (x, y) 위치를 중심으로 반경 r인 호를 추가합니다. 시작 각도는 startAngle, 종료 각도는 endAngle입니다.

```java
public void Arc(double x, double y, double radius, double startAngle, double endAngle, 
    bool counterclockwise)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| x | Double | 호의 중심의 x 좌표입니다. |
| y | Double | 호의 중심의 y 좌표입니다. |
| radius | Double | 호의 반경. |
| startAngle | Double | 호가 시작되는 각도이며, 양의 x축을 기준으로 시계 방향으로 측정하고 라디안으로 표현됩니다. |
| endAngle | Double | 호가 끝나는 각도이며, 양의 x축을 기준으로 시계 방향으로 측정하고 라디안으로 표현됩니다. |
| 반시계 방향 | Boolean | 두 각도 사이의 호를 반시계 방향으로 그리게 합니다. 기본값은 시계 방향으로 그려집니다. |

### 또 보기

* interface [ICanvasPathMethods](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
