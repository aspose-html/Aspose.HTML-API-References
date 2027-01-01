---
title: "ICanvasRenderingContext2D.Clip"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "ICanvasRenderingContext2D method. वर्तमान क्लिपिंग क्षेत्र और पथ द्वारा वर्णित क्षेत्र के बीच अंतर्संयोजन की गणना करके एक नया क्लिपिंग क्षेत्र बनाता है, जिसमें शून्य‑से‑भिन्न विंडिंग नंबर नियम का उपयोग किया जाता है। क्लिपिंग क्षेत्र की गणना करते समय खुले सबपाथ को अप्रत्यक्ष रूप से बंद किया जाना चाहिए बिना वास्तविक सबपाथ को प्रभावित किए। नया क्लिपिंग क्षेत्र वर्तमान क्लिपिंग क्षेत्र को प्रतिस्थापित करता है।"
type: docs

url: /hi/java/com.aspose.html.dom.canvas/icanvasrenderingcontext2d/clip/
---
## Clip() {#clip}

वर्तमान क्लिपिंग क्षेत्र और पथ द्वारा वर्णित क्षेत्र के प्रतिच्छेदन की गणना करके एक नया क्लिपिंग क्षेत्र बनाता है, गैर-शून्य विंडिंग नंबर नियम का उपयोग करते हुए। क्लिपिंग क्षेत्र की गणना करते समय खुले सबपाथ को अप्रत्यक्ष रूप से बंद किया जाना चाहिए, वास्तविक सबपाथ को प्रभावित किए बिना। नया क्लिपिंग क्षेत्र वर्तमान क्लिपिंग क्षेत्र को प्रतिस्थापित करता है।

```java
public void Clip()
```

### संबंधित देखें

* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Clip(CanvasFillRule) {#clip_1}

वर्तमान क्लिपिंग क्षेत्र और पथ द्वारा वर्णित क्षेत्र के प्रतिच्छेदन की गणना करके एक नया क्लिपिंग क्षेत्र बनाता है, गैर-शून्य विंडिंग नंबर नियम का उपयोग करते हुए। क्लिपिंग क्षेत्र की गणना करते समय खुले सबपाथ को अप्रत्यक्ष रूप से बंद किया जाना चाहिए, वास्तविक सबपाथ को प्रभावित किए बिना। नया क्लिपिंग क्षेत्र वर्तमान क्लिपिंग क्षेत्र को प्रतिस्थापित करता है।

```java
public void Clip(CanvasFillRule fillRule)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| fillRule | CanvasFillRule | एक बिंदु पथ के अंदर है या बाहर, यह निर्धारित करने के लिए उपयोग किया जाने वाला एल्गोरिद्म |

### संबंधित देखें

* enum [CanvasFillRule](../../canvasfillrule/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## Clip(Path2D, CanvasFillRule) {#clip_2}

वर्तमान क्लिपिंग क्षेत्र और पथ द्वारा वर्णित क्षेत्र के प्रतिच्छेदन की गणना करके एक नया क्लिपिंग क्षेत्र बनाता है, गैर-शून्य विंडिंग नंबर नियम का उपयोग करते हुए। क्लिपिंग क्षेत्र की गणना करते समय खुले सबपाथ को अप्रत्यक्ष रूप से बंद किया जाना चाहिए, वास्तविक सबपाथ को प्रभावित किए बिना। नया क्लिपिंग क्षेत्र वर्तमान क्लिपिंग क्षेत्र को प्रतिस्थापित करता है।

```java
public void Clip(Path2D path, CanvasFillRule fillRule)
```

| पैरामीटर | टाइप | विवरण |
| --- | --- | --- |
| पथ | Path2D | क्लिप करने के लिए एक Path2D पथ। |
| fillRule | CanvasFillRule | एक बिंदु पथ के अंदर है या बाहर, यह निर्धारित करने के लिए उपयोग किया जाने वाला एल्गोरिद्म। |

### संबंधित देखें

* class [Path2D](../../path2d/)
* enum [CanvasFillRule](../../canvasfillrule/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
