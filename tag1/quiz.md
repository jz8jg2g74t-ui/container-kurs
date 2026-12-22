# Quiz Tag 1

1. Was teilen sich alle Container auf einem Rechner?
   - [ ] Den Arbeitsspeicher eines gemeinsamen Gastsystems
   - [x] Den Kernel des Host-Betriebssystems
   - [ ] Eine gemeinsame IP-Adresse
   - [ ] Ein gemeinsames Image

2. Was ist Docker Hub?
 **Antwort:** Eine Registry, also ein Online-Speicher für Images (wie ein App Store). Dort kann man Images herunterladen (`docker pull`) und hochladen (`docker push`).

3. Welches Image lädt `docker pull nginx` herunter? Schreib den vollständigen Namen mit Tag.
**Antwort:** `docker.io/library/nginx:latest`. Ohne Tag nimmt Docker automatisch `latest`. `library/` steht für offizielle Images.

4. Was ist der Unterschied zwischen einem Image und einem Container?
**Antwort:** Ein Image ist eine unveränderliche Vorlage (Programm + Bibliotheken + Abhängigkeiten). Ein Container ist eine laufende Instanz dieses Images. Aus einem Image können mehrere Container entstehen.

5. Was zeigt `docker ps -a`, das `docker ps` nicht zeigt?
**Antwort:** Auch die gestoppten Container (Status „Exited“). `docker ps` zeigt nur laufende Container.

6. Warum sollte man in Anleitungen und Skripten immer einen festen Tag angeben?
 **Antwort:** Ohne Tag wird `latest` genommen, und das ändert sich mit der Zeit (z. B. war `latest` schon 1.31.11 statt 1.27). Mit festem Tag bekommt man immer dieselbe Version, das Ergebnis ist reproduzierbar.

7. Was bedeutet „alpine“ in `nginx:1.27-alpine`?
**Antwort:** Das Image basiert auf Alpine Linux, einer sehr kleinen Linux-Distribution. Deshalb ist es viel kleiner (74,5 MB statt 282 MB).

8. Nenne einen Grund, warum Container schneller starten als virtuelle Maschinen.
**Antwort:** Ein Container muss kein eigenes Betriebssystem booten. Er nutzt den bereits laufenden Kernel des Hosts und startet nur das Programm.
