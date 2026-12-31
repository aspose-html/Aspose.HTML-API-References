---
title: "ICSS2Properties.Azimuth"
second_title: "Aspose.HTML for Java API 参考"
description: "ICSS2Properties 属性。空间音频是听觉呈现中的重要风格属性。它提供了一种自然的方式来区分多个声音，就像现实中人们很少全部站在同一个位置一样。"
type: docs

url: /zh/java/com.aspose.html.dom.css/icss2properties/azimuth/
---
## ICSS2Properties.Azimuth property

空间音频是听觉呈现中的重要风格属性。它提供了一种自然的方式来区分多个声音，就像现实中（人们很少全部站在同一个位置）一样。

```java
public String Azimuth { get; set; }
```

### 返回值

azimuth 属性

### Property Value

这些值具有以下含义：

angle - 位置以角度描述，范围为‘-360deg’到‘360deg’。数值‘0deg’表示位于声场中心正前方。‘90deg’向右，‘180deg’向后，‘270deg’（或等价且更方便的‘-90deg’）向左。

left-side - 与 '270deg' 相同。使用 'behind' 时为 '270deg'。

far-left - 与 '300deg' 相同。使用 'behind' 时为 '240deg'。

left - 与 '320deg' 相同。使用 'behind' 时为 '220deg'。

center-left - 与 '340deg' 相同。使用 'behind' 时为 '200deg'。

center - 与 '0deg' 相同。使用 'behind' 时为 '180deg'。

center-right - 与 '20deg' 相同。使用 'behind' 时为 '160deg'。

right - 与 '40deg' 相同。使用 'behind' 时为 '140deg'。

far-right - 与 '60deg' 相同。使用 'behind' 时为 '120deg'。

right-side - 与 '90deg' 相同。使用 'behind' 时为 '90deg'。

leftwards - 将声音向左移动，相对于当前角度。更精确地说，减去 20 度。算术运算在 360 度取模下进行。注意，'leftwards' 更准确的描述是“逆时针转”，因为它始终减去 20 度，即使继承的方位已经在听者后方（此时声音实际上会向右移动）。

rightwards - 将声音向右移动，相对于当前角度。更精确地说，增加 20 度。算术细节请参见 'leftwards'。

### 另请参见

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
