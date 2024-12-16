Der __SwissQR Webservice__ wird mit Hilfe von __Docker__ zur Verfügung gestellt und gestarted.

## Installation

Installieren Sie __Docker__, wenn Sie das noch nicht getan haben:  [Details finden Sie unter https://docs.docker.com/engine/installation/](https://docs.docker.com/engine/installation/)

## Starten des Containers

### Direkt
```
docker run --name swissqr-service -p9990:9990 docker.swissqr.ch/swissqr
```

### Mit Docker Compose

Erstellen Sie eine __docker-compose.yml Datei__. Ersetzen Sie den fett markierten port (9990) duch einen anderen, falls dieser Port auf Ihrer Maschine belegt ist.


docker-compose.yml

```
version: "3.0"
services:
    swissqr-service:
      image: docker.swissqr.ch/swissqr
      container_name: swissqr
      ports:
        - "9990:__9990__"
      restart: always
```

Starten Sie den Container mit 

```
    docker-compose up 
``` 

### Überprüfen der Funktionalität

Sie können nun die Funktionalität mit einem Webbrowser z.B. mit der folgenden URL testen:

```
	http://localhost:9990/service/basic/ping```
```
