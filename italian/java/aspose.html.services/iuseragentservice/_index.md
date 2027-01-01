---
title: "Interfaccia IUserAgentService"
second_title: "Riferimento API Aspose.HTML per Java"
description: "interfaccia com.aspose.html.services.IUserAgentService. Un'interfaccia che descrive un ambiente di user agent"
type: docs

url: /it/java/com.aspose.html.services/iuseragentservice/
---
## IUserAgentService interface

Un'interfaccia che descrive un ambiente user agent.

```java
public interface IUserAgentService
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
[getCharSet]
[setCharSet] Gets or sets the primary character-set for a document. |
[getCSSEngineMode]
[setCSSEngineMode] Gets or sets mode in which CSS engine works. |
| [getFontsSettings](../../com.aspose.html.services/iuseragentservice/fontssettings/) Ottiene un oggetto [`FontsSettings`](../../com.aspose.html/fontssettings/) che è usato per la configurazione della gestione dei font. |
[getLanguage]
[setLanguage] The [`Language`](./language/) specifies the primary language for the element's contents and for any of the element's attributes that contain text. Its value must be a valid BCP 47 () language tag, or the empty String. Setting the attribute to the empty String indicates that the primary language is unknown. |
[getShowImagePlaceholders]
[setShowImagePlaceholders] Images can have fallback content: content that should be used when an external resource cannot be used (for example, because it is in an unsupported format). The property [`ShowImagePlaceholders`](./showimageplaceholders/) specifies whether to display the fallback image (default is true) |
[getUserStyleSheet]
[setUserStyleSheet] Allows to specify style information for a particular document |

### Vedi anche

* package [com.aspose.html.services](../../com.aspose.html.services/)
* package [Aspose.HTML](../../)
