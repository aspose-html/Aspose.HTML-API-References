---
title: "IWindow 인터페이스"
second_title: "Aspose.HTML for Java API 참조"
description: "com.aspose.html.window.IWindow 인터페이스. window 객체는 DOM 문서를 포함하는 창을 나타냅니다."
type: docs

url: /ko/java/com.aspose.html.window/iwindow/
---
## IWindow interface

window 객체는 DOM 문서를 포함하는 창을 나타냅니다.

```java
public interface IWindow : IDisposable, IDocumentView, IEventTarget, IGlobalEventHandlers, 
    IWindowEventHandlers, IWindowTimers
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [getDocument](../../com.aspose.html.window/iwindow/document/) document 속성은 Window 객체의 최신 Document 객체를 반환해야 합니다. |
| [getFrameElement](../../com.aspose.html.window/iwindow/frameelement/) Document의 frameElement 객체. |
| [getLocalStorage](../../com.aspose.html.window/iwindow/localstorage/) 키/값 쌍을 사용자 에이전트에 저장할 수 있는 Storage 객체를 반환합니다. |
| [getLocation](../../com.aspose.html.window/iwindow/location/) Window 인터페이스의 location 속성은 해당 Window 객체의 Document에 대한 Location 객체를 반환해야 합니다. |
[getName]
[setName] The name attribute of the Window object must, on getting, return the current name of the browsing context, and, on setting, set the name of the browsing context to the new value. |
| [getOpener](../../com.aspose.html.window/iwindow/opener/) Window 객체의 opener IDL 속성을 조회할 때, 현재 브라우징 컨텍스트가 생성된 브라우징 컨텍스트(오프너 브라우징 컨텍스트)의 WindowProxy 객체가 존재하고 아직 사용 가능하며 현재 브라우징 컨텍스트가 오프너를 포기하지 않은 경우 이를 반환해야 합니다; 그렇지 않으면 null을 반환해야 합니다. 설정할 때, 새 값이 null이면 현재 브라우징 컨텍스트는 오프너를 포기해야 합니다; 새 값이 다른 값이면 사용자 에이전트는 Window 객체의 [[DefineOwnProperty]] 내부 메서드를 호출하여 속성 이름 "opener"를 키로 사용하고, Property Descriptor { [[Value]]: value, [[Writable]]: true, [[Enumerable]]: true, [[Configurable]]: true }를 속성 기술자로 전달해야 하며, 여기서 value는 새 값입니다. |
| [getParent](../../com.aspose.html.window/iwindow/parent/) 브라우징 컨텍스트 b에 있는 Document의 Window 객체에 대한 parent IDL 속성은, 부모 브라우징 컨텍스트가 존재한다면(즉, b가 자식 브라우징 컨텍스트인 경우) 그 부모 브라우징 컨텍스트의 WindowProxy 객체를 반환하고, 그렇지 않으면(b 자체가 최상위 브라우징 컨텍스트이거나 분리된 중첩 브라우징 컨텍스트인 경우) b 자체의 WindowProxy 객체를 반환해야 합니다. |
| [getSelf](../../com.aspose.html.window/iwindow/self/) Window 객체의 브라우징 컨텍스트에 해당하는 WindowProxy 객체를 반환합니다. |
| [getTop](../../com.aspose.html.window/iwindow/top/) 브라우징 컨텍스트 b에 있는 Document의 Window 객체에 대한 top IDL 속성은, 최상위 브라우징 컨텍스트가 존재한다면 그 최상위 브라우징 컨텍스트의 WindowProxy 객체를 반환하고(최상위 브라우징 컨텍스트 자체인 경우 자체 WindowProxy 객체가 됨), 그렇지 않으면 자체 WindowProxy 객체를 반환해야 합니다(예: 분리된 중첩 브라우징 컨텍스트인 경우). |
| [getWindow](../../com.aspose.html.window/iwindow/window/) Window 객체의 브라우징 컨텍스트에 해당하는 WindowProxy 객체를 반환합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [alert](../../com.aspose.html.window/iwindow/alert/)(String) | 주어진 메시지와 함께 모달 알림을 표시하고 사용자가 닫을 때까지 기다립니다. |
| [atob](../../com.aspose.html.window/iwindow/atob/)(String) | 입력 데이터를 base64로 인코딩된 바이너리 데이터를 포함하는 유니코드 문자열 형태로 받아 디코딩하고, U+0000부터 U+00FF 범위의 문자들로 구성된 문자열을 반환합니다. 각 문자는 0x00부터 0xFF까지의 값을 갖는 바이너리 바이트를 나타내며 해당 바이너리 데이터에 대응합니다. |
| [btoa](../../com.aspose.html.window/iwindow/btoa/)(String) | 입력 데이터를 U+0000부터 U+00FF 범위의 문자만 포함하는 유니코드 문자열 형태로 받아, 각 문자가 0x00부터 0xFF까지의 바이너리 바이트를 나타내며, 이를 base64 표현으로 변환하여 반환합니다. |
| [confirm](../../com.aspose.html.window/iwindow/confirm/)(String) | 주어진 메시지와 함께 모달 OK/Cancel 프롬프트를 표시하고 사용자가 닫을 때까지 기다린 뒤, 사용자가 OK를 클릭하면 true, Cancel을 클릭하면 false를 반환합니다. |
| [matchMedia](../../com.aspose.html.window/iwindow/matchmedia/)(String) | 새 MediaQueryList 객체를 반환하며, 이를 사용해 문서가 미디어 쿼리 문자열과 일치하는지 판단하고, 문서가 해당 미디어 쿼리와 일치하거나 일치하지 않게 되는 시점을 감시할 수 있습니다. CSSOM View Module 사양을 참조하십시오: [https://www.w3.org/TR/cssom-view/#extensions-to-the-window-interface](https://www.w3.org/TR/cssom-view/#extensions-to-the-window-interface) |
| [prompt](../../com.aspose.html.window/iwindow/prompt/)(String, String) | 주어진 메시지와 함께 모달 텍스트 필드 프롬프트를 표시하고, 사용자가 이를 해제할 때까지 기다린 다음 사용자가 입력한 값을 반환합니다. 사용자가 프롬프트를 취소하면 null을 반환합니다. 두 번째 인수가 존재하면 해당 값이 기본값으로 사용됩니다. |

### 또 보기

* interface [IDocumentView](../../com.aspose.html.dom.views/idocumentview/)
* interface [IEventTarget](../../com.aspose.html.dom.events/ieventtarget/)
* interface [IGlobalEventHandlers](../../com.aspose.html.dom/iglobaleventhandlers/)
* interface [IWindowEventHandlers](../iwindoweventhandlers/)
* interface [IWindowTimers](../iwindowtimers/)
* package [com.aspose.html.window](../../com.aspose.html.window/)
* package [Aspose.HTML](../../)
