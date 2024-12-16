<p>In diesem Blog demonstrieren wir den Zugriff auf unser <a href="/docs/" target="_blank" rel="noopener noreferrer">SwissQR REST API </a>mit JavaScript.</p>
<p>Dieser Blog behandelt ausschliesslich Standard JavaScript. Unter Verwendung von JavaScript-Bibliotheken wie jQuery kann der Zugriff teilweise stark vereinfacht realisiert werden. Der Zugriff aus unterschiedlichen JavaScript-Bibliotheken wird in seinem separaten Blog zu einem späteren Zeitpunkt behandelt.</p>
<h3>Erstellen eines Swiss QR Barcode</h3>
<p>Ein Swiss QR Code kann dann wie folgt erstellt werden:</p>
<pre class="p1">// Objekt für den Serverzugriff anlegen
var xhr = new XMLHttpRequest();

// GET-Anfrage zusammensetzen
var urlString="https://swissqr.ch/service/simpleswissqr/barcode?ReferenceType=QRR";
urlString=urlString+'&amp;IBAN='+encodeURIComponent('CH4431999123000889012');
urlString=urlString+'&amp;Reference='+encodeURIComponent('210000000003139471430009017');
urlString=urlString+'&amp;CreditorName='+encodeURIComponent('Robert Schneider AG');
urlString=urlString+'&amp;CreditorStreet='+encodeURIComponent('Rue du Lac');
urlString=urlString+'&amp;CreditorHouseNumber='+encodeURIComponent('1268/2/22');
urlString=urlString+'&amp;CreditorPostalCode='+encodeURIComponent('2501');
urlString=urlString+'&amp;CreditorCity='+encodeURIComponent('Biel');
urlString=urlString+'&amp;CreditorCountry='+encodeURIComponent('Schweiz');
urlString=urlString+'&amp;UltimateCreditorName='+encodeURIComponent('Robert Schneider Services Switzerland AG');
urlString=urlString+'&amp;UltimateCreditorStreet='+encodeURIComponent('Rue du Lac');
urlString=urlString+'&amp;UltimateCreditorHouseNumber='+encodeURIComponent('1268/3/1');
urlString=urlString+'&amp;UltimateCreditorPostalCode='+encodeURIComponent('2501');
urlString=urlString+'&amp;UltimateCreditorCity='+encodeURIComponent('Biel');
urlString=urlString+'&amp;UltimateCreditorCountry='+encodeURIComponent('Schweiz');

urlString=urlString+'&amp;Message='+encodeURIComponent('QWERTY');
urlString=urlString+'&amp;DebitorName='+encodeURIComponent('Pia-Maria Rutschmann-Schnyder');
urlString=urlString+'&amp;DebitorStreet='+encodeURIComponent('Grosse Marktgasse');
urlString=urlString+'&amp;DebitorHouseNumber='+encodeURIComponent('28');
urlString=urlString+'&amp;DebitorPostalCode='+encodeURIComponent('9400');
urlString=urlString+'&amp;DebitorCity='+encodeURIComponent('Rorschach');
urlString=urlString+'&amp;DebitorCountry='+encodeURIComponent('Schweiz');

urlString=urlString+'&amp;Amount='+encodeURIComponent('1720.55');
urlString=urlString+'&amp;licenseKey='+encodeURIComponent('Lizenzschlüssel');

// Anfrage initialisieren und Rückgabetype definieren
xhr.open( "GET", urlString, true );
xhr.responseType = "arraybuffer";

xhr.onload = function( e ) {
  if ((xhr.status &gt;= 200) &amp;&amp; (xhr.status &lt; 300))
  {
    // REST-Anfrage OK, Array/Blob mit Binärdaten erstellen
    var arrayBuffer = new Uint8Array( this.response );
    var blob = new Blob( [ arrayBuffer ], { type: "image/png" } );

    // Weitere Verarbeitung, z.B. zuweisen der BLOB-Daten an ein Bild in einem HTML-Dokument ( &lt;img src="" id:qrcodepict /&gt; )
    var urlCreator = window.URL || window.webkitURL;
    var imageUrl = urlCreator.createObjectURL( blob );
    document.getElementById("qrcodepict").src = imageUrl;
  }
  else
  {
    // Fehler bei der REST-Anfrage
    alert('Error Code from REST Service: '+xhr.status.toString());
  }
};
// Anfrage absetzen
xhr.send();
</pre>
<h3>Erstellen eines Zahlteils</h3>
<p>Die Erstellung eines Zahlteils ist identisch mit dem kleinen Unterschied, dass wir einen anderen Pfad angeben. Zusätzlich definieren wir die Sprache mit dem Parameter "language" und das Rückgabeformat mit dem Parameter "pageFormat".</p>
<pre>// Objekt für den Serverzugriff anlegen
var xhr = new XMLHttpRequest();

// GET-Anfrage zusammensetzen
var urlString="https://swissqr.ch/service/simpleswissqr/paymentslip?ReferenceType=QRR";
urlString=urlString+'&amp;IBAN='+encodeURIComponent('CH4431999123000889012');
urlString=urlString+'&amp;Reference='+encodeURIComponent('210000000003139471430009017');
urlString=urlString+'&amp;CreditorName='+encodeURIComponent('Robert Schneider AG');
urlString=urlString+'&amp;CreditorStreet='+encodeURIComponent('Rue du Lac');
urlString=urlString+'&amp;CreditorHouseNumber='+encodeURIComponent('1268/2/22');
urlString=urlString+'&amp;CreditorPostalCode='+encodeURIComponent('2501');
urlString=urlString+'&amp;CreditorCity='+encodeURIComponent('Biel');
urlString=urlString+'&amp;CreditorCountry='+encodeURIComponent('Schweiz');
urlString=urlString+'&amp;UltimateCreditorName='+encodeURIComponent('Robert Schneider Services Switzerland AG');
urlString=urlString+'&amp;UltimateCreditorStreet='+encodeURIComponent('Rue du Lac');
urlString=urlString+'&amp;UltimateCreditorHouseNumber='+encodeURIComponent('1268/3/1');
urlString=urlString+'&amp;UltimateCreditorPostalCode='+encodeURIComponent('2501');
urlString=urlString+'&amp;UltimateCreditorCity='+encodeURIComponent('Biel');
urlString=urlString+'&amp;UltimateCreditorCountry='+encodeURIComponent('Schweiz');

urlString=urlString+'&amp;Message='+encodeURIComponent('QWERTY');
urlString=urlString+'&amp;DebitorName='+encodeURIComponent('Pia-Maria Rutschmann-Schnyder');
urlString=urlString+'&amp;DebitorStreet='+encodeURIComponent('Grosse Marktgasse');
urlString=urlString+'&amp;DebitorHouseNumber='+encodeURIComponent('28');
urlString=urlString+'&amp;DebitorPostalCode='+encodeURIComponent('9400');
urlString=urlString+'&amp;DebitorCity='+encodeURIComponent('Rorschach');
urlString=urlString+'&amp;DebitorCountry='+encodeURIComponent('Schweiz');

urlString=urlString+'&amp;Amount='+encodeURIComponent('1720.55');
// Gueltige Werte: A4,A5,A6
urlString=urlString+'&amp;pageFormat='+encodeURIComponent('A6');
// Gueltige Werte: de,fr,it,en
urlString=urlString+'&amp;language='+encodeURIComponent('de');

urlString=urlString+'&amp;licenseKey='+encodeURIComponent('Lizenzschlüssel');

// Anfrage initialisieren und Rückgabetype definieren
xhr.open( "GET", urlString, true );
xhr.responseType = "arraybuffer";

xhr.onload = function( e ) {
  if ((xhr.status &gt;= 200) &amp;&amp; (xhr.status &lt; 300))
  {
    // REST-Anfrage OK, Array/Blob mit Binärdaten erstellen
    var arrayBuffer = new Uint8Array( this.response );
    var blob = new Blob( [ arrayBuffer ], { type: "image/png" } );

    // Weitere Verarbeitung, z.B. zuweisen der BLOB-Daten an ein Bild in einem HTML-Dokument ( &lt;img src="" id:qrcodepict /&gt; )
    var urlCreator = window.URL || window.webkitURL;
    var imageUrl = urlCreator.createObjectURL( blob );
    document.getElementById("qrcodepict").src = imageUrl;
  }
  else
  {
    // Fehler bei der REST-Anfrage
    alert('Error Code from REST Service: '+xhr.status.toString());
  }
};
// Anfrage absetzen
xhr.send();
</pre>
<p></p>

<!-- wp:paragraph -->
<p></p>
<!-- /wp:paragraph -->