# docker run: Vordergrund, Hintergrund, Namen, Logs

## Aufgabe 1: Vordergrund

```bash
docker run nginx:1.27
```

1. Was passiert im Terminal? Kannst du noch Befehle eingeben? Der Container läuft im Vordergrund. Das Terminal zeigt nur die Logs von nginx und ist blockiert, man kann keine Befehle mehr eingeben.
2. Beende den Container mit Strg+C. Mit Strg+C wird nginx beendet und der Container gestoppt.
3. Prüfe mit `docker ps -a`: Welchen Namen hat Docker dem Container gegeben? Docker hat den Namen `friendly_grothendieck` vergeben (zufällig: Adjektiv + Name einer berühmten Person).

## Aufgabe 2: Hintergrund mit -d

```bash
docker run -d nginx:1.27
docker ps
```

1. Was gibt Docker nach dem Start aus? 51ce0f88373d2e9ee9d629db9192da40...Docker gibt die vollständige Container-ID aus. Der Container läuft im Hintergrund und das Terminal kann sofort weiterverwendet werden.
2. Starte noch zwei weitere Container mit demselben Befehl. Wie viele laufen jetzt?  Insgesamt laufen drei neu gestartete Container mit dem Image nginx:1.27. Zusätzlich laufen noch zwei Container aus früheren Übungen.
3. Wie unterscheidest du die Container ohne eigenen Namen?  Die Container lassen sich anhand ihrer eindeutigen Container-ID oder der automatisch vergebenen Namen unterscheiden.

## Aufgabe 3: Eigene Namen mit --name

```bash
docker run -d --name webserver1 nginx:1.27
docker run -d --name webserver1 nginx:1.27
```

1. Was passiert beim zweiten Befehl? Lies die Fehlermeldung.  Beim zweiten Befehl erscheint eine Fehlermeldung, weil der Name „webserver1“ bereits vergeben ist. Jeder Container muss einen eindeutigen Namen haben.
2. Starte einen zweiten Container mit dem Namen `webserver2`. 

## Aufgabe 4: Logs lesen

```bash
docker logs webserver1
docker logs -f webserver1
```

1. Was zeigt `docker logs`?  Der Befehl docker logs zeigt die bisherigen Logmeldungen des Containers, zum Beispiel Startinformationen, Konfigurationsmeldungen und mögliche Fehlermeldungen.
2. Was ist bei `-f` anders? Beende mit Strg+C. Läuft der Container danach noch?  Mit der Option -f werden auch neue Logmeldungen in Echtzeit angezeigt. Mit Strg+C wird nur die Logausgabe beendet. Der Container läuft weiterhin im Hintergrund.

## Aufgabe 5: Interaktiv mit -it

```bash
docker run -it alpine:3.20 sh
```

Du bist jetzt in einer Shell im Container. Probiere aus:

```sh
cat /etc/os-release
ls /
hostname
exit
```

1. Welches Betriebssystem meldet der Container?  Der Container meldet das Betriebssystem Alpine Linux in der Version 3.20.10.
2. Prüfe mit `docker ps -a`: Läuft der Container nach `exit` noch?  Nein, der Container läuft nach dem Beenden der Haupt-Shell nicht mehr. Der Status lautet „Exited (0)“, weil der Hauptprozess beendet wurde.
3. Was bedeuten `-i` und `-t` einzeln? Lies nach mit `docker run --help`.
-i (--interactive): Hält die Standardeingabe (STDIN) geöffnet, sodass Eingaben möglich sind.

-t (--tty): Stellt ein virtuelles Terminal zur Verfügung.

Zusammen ermöglichen beide Optionen die interaktive Arbeit im Container.

## Aufgabe 6: Automatisch aufräumen mit --rm

```bash
docker run --rm alpine:3.20 echo "Hallo aus dem Container"
docker ps -a
```

1. Taucht der Container in der Liste auf?  Nein, der Container erscheint nicht mehr in der Liste, weil er nach der Ausführung des Befehls automatisch entfernt wird.
2. Für welche Art von Aufgaben ist `--rm` praktisch?  Die Option --rm ist besonders praktisch für einmalige Aufgaben, kurze Tests, Skripte und temporäre Container, die nach der Ausführung nicht mehr benötigt werden.

## Aufgabe 7: Aufräumen

1. Zeig alle Container an, auch gestoppte. 
2. Lösche alle Container aus dieser Aufgabe.
3. Was macht `docker container prune`? Probier es aus.  Der Befehl docker container prune entfernt alle gestoppten Container. Laufende Container und Images bleiben erhalten. Vor dem Löschen wird eine Bestätigung angefordert.
