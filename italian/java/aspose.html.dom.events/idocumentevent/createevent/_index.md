---
title: "IDocumentEvent.CreateEvent"
second_title: "Riferimento API Aspose.HTML per Java"
description: "Metodo IDocumentEvent. Il metodo createEvent è usato per creare Event quando è scomodo o non necessario che l'utente crei un Event da solo."
type: docs

url: /it/java/com.aspose.html.dom.events/idocumentevent/createevent/
---
## IDocumentEvent.CreateEvent method

Il metodo createEvent è usato per creare Event quando è scomodo o non necessario che l'utente crei un Event da solo.

```java
public Event CreateEvent(String eventType)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| eventType | Stringa | Il parametro eventType specifica il tipo di interfaccia da creare. Se l'interfaccia specificata è supportata dall'implementazione, questo metodo restituirà una nuova istanza del tipo di interfaccia richiesto. Se l'evento deve essere inviato tramite il metodo, il metodo appropriato deve essere chiamato dopo la creazione per inizializzare i valori. Il metodo è usato per creare eventi quando è scomodo o non necessario che l'utente li crei autonomamente. Nei casi in cui l'implementazione fornita sia insufficiente, gli utenti possono fornire le proprie implementazioni da utilizzare con il metodo. |

### Valore di ritorno

Restituisce l'evento appena creato del tipo di evento specificato.

### Eccezioni

| eccezione | condizione |
| --- | --- |
| [dOMException](../../../com.aspose.html.dom/domexception/) | NOT_SUPPORTED_ERR: Sollevato se l'implementazione non supporta il tipo di interfaccia richiesto. |

### Vedi anche

* class [Event](../../event/)
* interface [IDocumentEvent](../)
* package [com.aspose.html.dom.events](../../../com.aspose.html.dom.events/)
* package [Aspose.HTML](../../../)
