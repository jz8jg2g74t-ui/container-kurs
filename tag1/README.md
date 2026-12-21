# Tag 1: Was ist Docker?

## Teil A: Container und virtuelle Maschine

Arbeitet zu zweit. Füllt die Tabelle nach der Einführung aus. Danach vergleichen wir gemeinsam.

| Frage | Virtuelle Maschine | Container |
|---|---|---|
| Hat ein eigenes, vollständiges Betriebssystem? |Ja |Nein, nutzt den Kernel des Host-Systems | 
| Wie lange dauert der Start ungefähr? | ca. 1 Minute oder länger |wenige Sekunden oder weniger |
| Wie groß ist so etwas ungefähr? |mehrere GB (z. B. 20–60 GB) | meist nur MB (z. B. 10–200 MB) |
| Wie viele passen auf einen Rechner? |wenige (ca. 5–20) | viele (Dutzende bis Hunderte) |
| Kann ein Windows-Programm auf einem Linux-Rechner laufen? |Ja, in einer Windows-VM |Nein, ein Container nutzt den Linux-Kernel des Hosts |

Nennt eine Situation, in der ihr lieber eine VM nehmen würdet.

## Teil B: Docker Hub erkunden

Öffne https://hub.docker.com und such nach `nginx`.

1. Woran erkennst du ein offizielles Image („Docker Official Image“)? Warum ist das wichtig?
   Offizielle Images haben das grüne Abzeichen „Docker Official Image“ und keinen Benutzer- oder Organisationsnamen vor dem Namen (z. B. nur `nginx`). Wichtig, weil sie von Docker gepflegt, regelmäßig aktualisiert und auf Sicherheitslücken geprüft werden.
2. Wie oft wurde nginx heruntergeladen?
   Über 1 Milliarde Mal (1B+ Pulls), dazu über 10.000 Sterne (10K+).
3. Such zusätzlich nach `mariadb` und `wordpress`. Sind das auch offizielle Images?
   Ja, beide sind Docker Official Images.
4. Such nach einem Image, das kein offizielles ist. Woran erkennst du den Unterschied?
   Beispiel: `nginx/nginx-ingress`. Vor dem Namen steht ein Organisationsname (`nginx/`), und statt „Docker Official Image“ hat es das blaue Abzeichen „Verified Publisher“ (NGINX Inc.).
5. Öffne die Seite des offiziellen nginx-Images und such den Abschnitt „How to use this image“. Was steht dort?
    Wie man das Image startet, z. B. `docker run --name some-nginx -d -p 8080:80 nginx`, wie man eigene Webseiten einbindet (`/usr/share/nginx/html`) und die Konfiguration anpasst.

## Teil C: Tags und Versionen

Ein Image-Name besteht aus Name und Tag, getrennt durch einen Doppelpunkt: `nginx:1.27`. Lässt man den Tag weg, nimmt Docker automatisch `latest`.

1. Öffne auf Docker Hub beim nginx-Image den Reiter „Tags“. Notiere drei Tags.
2. Lade drei Varianten herunter und vergleiche sie:

   ```bash
   docker pull nginx:1.27
   docker pull nginx:1.27-alpine
   docker pull nginx:latest
   docker images nginx
   ```
      Ergebnis (`docker images nginx`): nginx:1.27 = 282 MB (Download 75,5 MB), nginx:1.27-alpine = 74,5 MB (Download 21,9 MB), nginx:latest = 244 MB (Download 66,9 MB). Die Alpine-Variante ist mit Abstand am kleinsten. `latest` hat eine andere ID als `1.27`, ist also eine neuere Version.

3. Welche Variante ist am kleinsten? Was bedeutet „alpine“?
   Die Alpine-Variante ist am kleinsten (74,5 MB statt 282 MB, also ca. ein Viertel). Alpine Linux ist eine sehr kleine Linux-Distribution (ca. 5–8 MB), die nur das Nötigste enthält. Dadurch lädt das Image schneller, braucht weniger Speicher und bietet weniger Angriffsfläche.
4. Eine Versionsnummer wie `1.27.3` hat drei Teile. Was könnten die bedeuten
   Major.Minor.Patch (Semantic Versioning): 1 = Hauptversion (große Änderungen, evtl. nicht kompatibel), 27 = Nebenversion (neue Funktionen, kompatibel), 3 = Patch (Fehler- und Sicherheitskorrekturen).
5. Ein Kollege schreibt in alle Anleitungen nur `nginx` ohne Tag. Welches Problem bekommt er in einem Jahr?
   Ohne Tag nimmt Docker automatisch `latest`. Das ist in einem Jahr eine andere, neuere Version (man sieht schon heute: `latest` ≠ `1.27`). Sie kann sich anders verhalten oder Fehler verursachen, und die Anleitung liefert nicht mehr dasselbe Ergebnis. Besser immer eine feste Version angeben, z. B. `nginx:1.27`.

## Teil D: Der erste Test

```bash
docker run hello-world
```

1. Lies die Ausgabe in Ruhe. Docker erklärt darin selbst, welche vier Schritte passiert sind. Schreib sie in eigenen Worten auf.
   1) Der Docker Client (Befehl `docker`) kontaktiert die Docker Engine (Daemon).
   2) Die Engine lädt das Image `hello-world` von Docker Hub (Registry) herunter, passend zur CPU (amd64).
   3) Die Engine erstellt aus dem Image einen Container und startet ihn. Das Programm darin erzeugt den Text.
   4) Die Engine schickt die Ausgabe an den Client, der sie im Terminal anzeigt.
2. Führ den Befehl noch einmal aus. Was fehlt diesmal in der Ausgabe und warum?
   Die Zeilen zum Herunterladen fehlen („Unable to find image locally“, „Pulling from …“). Das Image ist schon lokal gespeichert, deshalb muss Docker es nicht noch einmal laden. Der Start ist dadurch schneller.
3. Läuft der Container noch? Prüfe es:

   ```bash
   docker ps
   docker ps -a
   ```
   Nein, der Container läuft nicht mehr. Er gibt nur den Text aus und beendet sich dann (Status „Exited (0)“ = ohne Fehler beendet).
   
   Was ist der Unterschied zwischen den beiden Befehlen?
   `docker ps` zeigt nur laufende Container, die Liste ist leer. `docker ps -a` zeigt alle Container, auch beendete. Dort sieht man zwei hello-world-Container (kind_sutherland und distracted_hypatia) mit Status „Exited (0)“, also ohne Fehler beendet. Zwei Container, weil der Befehl zweimal ausgeführt wurde: Aus einem Image können mehrere Container entstehen.

## Teil E: Der erste Webserver

```bash
docker run -d --name web -p 8080:80 nginx:1.27
```

1. Öffne die Seite über den Reiter „Ports“ im Browser.
2. Spiel den Lebenszyklus durch und prüfe nach jedem Schritt mit `docker ps -a` und im Browser, was sich ändert:

   ```bash
   docker stop web
   docker start web
   docker rm web
   ```

   Warum klappt `docker rm web` nicht, solange der Container läuft? Wie geht es trotzdem?

3. Zeichne den Lebenszyklus eines Containers als einfaches Bild: erstellt, läuft, gestoppt, gelöscht.

## Teil F: Begriffe zuordnen

Ordne zu: Image, Container, Registry, Docker Engine, Tag.

| Beschreibung | Begriff |
|---|---|
| Vorlage, aus der Container gestartet werden | |
| Laufende Instanz einer Vorlage | |
| Server, auf dem Vorlagen gespeichert werden, zum Beispiel Docker Hub | |
| Programm auf dem Rechner, das Container startet und verwaltet | |
| Versionsbezeichnung hinter dem Doppelpunkt | |
