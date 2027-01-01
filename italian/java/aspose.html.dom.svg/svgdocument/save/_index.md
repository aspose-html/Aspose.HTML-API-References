---
title: "SVGDocument.Save"
second_title: "Riferimento API Aspose.HTML per Java"
description: "Metodo SVGDocument. Salva il documento in un file locale specificato dall'URL. Tutte le risorse utilizzate in questo documento saranno salvate in una cartella adiacente il cui nome sarà costruito come output_file_name _files"
type: docs

url: /it/java/com.aspose.html.dom.svg/svgdocument/save/
---
## Save(Url) {#save_3}

Salva il documento in un file locale specificato da `url`. Tutte le risorse utilizzate in questo documento saranno salvate in una cartella adiacente, il cui nome sarà costruito come: output_file_name + "_files".

```java
public void Save(Url url)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| url | Url | URL locale del file di output. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | Generata se l'`url` specificato non è un URL di file locale valido. |

### Vedi anche

* class [Url](../../../com.aspose.html/url/)
* class [SVGDocument](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)

---

## Save(String) {#save_6}

Salva il documento in un file locale specificato da `path`. Tutte le risorse utilizzate in questo documento saranno salvate in una cartella adiacente, il cui nome sarà costruito come: output_file_name + "_files".

```java
public void Save(String path)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | Stringa | Percorso locale del file di output. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | Generata se il `path` specificato non è un percorso di file locale valido. |

### Vedi anche

* class [SVGDocument](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)

---

## Save(ResourceHandler) {#save}

Salva il contenuto del documento e le risorse utilizzando il [`ResourceHandler`](../../../com.aspose.html.saving.resourcehandlers/resourcehandler/).

```java
public void Save(ResourceHandler resourceHandler)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| resourceHandler | ResourceHandler | Il gestore delle risorse [`ResourceHandler`](../../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |

### Vedi anche

* class [ResourceHandler](../../../com.aspose.html.saving.resourcehandlers/resourcehandler/)
* class [SVGDocument](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)

---

## Save(String, SVGSaveFormat) {#save_7}

Salva il documento in un file locale specificato da `path`. Tutte le risorse utilizzate in questo documento saranno salvate in una cartella adiacente, il cui nome sarà costruito come: output_file_name + "_files".

```java
public void Save(String path, SVGSaveFormat saveFormat)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | Stringa | Percorso locale del file di output. |
| saveFormat | SVGSaveFormat | Formato in cui il documento viene salvato. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | Generata se il `path` specificato non è un percorso di file locale valido. |

### Vedi anche

* enum [SVGSaveFormat](../../../com.aspose.html.dom.svg.saving/svgsaveformat/)
* class [SVGDocument](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)

---

## Save(ResourceHandler, SVGSaveFormat) {#save_1}

Salva il contenuto del documento e le risorse utilizzando il [`ResourceHandler`](../../../com.aspose.html.saving.resourcehandlers/resourcehandler/).

```java
public void Save(ResourceHandler resourceHandler, SVGSaveFormat saveFormat)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| resourceHandler | ResourceHandler | Il gestore delle risorse [`ResourceHandler`](../../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |
| saveFormat | SVGSaveFormat | Formato in cui il documento viene salvato. |

### Vedi anche

* class [ResourceHandler](../../../com.aspose.html.saving.resourcehandlers/resourcehandler/)
* enum [SVGSaveFormat](../../../com.aspose.html.dom.svg.saving/svgsaveformat/)
* class [SVGDocument](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)

---

## Save(String, SVGSaveOptions) {#save_8}

Salva il documento in un file locale specificato da `path`. Tutte le risorse utilizzate in questo documento saranno salvate in una cartella adiacente, il cui nome sarà costruito come: output_file_name + "_files".

```java
public void Save(String path, SVGSaveOptions saveOptions)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| percorso | Stringa | Percorso locale del file di output. |
| saveOptions | SVGSaveOptions | Opzioni di salvataggio SVG. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | Generata se il `path` specificato non è un percorso di file locale valido. |

### Vedi anche

* class [SVGSaveOptions](../../../com.aspose.html.dom.svg.saving/svgsaveoptions/)
* class [SVGDocument](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)

---

## Save(ResourceHandler, SVGSaveOptions) {#save_2}

Salva il contenuto del documento e le risorse utilizzando il [`ResourceHandler`](../../../com.aspose.html.saving.resourcehandlers/resourcehandler/).

```java
public void Save(ResourceHandler resourceHandler, SVGSaveOptions saveOptions)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| resourceHandler | ResourceHandler | Il gestore delle risorse [`ResourceHandler`](../../../com.aspose.html.saving.resourcehandlers/resourcehandler/). |
| saveOptions | SVGSaveOptions | Opzioni di salvataggio SVG. |

### Vedi anche

* class [ResourceHandler](../../../com.aspose.html.saving.resourcehandlers/resourcehandler/)
* class [SVGSaveOptions](../../../com.aspose.html.dom.svg.saving/svgsaveoptions/)
* class [SVGDocument](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)

---

## Save(Url, SVGSaveFormat) {#save_4}

Salva il documento in un file locale specificato da `url`. Tutte le risorse utilizzate in questo documento saranno salvate in una cartella adiacente, il cui nome sarà costruito come: output_file_name + "_files".

```java
public void Save(Url url, SVGSaveFormat saveFormat)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| url | Url | URL locale del file di output. |
| saveFormat | SVGSaveFormat | Formato in cui il documento viene salvato. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | Generata se l'`url` specificato non è un URL di file locale valido. |

### Vedi anche

* class [Url](../../../com.aspose.html/url/)
* enum [SVGSaveFormat](../../../com.aspose.html.dom.svg.saving/svgsaveformat/)
* class [SVGDocument](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)

---

## Save(Url, SVGSaveOptions) {#save_5}

Salva il documento in un file locale specificato da `url`. Tutte le risorse utilizzate in questo documento saranno salvate in una cartella adiacente, il cui nome sarà costruito come: output_file_name + "_files".

```java
public void Save(Url url, SVGSaveOptions saveOptions)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| url | Url | URL locale del file di output. |
| saveOptions | SVGSaveOptions | Opzioni di salvataggio SVG. |

### Eccezioni

| eccezione | condizione |
| --- | --- |
| ArgumentException | Generata se l'`url` specificato non è un URL di file locale valido. |

### Vedi anche

* class [Url](../../../com.aspose.html/url/)
* class [SVGSaveOptions](../../../com.aspose.html.dom.svg.saving/svgsaveoptions/)
* class [SVGDocument](../)
* package [com.aspose.html.dom.svg](../../../com.aspose.html.dom.svg/)
* package [Aspose.HTML](../../../)
