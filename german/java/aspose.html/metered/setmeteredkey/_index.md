---
title: "Metered.SetMeteredKey"
second_title: "Aspose.HTML für Java API-Referenz"
description: "Metered-Methode. Legt den öffentlichen und privaten Metered‑Schlüssel fest. Wenn Sie eine Metered‑Lizenz beim Start der Anwendung erwerben, sollte diese API normalerweise aufgerufen werden; das reicht aus. Sollte jedoch stets das Hochladen von Verbrauchsdaten fehlschlagen und 24 Stunden überschreiten, wird die Lizenz in den Evaluierungsstatus gesetzt. Um einen solchen Fall zu vermeiden, sollten Sie regelmäßig den Lizenzstatus prüfen; ist er im Evaluierungsstatus, rufen Sie diese API erneut auf."
type: docs

url: /de/java/com.aspose.html/metered/setmeteredkey/
---
## Metered.SetMeteredKey method

Setzt den öffentlichen und privaten Schlüssel für die Messlizenz. Wenn Sie eine gemessene Lizenz erwerben, sollte diese API beim Start der Anwendung aufgerufen werden; normalerweise reicht das aus. Sollte jedoch stets das Hochladen von Verbrauchsdaten fehlschlagen und 24 Stunden überschreiten, wird die Lizenz auf den Evaluierungsstatus gesetzt. Um diesen Fall zu vermeiden, sollten Sie regelmäßig den Lizenzstatus prüfen; ist er im Evaluierungsstatus, rufen Sie diese API erneut auf.

```java
public void SetMeteredKey(String publicKey, String privateKey)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| publicKey | Zeichenkette | öffentlicher Schlüssel |
| privateKey | Zeichenkette | privater Schlüssel |

### Siehe auch

* class [Metered](../)
* package [com.aspose.html](../../../com.aspose.html/)
* package [Aspose.HTML](../../../)
