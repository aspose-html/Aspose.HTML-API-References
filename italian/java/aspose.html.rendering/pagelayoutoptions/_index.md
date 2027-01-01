---
title: "Enum PageLayoutOptions"
second_title: "Riferimento API Aspose.HTML per Java"
description: "enum com.aspose.html.rendering.PageLayoutOptions. Specifica i flag che, insieme ad altre opzioni PageSetup, determinano le dimensioni e i layout delle pagine. Questi flag possono essere combinati tra loro secondo le loro descrizioni"
type: docs

url: /it/java/com.aspose.html.rendering/pagelayoutoptions/
---
## PageLayoutOptions enumeration

Specifica i flag che, insieme ad altre opzioni di PageSetup, determinano le dimensioni e i layout delle pagine. Questi flag possono essere combinati secondo le loro descrizioni.

```java
[Flags]
public enum PageLayoutOptions
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| None | `0` | Valore predefinito che indica che PageLayoutOptions non influenzerà le dimensioni e i layout delle pagine. |
| FitToContentWidth | `1` | Questo flag indica che la larghezza delle pagine è determinata dalla dimensione del contenuto stesso, non dalla larghezza di pagina specificata. La larghezza del contenuto è calcolata individualmente per ogni pagina. |
| UseWidestPage | `2` | Quando combinato con FitToContentWidth indica che la larghezza di ogni pagina sarà la stessa e pari alla dimensione di contenuto più ampia tra tutte le pagine. |
| FitToWidestContentWidth | `3` | Questo flag indica che la larghezza della pagina è determinata dalla dimensione del contenuto stesso, non dalla larghezza di pagina specificata. La larghezza di ogni pagina sarà la stessa e pari alla dimensione di contenuto più ampia tra tutte le pagine. |
| FitToContentHeight | `10` | Questo flag indica che l'altezza della pagina è determinata dalla dimensione del contenuto stesso, non dall'altezza di pagina specificata. Tutto il contenuto del documento sarà collocato su un'unica pagina se questo flag è specificato. |
| ScaleToPageWidth | `100` | Questo flag indica che il contenuto del documento sarà scalato per adattarsi alla pagina in cui la differenza tra la larghezza di pagina disponibile e il contenuto sovrapposto è maggiore. È in conflitto con il flag FitToContentWidth e, se entrambi i flag sono specificati, avrà effetto solo ScaleToPageWidth. |
| ScaleToPageHeight | `1000` | Questo flag indica che il contenuto del documento sarà scalato per adattarsi all'altezza della prima pagina. È in conflitto con il flag FitToContentHeight e, se entrambi i flag sono specificati, avrà effetto solo ScaleToPageHeight. Tutto il contenuto del documento sarà posizionato su un'unica pagina. |

### Vedi anche

* package [com.aspose.html.rendering](../../com.aspose.html.rendering/)
* package [Aspose.HTML](../../)
