<h1 align="center">Streamilo</h1>

<p align="center"><img src="streamilo-vorschau.png" alt="Streamilo: Dein Stream. Alles in einem Fenster." width="840"></p>

<p align="center">
  <a href="https://github.com/x10Lukas/Stream-Manager-Releases/releases/latest"><img src="https://img.shields.io/github/v/release/x10Lukas/Stream-Manager-Releases?label=Version&amp;color=8b45ff&amp;labelColor=1a1230&amp;style=flat" alt="Neueste Version"></a>
  <a href="#windows"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2f7fd6?labelColor=1a1230&amp;style=flat" alt="Windows 10 und 11"></a>
  <a href="#ubuntu"><img src="https://img.shields.io/badge/Ubuntu-ab%2022.04-d9480f?labelColor=1a1230&amp;style=flat" alt="Ubuntu ab 22.04"></a>
  <a href="https://streamilo.vercel.app/"><img src="https://img.shields.io/badge/Webseite-streamilo.vercel.app-0e8fb3?labelColor=1a1230&amp;style=flat" alt="Webseite"></a>
  <a href="HANDBUCH.md"><img src="https://img.shields.io/badge/Handbuch-lesen-15803d?labelColor=1a1230&amp;style=flat" alt="Handbuch"></a>
</p>

Streamilo ist ein Programm für Windows, mit dem du deinen Twitch-Kanal steuerst oder in anderen Kanälen
moderierst: Chat, Moderation, Giveaways, Commands, Automationen, Alerts, Soundboard, OBS und Statistik in
einem Fenster. Für Ubuntu gibt es eine Testversion. Hier findest du die Installer. Der Quellcode ist nicht
öffentlich.

**[Neueste Version herunterladen](https://github.com/x10Lukas/Stream-Manager-Releases/releases/latest)**

Wie du alles bedienst, steht im [Handbuch](HANDBUCH.md).

> **Das ist eine frühe Version.** Die automatischen Tests laufen gegen Nachbauten von Twitch und OBS. Mit
> den echten Diensten ist noch nicht jede Funktion ausprobiert. Nimm Streamilo deshalb nicht gleich in
> einem wichtigen Stream zum ersten Mal.

## Installieren

### Windows

Du brauchst Windows 10 oder 11 und ein Twitch-Konto.

1. Lade unter „Assets“ die Datei `Streamilo_<Version>_x64-setup.exe` und starte sie.
2. Windows meldet „Der Computer wurde durch Windows geschützt“. Das liegt daran, dass der Installer kein
   gekauftes Zertifikat hat und Windows ihn deshalb nicht kennt. Klick auf **Weitere Informationen** und
   dann auf **Trotzdem ausführen**, aber nur, wenn du die Datei von dieser Seite hast.
3. Folge dem Installer. Er braucht keine Administratorrechte.

Ob die Datei unverändert ist, prüfst du in PowerShell. Die Prüfsumme muss dieselbe sein wie in der
Beschreibung der Version:

```powershell
Get-FileHash .\Streamilo_<Version>_x64-setup.exe
```

Neue Versionen findet Streamilo danach selbst. Installiert werden sie erst nach deinem Klick.

### Ubuntu

Du brauchst Ubuntu 22.04 oder neuer (64 Bit) und ein Twitch-Konto mit eingeschalteter Zwei-Faktor-Anmeldung.

1. Lade `Streamilo_0.9.0_amd64.deb` herunter: <https://github.com/x10Lukas/Stream-Manager-Releases/releases/latest>
2. Öffne ein Terminal und gib ein:

   ```bash
   sudo apt install ~/Downloads/Streamilo_0.9.0_amd64.deb
   ```

   Heißt dein Ordner anders, pass den Pfad an.

3. Starte Streamilo aus dem Anwendungsmenü und wähle Streamer oder Moderator.
4. Hol dir eine kostenlose Client-ID bei Twitch. Die App führt dich Schritt für Schritt dorthin.
5. Verbinde dein Twitch-Konto. Fragt Ubuntu nach dem Passwort für den Schlüsselbund, ist das normal: Dort liegt deine Anmeldung.

## Gut zu wissen

- Nimm die App nicht gleich in einem wichtigen Stream zum ersten Mal.
- Globale Hotkeys gehen mit Wayland nicht. Die App sagt das beim Einstellen.
- Updates kommen unter Linux nicht von selbst. Eine neue Version installierst du genauso wie diese.
- Klappt etwas nicht: **Einstellungen → Über → Logordner öffnen**. Die Dateien dort helfen bei der Suche. Zugangsdaten stehen nicht darin.
- Entfernen: `sudo apt remove streamilo`

## Client-ID holen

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

## Datenschutz

Streamilo hat keinen eigenen Server und schickt nichts an den Entwickler. Was auf deinem PC liegt und womit
sich die App verbindet, steht unter [Datenschutz](DATENSCHUTZ.md).

## Gut zu wissen

- Streamilo ist kein Produkt von Twitch und steht in keiner Verbindung zu Twitch.
- Die Lizenzen der enthaltenen freien Software stehen in der App unter **Einstellungen → Über**.
