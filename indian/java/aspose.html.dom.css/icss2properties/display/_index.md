---
title: "ICSS2Properties.Display"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "ICSS2Properties प्रॉपर्टी। इस प्रॉपर्टी के मानों के निम्नलिखित अर्थ हैं"
type: docs

url: /hi/java/com.aspose.html.dom.css/icss2properties/display/
---
## ICSS2Properties.Display property

इस प्रॉपर्टी के मानों के निम्नलिखित अर्थ हैं:

block - यह मान एक तत्व को मुख्य block बॉक्स उत्पन्न करने का कारण बनता है. inline - यह मान एक तत्व को एक या अधिक inline बॉक्स उत्पन्न करने का कारण बनता है. list-item - यह मान एक तत्व (जैसे, HTML में LI) को मुख्य block बॉक्स और एक list-item inline बॉक्स उत्पन्न करने का कारण बनता है. सूचियों के बारे में जानकारी और सूची स्वरूपण के उदाहरणों के लिए, कृपया [lists](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#lists) अनुभाग देखें. marker - यह मान एक बॉक्स से पहले या बाद में [generated content](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html) को मार्कर घोषित करता है. यह मान केवल [:before और :after pseudo-elements](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#before-after-content) के साथ उपयोग किया जाना चाहिए जो block-स्तर के तत्वों से जुड़े हों. अन्य मामलों में, इस मान को 'inline' के रूप में व्याख्या किया जाता है. अधिक जानकारी के लिए कृपया [markers](https://www.w3.org/TR/1998/REC-CSS2-19980512/generate.html#markers) अनुभाग देखें. none - यह मान एक तत्व को [formatting structure](https://www.w3.org/TR/1998/REC-CSS2-19980512/intro.html#formatting-structure) में कोई बॉक्स उत्पन्न नहीं करने का कारण बनता है (अर्थात, तत्व लेआउट पर कोई प्रभाव नहीं डालता). वंशज तत्व भी कोई बॉक्स उत्पन्न नहीं करते; इस व्यवहार को वंशजों पर ['display'](https://www.w3.org/TR/1998/REC-CSS2-19980512/visuren.html#propdef-display) गुण सेट करके ओवरराइड नहीं किया जा सकता. कृपया ध्यान दें कि 'none' डिस्प्ले एक अदृश्य बॉक्स नहीं बनाता; यह बिल्कुल कोई बॉक्स नहीं बनाता. CSS में ऐसे तंत्र शामिल हैं जो एक तत्व को फॉर्मेटिंग संरचना में बॉक्स उत्पन्न करने में सक्षम बनाते हैं जो स्वरूपण को प्रभावित करते हैं लेकिन स्वयं दृश्यमान नहीं होते. अधिक विवरण के लिए कृपया [visibility](https://www.w3.org/TR/1998/REC-CSS2-19980512/visufx.html#visibility) अनुभाग देखें. run-in और compact - ये मान संदर्भ के आधार पर block या inline बॉक्स बनाते हैं. गुण run-in और compact बॉक्स पर उनके अंतिम स्थिति (inline-स्तर या block-स्तर) के आधार पर लागू होते हैं. उदाहरण के लिए, ['white-space'](https://www.w3.org/TR/1998/REC-CSS2-19980512/text.html#propdef-white-space) गुण केवल तभी लागू होता है जब बॉक्स एक block बॉक्स बन जाता है. table, inline-table, table-row-group, [table-column](https://www.w3.org/TR/1998/REC-CSS2-19980512/tables.html#value-def-table-column), table-column-group, table-header-group, table-footer-group, table-row, table-cell, और table-caption - ये मान एक तत्व को तालिका तत्व की तरह व्यवहार करने का कारण बनते हैं (जैसा कि [tables](https://www.w3.org/TR/1998/REC-CSS2-19980512/tables.html) अध्याय में वर्णित प्रतिबंधों के अधीन).

```java
public String Display { get; set; }
```

### रिटर्न वैल्यू

display गुण

### संबंधित देखें

* interface [ICSS2Properties](../)
* package [com.aspose.html.dom.css](../../../com.aspose.html.dom.css/)
* package [Aspose.HTML](../../../)
