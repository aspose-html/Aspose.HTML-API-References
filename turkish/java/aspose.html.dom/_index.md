---
title: "com.aspose.html.dom"
second_title: "Aspose.HTML for Java API Referansı"
description: "com.aspose.html.dom Document Object Model paketi, herhangi bir HTML, XML veya SVG belgesiyle etkileşim kuran ve temsil eden API sağlar. DOM, tarayıcıda yüklü bir belge modeli olup belgeyi bir düğüm ağacı olarak temsil eder; her düğüm, örneğin bir öğe, metin, String veya yorum gibi belgenin bir bölümünü temsil eder."
type: docs

url: /tr/java/com.aspose.html.dom/
---
The **com.aspose.html.dom (Document Object Model)** paket, herhangi bir HTML, XML veya SVG belgesiyle etkileşim kuran ve temsil eden bir API sağlar. DOM, tarayıcıda yüklü olan ve belgeyi bir düğüm ağacı olarak temsil eden bir belge modelidir; burada her düğüm belgenin bir parçasını (ör. bir öğe, metin dizesi veya yorum) temsil eder.

## Sınıflar

| Sınıf | Açıklama |
| --- | --- |
| [Attr](./attr/) | Attr arayüzü, bir Element nesnesindeki niteliği temsil eder. Genellikle niteliğin izin verilen değerleri, belgeyle ilişkili bir şemada tanımlanır. |
| [CDATASection](./cdatasection/) | CDATA bölümleri, aksi takdirde işaretleme olarak kabul edilecek karakterler içeren metin bloklarını kaçırmak için kullanılır. |
| [CharacterData](./characterdata/) | CharacterData, DOM'daki karakter verilerine erişmek için bir dizi öznitelik ve yöntemle Node'u genişletir. |
| [Comment](./comment/) | CharacterData'dan miras alır ve bir yorumun içeriğini temsil eder, yani başlangıç '' arasındaki tüm karakterleri. |
| [Document](./document/) | Document, tüm HTML, XML veya SVG belgesini temsil eder. Kavramsal olarak, belge ağacının köküdür ve belgenin verilerine birincil erişimi sağlar. |
| [DocumentFragment](./documentfragment/) | DocumentFragment, \"hafif\" veya \"minimal\" bir Document nesnesidir. Bir belgenin ağacından bir bölüm çıkarmak ya da yeni bir belge fragmenti oluşturmak çok yaygındır. |
| [DocumentType](./documenttype/) | DocumentType, belge için tanımlanan varlıkların listesine bir arayüz sağlar. |
| [DOMException](./domexception/) | DOMException arayüzü, bir web API'sinin bir yöntemini çağırma veya bir özelliğine erişme sonucunda ortaya çıkan (istisna olarak adlandırılan) anormal bir olayı temsil eder. Bu, web API'lerinde hata koşullarının nasıl tanımlandığının temelidir. |
| [DOMObject](./domobject/) | DOMObject türü, tüm Document Object Model için temel bir nesneyi temsil etmek amacıyla kullanılır. Java ve ECMAScript için DOMObject, Object türüne bağlanmıştır. |
| [Element](./element/) | Element arayüzü, bir HTML veya XML belgesindeki bir öğeyi temsil eder. |
| [Entity](./entity/) | XML belgesinde, ayrılmış ya da ayrılmamış bilinen bir varlığı temsil eder. |
| [EntityReference](./entityreference/) | EntityReference düğümleri, ağaçta bir varlık referansını temsil etmek için kullanılabilir. |
| [EventTarget](./eventtarget/) | EventTarget arayüzü, olayları alabilen ve bunlar için dinleyicileri olabilen nesneler tarafından uygulanır. Başka bir deyişle, olayların herhangi bir hedefi bu arayüzle ilişkili üç yöntemi uygular. |
| [Node](./node/) | Node arayüzü, tüm Document Object Model için birincil veri tipidir. Belge ağacında tek bir düğümü temsil eder. Node arayüzünü uygulayan tüm nesneler çocuklarla ilgili yöntemler sunsa da, bu arayüzü uygulayan tüm nesnelerin çocuğu olması zorunlu değildir. Örneğin, [`Text`](../com.aspose.html.dom/text/) düğümlerinin çocuğu olmayabilir ve bu tür düğümlere çocuk eklemek bir [`DOMException`](../com.aspose.html.dom/domexception/) oluşmasına neden olur. |
| [Notation](./notation/) | DTD'de bildirilen bir notasyonu temsil eder. |
| [ProcessingInstruction](./processinginstruction/) | ProcessingInstruction, belge metninde işlemciye özgü bilgileri tutmak için XML'de kullanılan bir \"processing instruction\" (işlem talimatı) temsil eder. |
| [QualifiedName](./qualifiedname/) | HTML nitelikli bir adı temsil eder. |
| [ShadowRoot](./shadowroot/) | ShadowRoot, gölge ağacının kök düğümüdür. |
| [Text](./text/) | Text arayüzü, CharacterData'dan miras alır ve bir Element veya Attr'in metinsel içeriğini (XML'de karakter verisi olarak adlandırılır) temsil eder. |
| [TypeInfo](./typeinfo/) | TypeInfo, belgeyle ilişkili şemalarda belirtilen, Element veya Attr düğümlerinden referans alınan bir türü temsil eder. |
## Arabirimler

| Arabirim | Açıklama |
| --- | --- |
| [IBrowsingContext](./ibrowsingcontext/) | Bir gezinme bağlamı, [`Document`](../com.aspose.html.dom/document/) nesnelerinin kullanıcıya sunulduğu ortamdır. |
| [IChildNode](./ichildnode/) | Bir üst düğüme sahip olabilen [`Node`](../com.aspose.html.dom/node/) tarafından uygulanması gereken [`IChildNode`](../com.aspose.html.dom/ichildnode/) arayüzünü tanımlar. |
| [IDOMImplementation](./idomimplementation/) | DOMImplementation arayüzü, belge nesne modelinin belirli bir örneğinden bağımsız işlemler gerçekleştirmek için bir dizi yöntem sunar. |
| [IGlobalEventHandlers](./iglobaleventhandlers/) | Sistem olay işleme desteği olan tüm elementler tarafından miras alınması gereken arayüzü temsil eder. |
| [INonDocumentTypeChildNode](./inondocumenttypechildnode/) | Tanımlar [`IChildNode`](../com.aspose.html.dom/ichildnode/) ve bunlar [`DOCUMENT_TYPE_NODE`](../com.aspose.html.dom/node/document_type_node/) değildir. |
| [INonElementParentNode](./inonelementparentnode/) | Tanımlar [`IParentNode`](../com.aspose.html.dom/iparentnode/) ve bunlar Element türü değildir. |
| [IParentNode](./iparentnode/) | Her olası üst düğüm tarafından uygulanabilen [`IParentNode`](../com.aspose.html.dom/iparentnode/) arayüzünü tanımlar. |
| [IStorage](./istorage/) | Web Storage API'sinin bu arayüzü, belirli bir alanın oturum veya yerel depolamasına erişim sağlar. Web Storage spesifikasyonuna bakın: [https://html.spec.whatwg.org/multipage/webstorage.html#webstorage](https://html.spec.whatwg.org/multipage/webstorage.html#webstorage) |
## Numaralandırma

| Numaralandırma | Açıklama |
| --- | --- |
| [ShadowRootMode](./shadowrootmode/) | ShadowRoot'in çalışabileceği modlar. |
