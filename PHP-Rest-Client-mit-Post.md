In diesem Blog demonstrieren wir den Zugriff auf unser <a href="/docs/" target="_blank" rel="noopener noreferrer">SwissQR REST API </a>mit php.

Dieser Blog behandelt den Zugriff von php via curl. Natürlich können auch komfortable Bibliotheken wie beispielsweise Httpful verwendet werden.
<h3>Erstellen eines Zahlteils</h3>
<pre>    &lt;?php
    // put your code here
    try
    {
      $values=array(
        'QRR',
        'CH4431999123000889012',
        '210000000003139471430009017',
        'Robert Schneider AG',
        'Rue du Lac',
        '1268/2/22',
        '2501',
        'Biel',
        'Schweiz',
        'Robert Schneider Services Switzerland AG',
        'Rue du Lac',
        '1268/3/1',
        '2501',
        'Biel',
        'Schweiz',
        'QWERTY',
        'Pia-Maria Rutschmann-Schnyder',
        'Grosse Marktgasse',
        '28',
        '9400',
        'Rorschach',
        'Schweiz',
        '8200.75',
        'A6',
        'de',
        'Lizenzschluessel'
      );
      
      $data = array(
          'ReferenceType' =&gt; $values[0],
          'IBAN' =&gt; $values[1],
          'Reference' =&gt; $values[2],
          'CreditorName' =&gt; $values[3],
          'CreditorStreet' =&gt; $values[4],
          'CreditorHouseNumber' =&gt; $values[5],
          'CreditorPostalCode' =&gt; $values[6],
          'CreditorCity' =&gt; $values[7],
          'CreditorCountry' =&gt; $values[8],
          'UltimateCreditorName' =&gt; $values[9],
          'UltimateCreditorStreet' =&gt; $values[10],
          'UltimateCreditorHouseNumber' =&gt; $values[11],
          'UltimateCreditorPostalCode' =&gt; $values[12],
          'UltimateCreditorCity' =&gt; $values[13],
          'UltimateCreditorCountry' =&gt; $values[14],
          'Message' =&gt; $values[15],
          'DebitorName' =&gt; $values[16],
          'DebitorStreet' =&gt; $values[17],
          'DebitorHouseNumber' =&gt; $values[18],
          'DebitorPostalCode' =&gt; $values[19],
          'DebitorCity' =&gt; $values[20],
          'DebitorCountry' =&gt; $values[21],
          'Amount' =&gt; $values[22],
          'pageFormat' =&gt; $values[23],
          'language' =&gt; $values[24],
          'licenseKey' =&gt; $values[25]
      );
      // POST-Anfrage mit http_build_query zusammensetzen
      $urlString="https://swissqr.ch/service/simpleswissqr/paymentslip?";
      $postvars = http_build_query($data);      
      
      $ch = curl_init();
      curl_setopt($ch, CURLOPT_URL, $urlString);
      // SSL deaktivieren
      curl_setopt($ch, CURLOPT_SSL_VERIFYPEER,false);      
      // Wir verwenden die POST Methode
      curl_setopt($ch, CURLOPT_POST, 1);
      curl_setopt($ch, CURLOPT_POSTFIELDS, $postvars);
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
        //$imgTag='&lt;img src="data:image/jpg;base64,'.base64_encode($content).'"&gt;';
        //echo $imgTag;
      }
      curl_close($ch);
    } catch (Exception $e)
    {
      // Es ist ein Fehler aufgetreten. Ueberpruefen Sie die Fehlermeldung
      trigger_error(sprintf('Curl failed with error #%d: %s', $e-&gt;getCode(), $e-&gt;getMessage()), E_USER_ERROR);
    }
    ?&gt;
</pre>