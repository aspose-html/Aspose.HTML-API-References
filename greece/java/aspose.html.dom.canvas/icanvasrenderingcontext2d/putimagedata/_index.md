---
title: "ICanvasRenderingContext2D.PutImageData"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "ICanvasRenderingContext2D method. Ζωγραφίζει δεδομένα από το δεδομένο αντικείμενο ImageData στο bitmap. Εάν παρέχεται ένα βρώμικο ορθογώνιο, μόνο τα pixel από αυτό το ορθογώνιο ζωγραφίζονται. Αυτή η μέθοδος δεν επηρεάζεται από τον πίνακα μετασχηματισμού του καμβά."
type: docs

url: /el/java/com.aspose.html.dom.canvas/icanvasrenderingcontext2d/putimagedata/
---
## PutImageData(IImageData, double, double) {#putimagedata}

Ζωγραφίζει δεδομένα από το δεδομένο αντικείμενο ImageData πάνω στο bitmap. Εάν παρέχεται ένα βρώμικο ορθογώνιο, μόνο τα pixel από εκείνο το ορθογώνιο ζωγραφίζονται. Αυτή η μέθοδος δεν επηρεάζεται από τον πίνακα μετασχηματισμού του καμβά.

```java
public void PutImageData(IImageData imagedata, double dx, double dy)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| imagedata | IImageData | Ένα αντικείμενο ImageData που περιέχει τον πίνακα των τιμών pixel. |
| dx | Double | Οριζόντια θέση (συντεταγμένη x) στην οποία τοποθετείται το δεδομένο εικόνας στον προορισμένο καμβά. |
| dy | Double | Κατακόρυφη θέση (συντεταγμένη y) στην οποία τοποθετείται το δεδομένο εικόνας στον προορισμένο καμβά. |

### Δείτε επίσης

* interface [IImageData](../../iimagedata/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)

---

## PutImageData(IImageData, double, double, double, double, double, double) {#putimagedata_1}

Ζωγραφίζει δεδομένα από το δεδομένο αντικείμενο ImageData πάνω στο bitmap. Εάν παρέχεται ένα βρώμικο ορθογώνιο, μόνο τα pixel από εκείνο το ορθογώνιο ζωγραφίζονται. Αυτή η μέθοδος δεν επηρεάζεται από τον πίνακα μετασχηματισμού του καμβά.

```java
public void PutImageData(IImageData imagedata, double dx, double dy, double dirtyX, double dirtyY, 
    double dirtyWidth, double dirtyHeight)
```

| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| imagedata | IImageData | Ένα αντικείμενο ImageData που περιέχει τον πίνακα των τιμών pixel. |
| dx | Double | Οριζόντια θέση (συντεταγμένη x) στην οποία τοποθετείται το δεδομένο εικόνας στον προορισμένο καμβά. |
| dy | Double | Κατακόρυφη θέση (συντεταγμένη y) στην οποία τοποθετείται το δεδομένο εικόνας στον προορισμένο καμβά. |
| dirtyX | Double | Οριζόντια θέση (συντεταγμένη x). Η συντεταγμένη x της επάνω αριστερής γωνίας των δεδομένων εικόνας σας. Προεπιλογή είναι 0. |
| dirtyY | Double | Κατακόρυφη θέση (συντεταγμένη y). Η συντεταγμένη y της επάνω αριστερής γωνίας των δεδομένων εικόνας σας. Προεπιλογή είναι 0. |
| dirtyWidth | Double | Πλάτος του ορθογωνίου που θα ζωγραφιστεί. Προεπιλογή είναι το πλάτος των δεδομένων εικόνας. |
| dirtyHeight | Double | Ύψος του ορθογωνίου που θα ζωγραφιστεί. Προεπιλογή είναι το ύψος των δεδομένων εικόνας. |

### Δείτε επίσης

* interface [IImageData](../../iimagedata/)
* interface [ICanvasRenderingContext2D](../)
* package [com.aspose.html.dom.canvas](../../../com.aspose.html.dom.canvas/)
* package [Aspose.HTML](../../../)
