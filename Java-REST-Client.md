In diesem Blog demonstrieren wir den Zugriff auf unser [SwissQR REST API](https://swissqr.ch/docs/) mit Java. Wir empfehlen die Benutzung des Jersey Clients mit dem wir unsere Funktionalität auch ausgetestet haben. Mit Maven kann die Abhängigkeit folgendermassen definiert werden:

```Java
<dependency>
 <groupId>org.glassfish.jersey.core</groupId>
 <artifactId>jersey-client</artifactId>
 <version>2.12</version>
</dependency>
```

### Erstellen von einem Swiss QR Barcode

Ein Swiss QR Code kann dann wie folgt erstellt werden:

```Java
Client client = ClientBuilder.newClient();

InputStream is = client.target("https://swissqr.ch/service/simpleswissqr")
  .path("/barcode")
  .queryParam("Creditor", "Robert Schneider AG,Rue du Lac 1268/2/22,2501 Biel")
  .queryParam("Debitor", "Pia-Maria Rutschmann-Schnyder,Grosse Marktgasse 28,9400 Rorschach")
  .queryParam("ReferenceType", "QRR")  
  .queryParam("Reference", "210000000003139471430009017")
  .queryParam("AdditionalInformation", "Instruction of 15.09.2019##S1/01/20170309/11/10201409/20/14000000/22/36958/30/CH106017086/40/1020/41/3010")
  .queryParam("AlternativeSchemeParameters", "UV1;1.1;1278564;1A-2F-43-AC-9B-33-21-B0-CC-D4-28-56;TCXVMKC22;2019-02-10T15: 12:39:22 test")
  .queryParam("DueDate", "2019-10-31")
  .queryParam("IBAN", "CH4431999123000889012")
  .queryParam("Amount", "123949.75")
  .queryParam("Currency", "CHF")
  .request()
  .header("licenseKey", LICENSE)
    .accept("image/png")
    .get(InputStream.class);

// And we store the result in a file
  File file = new File("./src/test/resources/generated/testBarcodeCH.png");
  file.delete();
  Files.copy(is, file.toPath());
```

Wir könnten die Adressfelder auch als Einzelfelder übergeben.

### Erstellen eines Zahlteils

Die Erstellung eines Zahlteils ist identisch mit dem kleinen Unterschied, dass wir einen anderen Pfad angeben. Wir könnten nun ebenfalls eine png Datei erstellen, aber hier ist pdf besser:

```Java
Client client = ClientBuilder.newClient();

InputStream is = client.target("https://swissqr.ch/service/paymentslip")
 .path("/paymentslip")
 .queryParam("Creditor", "Robert Schneider AG,Rue du Lac 1268/2/22,2501 Biel")
 .queryParam("Debitor", "Pia-Maria Rutschmann-Schnyder,Grosse Marktgasse 28,9400 Rorschach")
 .queryParam("ReferenceType", "QRR") 
 .queryParam("Reference", "210000000003139471430009017")
 .queryParam("AdditionalInformation", "Instruction of 15.09.2019##S1/01/20170309/11/10201409/20/14000000/22/36958/30/CH106017086/40/1020/41/3010")
 .queryParam("AlternativeSchemeParameters", "UV1;1.1;1278564;1A-2F-43-AC-9B-33-21-B0-CC-D4-28-56;TCXVMKC22;2019-02-10T15: 12:39:22 test")
 .queryParam("DueDate", "2019-10-31")
 .queryParam("IBAN", "CH4431999123000889012")
 .queryParam("Amount", "123949.75")
 .queryParam("Currency", "CHF")
 .request()
 .header("licenseKey", LICENSE)
 .accept("application/pdf)
 .get(InputStream.class);

// And we store the result in a file
 File file = new File("./src/test/resources/generated/testZahlteil.pdf");
 file.delete();
 Files.copy(is, file.toPath());
```

### Überprüfen der Daten

Der Aufruf der Überprüfung ob die Daten korrekt und vollständig sind, funktioniert wie folgt:

```Java
Client client = ClientBuilder.newClient();
List<Map> errors = client.target("https://swissqr.ch/service/check")
 .path("/check")
 .queryParam("Creditor", "Robert Schneider AG,Rue du Lac 1268/2/22,2501 Biel")
 .queryParam("Debitor", "Pia-Maria Rutschmann-Schnyder,Grosse Marktgasse 28,9400 Rorschach")
 .queryParam("ReferenceType", "QRR") 
 .queryParam("Reference", "210000000003139471430009017")
 .queryParam("AdditionalInformation", "Instruction of 15.09.2019##S1/01/20170309/11/10201409/20/14000000/22/36958/30/CH106017086/40/1020/41/3010")
 .queryParam("AlternativeSchemeParameters", "UV1;1.1;1278564;1A-2F-43-AC-9B-33-21-B0-CC-D4-28-56;TCXVMKC22;2019-02-10T15: 12:39:22 test")
 .queryParam("DueDate", "2019-10-31")
 .queryParam("IBAN", "CH4431999123000889012")
 .queryParam("Amount", "123949.75")
 .queryParam("Currency", "CHF")
 .request()
 .header("licenseKey", LICENSE) 
 .accept("application/json)
 .get(new GenericType<ArrayList<Map\>>() {}
```

### Massenverarbeitung

Für die Massenverarbeitung können die Barcode-Datenz.B. als Json Liste oder als CSV Format übergeben werden. Das Resultat wird als ZIP Datei mit den QR Barcodes zurückgeliefert. Es stehen die folgenden Felder zur Verfügung:

-   contentType (fester Wert: ContentBarcodeCH)
-   filename (Dateinamen in der zip Datei)
-   pictureFormat (z.B. png)
-   IBAN
-   Amount
-   Creditor
-   UltimateCreditor
-   Debitor
-   ReferenceType
-   Reference
*   DueDate

Wir machen hier ein Beispiel mit CSV Daten.

```Java
// read csv
InputStream is = this.getClass().getResourceAsStream("/formats/ch.csv");
Scanner s = new Scanner(is).useDelimiter("\\\\A");
String csvInString = s.hasNext() ? s.next() : "";

// call webservice
Client client = getClient();
WebTarget webTarget = client.target("https://swissqr.ch/service/objects").path("/barcodes");
InputStream inputStream = webTarget.request()
.header("licenseKey", LICENSE) 
.accept("application/zip")
.post(Entity.text(csv), InputStream.class);

// copy result to file
File file = new File("./src/test/resources/generated/testCreateBarCodeCSV.zip");
file.delete();
Files.copy(inputStream, file.toPath());
```

Indem der multipart.bodyPart() Aufruf wiederholt wird, können wir mehrere Dateien zur Verarbeitung übergeben. Wir können die selbe CSV Datei für die Generierung von Payment Slips benutzen. Wir empfehlen jedoch bei pictureFormat den Wert ‚pdf‘. Zusätzlich haben Sie die folgenden Felder zur Verfügung:

-   language (en,de,fr,it)
-   paperFormat (A4,A5,A6)
-   printLines (true,false)

```Java
String HTTP\_URL = "https://swissqr.ch/service/parser"; 

Client client = getClient();
WebTarget webTarget = client.target(HTTP\_URL).path("/paymentslips");
InputStream inputStream = webTarget.request()
.header("licenseKey", LICENSE) 
.accept("application/zip")
.post(Entity.json(l),InputStream.class);
```

### Barcodes lesen aus Bild und PDF Dateien.

Mit dem "objects" Service übergeben wir eine oder mehrere Bild-Dateien und erhalten eine Liste von json Objekten mit den interpretierten Barcodes zurück.

```Java
String HTTP\_URL = "https://swissqr.ch/service/parser";

Client client = ClientBuilder.newClient().register(JacksonFeature.class).register(MultiPartFeature.class);
WebTarget webTarget = client.target(HTTP\_URL).path("/objects");
MultiPart multiPart = new MultiPart();
multiPart.setMediaType(MediaType.MULTIPART\_FORM\_DATA\_TYPE);

FileDataBodyPart fileDataBodyPart = new FileDataBodyPart("file", new File("./src/test/resources/write.png"), MediaType.APPLICATION\_OCTET\_STREAM\_TYPE);
multiPart.bodyPart(fileDataBodyPart);

List response = webTarget.request()
.header("licenseKey", LICENSE) 
.accept(MediaType.APPLICATION\_JSON)
.post(Entity.entity(multiPart, multiPart.getMediaType()),ArrayList.class);

LOG.info(response);
```