---
title: "License.SetLicense"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "Μέθοδος License. Εξουσιοδοτεί το στοιχείο"
type: docs

url: /el/java/com.aspose.html/license/setlicense/
---
## SetLicense(String) {#setlicense_1}

Αδειοδοτεί το συστατικό.

```java
public void SetLicense(String licenseName)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| licenseName | String | Μπορεί να είναι πλήρες ή σύντομο όνομα αρχείου ή όνομα ενσωματωμένου πόρου. Χρησιμοποιήστε μια κενή συμβολοσειρά για να μεταβείτε σε λειτουργία αξιολόγησης. |

## Σχόλια

Προσπαθεί να βρει την άδεια στις ακόλουθες τοποθεσίες:

1. Ρητή διαδρομή.

2. Ο φάκελος που περιέχει το σύνολο (assembly) του στοιχείου Aspose.

3. Ο φάκελος που περιέχει το σύνολο (assembly) κλήσης του πελάτη.

4. Ο φάκελος που περιέχει το αρχικό (startup) σύνολο (assembly).

5. Ένας ενσωματωμένος πόρος στο σύνολο (assembly) κλήσης του πελάτη.

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. Ρητή διαδρομή.

2. Ένας ενσωματωμένος πόρος στο σύνολο (assembly) κλήσης του πελάτη.

2. Ο φάκελος που περιέχει το αρχείο JAR του στοιχείου Aspose.

3. Ο φάκελος που περιέχει το αρχείο JAR κλήσης του πελάτη.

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

* class [License](../)
* package [com.aspose.html](../../../com.aspose.html/)
* package [Aspose.HTML](../../../)

---

## SetLicense(Stream) {#setlicense}

Αδειοδοτεί το συστατικό.

```java
public void SetLicense(Stream stream)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| ροή | Stream | Μια ροή που περιέχει την άδεια. |

## Σχόλια

Χρησιμοποιήστε αυτή τη μέθοδο για να φορτώσετε μια άδεια από μια ροή.

## Παραδείγματα

```java
[C#]

License license = new License();
license.SetLicense(myStream);
```

### Δείτε επίσης

* class [License](../)
* package [com.aspose.html](../../../com.aspose.html/)
* package [Aspose.HTML](../../../)
