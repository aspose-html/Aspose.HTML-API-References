---
title: "Metered‑Klasse"
second_title: "Aspose.HTML für Java API-Referenz"
description: "com.aspose.html.Metered Klasse. Stellt Methoden zum Festlegen des gemessenen Schlüssels bereit"
type: docs

url: /de/java/com.aspose.html/metered/
---
## Metered class

Stellt Methoden bereit, um einen gemessenen Schlüssel zu setzen.

```java
public class Metered
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Metered](metered/)() | Initialisiert eine neue Instanz dieser Klasse. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [setMeteredKey](../../com.aspose.html/metered/setmeteredkey/)(String, String) | Setzt den öffentlichen und privaten Schlüssel für die Messlizenz. Wenn Sie eine gemessene Lizenz erwerben, sollte diese API beim Start der Anwendung aufgerufen werden; normalerweise reicht das aus. Sollte jedoch stets das Hochladen von Verbrauchsdaten fehlschlagen und 24 Stunden überschreiten, wird die Lizenz auf den Evaluierungsstatus gesetzt. Um diesen Fall zu vermeiden, sollten Sie regelmäßig den Lizenzstatus prüfen; ist er im Evaluierungsstatus, rufen Sie diese API erneut auf. |
| static [GetConsumptionCredit](../../com.aspose.html/metered/getconsumptioncredit/)() | Liefert das Verbrauchsguthaben |
| static [GetConsumptionQuantity](../../com.aspose.html/metered/getconsumptionquantity/)() | Liefert die Verbrauchsdateigröße |
| static [IsMeteredLicensed](../../com.aspose.html/metered/ismeteredlicensed/)() | Überprüft, ob Metered lizenziert ist |

## Beispiele

In diesem Beispiel wird versucht, den öffentlichen und privaten Schlüssel für Metered zu setzen

```java
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

die Komponenten‑Jar‑Datei:

```java
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Siehe auch

* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
