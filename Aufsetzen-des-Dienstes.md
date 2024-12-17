Der __SwissQR Webservice__ wird mit Hilfe von __Docker__ zur Verfügung gestellt und gestarted.

## Installation

Installieren Sie __Docker__, wenn Sie das noch nicht getan haben:  [Details finden Sie unter hier](https://docs.docker.com/engine/installation/). Wenn Sie den Service nicht auf einem lokalen Rechner installieren wollen, empfehle ich einen externen Coud Service Provider zu Benutzen: e.g. [Digital Ocean](https://www.digitalocean.com) 

## Starten des Containers

### Mit Docker Compose

Erstellen Sie eine __docker-compose.yml Datei__. Ersetzen Sie den Ziel Port (9999:__9990__) duch einen anderen, falls dieser Port auf Ihrer Maschine belegt ist.


docker-compose.yml

```
version: "3.0"
services:
    swissqr-service:
      image: docker.swissqr.ch/swissqr
      container_name: swissqr
      ports:
        - "9990:9990"
      restart: always
```

Starten Sie den Container mit 

```
    docker compose up 
``` 
oder wenn Sie den Service als Deamon im Hintergrund laufen lassen wollen mit
```
    docker compose up -d
``` 
Sie können den Service mit folgendem Befehl beenden
```
    docker compose down
``` 


### Direkt
```
docker run --name swissqr-service -p9990:9990 docker.swissqr.ch/swissqr
```

## Überprüfen der Funktionalität

Sie können nun die Funktionalität mit einem Webbrowser z.B. mit der folgenden URL testen:

```
	http://localhost:9990
```
Wenn HTTPS als "Schemes" selektiert ist, ändern Sie die Einstellung auf HTTP!

