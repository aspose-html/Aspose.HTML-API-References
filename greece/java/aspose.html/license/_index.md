---
title: "License Κλάση"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "com.aspose.html.License class. Παρέχει μεθόδους για την αδειοδότηση του συστατικού"
type: docs

url: /el/java/com.aspose.html/license/
---
## License class

Παρέχει μεθόδους για την αδειοδότηση του στοιχείου.

```java
public class License
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [License](license/)() | Αρχικοποιεί ένα νέο στιγμιότυπο αυτής της κλάσης. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [setLicense](../../com.aspose.html/license/setlicense/#setlicense)(Stream) | Αδειοδοτεί το συστατικό. |
| [setLicense](../../com.aspose.html/license/setlicense/#setlicense_1)(String) | Αδειοδοτεί το συστατικό. |

## Παραδείγματα

Σε αυτό το παράδειγμα, θα γίνει προσπάθεια να βρεθεί ένα αρχείο άδειας με όνομα MyLicense.lic στον φάκελο που περιέχει το συστατικό, στον φάκελο που περιέχει το calling assembly, στον φάκελο του entry assembly και, στη συνέχεια, στους ενσωματωμένους πόρους του calling assembly.

```java
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");
```

το αρχείο jar του στοιχείου:

```java
License license = new License();
license.setLicense("MyLicense.lic");
```

### Δείτε επίσης

* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
