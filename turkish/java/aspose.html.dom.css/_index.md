---
title: "com.aspose.html.dom.css"
second_title: "Aspose.HTML for Java API Referansı"
description: "DOM Level 2 Stil Şartnamesi için arabirimler sağlar. Katmanlı Stil Sayfaları (CSS), yazarların ve kullanıcıların yapılandırılmış belgelere, örneğin HTML belgeleri ve XML uygulamaları, yazı tipleri ve boşluklar gibi stiller eklemesine olanak tanıyan bir stil sayfası dilidir. Medya‑özel stil sayfalarını destekler, böylece yazarlar belgelerinin sunumunu görsel tarayıcılara, işitsel cihazlara, yazıcılara, braille cihazlarına, taşınabilir cihazlara vb. göre özelleştirebilir. Ayrıca içerik konumlandırma, tablo düzeni özellikleri, uluslararasılaştırma ve kullanıcı arayüzüyle ilgili bazı özellikleri destekler. Belgelerin sunum stilini içerikten ayırarak CSS, web oluşturmayı ve site bakımını basitleştirir."
type: docs

url: /tr/java/com.aspose.html.dom.css/
---
DOM Level 2 Stil Şartı için arabirimler sağlar. Cascading Style Sheets (CSS), yazarların ve kullanıcıların yapılandırılmış belgelere (ör. HTML belgeleri ve XML uygulamaları) stil (ör. yazı tipleri ve boşluklar) eklemesine olanak tanıyan bir stil sayfası dilidir. Medya‑özel stil sayfalarını destekler, böylece yazarlar belgelerinin sunumunu görsel tarayıcılara, işitsel cihazlara, yazıcılara, braille cihazlarına, taşınabilir cihazlara vb. göre özelleştirebilir. Ayrıca içerik konumlandırma, tablo düzeni, uluslararasılaştırma özellikleri ve kullanıcı arayüzüyle ilgili bazı özellikleri destekler. Belgelerin sunum stilini içerikten ayırarak, CSS web oluşturmayı ve site bakımını basitleştirir.

## Sınıflar

| Sınıf | Açıklama |
| --- | --- |
| [Counter](./counter/) | Counter arabirimi, herhangi bir sayaç veya sayaç fonksiyonu değerini temsil etmek için kullanılır. Bu arabirim, temel stil özelliğindeki değerleri yansıtır. |
| [CSSPrimitiveValue](./cssprimitivevalue/) | CSSPrimitiveValue arabirimi, CSSValue arabiriminden türetilir ve bir CSS özelliğinin mevcut hesaplanmış değerini temsil eder. |
| [CSSValue](./cssvalue/) | Basit veya karmaşık bir değeri temsil eder. CSSValue nesnesi yalnızca bir CSS özelliği bağlamında bulunur. |
| [CSSValueList](./cssvaluelist/) | CSSValueList arabirimi, CSS değerlerinin sıralı bir koleksiyonunun soyutlamasını sağlar. |
| [Rect](./rect/) | Rect arabirimi, herhangi bir rect değerini temsil etmek için kullanılır. Bu arabirim, temel stil özelliğindeki değerleri yansıtır. Bu nedenle, [`CSSPrimitiveValue`](../com.aspose.html.dom.css/cssprimitivevalue/) nesnelerinde yapılan değişiklikler stil özelliğini değiştirir. |
| [RGBColor](./rgbcolor/) | RGBColor arabirimi, herhangi bir RGB renk değerini temsil etmek için kullanılır. Bu arabirim, temel stil özelliğindeki değerleri yansıtır. Bu nedenle, CSSPrimitiveValue nesnelerinde yapılan değişiklikler stil özelliğini değiştirir. |
## Arabirimler

| Arabirim | Açıklama |
| --- | --- |
| [ICSS2Properties](./icss2properties/) | CSS2Properties arabirimi, bir [`CSSStyleDeclaration`](../com.aspose.html.dom.css/icssstyledeclaration/) içinde özellikleri alıp ayarlamak için kullanışlı bir mekanizma sağlar. Bu arabirimin öznitelikleri, CSS2'de belirtilen tüm özelliklere karşılık gelir. Bu arabirimin bir özniteliğini almak, [`CSSStyleDeclaration`](../com.aspose.html.dom.css/icssstyledeclaration/) arabirimindeki getPropertyValue metodunu çağırmaya eşdeğerdir. Bu arabirimin bir özniteliğini ayarlamak, [`CSSStyleDeclaration`](../com.aspose.html.dom.css/icssstyledeclaration/) arabirimindeki setProperty metodunu çağırmaya eşdeğerdir. |
| [ICSSCharsetRule](./icsscharsetrule/) | CSSCharsetRule arabirimi, bir CSS stil sayfasındaki @charset kuralını temsil eder. encoding özniteliğinin değeri, DOM nesnelerindeki metin verisinin kodlamasını etkilemez; bu kodlama her zaman UTF-16'dır. Bir stil sayfası yüklendikten sonra, encoding özniteliğinin değeri @charset kuralında bulunan değerdir. Orijinal belgede @charset bulunmazsa, hiçbir CSSCharsetRule oluşturulmaz. Encoding özniteliğinin değeri, stil sayfasının serileştirilmesinde kullanılan kodlama için bir ipucu olarak da kullanılabilir. |
| [ICSSCounterStyleRule](./icsscounterstylerule/) | CSSCounterStyleRule arabirimi, yazarların özel bir sayaç stili tanımlamasına izin veren bir @counter-style at-rule'u temsil eder. |
| [ICSSFontFaceRule](./icssfontfacerule/) | CSSFontFaceRule arabirimi, bir CSS stil sayfasındaki @font-face kuralını temsil eder. @font-face kuralı, bir dizi yazı tipi tanımını tutmak için kullanılır. |
| [ICSSImportRule](./icssimportrule/) | CSSImportRule arabirimi, bir CSS stil sayfasındaki @import kuralını temsil eder. @import kuralı, diğer stil sayfalarından stil kurallarını içe aktarmak için kullanılır. |
| [ICSSKeyframeRule](./icsskeyframerule/) | Bu [`CSSKeyframeRule`](../com.aspose.html.dom.css/icsskeyframerule/) arabirimi, belirli bir ana kare için bir dizi stili temsil eden bir nesneyi tanımlar. Bu, bir @keyframes at-rule'un tek bir ana karenin içeriğine karşılık gelir. |
| [ICSSKeyframesRule](./icsskeyframesrule/) | CSSKeyframeRule arabiriminin name özelliği, animation-name özelliği tarafından kullanılan animasyonun adını alır ve ayarlar. |
| [ICSSMarginRule](./icssmarginrule/) | CSSMarginRule arabirimi, bir @page at-rule içinde bir margin at-rule'u (ör. @top-left) temsil eder. |
| [ICSSMediaRule](./icssmediarule/) | CSSMediaRule arabirimi, bir CSS stil sayfasındaki @media kuralını temsil eder. @media kuralı, belirli medya türleri için stil kurallarını sınırlamak amacıyla kullanılabilir. |
| [ICSSPageRule](./icsspagerule/) | CSSPageRule arabirimi, bir CSS stil sayfasındaki @page kuralını temsil eder. @page kuralı, sayfalı medya için bir sayfa kutusunun boyutlarını, yönünü, kenar boşluklarını vb. belirtmek için kullanılır. |
| [ICSSRule](./icssrule/) | CSSRule arabirimi, herhangi bir CSS ifadesi türü için soyut temel arabirimdir. Bu, hem kural setlerini hem de at-rule'ları içerir. Bir uygulamanın, kural ayrıştırıcı tarafından tanınmasa bile bir CSS stil sayfasında belirtilen tüm kuralları koruması beklenir. Tanınmayan kurallar, arabirim kullanılarak temsil edilir. |
| [ICSSRuleList](./icssrulelist/) | CSSRuleList, yalnızca okunabilir [`CSSRule`](../com.aspose.html.dom.css/icssrule/) nesnelerinden oluşan sıralı bir koleksiyonu temsil eder. |
| [ICSSStyleDeclaration](./icssstyledeclaration/) | CSSStyleDeclaration arabirimi, bir CSS bildirim bloğu olan bir nesneyi temsil eder ve stil bilgilerini ve çeşitli stil ile ilgili yöntem ve özellikleri ortaya çıkarır. |
| [ICSSStyleRule](./icssstylerule/) | CSSStyleRule arabirimi, tek bir CSS stil kuralını temsil eder. selectorText özniteliği, alındığında, ilişkili seçici grubunun serileştirilmiş sonucunu döndürmelidir. |
| [ICSSStyleSheet](./icssstylesheet/) | CSSStyleSheet arabirimi, tek bir CSS stil sayfasını temsil eder ve stil sayfasında bulunan kural listesini incelemenize ve değiştirmenize olanak tanır. Ebeveyninden, [`IStyleSheet`](../com.aspose.html.dom.css/istylesheet/) özellik ve yöntemlerini devralır. |
| [ICSSUnknownRule](./icssunknownrule/) | CSSUnknownRule arabirimi, bu kullanıcı aracısı tarafından desteklenmeyen bir at-rule'u temsil eder. |
| [ICSSValueList](./icssvaluelist/) | CSSValueList arabirimi, [`CSSValue`](../com.aspose.html.dom.css/cssvalue/) arabiriminden türetilir ve CSS değerlerinden oluşan sıralı bir koleksiyon soyutlamasını sağlar. |
| [IDocumentCSS](./idocumentcss/) | Bu arabirim, bir CSS görünümüne sahip bir belgeyi temsil eder. |
| [IDocumentStyle](./idocumentstyle/) | DocumentStyle arabirimi, bir belgede gömülü stil sayfalarının alınmasını sağlayan bir mekanizma sunar. Beklenti, Document arabiriminin bir örneği üzerinde bağlama özgü dönüştürme yöntemleri kullanılarak DocumentStyle arabiriminin bir örneğinin elde edilebilmesidir. |
| [IElementCSSInlineStyle](./ielementcssinlinestyle/) | Elemanlara eklenen satır içi stil bilgileri style özniteliği aracılığıyla ortaya çıkar. Bu, HTML elemanları için STYLE özniteliğinin içeriğini (veya aynı şekilde STYLE özniteliğini kullanan diğer şema veya DTD'lerdeki elemanları) temsil eder. Elemanın satır içi CSS stil bilgilerini desteklemesi durumunda, Element arabiriminin bir örneği üzerinde bağlama özgü dönüştürme yöntemleri kullanılarak ElementCSSInlineStyle arabiriminin bir örneğinin elde edilmesi beklenir. |
| [ILinkStyle](./ilinkstyle/) | LinkStyle arabirimi, bir stil sayfasının bir belgeye bağlayan düğümden alınmasını sağlayan bir mekanizma sunar. LinkStyle arabiriminin bir örneği, bağlama özgü dönüştürme yöntemleri kullanılarak bir bağlama düğümünün (HTMLLinkElement, |
| [IMediaList](./imedialist/) | MediaList arabirimi, bu koleksiyonun nasıl uygulanacağını tanımlamadan veya kısıtlamadan, medyaların sıralı bir koleksiyonunun soyutlamasını sağlar. Boş bir liste, "all" ortamını içeren bir listeye eşittir. |
| [IStyleSheet](./istylesheet/) | StyleSheet arabirimi, herhangi bir stil sayfası türü için soyut temel arabirimdir. Yapılandırılmış bir belgeyle ilişkili tek bir stil sayfasını temsil eder. HTML'de, StyleSheet arabirimi, HTML LINK öğesi aracılığıyla eklenen harici bir stil sayfasını veya satır içi STYLE öğesini temsil eder. XML'de, bu arabirim, stil sayfası işleme talimatı aracılığıyla eklenen harici bir stil sayfasını temsil eder. CSS stil sayfaları, daha özel [`CSSStyleSheet`](../com.aspose.html.dom.css/icssstylesheet/) arabirimini daha da uygulayacaktır. |
| [IStyleSheetList](./istylesheetlist/) | StyleSheetList arabirimi, [`CSSStyleSheet`](../com.aspose.html.dom.css/icssstylesheet/) nesnelerinin bir listesini temsil eder. Bu nesnenin bir örneği, [`Document.styleSheets`](../com.aspose.html.dom/document/stylesheets/) aracılığıyla döndürülebilir. |
| [IViewCSS](./iviewcss/) | IViewCSS arabirimi, bir öğenin tüm CSS özelliklerinin değerlerine erişim sağlayan Window nesnesine bir uzantıyı temsil eder. |
## Numaralandırma

| Numaralandırma | Açıklama |
| --- | --- |
| [CSSEngineMode](./cssenginemode/) | CSSEngine modunu belirtir. Değerlerin aşağıdaki anlamı vardır: |
