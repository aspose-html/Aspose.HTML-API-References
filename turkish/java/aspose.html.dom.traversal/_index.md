---
title: "com.aspose.html.dom.traversal"
second_title: "Aspose.HTML for Java API Referansı"
description: "com.aspose.html.dom.traversal paketi, öğeler arasında gezinmek ve bir düğümü ve onun çocuklarını belge sırasına göre dolaşmak için yineleyiciler ve ağaç yürüyücüleri oluşturan yöntemler içerir."
type: docs

url: /tr/java/com.aspose.html.dom.traversal/
---
**com.aspose.html.dom.traversal** paketi, öğeler arasında gezinmek ve bir düğümü ve çocuklarını belge sırasına göre dolaşmak için yineleyiciler ve ağaç yürütücüleri oluşturan yöntemler içerir.

## Arabirimler

| Arabirim | Açıklama |
| --- | --- |
| [IDocumentTraversal](./idocumenttraversal/) | DocumentTraversal, bir düğümü ve onun çocuklarını belge sırasına göre (derinlik öncelikli, ön sipariş dolaşımı, yani belgenin metin temsilinde başlangıç etiketlerinin ortaya çıkış sırasına eşdeğer) dolaşmak için yineleyiciler ve ağaç yürüyücüleri oluşturan yöntemler içerir. Traversal özelliğini destekleyen DOM'larda, DocumentTraversal, Document arayüzünü uygulayan aynı nesneler tarafından uygulanacaktır. |
| [IElementTraversal](./ielementtraversal/) | ElementTraversal arayüzü, bir yazarın bir belgede öğeler arasında kolayca gezinmesini sağlayan yalnızca okunabilir niteliklerden oluşur. Element Traversal'ın uyumlu uygulamalarında, Element'i uygulayan tüm nesneler aynı zamanda ElementTraversal arayüzünü de uygulamalıdır. |
| [INodeFilter](./inodefilter/) | Filtreler, düğümleri "filtreleyebilen" nesnelerdir. Bir NodeIterator veya TreeWalker'a bir NodeFilter verildiğinde, bir sonraki düğümü döndürmeden önce filtreyi uygular. Filtre düğümü kabul etmesi gerektiğini söylerse, dolaşım mantığı onu döndürür; aksi takdirde, dolaşım bir sonraki düğümü arar ve reddedilen düğümün hiç olmadığını varsayar. |
| [INodeIterator](./inodeiterator/) | Yineleyiciler, bir düğüm kümesi üzerinden adım adım ilerlemek için kullanılır; örneğin bir NodeList'teki düğüm kümesi, belirli bir Düğüm tarafından yönetilen belge alt ağacı, bir sorgunun sonuçları veya başka herhangi bir düğüm kümesi. Yineleme yapılacak düğüm kümesi, NodeIterator'ın uygulaması tarafından belirlenir. DOM Level 2, bir belge alt ağacının belge sırasına göre dolaşımı için tek bir NodeIterator uygulaması tanımlar. Bu yineleyicilerin örnekleri, DocumentTraversal .createNodeIterator() çağrısı ile oluşturulur. |
| [ITraversal](./itraversal/) | Yineleyiciler, bir düğüm kümesi üzerinden adım adım ilerlemek için kullanılır; örneğin bir NodeList'teki düğüm kümesi, belirli bir Düğüm tarafından yönetilen belge alt ağacı, bir sorgunun sonuçları veya başka herhangi bir düğüm kümesi. Yineleme yapılacak düğüm kümesi, NodeIterator'ın uygulaması tarafından belirlenir. DOM Level 2, bir belge alt ağacının belge sırasına göre dolaşımı için tek bir NodeIterator uygulaması tanımlar. Bu yineleyicilerin örnekleri, DocumentTraversal .createNodeIterator() çağrısı ile oluşturulur. |
| [ITreeWalker](./itreewalker/) | TreeWalker nesneleri, whatToShow bayrakları ve filtre (varsa) tarafından tanımlanan belge görünümünü kullanarak bir belge ağacını veya alt ağacını gezinmek için kullanılır. TreeWalker kullanan herhangi bir işlev, TreeWalker tarafından tanımlanan herhangi bir görünümü otomatik olarak destekleyecektir. |
