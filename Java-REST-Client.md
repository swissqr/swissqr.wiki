In diesem Blog demonstrieren wir den Zugriff auf unser <a href="https://swissqr.ch/docs/" target="_blank">SwissQR REST API </a>mit Java.

Wir empfehlen die Benutzung des Jersey Clients mit dem wir unsere Funktionalität auch ausgetestet haben.

Mit Maven kann die Abhängigkeit folgendermassen definiert werden:
<pre>&lt;dependency&gt;
 &lt;groupId&gt;org.glassfish.jersey.core&lt;/groupId&gt;
 &lt;artifactId&gt;jersey-client&lt;/artifactId&gt;
 &lt;version&gt;2.12&lt;/version&gt;
&lt;/dependency&gt;</pre>
<h2 id="SwissQR-Barcode-Check">Lizenzen</h2>
Sie benötigen einen<span> </span><strong>Lizenzcode</strong>, um die folgenden Methoden aufzurufen. Wird kein Lizenzcode angegeben, werden Barcodes mit einem Test Icon generiert. Der Lizenzcode wird als Header Parameter ‚<span>licenseKey‘ übergeben. Bei http get Aufrufen kann er auch alternativ als get parameter übergeben werden. Wenn der Lizenzcode nicht gültig is, wird der Fehlercode 401 zurückgeliefert.</span>

Lizenzen können über unseren <a href="https://swissqr.ch/shop/">Webshop</a><span> </span>gekauft werden.
<h3></h3>
<h3>Erstellen von einem Swiss QR Barcode</h3>
Ein Swiss QR Code kann dann wie folgt erstellt werden:
<pre>Client <span class="s1">client</span> = ClientBuilder.newClient();

InputStream <span class="s1">is</span> = <span class="s1">client</span>.target("https://swissqr.ch/service/simpleswissqr")
<span class="s3">  .path(</span>"/barcode"<span class="s3">)</span>
<span class="s3">  .queryParam(</span>"Creditor"<span class="s3">, </span>"Robert Schneider AG,Rue du Lac 1268/2/22,2501 Biel"<span class="s3">)</span>
<span class="s3">  .queryParam(</span>"Debitor"<span class="s3">, </span>"Pia-Maria Rutschmann-Schnyder,Grosse Marktgasse 28,9400 Rorschach"<span class="s3">)</span>
<span class="s3">  .queryParam(</span>"ReferenceType"<span class="s3">, </span>"QRR"<span class="s3">)  </span>
<span class="s3">  .queryParam(</span>"Reference"<span class="s3">, </span>"210000000003139471430009017"<span class="s3">)</span>
<span class="s3">  .queryParam(</span>"AdditionalInformation"<span class="s3">, </span>"Instruction of 15.09.2019##S1/01/20170309/11/10201409/20/14000000/22/36958/30/CH106017086/40/1020/41/3010"<span class="s3">)</span>
<span class="s3">  .queryParam(</span>"AlternativeSchemeParameters"<span class="s3">, </span>"UV1;1.1;1278564;1A-2F-43-AC-9B-33-21-B0-CC-D4-28-56;TCXVMKC22;2019-02-10T15: 12:39:22 test"<span class="s3">)</span>
<span class="s3">  .queryParam(</span>"DueDate"<span class="s3">, </span>"2019-10-31"<span class="s3">)</span>
<span class="s3">  .queryParam(</span>"IBAN"<span class="s3">, </span>"CH4431999123000889012"<span class="s3">)</span>
<span class="s3">  .queryParam(</span>"Amount"<span class="s3">, </span>"123949.75"<span class="s3">)</span>
  .queryParam(<span class="s4">"Currency"</span>, <span class="s4">"CHF"</span>)
  .request()
  .header(<span class="s1" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">"licenseKey"</span><span style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">, </span><span class="s2" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">LICENSE</span><span style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">)
</span><span style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">    .accept(</span><span class="s4" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">"image/png"</span><span style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">)
    .get(InputStream.</span><span class="s5" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">class</span><span style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">);

// And we store the result in a file
</span><span class="s3" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">  File </span><span class="s1" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">file</span><span class="s3" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;"> = </span><span class="s5" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">new</span><span class="s3" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;"> File(</span><span style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">"./src/test/resources/generated/testBarcodeCH.png"</span><span class="s3" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">);</span><span style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">
</span><span class="s1" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">  file</span><span style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">.delete();
  Files.copy(</span><span class="s1" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">is</span><span style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">, </span><span class="s1" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">file</span><span style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">.toPath());</span></pre>
Wir könnten die Adressfelder auch als Einzelfelder übergeben.
<h3>Erstellen eines Zahlteils</h3>
Die Erstellung eines Zahlteils ist identisch mit dem kleinen Unterschied, dass wir einen anderen Pfad angeben. Wir könnten nun ebenfalls eine png Datei erstellen, aber hier ist pdf besser:
<pre>Client <span class="s1">client</span> = ClientBuilder.newClient();

InputStream <span class="s1">is</span> = <span class="s1">client</span>.target("https://swissqr.ch/service/paymentslip")
<span class="s3"> .path(</span>"/paymentslip"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"Creditor"<span class="s3">, </span>"Robert Schneider AG,Rue du Lac 1268/2/22,2501 Biel"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"Debitor"<span class="s3">, </span>"Pia-Maria Rutschmann-Schnyder,Grosse Marktgasse 28,9400 Rorschach"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"ReferenceType"<span class="s3">, </span>"QRR"<span class="s3">) </span>
<span class="s3"> .queryParam(</span>"Reference"<span class="s3">, </span>"210000000003139471430009017"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"AdditionalInformation"<span class="s3">, </span>"Instruction of 15.09.2019##S1/01/20170309/11/10201409/20/14000000/22/36958/30/CH106017086/40/1020/41/3010"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"AlternativeSchemeParameters"<span class="s3">, </span>"UV1;1.1;1278564;1A-2F-43-AC-9B-33-21-B0-CC-D4-28-56;TCXVMKC22;2019-02-10T15: 12:39:22 test"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"DueDate"<span class="s3">, </span>"2019-10-31"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"IBAN"<span class="s3">, </span>"CH4431999123000889012"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"Amount"<span class="s3">, </span>"123949.75"<span class="s3">)</span>
 .queryParam(<span class="s4">"Currency"</span>, <span class="s4">"CHF"</span>)
 .request()
 .header(<span class="s1">"licenseKey"</span><span>, </span><span class="s2">LICENSE)</span>
 .accept(<span class="s4">"application/pdf</span>)
 .get(InputStream.<span class="s5">class</span>);

// And we store the result in a file
<span class="s3"> File </span><span class="s1">file</span><span class="s3"> = </span><span class="s5">new</span><span class="s3"> File(</span>"./src/test/resources/generated/testZahlteil.pdf"<span class="s3">);</span>
<span class="s1"> file</span>.delete();
 Files.copy(<span class="s1">is</span>, <span class="s1">file</span>.toPath());</pre>
<h3>Überprüfen der Daten</h3>
Der Aufruf der Überprüfung ob die Daten korrekt und vollständig sind, funktioniert wie folgt:
<pre>Client <span class="s1">client</span> = ClientBuilder.newClient();
List&lt;Map&gt; <span class="s1">errors</span> = <span class="s1">client</span>.target("https://swissqr.ch/service/check")
<span class="s3"> .path(</span>"/check"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"Creditor"<span class="s3">, </span>"Robert Schneider AG,Rue du Lac 1268/2/22,2501 Biel"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"Debitor"<span class="s3">, </span>"Pia-Maria Rutschmann-Schnyder,Grosse Marktgasse 28,9400 Rorschach"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"ReferenceType"<span class="s3">, </span>"QRR"<span class="s3">) </span>
<span class="s3"> .queryParam(</span>"Reference"<span class="s3">, </span>"210000000003139471430009017"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"AdditionalInformation"<span class="s3">, </span>"Instruction of 15.09.2019##S1/01/20170309/11/10201409/20/14000000/22/36958/30/CH106017086/40/1020/41/3010"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"AlternativeSchemeParameters"<span class="s3">, </span>"UV1;1.1;1278564;1A-2F-43-AC-9B-33-21-B0-CC-D4-28-56;TCXVMKC22;2019-02-10T15: 12:39:22 test"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"DueDate"<span class="s3">, </span>"2019-10-31"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"IBAN"<span class="s3">, </span>"CH4431999123000889012"<span class="s3">)</span>
<span class="s3"> .queryParam(</span>"Amount"<span class="s3">, </span>"123949.75"<span class="s3">)</span>
 .queryParam(<span class="s4">"Currency"</span>, <span class="s4">"CHF"</span>)
 .request()
 .header(<span class="s1">"licenseKey"</span><span>, </span><span class="s2">LICENSE)</span> 
 .accept(<span class="s4">"application/json</span>)
 .get(<span class="s1">new</span> GenericType&lt;ArrayList&lt;<span class="s2">Map</span>&gt;&gt;() {}</pre>
<h3>Massenverarbeitung</h3>
Für die Massenverarbeitung können die Barcode-Datenz.B. als Json Liste oder als CSV Format übergeben werden. Das Resultat wird als ZIP Datei mit den QR Barcodes zurückgeliefert. Es stehen die folgenden Felder zur Verfügung:
<ul>
 	<li>contentType (fester Wert: ContentBarcodeCH)</li>
 	<li>filename (Dateinamen in der zip Datei)</li>
 	<li>pictureFormat (z.B. png)</li>
 	<li>IBAN</li>
 	<li>Amount</li>
 	<li>Creditor</li>
 	<li>UltimateCreditor</li>
 	<li>Debitor</li>
 	<li>ReferenceType</li>
 	<li>Reference</li>
 	<li>DueDate</li>
</ul>
Wir machen hier ein Beispiel mit CSV Daten.
<pre class="p1">// read csv
InputStream <span class="s1">is</span> = <span class="s2">this</span>.getClass().getResourceAsStream(<span class="s3">"/formats/ch.csv"</span>);
Scanner <span class="s1">s</span> = <span class="s4">new</span><span class="s5"> Scanner(</span><span class="s6">is</span><span class="s5">)</span>.useDelimiter(<span class="s3">"\\A"</span>);
String <span class="s1">csvInString</span> = <span class="s1">s</span>.hasNext() ? <span class="s1">s</span>.next() : <span class="s3">""</span>;

// call webservice
Client <span class="s1">client</span> = getClient();
WebTarget <span class="s1">webTarget</span> = <span class="s1">client</span>.target(<span class="s2">"https://swissqr.ch</span>/service/objects<span class="s2">"</span>).path(<span class="s3">"/barcodes"</span>);
InputStream <span class="s1">inputStream</span> = <span class="s1">webTarget</span>.request()
.header(<span class="s1">"licenseKey"</span><span>, </span><span class="s2">LICENSE)</span> 
.<span class="s4">accept(</span>"application/zip"<span class="s4">)
</span>.post(Entity.text(<span class="s1">csv</span>), InputStream.<span class="s5">class</span>);

// copy result to file
File <span class="s1" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">file</span><span class="s4" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;"> = </span><span class="s5" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">new</span><span class="s4" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;"> File(</span><span style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">"./src/test/resources/generated/testCreateBarCodeCSV.zip"</span><span class="s4" style="color: #555555; font-size: 17px; background-color: #ffffff; font-family: Roboto, Helvetica, Arial, sans-serif;">);
</span><span class="s1">file</span>.delete();
Files.copy(<span class="s1">inputStream</span>, <span class="s1">file</span>.toPath());</pre>
Indem der multipart.bodyPart() Aufruf wiederholt wird, können wir mehrere Dateien zur Verarbeitung übergeben.

Wir können die selbe CSV Datei für die Generierung von Payment Slips benutzen.
Wir empfehlen jedoch bei pictureFormat den Wert ‚pdf‘. Zusätzlich haben Sie die folgenden Felder zur Verfügung:
<ul>
 	<li>language (en,de,fr,it)</li>
 	<li>paperFormat (A4,A5,A6)</li>
 	<li>printLines (true,false)</li>
</ul>
<pre class="p1">String <span class="s1">HTTP_URL</span> = <span class="s3">"https://swissqr.ch/service/parser"</span>; 

Client <span class="s1">client</span> = getClient();
WebTarget <span class="s1">webTarget</span> = <span class="s1">client</span>.target(<span class="s2">HTTP_URL</span>).path(<span class="s3">"/paymentslips"</span>);
InputStream <span class="s1">inputStream</span> = <span class="s1">webTarget</span>.request()
.header(<span class="s1">"licenseKey"</span><span>, </span><span class="s2">LICENSE)</span> 
.accept(<span class="s3">"application/zip"</span>)
.post(Entity.json(<span class="s1">l</span>),InputStream.<span class="s4">class</span>);

</pre>
<h3>Barcodes lesen aus Bild und PDF Dateien.</h3>
Mit dem "objects" Service übergeben wir eine oder mehrere Bild-Dateien und erhalten eine Liste von json Objekten mit den interpretierten Barcodes zurück.
<pre class="p1">String <span class="s1">HTTP_URL</span> = <span class="s3">"https://swissqr.ch/service/parser"</span>;

Client <span class="s1">client</span> = ClientBuilder.newClient().register(JacksonFeature.<span class="s4">class</span>).register(MultiPartFeature.<span class="s4">class</span>);
WebTarget <span class="s1">webTarget</span> = <span class="s1">client</span>.target(<span class="s1">HTTP_URL</span>).path(<span class="s3">"/objects"</span>);
MultiPart <span class="s1">multiPart</span> = <span class="s4">new</span> MultiPart();
<span class="s1">multiPart</span>.setMediaType(MediaType.<span class="s2">MULTIPART_FORM_DATA_TYPE</span>);

FileDataBodyPart <span class="s1">fileDataBodyPart</span> = <span class="s4">new</span> FileDataBodyPart(<span class="s3">"file"</span>, <span class="s4">new</span> File(<span class="s3">"./src/test/resources/write.png"</span>), <span class="s5">MediaType.</span>APPLICATION_OCTET_STREAM_TYPE<span class="s5">);</span>
multiPart<span class="s5">.bodyPart(</span>fileDataBodyPart<span class="s5">);</span>

<span class="s6">List</span> <span class="s1">response</span> = <span class="s1">webTarget</span>.request()
.header(<span class="s1">"licenseKey"</span><span>, </span><span class="s2">LICENSE)</span> 
.accept(MediaType.<span class="s2">APPLICATION_JSON</span>)
.post(Entity.entity(<span class="s1">multiPart</span>, <span class="s1">multiPart</span>.getMediaType()),ArrayList.<span class="s4">class</span>);

<span class="s2">LOG</span>.info(<span class="s1">response</span>);</pre>
&nbsp;