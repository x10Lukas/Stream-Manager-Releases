<p align="center"><img src="streamilo.png" alt="Streamilo" width="360"></p>

# Handbuch

So richtest du Streamilo ein und benutzt es.

- [Installieren](#installieren)
- [Erster Start](#erster-start)
- [Twitch verbinden](#twitch-verbinden)
- [OBS verbinden](#obs-verbinden)
- [Streamer oder Moderator](#streamer-oder-moderator)
- [Größe der Oberfläche](#größe-der-oberfläche)
- [Die Module](#die-module)
- [Sichern und Wiederherstellen](#sichern-und-wiederherstellen)
- [Neue Version installieren](#neue-version-installieren)
- [Deinstallieren](#deinstallieren)
- [Datenschutz](#datenschutz)
- [Wenn etwas nicht klappt](#wenn-etwas-nicht-klappt)

## Installieren

### Windows

Du brauchst Windows 10 oder 11.

1. Starte `Streamilo_<Version>_x64-setup.exe`.
2. Windows meldet „Der Computer wurde durch Windows geschützt“. Das liegt daran, dass der Installer kein
   gekauftes Zertifikat hat und Windows ihn deshalb nicht kennt. Klick auf **Weitere Informationen** und
   dann auf **Trotzdem ausführen**, aber nur, wenn du die Datei von der offiziellen Seite hast:
   <https://github.com/x10Lukas/Stream-Manager-Releases>.
3. Folge dem Installer. Er braucht keine Administratorrechte und installiert nur für dein
   Windows-Konto.

Fehlt auf dem PC die WebView2-Laufzeit von Microsoft, lädt der Installer sie nach. Bei Windows 11 ist
sie schon dabei.

### Ubuntu

Die Version für Linux ist zum Testen gedacht. Du brauchst Ubuntu 22.04 oder neuer, 64 Bit (x86_64).

1. Lade `Streamilo_<Version>_amd64.deb` von der offiziellen Seite in den Ordner Downloads.
2. Öffne ein Terminal und gib das ein, mit der richtigen Versionsnummer:

   ```bash
   sudo apt install ~/Downloads/Streamilo_<Version>_amd64.deb
   ```

3. Danach steht Streamilo im Anwendungsmenü.

Was unter Linux anders ist:

- Updates installierst du von Hand, siehe [Von Hand installieren](#von-hand-installieren).
- Globale Hotkeys gehen nur, wenn du beim Anmelden am Zahnrad **Ubuntu auf Xorg** wählst. Mit Wayland
  sagt dir die App, dass sie nicht gehen. Neuere Ubuntu-Versionen bieten Xorg nicht mehr an.
- Kopierst du die Overlay-Adresse, füg sie ein, solange Streamilo läuft.

## Erster Start

Beim ersten Start führt dich die App durch die Einrichtung:

1. **Streamer oder Moderator:** Danach richtet sich, welche Bereiche du siehst und welche Berechtigungen
   Twitch abfragt. Du wechselst später jederzeit oben links.
2. **Mit Twitch verbinden:** Hast du noch keine Client-ID, erklärt die App, wie du eine bekommst. Dieselbe
   Anleitung steht im nächsten Abschnitt.
3. Als Moderator wählst du deine Kanäle. Als Streamer kannst du OBS und das Overlay einrichten.

Mit **Zurück** geht nichts verloren. **Später fortsetzen** bringt dich in die App, oben bleibt ein
Hinweis zum Weitermachen stehen. Auch nach einem Neustart geht es an derselben Stelle weiter.

## Twitch verbinden

Twitch verlangt, dass jedes Programm dort registriert ist. Das machst du einmal selbst, es ist
kostenlos. Du bekommst dabei eine **Client-ID**, die du in die App einträgst. Die App führt dich durch
dieselben Schritte, später auch unter **Einstellungen → Twitch → Anleitung zeigen**.

1. **Zwei-Faktor-Anmeldung prüfen.** Ohne sie lässt Twitch niemanden eine Anwendung registrieren. Du
   schaltest sie unter <https://www.twitch.tv/settings/security> ein. Lade danach die Konsole neu.
2. **Neue Anwendung beginnen.** Öffne die Konsole unter <https://dev.twitch.tv/console/apps>, melde dich
   mit deinem Twitch-Konto an und wähle den Knopf zum Registrieren (Register Your Application).
3. **Formular ausfüllen:**

   | Feld                     | Was hineingehört                                                                                                                              |
   | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
   | Name                     | 3 bis 100 Zeichen, bei Twitch einmalig und ohne das Wort „Twitch“, zum Beispiel „Streamilo“ und dein Kanalname                                |
   | OAuth Redirect URLs      | Hierhin schickt Twitch dich nach der Anmeldung zurück. Genau `http://localhost:17563/oauth/callback`, danach auf **Hinzufügen** (Add) klicken |
   | Kategorie (Category)     | **Broadcaster Suite**                                                                                                                         |
   | Client-Typ (Client Type) | **Öffentlich** (Public). Später lässt sich der Typ nicht mehr ändern                                                                          |

   Bestätige **Ich bin kein Roboter** und klick auf **Erstellen** (Create).

4. **Client-ID kopieren.** Klick in der Liste bei deiner Anwendung auf **Verwalten** (Manage). Dort steht
   die Client-ID. Ein Client-Geheimnis brauchst du nicht. Erzeuge keines und trag nie eines in die App ein.
5. **Client-ID eintragen,** speichern und auf **Mit Twitch verbinden** klicken. Dein Browser öffnet sich,
   dort bestätigst du die Anmeldung.

| Es klappt nicht?                                   | Das hilft                                                                                                                                           |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Twitch lehnt den Namen ab                          | Er ist schon vergeben oder enthält „Twitch“. Häng eine Zahl an                                                                                      |
| Der Browser zeigt „redirect_mismatch“              | Die Adresse unter „OAuth Redirect URLs“ stimmt nicht genau. Sie beginnt mit `http`, nicht mit `https`, und hat am Ende keinen Schrägstrich          |
| Der Browser zeigt „invalid client“                 | Die Client-ID stimmt nicht. Oft ist es versehentlich ein Client-Geheimnis, beide sehen gleich aus                                                   |
| Die App meldet, dass Twitch ein Geheimnis verlangt | Der Client-Typ ist „Vertraulich“ und lässt sich nicht ändern. Registriere eine neue Anwendung mit dem Typ „Öffentlich“ und trag deren Client-ID ein |

Die App merkt sich die Anmeldung in der Windows-Anmeldeinformationsverwaltung, unter Ubuntu im
Schlüsselbund. Benutzt du sie länger als 30 Tage nicht, meldest du dich neu an. Unter **Berechtigungen**
siehst du, was die App darf und wofür sie es braucht.

## OBS verbinden

Du brauchst OBS Studio ab Version 28.

1. Öffne in OBS **Werkzeuge → WebSocket-Servereinstellungen** und hak **WebSocket-Server aktivieren**
   an.
2. Klick dort auf **Verbindungsinformationen anzeigen**. Du brauchst Serverport und Serverpasswort.
3. Öffne in der App **OBS Studio**, klick auf **Verbindung einrichten** und trag beides ein. **Testen**
   prüft die Angaben, bevor du speicherst.

Läuft OBS auf einem anderen PC, trägst du dessen Adresse ein. Die Verbindung ist dann nicht
verschlüsselt. Mach das nur in deinem eigenen Netzwerk.

Für Alerts im Stream brauchst du zusätzlich das [Overlay](#alerts).

## Streamer oder Moderator

Oben links wechselst du zwischen zwei Modi:

| Modus     | Was du siehst                                                                                       |
| --------- | --------------------------------------------------------------------------------------------------- |
| Streamer  | deinen eigenen Kanal mit allen Bereichen                                                            |
| Moderator | Chat und Moderation der Kanäle, in denen du hilfst, auf Wunsch auch jeden anderen Chat zum Mitlesen |

Als Moderator öffnest du mehrere Kanäle als Tabs, nebeneinander oder in eigenen Fenstern. Verlauf, Notizen
und Protokoll bleiben je Kanal getrennt. Commands, Automationen, Alerts, Giveaways und eigene Regeln laufen
nur im Streamer-Modus und nur in deinem Kanal. Läuft gerade ein Stream oder Giveaway, fragt die App vor dem
Wechsel nach.

## Größe der Oberfläche

Mit **Strg** und **Plus**, **Minus** oder dem Mausrad machst du alles größer oder kleiner, **Strg+0** setzt
es zurück. Dasselbe geht unter **Einstellungen → Allgemein**.

## Die Module

### Dashboard

Zeigt, ob du live bist, dazu Zuschauer, Laufzeit, Follower, Abonnenten und die letzten Ereignisse. Von
hier änderst du Titel und Kategorie, schreibst in den Chat, stellst Chat-Modi um, startest ein
Giveaway aus einer Vorlage und wechselst die Szene in OBS.

Kann die App einen Wert gerade nicht abrufen, steht das dabei. Alte Zahlen gibt sie nie als aktuell
aus.

### Live Chat

- Rechtsklick auf eine Nachricht: antworten, kopieren, Notiz anlegen, löschen, Timeout, Bann.
- **Spalte hinzufügen** zeigt bis zu vier Ansichten nebeneinander, etwa nur Hervorgehobenes.
- **Eigenes Fenster** öffnet den Chat getrennt, auf Wunsch immer im Vordergrund.
- **Verlauf durchsuchen** findet gespeicherte Nachrichten. Ab Werk hebt die App sie 30 Tage auf.
- **Ansicht anpassen** führt zu Schrift, Farben, Hervorhebungen und ausgeblendeten Nutzern. Dort
  schaltest du auch Emotes von BetterTTV, FrankerFaceZ und 7TV ein.
- **/Befehle** wie `/timeout`, `/raid` oder `/poll` tun dasselbe wie auf Twitch. Tippst du `/`, `@` oder
  `:`, erscheinen Vorschläge. Einen unbekannten Befehl schickt die App nie in den Chat.
- **Schnelle Aktionen** neben dem Chat: Werbung, Clip, Raid, Umfrage, Vorhersage, Shoutout und mehr. Was
  dort steht, wählst du selbst.
- **Von AutoMod zurückgehalten:** Solche Nachrichten stehen über dem Eingabefeld. Dort erlaubst du sie oder
  lehnst sie ab.
- **Wer ist da?** zeigt, wer gerade im Chat ist.

„In dieser App ausblenden“ wirkt nur bei dir. Auf Twitch bleibt die Nachricht sichtbar.

### Livestream

**Stream** blendet neben dem Chat den Player von Twitch ein, die Breite ziehst du mit der Maus. Dein eigener
Stream startet ohne Ton, sonst hörst du dich selbst mit Verzögerung. Angemeldet ist der Player nicht, deshalb
kann er Werbung zeigen, auch wenn du abonniert hast.

### Kanalpunkte

Einlösungen erscheinen im Chat und unter **Kanalpunkte**. Dort meldest du sie als erledigt oder lehnst sie ab,
dann bekommt der Zuschauer seine Punkte zurück. Belohnungen legst du auf derselben Seite an.

Twitch lässt ein Programm nur die Belohnungen verwalten, die es selbst angelegt hat. Alle anderen siehst du,
änderst sie aber auf Twitch. Kanalpunkte gibt es nur für Affiliates und Partner.

### Moderation

| Bereich         | Was du dort tust                                                                        |
| --------------- | --------------------------------------------------------------------------------------- |
| Zu prüfen       | über Nutzer entscheiden, die eine Regel vorgemerkt hat                                  |
| Entsperranträge | Anträge gebannter Nutzer annehmen oder ablehnen                                         |
| Verdächtig      | Nutzer beobachten oder einschränken                                                     |
| AutoMod         | einstellen, wie streng Twitch selbst filtert                                            |
| Sperren         | gebannte Nutzer ansehen, Sperren aufheben, Nutzer per Name sperren                      |
| Chat            | Chat-Modi wie Slow Mode, blockierte Begriffe, die Twitch selbst durchsetzt, Chat leeren |
| Regeln          | Links, Wörter, Großbuchstaben, Wiederholungen und Spam automatisch erkennen             |
| Protokoll       | was du, deine Mods und die Regeln getan haben                                           |

Neue Regeln sind aus und merken Nutzer nur vor. Sieh dir ein paar Streams lang an, wen eine Regel
trifft, und lass sie erst dann löschen oder Timeouts geben. Bannen kann eine Regel nie.

Regeln wirken nur, solange die App läuft, und erst nachdem die Nachricht angekommen ist. Zuschauer
sehen sie also kurz.

### Giveaways

1. **Neues Giveaway** anlegen: Gewinn, Command zum Mitmachen, Bedingungen, Laufzeit. Wiederkehrende
   Giveaways speicherst du als Vorlage.
2. **Giveaway starten**. Ab jetzt stehen Gewinn und Bedingungen fest.
3. **Beenden**, oder du lässt die Laufzeit ablaufen. Danach ändert sich die Teilnehmerliste nicht mehr.
4. **Gewinner ziehen** und im Chat verkünden.

Meldet sich ein Gewinner nicht, ziehst du mit **Neu ziehen** Ersatz und gibst einen Grund an. Unter
**Nachweis der Ziehung** rechnet die App das Ergebnis aus Startwert und Teilnehmerliste noch einmal
nach. Unter **Abgelehnt** steht, wer nicht mitmachen durfte und warum.

### Commands

Antworten auf Wörter wie `!discord`. Ein paar Commands sind vorbereitet, aber aus. Trag deine Links
ein und schalte sie ein.

Mehrere Antworten wechseln sich zufällig ab. Platzhalter wie `{user}` oder `{uptime}` fügst du über das
Menü am Textfeld ein. Wer einen Command benutzen darf und wie lange er danach pausiert, stellst du je
Command ein. Für dich gilt keine Pause.

### Automation

Eine Automation besteht aus Auslöser, Bedingungen und Aktionen, zum Beispiel: Raid ab 10 Zuschauern →
Szene wechseln → Sound abspielen → im Chat danken.

1. **Neue Automation** öffnen und einen fertigen Anfang wählen oder leer beginnen.
2. Bausteine hinzufügen und von Punkt zu Punkt verbinden. Bedingungen haben zwei Ausgänge, „Ja“ und
   „Nein“.
3. **Testen** spielt den Ablauf mit Beispieldaten durch. Gesendet oder gesperrt wird dabei nichts.
4. Speichern und einschalten.

Unter **Protokoll** steht, was gelaufen ist und woran es gegebenenfalls lag. Jede Automation handelt
höchstens 30-mal pro Minute. Stream und Aufnahme kann keine Automation starten oder beenden.

### Alerts

Alerts erscheinen im Overlay, einer Browserquelle in OBS:

1. Schalte auf der Seite **Alerts** das Overlay ein und klick auf **Adresse kopieren**.
2. Füge in OBS unter „Quellen“ eine **Browserquelle** hinzu. Trag die Adresse ein, dazu Breite 1920 und
   Höhe 1080.
3. Hak dort **Audio über OBS steuern** an, dann hat der Ton einen eigenen Regler.
4. Lege einen Alert an und zeig ihn mit Beispieldaten.

Die Adresse ist geheim. Zeig sie nicht im Stream. Ist sie doch einmal zu sehen, klick auf **Neue
Adresse erzeugen** und trag die neue in OBS ein.

Alerts laufen nacheinander. In der Warteschlange überspringst, verwirfst oder pausierst du sie.

### Soundboard

Importiere MP3, WAV, OGG, FLAC oder M4A bis 50 MB. Die App legt eine eigene Kopie an, die Originaldatei
darfst du danach verschieben.

Jeder Sound kann einen Hotkey haben. Er wirkt auch, wenn ein Spiel im Vordergrund ist. Belegt schon ein
anderes Programm die Kombination, zeigt die App das an.

Unter **Ausgabe** wählst du das Gerät. Mit einem virtuellen Audiokabel landet der Ton getrennt in OBS.

### OBS Studio

Szenen wechseln, Quellen ein- und ausblenden, Ton regeln, Aufnahme und Stream steuern. Ein Klick auf
eine Szene wechselt sofort. Stream starten, Stream beenden und Aufnahme beenden fragen vorher nach.

Schließt du OBS, verbindet sich die App beim nächsten Start von OBS von selbst.

### Analytics

Werte nach Tag, Woche, Monat, Jahr, eigenem Zeitraum oder für einen einzelnen Stream, auf Wunsch im
Vergleich mit dem Zeitraum davor.

- **Von Twitch gemeldet:** Zuschauer, Streamdauer, Follower, Abonnenten. Die App liest sie ab, solange
  sie läuft. Einen Verlauf bietet Twitch nicht an.
- **Von der App gezählt:** Nachrichten, Commands, Giveaway-Teilnahmen, Moderation, Alerts.

Lief die App nicht, bleibt eine Lücke. Lass sie also während des ganzen Streams offen.

### Activity Feed

Alles, was passiert ist, mit Filter, Suche und Zeitraum. Ein Klick auf einen Eintrag zeigt
Einzelheiten. Den Feed und die Statistik exportierst du als CSV-Datei für Excel.

## Sichern und Wiederherstellen

Unter **Einstellungen → Daten und Sicherung**:

- **Sicherung erstellen** schreibt alle Daten, Einstellungen und Sounds in eine einzige Datei. Leg sie
  auf ein anderes Laufwerk.
- **Sicherung wiederherstellen** ersetzt beim nächsten Start alle Daten durch die aus der Datei. Die
  bisherigen bleiben als Kopie im Ordner `backups` erhalten.

Zugangsdaten sind nie in einer Sicherung. Auf einem neuen PC meldest du dich neu bei Twitch an und
trägst das OBS-Passwort neu ein.

Die Datei enthält Chatnachrichten und Namen deiner Zuschauer. Gib sie nicht weiter. Spiel auch nur eigene
Sicherungen ein, denn sie bestimmen Commands, Automationen und OBS-Adressen.

## Neue Version installieren

Unter Windows geht das von selbst, unter Ubuntu [von Hand](#von-hand-installieren).

Streamilo sucht selbst nach neuen Versionen und zeigt oben einen Hinweis. Unter **Einstellungen → Über**
siehst du, was sich ändert. **Installieren und neu starten** lädt die Version, prüft ihre Signatur und startet
die App neu. Deine Daten bleiben.

- Nach dem Update weist dich die App einmal auf die **Neuigkeiten** hin. Die Seite steht auch immer in der
  Seitenleiste.
- Ohne deinen Klick installiert Streamilo nichts.
- Solange du live bist, OBS streamt oder in einem deiner geöffneten Kanäle gestreamt wird, geht es nicht.
  Auch der Hinweis erscheint erst danach.
- **Selbst nach Updates suchen** lässt sich dort abschalten. Dann sucht die App nur, wenn du auf
  **Nach Updates suchen** drückst.

### Von Hand installieren

1. Beende die App.
2. Starte den neuen Installer. Er ersetzt die alte Version, deine Daten bleiben. Fragt er, ob er die alte
   vorher deinstallieren soll, geht beides. Hak dabei nur nicht **Lösche die Anwendungsdaten** an.

Unter Ubuntu lädst du das neue Paket und installierst es genauso wie beim ersten Mal.

Ändert sich die Datenbank, legt die App beim ersten Start von selbst eine Kopie im Ordner `backups` an.

Eine ältere Version kann die Datenbank einer neueren nicht öffnen und sagt das beim Start. Installiere
dann wieder die neuere.

## Deinstallieren

**Windows-Einstellungen → Apps → Installierte Apps → Streamilo → Deinstallieren.**

Deine Daten bleiben dabei liegen, falls du die App später wieder installierst. Sollen sie weg, hak im
Deinstallationsprogramm **Lösche die Anwendungsdaten** an. Das lässt sich nicht rückgängig machen.

Unter Ubuntu: `sudo apt remove streamilo`. Die Daten bleiben im Ordner `~/.local/share/de.lukas.streamilo`,
den du danach selbst löschen kannst.

Trenne vorher das Konto unter **Einstellungen → Twitch**. Dann widerruft die App ihren Zugang bei Twitch
und löscht die gespeicherten Zugangsdaten. Lösche genauso deine OBS-Profile, wenn du deren Passwörter
nicht behalten willst.

## Datenschutz

Streamilo hat keinen eigenen Server und schickt nichts an den Entwickler. Was auf deinem PC liegt und womit
sich die App verbindet, steht unter [Datenschutz](DATENSCHUTZ.md) und in der App unter
**Einstellungen → Über**.

## Wenn etwas nicht klappt

| Was du siehst                                   | Was hilft                                                                                                                 |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Twitch meldet beim Anmelden „redirect_mismatch“ | Die Adresse unter „OAuth Redirect URLs“ in der Twitch-Konsole muss Zeichen für Zeichen mit der in der App übereinstimmen. |
| „Es fehlen Berechtigungen“                      | Melde dich unter Einstellungen → Twitch neu an.                                                                           |
| „Die Anmeldung gilt nicht mehr“                 | Du hast dein Passwort geändert, den Zugang entzogen oder die App lange nicht benutzt. Melde dich neu an.                  |
| Die Anmeldung meldet einen belegten Port        | Ein anderes Programm benutzt Port 17563. Beende es und versuch es noch einmal.                                            |
| OBS: Verbindung schlägt fehl                    | Läuft OBS, ist der WebSocket-Server an, stimmt der Port? Eine Firewall auf dem anderen PC kann die Verbindung verhindern. |
| OBS: Passwort falsch                            | Kopiere es in OBS neu und trag es im Profil ein. Die App versucht es von selbst nicht noch einmal.                        |
| Alerts erscheinen nicht in OBS                  | Ist das Overlay an und die Adresse aktuell? Die Seite „Alerts“ zeigt, wie viele Overlays gerade geöffnet sind.            |
| Ein Hotkey reagiert nicht                       | Ein anderes Programm hat ihn belegt, oder das Spiel läuft als Administrator. Nimm eine andere Kombination.                |
| Ein Sound ist nicht zu hören                    | Prüf Gerät und Gesamtlautstärke unter Soundboard → Ausgabe.                                                               |
| In Analytics fehlen Zeiten                      | Die App lief da nicht oder hatte keine Verbindung.                                                                        |

Den Stand aller Verbindungen siehst du oben in der Leiste und auf dem Dashboard. Die Logdateien öffnest
du unter **Einstellungen → Über → Logordner öffnen**. Zugangsdaten stehen nicht darin.
