In diesem Blog demonstrieren wir den Zugriff auf unser <a href="/docs/" target="_blank" rel="noopener noreferrer">SwissQR REST API </a>mit php.

Dieser Blog behandelt den Zugriff von php via curl. Natürlich können auch komfortable Bibliotheken wie beispielsweise Httpful verwendet werden.
<h3>Erstellen eines Swiss QR Barcode</h3>
Ein Swiss QR Code kann dann wie folgt erstellt werden:
<pre class="p1">    &lt;?php
    try
    {
      // GET-Anfrage zusammensetzen
      $urlString="https://swissqr.ch/service/simpleswissqr/barcode?ReferenceType=QRR";
      $urlString=$urlString.'&amp;IBAN='.urlencode('CH4431999123000889012');
      $urlString=$urlString.'&amp;Reference='.urlencode('210000000003139471430009017');
      $urlString=$urlString.'&amp;CreditorName='.urlencode('Robert Schneider AG');
      $urlString=$urlString.'&amp;CreditorStreet='.urlencode('Rue du Lac');
      $urlString=$urlString.'&amp;CreditorHouseNumber='.urlencode('1268/2/22');
      $urlString=$urlString.'&amp;CreditorPostalCode='.urlencode('2501');
      $urlString=$urlString.'&amp;CreditorCity='.urlencode('Biel');
      $urlString=$urlString.'&amp;CreditorCountry='.urlencode('Schweiz');
      $urlString=$urlString.'&amp;UltimateCreditorName='.urlencode('Robert Schneider Services Switzerland AG');
      $urlString=$urlString.'&amp;UltimateCreditorStreet='.urlencode('Rue du Lac');
      $urlString=$urlString.'&amp;UltimateCreditorHouseNumber='.urlencode('1268/3/1');
      $urlString=$urlString.'&amp;UltimateCreditorPostalCode='.urlencode('2501');
      $urlString=$urlString.'&amp;UltimateCreditorCity='.urlencode('Biel');
      $urlString=$urlString.'&amp;UltimateCreditorCountry='.urlencode('Schweiz');

      $urlString=$urlString.'&amp;Message='.urlencode('QWERTY');
      $urlString=$urlString.'&amp;DebitorName='.urlencode('Pia-Maria Rutschmann-Schnyder');
      $urlString=$urlString.'&amp;DebitorStreet='.urlencode('Grosse Marktgasse');
      $urlString=$urlString.'&amp;DebitorHouseNumber='.urlencode('28');
      $urlString=$urlString.'&amp;DebitorPostalCode='.urlencode('9400');
      $urlString=$urlString.'&amp;DebitorCity='.urlencode('Rorschach');
      $urlString=$urlString.'&amp;DebitorCountry='.urlencode('Schweiz');

      $urlString=$urlString.'&amp;Amount='.urlencode('1720.55');
      $urlString=$urlString.'&amp;licenseKey='.urlencode('Lizenzschlüssel');
      
      $ch = curl_init();
      curl_setopt($ch, CURLOPT_URL, $urlString);
      // SSL deaktivieren
      curl_setopt($ch, CURLOPT_SSL_VERIFYPEER,false);      
      // Wir verwenden die GET Methode
      curl_setopt($ch, CURLOPT_CUSTOMREQUEST, "GET");
      curl_setopt($ch, CURLOPT_HTTPHEADER, array('Accept: image/jpeg'));
      curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
      curl_setopt($ch, CURLOPT_BINARYTRANSFER, 1);
      $content = curl_exec($ch);
      if ($content==FALSE)
      {
        throw new Exception(curl_error($ch), curl_errno($ch));
      } else
      {
        // Wir geben den Barcode ueber ein Image-Tag auf dem Browser aus
        $imgSrc="data:image/jpg;base64,".base64_encode($content);
        $imgTag='&lt;img src="'.$imgSrc.'" /&gt;';
        echo $imgTag;
      }
      curl_close($ch);
    } catch (Exception $e)
    {
      // Es ist ein Fehler aufgetreten. Ueberpruefen Sie die Fehlermeldung
      trigger_error(sprintf('Curl failed with error #%d: %s', $e-&gt;getCode(), $e-&gt;getMessage()), E_USER_ERROR);
    }
    ?&gt;
</pre>
<h3>Erstellen eines Zahlteils</h3>
Die Erstellung eines Zahlteils ist identisch mit dem kleinen Unterschied, dass wir einen anderen Pfad angeben. Zusätzlich definieren wir die Sprache mit dem Parameter "language" und das Rückgabeformat mit dem Parameter "pageFormat".
<pre>    &lt;?php
    try
    {
      // GET-Anfrage zusammensetzen
      $urlString="https://swissqr.ch/service/simpleswissqr/paymentslip?ReferenceType=QRR";
      $urlString=$urlString.'&amp;IBAN='.urlencode('CH4431999123000889012');
      $urlString=$urlString.'&amp;Reference='.urlencode('210000000003139471430009017');
      $urlString=$urlString.'&amp;CreditorName='.urlencode('Robert Schneider AG');
      $urlString=$urlString.'&amp;CreditorStreet='.urlencode('Rue du Lac');
      $urlString=$urlString.'&amp;CreditorHouseNumber='.urlencode('1268/2/22');
      $urlString=$urlString.'&amp;CreditorPostalCode='.urlencode('2501');
      $urlString=$urlString.'&amp;CreditorCity='.urlencode('Biel');
      $urlString=$urlString.'&amp;CreditorCountry='.urlencode('Schweiz');
      $urlString=$urlString.'&amp;UltimateCreditorName='.urlencode('Robert Schneider Services Switzerland AG');
      $urlString=$urlString.'&amp;UltimateCreditorStreet='.urlencode('Rue du Lac');
      $urlString=$urlString.'&amp;UltimateCreditorHouseNumber='.urlencode('1268/3/1');
      $urlString=$urlString.'&amp;UltimateCreditorPostalCode='.urlencode('2501');
      $urlString=$urlString.'&amp;UltimateCreditorCity='.urlencode('Biel');
      $urlString=$urlString.'&amp;UltimateCreditorCountry='.urlencode('Schweiz');

      $urlString=$urlString.'&amp;Message='.urlencode('QWERTY');
      $urlString=$urlString.'&amp;DebitorName='.urlencode('Pia-Maria Rutschmann-Schnyder');
      $urlString=$urlString.'&amp;DebitorStreet='.urlencode('Grosse Marktgasse');
      $urlString=$urlString.'&amp;DebitorHouseNumber='.urlencode('28');
      $urlString=$urlString.'&amp;DebitorPostalCode='.urlencode('9400');
      $urlString=$urlString.'&amp;DebitorCity='.urlencode('Rorschach');
      $urlString=$urlString.'&amp;DebitorCountry='.urlencode('Schweiz');

      $urlString=$urlString.'&amp;Amount='.urlencode('1720.55');
      // Gueltige Werte: A4,A5,A6
      $urlString=$urlString.'&amp;pageFormat='.urlencode('A6');
      // Gueltige Werte: de,fr,it,en
      $urlString=$urlString.'&amp;language='.urlencode('de');

      $urlString=$urlString.'&amp;licenseKey='.urlencode('Lizenzschlüssel');
      
      $ch = curl_init();
      curl_setopt($ch, CURLOPT_URL, $urlString);
      // SSL deaktivieren
      curl_setopt($ch, CURLOPT_SSL_VERIFYPEER,false);      
      // Wir verwenden die GET Methode
      curl_setopt($ch, CURLOPT_CUSTOMREQUEST, "GET");
      curl_setopt($ch, CURLOPT_HTTPHEADER, array('Accept: image/jpeg'));
      curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
      curl_setopt($ch, CURLOPT_BINARYTRANSFER, 1);
      $content = curl_exec($ch);
      if ($content==FALSE)
      {
        throw new Exception(curl_error($ch), curl_errno($ch));
      } else
      {
        // Wir geben den Barcode ueber ein Image-Tag auf dem Browser aus
        $imgSrc="data:image/jpg;base64,".base64_encode($content);
        $imgTag='&lt;img src="'.$imgSrc.'" /&gt;';
        echo $imgTag;
      }
      curl_close($ch);
    } catch (Exception $e)
    {
      // Es ist ein Fehler aufgetreten. Ueberpruefen Sie die Fehlermeldung
      trigger_error(sprintf('Curl failed with error #%d: %s', $e-&gt;getCode(), $e-&gt;getMessage()), E_USER_ERROR);
    }
    ?&gt;
</pre>