---
title: "DocDevice Class"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.rendering.doc.DocDevice class. DOCX दस्तावेज़ में रेंडरिंग का प्रतिनिधित्व करता है।"
type: docs

url: /hi/java/com.aspose.html.rendering.doc/docdevice/
---
## DocDevice class

DOCX दस्तावेज़ में रेंडरिंग का प्रतिनिधित्व करता है।

```java
public class DocDevice : Device<DocGraphicContext, DocRenderingOptions>
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [DocDevice](docdevice/#constructor)(ICreateStreamProvider) | `DocDevice` क्लास का एक नया इंस्टेंस प्रारंभ करता है। |
| [DocDevice](docdevice/#constructor_4)(Stream) | `DocDevice` क्लास का एक नया इंस्टेंस आउटपुट स्ट्रीम द्वारा प्रारंभ करता है। |
| [DocDevice](docdevice/#constructor_5)(String) | `DocDevice` क्लास का एक नया इंस्टेंस आउटपुट फ़ाइल नाम द्वारा प्रारंभ करता है। |
| [DocDevice](docdevice/#constructor_1)(DocRenderingOptions, ICreateStreamProvider) | `DocDevice` क्लास का एक नया इंस्टेंस रेंडरिंग विकल्पों और स्ट्रीम प्रदाता द्वारा प्रारंभ करता है। |
| [DocDevice](docdevice/#constructor_2)(DocRenderingOptions, Stream) | `DocDevice` क्लास का एक नया इंस्टेंस रेंडरिंग विकल्पों और आउटपुट स्ट्रीम द्वारा प्रारंभ करता है। |
| [DocDevice](docdevice/#constructor_3)(DocRenderingOptions, String) | `DocDevice` क्लास का एक नया इंस्टेंस रेंडरिंग विकल्पों और आउटपुट फ़ाइल नाम द्वारा प्रारंभ करता है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [getGraphicContext](../../com.aspose.html.rendering/device-2/graphiccontext/) |
| [getOptions](../../com.aspose.html.rendering/device-2/options/) |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [addRect](../../com.aspose.html.rendering.doc/docdevice/addrect/)(RectangleF) | वर्तमान पथ में एक आयत को पूर्ण उपपथ के रूप में जोड़ता है। |
| [beginDocument](../../com.aspose.html.rendering.doc/docdevice/begindocument/)(Document) | दस्तावेज़ की रेंडरिंग शुरू करता है। |
| [beginElement](../../com.aspose.html.rendering.doc/docdevice/beginelement/)(Element, RectangleF) | HTML नोड की रेंडरिंग शुरू करता है। |
| [beginPage](../../com.aspose.html.rendering.doc/docdevice/beginpage/)(SizeF) | नए पृष्ठ की रेंडरिंग शुरू करता है। |
| [clip](../../com.aspose.html.rendering.doc/docdevice/clip/)(FillRule) | वर्तमान क्लिपिंग पथ को वर्तमान पथ के साथ प्रतिच्छेद करके संशोधित करता है, FillMode नियम का उपयोग करके भरने के क्षेत्र को निर्धारित करता है। यह मेथड वर्तमान पथ को समाप्त करता है। |
| [closePath](../../com.aspose.html.rendering.doc/docdevice/closepath/)() | वर्तमान बिंदु से उपपथ के प्रारंभ बिंदु तक एक सीधी रेखा खंड जोड़कर वर्तमान उपपथ को बंद करता है। यदि वर्तमान उपपथ पहले से बंद है, तो "ClosePath" कुछ नहीं करता। यह ऑपरेटर वर्तमान उपपथ को समाप्त करता है। वर्तमान पथ में एक और खंड जोड़ने से एक नया उपपथ शुरू होता है, भले ही नया खंड "ClosePath" मेथड द्वारा पहुँचे अंतिम बिंदु से शुरू हो। |
| [cubicBezierTo](../../com.aspose.html.rendering.doc/docdevice/cubicbezierto/)(PointF, PointF, PointF) | वर्तमान पथ में एक क्यूबिक बीज़ियर वक्र जोड़ता है। यह वक्र वर्तमान बिंदु से बिंदु pt2 तक विस्तारित होता है, जहाँ pt1 और pt2 बीज़ियर नियंत्रण बिंदु के रूप में उपयोग होते हैं। नया वर्तमान बिंदु pt3 है। |
| [dispose](../../com.aspose.html.rendering/device-2/dispose/)() |  |
| [drawImage](../../com.aspose.html.rendering.doc/docdevice/drawimage/)(byte[], WebImageFormat, RectangleF) | निर्दिष्ट छवि को ड्रॉ करता है। |
| [endDocument](../../com.aspose.html.rendering/device-2/enddocument/)() |  |
| [endElement](../../com.aspose.html.rendering.doc/docdevice/endelement/)(Element) | HTML नोड की रेंडरिंग समाप्त करता है। |
| [endPage](../../com.aspose.html.rendering.doc/docdevice/endpage/)() | वर्तमान पृष्ठ की रेंडरिंग समाप्त करता है। |
| [fill](../../com.aspose.html.rendering.doc/docdevice/fill/)(FillRule) | वर्तमान पथ द्वारा घिरे पूरे क्षेत्र को भरता है। यदि पथ में कई असंबद्ध उपपथ हैं, तो यह सभी उपपथों के अंदर को एक साथ भरता है। यह मेथड वर्तमान पथ को समाप्त करता है। |
| [fillText](../../com.aspose.html.rendering.doc/docdevice/filltext/)(String, PointF) | निर्दिष्ट स्थान पर निर्दिष्ट टेक्स्ट स्ट्रिंग को भरता है। |
| [flush](../../com.aspose.html.rendering.doc/docdevice/flush/)() | सभी डेटा को आउटपुट स्ट्रीम में फ्लश करता है। |
| [lineTo](../../com.aspose.html.rendering.doc/docdevice/lineto/)(PointF) | वर्तमान बिंदु से बिंदु (pt) तक एक सीधी रेखा खंड जोड़ता है। नया वर्तमान बिंदु pt है। |
| [moveTo](../../com.aspose.html.rendering.doc/docdevice/moveto/)(PointF) | वर्तमान बिंदु को पैरामीटर pt के निर्देशांक पर ले जाकर एक नया सबपाथ शुरू करता है, किसी भी जोड़ने वाली रेखा खंड को छोड़ते हुए। यदि वर्तमान पाथ में पिछली पाथ निर्माण विधि भी "MoveTo" थी, तो नया "MoveTo" उसे ओवरराइड कर देता है; पाथ में पिछले "MoveTo" ऑपरेशन का कोई अंश नहीं रहता। |
| [restoreGraphicContext](../../com.aspose.html.rendering/device-2/restoregraphiccontext/)() |  |
| [saveGraphicContext](../../com.aspose.html.rendering/device-2/savegraphiccontext/)() |  |
| [stroke](../../com.aspose.html.rendering.doc/docdevice/stroke/)() | वर्तमान पाथ के साथ एक रेखा स्ट्रोक करता है। स्ट्रोक की गई रेखा पाथ के प्रत्येक सीधी या वक्र खंड का अनुसरण करती है, खंड के केंद्र में स्थित और उसके समानांतर पक्षों के साथ। पाथ के प्रत्येक सबपाथ को अलग-अलग माना जाता है। यह मेथड वर्तमान पाथ को समाप्त करता है। |
| [strokeAndFill](../../com.aspose.html.rendering.doc/docdevice/strokeandfill/)(FillRule) | वर्तमान पाथ को स्ट्रोक और भरता है। यह मेथड वर्तमान पाथ को समाप्त करता है। |
| [strokeText](../../com.aspose.html.rendering.doc/docdevice/stroketext/)(String, PointF) | निर्दिष्ट स्थान पर निर्दिष्ट टेक्स्ट स्ट्रिंग को स्ट्रोक करता है। |

## अन्य सदस्य

| नाम | विवरण |
| --- | --- |
| class [DocGraphicContext](../../com.aspose.html.rendering.doc/docdevice.docgraphiccontext) | DocDevice के लिए वर्तमान ग्राफ़िक्स नियंत्रण पैरामीटर रखता है। ये पैरामीटर उस वैश्विक फ्रेमवर्क को परिभाषित करते हैं जिसमें ग्राफ़िक्स ऑपरेटर निष्पादित होते हैं। |

### संबंधित देखें

* class [Device&lt;TGraphicContext,TRenderingOptions&gt;](../../com.aspose.html.rendering/device-2/)
* class [DocGraphicContext](../docdevice.docgraphiccontext/)
* class [DocRenderingOptions](../docrenderingoptions/)
* package [com.aspose.html.rendering.doc](../../com.aspose.html.rendering.doc/)
* package [Aspose.HTML](../../)
