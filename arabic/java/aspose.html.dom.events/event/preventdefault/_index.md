---
title: "Event.PreventDefault"
second_title: "مرجع API لـ Aspose.HTML للـ Java"
description: "طريقة Event. إذا كان الحدث قابلًا للإلغاء تُستخدم طريقة PreventDefault للدلالة على أنه يجب إلغاء الحدث، مما يعني أن أي إجراء افتراضي عادةً ما يتخذها التنفيذ نتيجةً للحدث لن يحدث."
type: docs

url: /ar/java/com.aspose.html.dom.events/event/preventdefault/
---
## Event.PreventDefault method

إذا كان الحدث قابلًا للإلغاء، تُستخدم طريقة `PreventDefault` للدلالة على أنه يجب إلغاء الحدث، مما يعني أن أي إجراء افتراضي عادةً ما يتخذها التنفيذ نتيجةً للحدث لن يحدث.

```java
public void PreventDefault()
```

## ملاحظات

إذا تم استدعاء طريقة `PreventDefault` خلال أي مرحلة من مراحل تدفق الحدث، يتم إلغاء الحدث. أي إجراء افتراضي مرتبط بالحدث لن يحدث. استدعاء هذه الطريقة لحدث غير قابل للإلغاء لا يؤثر. بمجرد استدعاء `PreventDefault` ستظل سارية طوال ما تبقى من انتشار الحدث. يمكن استخدام هذه الطريقة خلال أي مرحلة من مراحل تدفق الحدث.

### انظر أيضًا

* class [Event](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
