<h3>Installation</h3>

[Installieren sie die jar Bibiothek
](https://github.com/swissqr/swissqr/packages/2348698)


Im Folgenden finden Sie die Beispiele, die zeigen, wie Sie unsere <a href="/home/schnittstellen/java/">Java Bibliothek</a> benutzen:
<h3>Content Objekte</h3>
Content Objekte beschreiben den Barcode-Inhalt. Für jeden Barcodetyp gibt es eine separate Content Klasse, welches das Interface IContent implementiert.  Die "Content" Klasse für Swiss QR Codes lautet z.B. ContentBarcodeCH:
<pre class="p1"><span class="Apple-tab-span">
 </span><span class="Apple-tab-span"> ContentBarcodeCH</span> content = <span class="s2">new</span> ContentBarcodeCH()
    .paymentAmount(<span class="s1">new</span> PaymentAmount(123949.75)) .paymentReference(<span class="s1">new</span> PaymentReference(ReferenceType.<span class="s1">QRR,</span><span class="s2">"</span>210000000003139471430009017<span class="s2">",""</span>))
 <span class="s3"><span class="Apple-tab-span">   </span>.creditor(</span><span class="s2">new</span><span class="s3"> CreditorInformation().iban(</span>"CH4431999123000889012"<span class="s3">).creditorAddress(</span><span class="s2">new</span><span class="s3"> Address(</span>"Robert Schneider AG,Rue du Lac 1268/2/22,2501 Biel"<span class="s3">)))
</span> <span class="s3"><span class="Apple-tab-span">   </span>.debitor(</span><span class="s2">new</span><span class="s3"> Address(</span>"Pia-Maria Rutschmann-Schnyder,Grosse Marktgasse 28,9400 Rorschach"<span class="s3">)); </span></pre>
In diesem Beispiel wurde die Address-Parsing Funktion benutzt. Natürlich können Sie die Address-Felder ebenfalls separat setzten.

Hier ist die komplette Liste der IContent Klassen: <a href="/apidocs/ch/swissqr/content/ContentBarcodeCH.html" title="class in ch.swissqr.content" target="blank_">ContentBarcodeCH</a><span>,  </span><a href="/apidocs/ch/swissqr/content/ContentBarcodeEU.html" title="class in ch.swissqr.content" target="blank_">ContentBarcodeEU</a><span>, </span><a href="/apidocs/ch/swissqr/content/ContentBase.html" title="class in ch.swissqr.content" target="blank_">ContentBase</a><span>, </span><a href="/apidocs/ch/swissqr/content/ContentMail.html" title="class in ch.swissqr.content" target="blank_">ContentMail</a><span>, </span><a href="/apidocs/ch/swissqr/content/ContentSMS.html" title="class in ch.swissqr.content" target="blank_">ContentSMS</a><span>, </span><a href="/apidocs/ch/swissqr/content/ContentString.html" title="class in ch.swissqr.content" target="blank_">ContentString</a><span>, </span><a href="/apidocs/ch/swissqr/content/ContentTel.html" title="class in ch.swissqr.content" target="blank_">ContentTel</a><span>, </span><a href="/apidocs/ch/swissqr/content/ContentVCard.html" title="class in ch.swissqr.content" target="blank_">ContentVCard</a>
<h3>Content Objekte - Checks</h3>
Die ContentBarcodeCH Klasse implementiert die folgenden zwei Methoden, welche die Vollstädigkeit und Konsistenz der Daten überprüfen:
<ul>
 	<li>isOK() liefert true wenn es eine Fehler gibt</li>
 	<li>check() liefert eine Liste von Fehlern oder eine leere Liste wenn es keine Fehler gibt</li>
</ul>
<pre>if (!content.isOK()) { <span class="Apple-tab-span"> </span><span class="Apple-tab-span"> 
</span>   List&lt;Error&gt; <span class="s1">errors</span> = <span class="s2">c</span>.check();
}</pre>
<h3>QR Barcodes Erstellen</h3>
Barcodes werden aus einem IContent Objekt  mit Hilfe der Klasse QRBarcode erstellt. Da beim SwissQR die Grösse, der Error-Correction-Level und das Bild in der Mitte vordefiniert sind, benutzen wir die Unterklasse QRSwissBarcode.  Hier das Beispiel um eine Datei zu erstellen:
<pre><span class="Apple-tab-span">
</span>  QRSwissBarcode <span class="s1">bc</span> = <span class="s2">new</span> QRSwissBarcode();
  BufferedImage <span class="s1">image</span> =<span class="Apple-converted-space">  </span><span class="s1">bc</span>.createImage(content, <span class="s3">"PNG"</span>);
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span>FileOutputStream <span class="s1">fos</span> = <span class="s2">new</span> FileOutputStream(<span class="s3">"test.png"</span>);
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span>ImageIO.write(<span class="s1">image</span>, <span class="s3">"PNG"</span>, <span class="s1">fos</span>);
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="s1">fos</span>.close();</pre>
Alternativ gibt es bei, den Content Objekten (z.B. QRSwissBarcode) die toBarcode() Hilfs-Methode mit welcher man das <span class="Apple-tab-span">BufferedImage direkt aus dem Content Objekt erstellen kann.</span>
<pre><span class="Apple-tab-span"> </span><span class="Apple-tab-span"> 
  BufferedImage <span class="s1">image</span> =<span class="Apple-converted-space">  </span><span class="s1">content</span>.toBarcode( <span class="s3">"PNG"</span>);
</span>  FileOutputStream <span class="s1">fos</span> = <span class="s2">new</span> FileOutputStream(<span class="s3">"test.png"</span>);
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span>ImageIO.write(<span class="s1">image</span>, <span class="s3">"PNG"</span>, <span class="s1">fos</span>);
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="s1">fos</span>.close();

</pre>
<h3>Zahlteil Erstellen</h3>
Sie können aus einem ContentBarcodeCH Objekt ebenfalls eine pdf Zahlteildatei generieren. Die relevante Kasse ist <a href="/apidocs/ch/swissqr/paymentslip/PaymentSlipPDF.html" title="class in ch.swissqr.paymentslip" target="classFrame">PaymentSlipPDF</a>.
<pre class="p1"><span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="Apple-tab-span"> 
</span>   PaymentSlipPDF <span class="s1">ps</span> = <span class="s2">new</span> PaymentSlipPDF(<span class="s1">content</span>, <span class="s1">"de"</span>, PaymentSlipPDF.Format.<span class="s3">A4</span>, <span class="s2">true</span>);
<span class="s4"><span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span></span><span class="s1">ps</span><span class="s4">.save(</span><span class="s2">new</span><span class="s4"> File(</span>"zahlteil.pdf")<span class="s4">;</span>
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="s1">ps</span>.close();

</pre>
Oder Sie können mit Streams arbeiten und das Ausgabe-Dateiformat angeben:
<pre><span class="Apple-tab-span" style="color: #333333; font-family: Consolas, Monaco, monospace; font-size: 13px;">
 </span><span class="Apple-tab-span" style="color: #333333; font-family: Consolas, Monaco, monospace; font-size: 13px;"> </span><span class="Apple-tab-span" style="color: #333333; font-family: Consolas, Monaco, monospace; font-size: 13px;"> </span><span style="background-color: #f5f5f5; color: #333333; font-family: Consolas, Monaco, monospace; font-size: 13px;">FileOutputStream </span><span class="s1" style="color: #333333; font-family: Consolas, Monaco, monospace; font-size: 13px;">os</span><span style="background-color: #f5f5f5; color: #333333; font-family: Consolas, Monaco, monospace; font-size: 13px;"> = </span><span class="s2" style="color: #333333; font-family: Consolas, Monaco, monospace; font-size: 13px;">new</span><span style="background-color: #f5f5f5; color: #333333; font-family: Consolas, Monaco, monospace; font-size: 13px;"> FileOutputStream(</span><span class="s3" style="color: #333333; font-family: Consolas, Monaco, monospace; font-size: 13px;">"test.png"</span><span style="background-color: #f5f5f5; color: #333333; font-family: Consolas, Monaco, monospace; font-size: 13px;">;</span>
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="s1">ps</span>.write(<span class="s1">os</span>, "png");
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="s1">os</span>.close();

</pre>
<h3>Lesen von Barcodes</h3>
Der String-Inhalt von einer QR Bilddatei kann folgendermassen bestimmt werden:
<pre class="p2"><span class="Apple-tab-span">
 </span><span class="Apple-tab-span"> </span>QRBarcode <span class="s2">bc</span> = <span class="s3">new</span> QRBarcode();
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span>String <span class="s2">str</span> = <span class="s2">bc</span>.readImage(<span class="s3">new</span> FileInputStream(<span class="s3">new</span><span class="s1"> File(</span>"swissref.png"<span class="s1">)</span>));

</pre>
Dieser Resultat-String kann dann in ein Content Objekt umgewandelt werden:
<pre class="p2"><span class="Apple-tab-span">
 </span><span class="Apple-tab-span"> </span>ContentBarcodeCH <span class="s2">ch</span> = <span class="s3">new</span> ContentBarcodeCH(str);

<span class="Apple-tab-span"></span></pre>
<h3 class="post-text" itemprop="text">Massenverarbeitung: Externe Datenformate</h3>
<p itemprop="text">Hier noch ein kleines Beispiel zur Massenverarbeitung. Das Interface <a href="/apidocs/ch/swissqr/content/ch/formats/IFormat.html" title="interface in ch.swissqr.content.ch.formats" target="classFrame"><span class="interfaceName">IFormat </span></a>bietet Methoden zum Lesen und Schreiben von unterschiedlichen Datei-Formaten. Hier ein Beispiel für CSVFormat. Wir erstellen die QR-Barcodes mit Hilfe von einer CSV Datei:</p>

<pre class="p1"><span class="Apple-tab-span">
 </span><span class="Apple-tab-span"> </span>String <span class="s1">contentString</span> = <span class="s2">new</span> String(Files.readAllBytes(Paths.get(<span class="s3">"test.csv"</span>)));

<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span>IFormat <span class="s1">fmt</span> = <span class="s2">new</span> CSVFormat();
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="s2">for</span> (IContent <span class="s1">c</span> : <span class="s1">fmt</span>.read(<span class="s1">contentString</span>)) {
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span>    BufferedImage <span class="s1">img</span> = <span class="s1">c</span>.toBarcode(<span class="s3">"PNG"</span>, <span class="s2">null</span>, <span class="s2">null</span>);
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span> <span class="Apple-converted-space">    </span>ImageIO.write(<span class="s1">img</span>, <span class="s3">"PNG"</span>, <span class="s2">new</span> File(<span class="s1">c</span>.getProperties().getProperty(<span class="s3">"filename"</span>)+".png"));
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span>}

</pre>
<p itemprop="text">Die csv Datei hat das folgende Format:</p>

<pre class="p1">IBAN,Amount,Creditor,UltimateCreditor,<span class="s1">Debitor</span>,ReferenceType ,Reference ,DueDate,filename,contentType,pictureFormat
CH4431999123000889012,1," Robert <span class="s1">Schneider</span> AG,Rue <span class="s1">du</span> <span class="s1">Lac</span> 1268/2/22,2501 <span class="s1">Biel</span>"," Robert <span class="s1">Schneider</span> Services <span class="s1">Switzerland</span> AG,Rue <span class="s1">du</span> <span class="s1">Lac</span> 1268/3/1,2501 <span class="s1">Biel</span>"," <span class="s1">Pia</span>-<span class="s1">Maria</span> <span class="s1">Rutschmann</span>-<span class="s1">Schnyder</span>,<span class="s1">Grosse</span> <span class="s1">Marktgasse</span> 28,9400 <span class="s1">Rorschach</span><span class="Apple-converted-space">  </span>", QRR,1,43769,ref1,ContentBarcodeCH,<span class="s1">png</span></pre>
<h3 itemprop="text"></h3>
<h3 class="post-text" itemprop="text">PDF Verarbeitung - Zahlteil Anhängen</h3>
Im Kapitel "Zahlteil Erstellen" haben wir gezeigt wie Sie eine PDF Datei generieren. Sie können den Zahlteil aber auch mit einer bestehende Rechnungs-PDF Datei in eine neue PDF Datei kombinieren:
<pre class="p1"><span class="s1"><span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span>Document </span><span class="s2">doc</span><span class="s1"> = </span><span class="s3">new</span><span class="s1"> Document(</span><span class="s3">new</span><span class="s1"> File(</span>"invoice-sample.pdf"<span class="s1">));</span>
<span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span><span class="s2">doc</span>.addPaymentSlip(<span class="s2">content</span>, <span class="s4">"en"</span>);
<span class="s1"><span class="Apple-tab-span"> </span><span class="Apple-tab-span"> </span></span><span class="s2">doc</span><span class="s1">.save(</span><span class="s3">new</span><span class="s1"> File(</span>"invoice-sample-combined.pdf"<span class="s1">));</span></pre>
<h3 class="post-text" itemprop="text">PDF Verarbeitung - Lesen von Barcodes</h3>
Der Inhalt von allen Barcode-Images aus einem PDF Dokument kann folgendermassen bestimmt werden:
<pre class="p1">  
  Document <span class="s1">doc</span> = <span class="s2">new</span> Document(<span class="s2">new</span> File(<span class="s3">"test_en.pdf"</span>));
  List&lt;IContent&gt; <span class="s1">list</span> = <span class="s1">doc</span>.getContent();

</pre>
Oder, wenn Sie jedoch nur and SwissQR Codes interessiert sind:
<pre><span class="Apple-tab-span">
 </span>Document <span class="s1">doc</span> = <span class="s2">new</span> Document(<span class="s2">new</span> File(<span class="s3">"test_en.pdf"</span>));
 List&lt;ContentBarcodeCH&gt; <span class="s1">list</span> = <span class="s1">doc</span>.getSwissBarcodeContent();</pre>