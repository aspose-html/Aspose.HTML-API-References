---
title: "Класс InputElement"
second_title: "Пакет com.aspose.html.toolkit.markdown.syntax.parser содержит объекты и методы, позволяющие разбирать markdown‑документ"
description: "класс com.aspose.html.forms.InputElement. InputElement представляет собой оболочку, связанную с HTMLInputElement"
type: docs

url: /ru/java/com.aspose.html.forms/inputelement/
---
## InputElement class

InputElement представляет оболочку, связанную с HTMLInputElement.

```java
public class InputElement : FormElement<HTMLInputElement>
```

## Свойства

| Имя | Описание |
| --- | --- |
| [getElementType](../../com.aspose.html.forms/formelement/elementtype/) Получает тип элемента. |
| [getHtmlElement](../../com.aspose.html.forms/formelement-1/htmlelement/) |
| [id](../../com.aspose.html.forms/inputelement/id/) { get; set; } | Представляет атрибут Id входного элемента. |
| [getList](../../com.aspose.html.forms/inputelement/list/) Представляет список вариантов |
| [name](../../com.aspose.html.forms/inputelement/name/) { get; set; } | Представляет атрибут name входного элемента. |
[getType]
[setType] Type of the form control. |
| [value](../../com.aspose.html.forms/inputelement/value/) { get; set; } | Представляет строковое значение элемента ввода, которое напрямую сопоставлено с атрибутом 'value'. |

## Методы

| Имя | Описание |
| --- | --- |
| [addFile](../../com.aspose.html.forms/inputelement/addfile/)(String) | Этот метод добавляет файлы в коллекцию [`Files`](../../com.aspose.html/htmlinputelement/files/), которые будут отправлены при следующем веб‑запросе. |
| [getCheckboxValue](../../com.aspose.html.forms/inputelement/getcheckboxvalue/)() | Возвращает состояние отмеченности для элемента ввода типа Checkbox. |
| [getColorValue](../../com.aspose.html.forms/inputelement/getcolorvalue/)() | Этот метод используется для получения значения в виде цвета. Метод действителен только если тип элемента ввода — "color". |
| [getDateTimeLocalValue](../../com.aspose.html.forms/inputelement/getdatetimelocalvalue/)() | Этот метод используется для получения значения в виде объекта DateTime. Метод действителен только если тип элемента ввода — "datetime-local". |
| [getDateValue](../../com.aspose.html.forms/inputelement/getdatevalue/)() | Этот метод используется для получения значения в виде объекта DateTime. Метод действителен только если тип элемента ввода — "date". |
| [getEmailValue](../../com.aspose.html.forms/inputelement/getemailvalue/)() | Этот метод используется для получения значения в виде строкового объекта email. Метод действителен только если тип элемента ввода — "email". |
| [getMonthValue](../../com.aspose.html.forms/inputelement/getmonthvalue/)() | Этот метод используется для получения значения в виде объекта DateTime. Метод действителен только если тип элемента ввода — "month". |
| [getNumberValue](../../com.aspose.html.forms/inputelement/getnumbervalue/)() | Этот метод используется для получения значения в виде числа. Этот метод действителен, если тип входного элемента — "number". |
| [getPasswordValue](../../com.aspose.html.forms/inputelement/getpasswordvalue/)() | Этот метод используется для получения значения в виде объекта строки пароля. Этот метод действителен, если тип входного элемента — "password". |
| [getRadioValue](../../com.aspose.html.forms/inputelement/getradiovalue/)() | Возвращает состояние отмеченности для входного элемента типа radio. |
| [getTimeValue](../../com.aspose.html.forms/inputelement/gettimevalue/)() | Этот метод используется для получения значения в виде объекта TimeSpan. Этот метод действителен, если тип входного элемента — "time". |
| [getUrlValue](../../com.aspose.html.forms/inputelement/geturlvalue/)() | Этот метод используется для получения значения в виде объекта [`Url`](../../com.aspose.html/url/). Этот метод действителен, если тип входного элемента — "url". |
| [getWeekValue](../../com.aspose.html.forms/inputelement/getweekvalue/)() | Этот метод используется для получения значения в виде строки недели. Этот метод действителен, если тип входного элемента — "week". |
| [setCheckboxValue](../../com.aspose.html.forms/inputelement/setcheckboxvalue/)(bool) | Устанавливает состояние отмеченности для входного элемента типа Checkbox. |
| [setColorValue](../../com.aspose.html.forms/inputelement/setcolorvalue/)(Color) | Этот метод используется для установки цвета в качестве значения для входного элемента. Этот метод действителен, если тип входного элемента — "color". |
| [setDateTimeLocalValue](../../com.aspose.html.forms/inputelement/setdatetimelocalvalue/)(DateTime) | Этот метод используется для установки объекта DateTime в качестве значения для входного элемента. Этот метод действителен, если тип входного элемента — "datetime-local". |
| [setDateValue](../../com.aspose.html.forms/inputelement/setdatevalue/)(DateTime) | Этот метод используется для установки объекта DateTime в качестве значения для входного элемента. Этот метод действителен, если тип входного элемента — "date". |
| [setEmailValue](../../com.aspose.html.forms/inputelement/setemailvalue/)(String) | Этот метод используется для установки строки email в качестве значения для входного элемента. Этот метод действителен, если тип входного элемента — "email". |
| [setMonthValue](../../com.aspose.html.forms/inputelement/setmonthvalue/)(DateTime) | Этот метод используется для установки объекта DateTime в качестве значения для входного элемента. Этот метод действителен, если тип входного элемента — "month". |
| [setNumberValue](../../com.aspose.html.forms/inputelement/setnumbervalue/)(float) | Этот метод используется для установки числа в качестве значения для входного элемента. Этот метод действителен, если тип входного элемента — "number". |
| [setPasswordValue](../../com.aspose.html.forms/inputelement/setpasswordvalue/)(String) | Этот метод используется для установки строки пароля в качестве значения для входного элемента. Этот метод действителен, если тип входного элемента — "password". |
| [setRadioValue](../../com.aspose.html.forms/inputelement/setradiovalue/)(bool) | Устанавливает состояние отмеченности для входного элемента типа radio. |
| [setTimeValue](../../com.aspose.html.forms/inputelement/settimevalue/)(TimeSpan) | Этот метод используется для установки объекта TimeSpan в качестве значения для входного элемента. Этот метод действителен, если тип входного элемента — "time". |
| [setUrlValue](../../com.aspose.html.forms/inputelement/seturlvalue/)(Url) | Этот метод используется для установки объекта [`Url`](../../com.aspose.html/url/) в качестве значения для входного элемента. Этот метод действителен, если тип входного элемента — "url". |
| [setWeekValue](../../com.aspose.html.forms/inputelement/setweekvalue/)(String) | Этот метод используется для установки строки 'week' в качестве значения для входного элемента. Этот метод действителен, если тип входного элемента — "week". |

### См. также

* class [FormElement&lt;T&gt;](../formelement-1/)
* class [HTMLInputElement](../../com.aspose.html/htmlinputelement/)
* package [com.aspose.html.forms](../../com.aspose.html.forms/)
* package [Aspose.HTML](../../)
