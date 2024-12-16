</p>
Sie Docker, wenn Sie das noch nicht getan haben.  <a href="https://docs.docker.com/engine/installation/">Details
finden Sie unter https://docs.docker.com/engine/installation/</a></span></font></font></p>
<h2 class="western">Starten des Containers</h2>
<h3 class="western">Direkt</h3>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<font face="Arial, sans-serif"><font size="2" style="font-size: 10pt"><font color="#000000"><font face="Menlo-Regular, serif"><span style="font-style: normal">docker
run --name </span></font></font><font color="#000000"><font face="Menlo-Regular, serif"><span style="font-style: normal">swissqr-service</span></font></font><font color="#000000"><font face="Menlo-Regular, serif"><span style="font-style: normal">
-p9990:9990 docker.swissqr.ch/swissqr</span></font></font></font></font></p>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<br/>

</p>
<h3 class="western">Docker Compose</h3>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<br/>

</p>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<font face="Arial, sans-serif"><font size="2" style="font-size: 10pt">Uberprüfen
Sie das docker-compose file. Ersetzen Sie den fett markierten port
(9990) duch einen anderen, falls dieser Port auf Ihrer Maschine
belegt ist.</font></font></p>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<br/>

</p>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<font face="Arial, sans-serif"><font size="2" style="font-size: 10pt">docker-compose.yml</font></font></p>

version: 			"3.0" 			services: 			    swissqr-service: 			      image: 			docker.swissqr.ch/swissqr 			      container_name: 			swissqr 			      ports: 			        - 			"9990:9990" 			      restart: 			always
--



<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<br/>

</p>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<font face="Arial, sans-serif"><font size="2" style="font-size: 10pt">Starten
Sie den Container mit </font></font>
</p>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<font face="Arial, sans-serif"><font size="2" style="font-size: 10pt">	docker-compose
up </font></font>
</p>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
 
</p>
<h2 class="western">Überprüfen der Funktionalität</h2>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<br/>

</p>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<font face="Arial, sans-serif"><font size="2" style="font-size: 10pt">Sie
können nun die Funktionalität z.B. mit der folgenden URL testen:</font></font></p>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<br/>

</p>
<p style="font-weight: normal; line-height: 100%; margin-bottom: 0in">
<font face="Arial, sans-serif"><font size="2" style="font-size: 10pt">	http://localhost:9990/service/basic/phone?telNo=12345</font></font></p>
</body>
</html>�Docker Image
Einleitung
Sie haben ein Zip File mit den folgenden Komponenten erhalten.

1) Dieses Dokument
2) Docker Compose File

Installation
Installieren Sie Docker, wenn Sie das noch nicht getan haben.  [Details finden Sie unter https://docs.docker.com/engine/installation/](https://docs.docker.com/engine/installation/)

Ihr gekauftes  Docker Image ist in dem folgenden Repository verfügbar und wird beim Start automatisch heruntergeladen:

    • docker.swissqr.ch

Starten des Containers
Direkt
docker run --name swissqr-service -p9990:9990 docker.swissqr.ch/swissqr

Docker Compose

Uberprüfen Sie das docker-compose file. Ersetzen Sie den fett markierten port (9990) duch einen anderen, falls dieser Port auf Ihrer Maschine belegt ist.

docker-compose.yml
version: "3.0"
services:
    swissqr-service:
      image: docker.swissqr.ch/swissqr
      container_name: swissqr
      ports:
        - "9990:9990"
      restart: always

Starten Sie den Container mit 
	docker-compose up 
 
Überprüfen der Funktionalität

Sie können nun die Funktionalität z.B. mit der folgenden URL testen:

	http://localhost:9990/service/basic/phone?telNo=12345