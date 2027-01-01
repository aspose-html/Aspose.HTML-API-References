---
title: "Event.StopPropagation"
second_title: "Riferimento API Aspose.HTML per Java"
description: "Metodo Event. Il metodo StopPropagation è usato per impedire ulteriore propagazione di un evento durante il flusso dell'evento"
type: docs

url: /it/java/com.aspose.html.dom.events/event/stoppropagation/
---
## Event.StopPropagation method

Il metodo `StopPropagation` è usato per impedire ulteriore propagazione di un evento durante il flusso dell'evento.

```java
public void StopPropagation()
```

## Osservazioni

Se questo metodo è chiamato da qualsiasi [`IEventListener`](../../ieventlistener/) l'evento cesserà di propagarsi attraverso l'albero. L'evento completerà il dispatch a tutti gli ascoltatori sull'[`IEventTarget`](../../ieventtarget/) corrente prima che il flusso di eventi si fermi. Questo metodo può essere usato in qualsiasi fase del flusso di eventi.

### Vedi anche

* class [Event](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
