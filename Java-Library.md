
Im Folgenden finden Sie die Beispiele, die zeigen, wie Sie unsere [Java Bibliothek](https://github.com/swissqr?tab=packages&repo_name=swissqr) benutzen:

### Content Objekte

Content Objekte beschreiben den Barcode-Inhalt. Für jeden Barcodetyp gibt es eine separate Content Klasse, welches das Interface IContent implementiert.  Die "Content" Klasse für Swiss QR Codes lautet z.B. ContentBarcodeCH:

```Java
  ContentBarcodeCH content = new ContentBarcodeCH()
    .paymentAmount(new PaymentAmount(123949.75)) .paymentReference(new PaymentReference(ReferenceType.QRR,"210000000003139471430009017",""))
    .creditor(new CreditorInformation().iban("CH4431999123000889012").creditorAddress(new Address("Robert Schneider AG,Rue du Lac 1268/2/22,2501 Biel")))
    .debitor(new Address("Pia-Maria Rutschmann-Schnyder,Grosse Marktgasse 28,9400 Rorschach")); 
```

In diesem Beispiel wurde die Address-Parsing Funktion benutzt. Natürlich können Sie die Address-Felder ebenfalls separat setzten. Hier ist die komplette Liste der IContent Klassen: [ContentBarcodeCH](/apidocs/ch/swissqr/content/ContentBarcodeCH.html "class in ch.swissqr.content"),  [ContentBarcodeEU](/apidocs/ch/swissqr/content/ContentBarcodeEU.html "class in ch.swissqr.content"), [ContentBase](/apidocs/ch/swissqr/content/ContentBase.html "class in ch.swissqr.content"), [ContentMail](/apidocs/ch/swissqr/content/ContentMail.html "class in ch.swissqr.content"), [ContentSMS](/apidocs/ch/swissqr/content/ContentSMS.html "class in ch.swissqr.content"), [ContentString](/apidocs/ch/swissqr/content/ContentString.html "class in ch.swissqr.content"), [ContentTel](/apidocs/ch/swissqr/content/ContentTel.html "class in ch.swissqr.content"), [ContentVCard](/apidocs/ch/swissqr/content/ContentVCard.html "class in ch.swissqr.content")

### Content Objekte - Checks

Die ContentBarcodeCH Klasse implementiert die folgenden zwei Methoden, welche die Vollstädigkeit und Konsistenz der Daten überprüfen:

-   isOK() liefert true wenn es eine Fehler gibt
-   check() liefert eine Liste von Fehlern oder eine leere Liste wenn es keine Fehler gibt

if (!content.isOK()) {    List<Error> errors = c.check();
}

### QR Barcodes Erstellen

Barcodes werden aus einem IContent Objekt  mit Hilfe der Klasse QRBarcode erstellt. Da beim SwissQR die Grösse, der Error-Correction-Level und das Bild in der Mitte vordefiniert sind, benutzen wir die Unterklasse QRSwissBarcode.  Hier das Beispiel um eine Datei zu erstellen:

```Java
  QRSwissBarcode bc = new QRSwissBarcode();
  BufferedImage image =  bc.createImage(content, "PNG");
  FileOutputStream fos = new FileOutputStream("test.png");
  ImageIO.write(image, "PNG", fos);
  fos.close();
```

Alternativ gibt es bei, den Content Objekten (z.B. QRSwissBarcode) die toBarcode() Hilfs-Methode mit welcher man das BufferedImage direkt aus dem Content Objekt erstellen kann.

```Java
  BufferedImage image =  content.toBarcode( "PNG");
  FileOutputStream fos = new FileOutputStream("test.png");
  ImageIO.write(image, "PNG", fos);
  fos.close();
```

### Zahlteil Erstellen

Sie können aus einem ContentBarcodeCH Objekt ebenfalls eine pdf Zahlteildatei generieren. Die relevante Kasse ist [PaymentSlipPDF](/apidocs/ch/swissqr/paymentslip/PaymentSlipPDF.html "class in ch.swissqr.paymentslip").

```Java
  PaymentSlipPDF ps = new PaymentSlipPDF(content, "de", PaymentSlipPDF.Format.A4, true);
  ps.save(new File("zahlteil.pdf");
  ps.close();
```

Oder Sie können mit Streams arbeiten und das Ausgabe-Dateiformat angeben:

```Java
 FileOutputStream os = new FileOutputStream("test.png";
 ps.write(os, "png");
 os.close();
```

### Lesen von Barcodes

Der String-Inhalt von einer QR Bilddatei kann folgendermassen bestimmt werden:

```Java
 QRBarcode bc = new QRBarcode();
 String str = bc.readImage(new FileInputStream(new File("swissref.png")));
```

Dieser Resultat-String kann dann in ein Content Objekt umgewandelt werden:

```Java
 ContentBarcodeCH ch = new ContentBarcodeCH(str);
```

### Massenverarbeitung: Externe Datenformate

Hier noch ein kleines Beispiel zur Massenverarbeitung. Das Interface [IFormat](/apidocs/ch/swissqr/content/ch/formats/IFormat.html "interface in ch.swissqr.content.ch.formats") bietet Methoden zum Lesen und Schreiben von unterschiedlichen Datei-Formaten. Hier ein Beispiel für CSVFormat. Wir erstellen die QR-Barcodes mit Hilfe von einer CSV Datei:

```Java
 String contentString = new String(Files.readAllBytes(Paths.get("test.csv")));

 IFormat fmt = new CSVFormat();
 for (IContent c : fmt.read(contentString)) {
     BufferedImage img = c.toBarcode("PNG", null, null);
      ImageIO.write(img, "PNG", new File(c.getProperties().getProperty("filename")+".png"));
 }
```

Die csv Datei hat das folgende Format:

```CSV
IBAN,Amount,Creditor,UltimateCreditor,Debitor,ReferenceType ,Reference ,DueDate,filename,contentType,pictureFormat
CH4431999123000889012,1," Robert Schneider AG,Rue du Lac 1268/2/22,2501 Biel"," Robert Schneider Services Switzerland AG,Rue du Lac 1268/3/1,2501 Biel"," Pia\-Maria Rutschmann\-Schnyder,Grosse Marktgasse 28,9400 Rorschach  ", QRR,1,43769,ref1,ContentBarcodeCH,png
```

### PDF Verarbeitung - Zahlteil Anhängen

Im Kapitel "Zahlteil Erstellen" haben wir gezeigt wie Sie eine PDF Datei generieren. Sie können den Zahlteil aber auch mit einer bestehende Rechnungs-PDF Datei in eine neue PDF Datei kombinieren:

```Java
  Document doc = new Document(new File("invoice-sample.pdf"));
  doc.addPaymentSlip(content, "en");
  doc.save(new File("invoice-sample-combined.pdf"));
```

### PDF Verarbeitung - Lesen von Barcodes

Der Inhalt von allen Barcode-Images aus einem PDF Dokument kann folgendermassen bestimmt werden:

```Java
  Document doc = new Document(new File("test\_en.pdf"));
  List<IContent> list = doc.getContent();
```

Oder, wenn Sie jedoch nur and SwissQR Codes interessiert sind:

```Java
 Document doc = new Document(new File("test\_en.pdf"));
 List<ContentBarcodeCH> list = doc.getSwissBarcodeContent();
 ```
