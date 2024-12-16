Unser API unterstützt Bulk Operationen. Damit können Sie eine Menge von Barcodes oder Payment Slips auf einmal erstellen. 

Hier wird kurz geschildert, wie Sie die Funktion mit Hilfe von [curl](https://en.wikipedia.org/wiki/CURL) testen können.

In [Swagger](https://swissqr.ch/docs/) finden Sie die Operationen unter dem Titel __BulkService__. Hier sind die Beispieldaten von einer Liste mit einem Barcode. Sie haben die Möglichkeit einen File Namen und ein Bildformat anzugeben: 
```
[
  {
    "contentType": "ContentBarcodeCH",
    "filename": "file1",
    "pictureFormat": "jpeg",
    "creditorInformation": {
      "iban": "IB4431999123000889012",
      "creditorAddress": {
        "name": "Robert Schneider AG",
        "street": "Rue du Lac",
        "houseNumber": "1268/2/22",
        "postalCode": "2501",
        "city": "Biel",
        "countryISO": "CH"
      }
    },
    "paymentAmount": {
      "amount": 100.1,
      "currency": "CHF"
    },
    "paymentReference": {
      "referenceType": "NON",
      "unstructuredMessage": "Invoice no 123"
    },
    "debitor": {
      "name": "Pia-Maria Rutschmann-Schnyder",
      "street": "Grosse Marktgasse",
      "houseNumber": "28",
      "postalCode": "Rorschach",
      "city": "Schindellegi",
      "countryISO": "CH"
    }
  }
]
``` 
Swagger generiert mit __Execute__ ebenfalls die foldgende __curl syntax__: 

``` 
curl -X POST "https://swissqr.ch/service/objects/barcodes" -H "accept: application/zip" -H "Content-Type: text/plain" -d "[ { \"contentType\": \"ContentBarcodeCH\", \"filename\": \"file1\", \"pictureFormat\": \"jpeg\", \"creditorInformation\": { \"iban\": \"IB4431999123000889012\", \"creditorAddress\": { \"name\": \"Robert Schneider AG\", \"street\": \"Rue du Lac\", \"houseNumber\": \"1268/2/22\", \"postalCode\": \"2501\", \"city\": \"Biel\", \"countryISO\": \"CH\" } }, \"paymentAmount\": { \"amount\": 100.1, \"currency\": \"CHF\" }, \"paymentReference\": { \"referenceType\": \"NON\", \"unstructuredMessage\": \"Invoice no 123\" }, \"debitor\": { \"name\": \"Pia-Maria Rutschmann-Schnyder\", \"street\": \"Grosse Marktgasse\", \"houseNumber\": \"28\", \"postalCode\": \"Rorschach\", \"city\": \"Schindellegi\", \"countryISO\": \"CH\" } }]"
``` 

Öffnen Sie ein Command Line Terminal in Ihrem Betriebssystem. Vor dem Ausführen müssen Sie nur noch die Ausgabedetei mit dem "__--output__" Parameter spezifizieren: 

``` 
curl -X POST "https://swissqr.ch/service/objects/barcodes" -H "accept: application/zip" -H "Content-Type: text/plain" -d "[ { \"contentType\": \"ContentBarcodeCH\", \"filename\": \"file1\", \"pictureFormat\": \"jpeg\", \"creditorInformation\": { \"iban\": \"IB4431999123000889012\", \"creditorAddress\": { \"name\": \"Robert Schneider AG\", \"street\": \"Rue du Lac\", \"houseNumber\": \"1268/2/22\", \"postalCode\": \"2501\", \"city\": \"Biel\", \"countryISO\": \"CH\" } }, \"paymentAmount\": { \"amount\": 100.1, \"currency\": \"CHF\" }, \"paymentReference\": { \"referenceType\": \"NON\", \"unstructuredMessage\": \"Invoice no 123\" }, \"debitor\": { \"name\": \"Pia-Maria Rutschmann-Schnyder\", \"street\": \"Grosse Marktgasse\", \"houseNumber\": \"28\", \"postalCode\": \"Rorschach\", \"city\": \"Schindellegi\", \"countryISO\": \"CH\" } }]" --output test.zip
``` 
Damit wird die Datei __test.zip__ mit den Inhalt __file1.jpeg__ estellt.