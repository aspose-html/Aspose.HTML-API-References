---
title: "com.aspose.html.dom.events"
second_title: "Aspose.HTML for Java API Referansı"
description: "com.aspose.html.dom.events paketi, DOM güncellemeleriyle ilgili herhangi bir olay için nesneler sağlar. Olayla ilişkili belirli bağlamsal bilgi gözlemlerine aboneliği ve ayrıca özel olayların oluşturulmasını içerir."
type: docs

url: /tr/java/com.aspose.html.dom.events/
---
The **com.aspose.html.dom.events** paket, DOM güncellemeleriyle ilgili tüm olaylar için nesneler sağlar. Olayla ilişkili belirli bağlamsal bilgi gözlemlerine abonelik ve özel olayların oluşturulmasını içerir.

## Sınıflar

| Sınıf | Açıklama |
| --- | --- |
| [CustomEvent](./customevent/) | CustomEvent arayüzünü kullanan olaylar, özel verileri taşımak için kullanılabilir. |
| [DocumentLoadErrorEvent](./documentloaderrorevent/) | DocumentLoadErrorEvent, istenen kaynak mevcut olmadığında meydana gelir. |
| [DOMEventHandler](./domeventhandler/) | Document Object Model (DOM) olay işleme için genel bir geri çağırma temsilcisini temsil eder. |
| [ErrorEvent](./errorevent/) | ErrorEvent, çalışma zamanında meydana gelen hatalar hakkında bağlamsal bilgi sağlar. |
| [Event](./event/) | Bu, olayı işleyen işleyiciye olay hakkında bağlamsal bilgi sağlamak için kullanılır. |
| [FocusEvent](./focusevent/) | FocusEvent arayüzü, odak olaylarıyla ilişkili belirli bağlamsal bilgileri sağlar. |
| [InputEvent](./inputevent/) | DOM güncellenirken giriş olayları bildirim olarak gönderilir. |
| [KeyboardEvent](./keyboardevent/) | KeyboardEvent arayüzü, klavye aygıtlarıyla ilişkili belirli bağlamsal bilgiler sağlar. Her klavye olayı, bir değer kullanarak bir tuşa referans verir. Klavye olayları genellikle odaklanmış öğeye yönlendirilir. |
| [MouseEvent](./mouseevent/) | MouseEvent arayüzü, fare olaylarıyla ilişkili belirli bağlamsal bilgiler sağlar. |
| [UIEvent](./uievent/) | UIEvent arayüzü, kullanıcı arayüzü olaylarıyla ilişkili belirli bağlamsal bilgiler sağlar. |
| [WheelEvent](./wheelevent/) | WheelEvent arayüzü, tekerlek olaylarıyla ilişkili belirli bağlamsal bilgiler sağlar. WheelEvent arayüzünün bir örneğini oluşturmak için, isteğe bağlı bir WheelEventInit sözlüğü geçirerek WheelEvent yapıcısını kullanın. |
## Arabirimler

| Arabirim | Açıklama |
| --- | --- |
| [IDocumentEvent](./idocumentevent/) | DocumentEvent arayüzü, kullanıcının uygulama tarafından desteklenen bir türde Olay oluşturmasını sağlayan bir mekanizma sunar. DocumentEvent arayüzünün, Event modelini destekleyen bir uygulamada Document arayüzünü uygulayan aynı nesne üzerinde uygulanması beklenir. |
| [IEventListener](./ieventlistener/) | Bu arayüz, olayları işlemek için birincil yöntemdir. Kullanıcılar arayüzü uygular ve yöntemi kullanarak dinleyicilerini kaydeder. Kullanıcılar, dinleyiciyi kullandıktan sonra kaydını da kaldırmalıdır. |
| [IEventTarget](./ieventtarget/) | EventTarget arayüzü, DOM Olay Modelini destekleyen bir uygulamadaki tüm Düğümler tarafından uygulanır. Bu nedenle, bu arayüz Node arayüzünün bir örneği üzerinde bağlama özgü dönüştürme yöntemleri kullanılarak elde edilebilir. Arayüz, Event Listener'ların kaydedilmesini ve kaldırılmasını ve olayların o nesneye gönderilmesini sağlar. |
