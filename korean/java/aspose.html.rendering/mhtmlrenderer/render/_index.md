---
title: "MhtmlRenderer.Render"
second_title: "Aspose.HTML for Java API 참조"
description: "MhtmlRenderer 메서드. 지정된 IDevice에 여러 MHTML 문서를 렌더링합니다. 렌더링은 리소스 로드 네트워크 작업, 활성 타이머, 애니메이션 작업이 없거나 지정된 시간 제한이 경과했을 때 수행됩니다."
type: docs

url: /ko/java/com.aspose.html.rendering/mhtmlrenderer/render/
---
## Render(IDevice, TimeSpan, params Stream[]) {#render_10}

지정된 [`IDevice`](../../idevice/)에 여러 MHTML 문서를 렌더링합니다. 렌더링은 리소스 로드 네트워크 작업, 활성 타이머, 애니메이션 작업이 없거나 지정된 시간 제한이 경과했을 때 수행됩니다.

```java
public void Render(IDevice device, TimeSpan timeout, params Stream[] sources)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 장치 | IDevice | 디바이스. |
| timeout | TimeSpan | 대기할 밀리초 수를 나타내는 TimeSpan이거나, 무한히 대기하기 위해 -1밀리초를 나타내는 TimeSpan입니다. |
| 문서 | Stream[] | 렌더링할 문서. |

### 또 보기

* interface [IDevice](../../idevice/)
* class [MhtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, CancellationToken, params Stream[]) {#render_9}

특정 [`IDevice`](../../idevice/)에 여러 MHTML 문서를 렌더링하는 메서드를 정의하고, 작업 취소를 요청하기 위해 취소 토큰을 사용합니다.

```java
public void Render(IDevice device, CancellationToken cancellationToken, 
    params Stream[] sources)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 장치 | IDevice | 출력 장치. |
| cancellationToken | CancellationToken | 작업이 완료될 때까지 관찰할 CancellationToken. |
| 소스 | Stream[] | 렌더링할 MHTML 문서. |

### 또 보기

* interface [IDevice](../../idevice/)
* class [MhtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, Stream, Configuration) {#render_4}

지정된 [`IDevice`](../../idevice/)에 MHTML 문서를 렌더링합니다.

```java
public void Render(IDevice device, Stream source, Configuration configuration)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 장치 | IDevice | 디바이스. |
| 문서 | Stream | 문서. |
| configuration | Configuration | 구성입니다. |

### 또 보기

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [MhtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, Stream, Configuration, TimeSpan) {#render_5}

지정된 [`IDevice`](../../idevice/)에 MHTML 문서를 렌더링합니다. 렌더링은 리소스 로드 네트워크 작업, 활성 타이머, 애니메이션 작업이 없거나 지정된 시간 제한이 경과했을 때 수행됩니다.

```java
public void Render(IDevice device, Stream source, Configuration configuration, TimeSpan timeout)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 장치 | IDevice | 디바이스. |
| 문서 | Stream | 문서. |
| configuration | Configuration | 구성입니다. |
| timeout | TimeSpan | 대기할 밀리초 수를 나타내는 TimeSpan이거나, 무한히 대기하기 위해 -1밀리초를 나타내는 TimeSpan입니다. |

### 또 보기

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [MhtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, IList&lt;Stream&gt;, Configuration) {#render_1}

지정된 [`IDevice`](../../idevice/)에 여러 MHTML 문서를 렌더링합니다.

```java
public void Render(IDevice device, IList<Stream> sources, Configuration configuration)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 장치 | IDevice | 디바이스. |
| 문서 | IList`1 | 렌더링할 문서들의 IList. |
| configuration | Configuration | 구성입니다. |

### 또 보기

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [MhtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)

---

## Render(IDevice, IList&lt;Stream&gt;, Configuration, TimeSpan) {#render_2}

지정된 [`IDevice`](../../idevice/)에 여러 MHTML 문서를 렌더링합니다. 렌더링은 리소스 로드 네트워크 작업, 활성 타이머, 애니메이션 작업이 없거나 지정된 시간 제한이 경과했을 때 수행됩니다.

```java
public void Render(IDevice device, IList<Stream> sources, Configuration configuration, 
    TimeSpan timeout)
```

| 매개변수 | 유형 | 설명 |
| --- | --- | --- |
| 장치 | IDevice | 디바이스. |
| 문서 | IList`1 | 렌더링할 문서들의 IList. |
| configuration | Configuration | 구성입니다. |
| timeout | TimeSpan | 대기할 밀리초 수를 나타내는 TimeSpan이거나, 무한히 대기하기 위해 -1밀리초를 나타내는 TimeSpan입니다. |

### 또 보기

* interface [IDevice](../../idevice/)
* class [Configuration](../../../com.aspose.html/configuration/)
* class [MhtmlRenderer](../)
* package [com.aspose.html.rendering](../../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../../)
