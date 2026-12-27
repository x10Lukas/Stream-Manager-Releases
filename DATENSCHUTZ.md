# Datenschutz

Streamilo läuft nur auf deinem PC. Es gibt keinen eigenen Server, keine Werbung und keine
Nutzungsstatistik für den Entwickler. Dieselben Angaben stehen in der App unter **Einstellungen → Über**.

## Was auf deinem PC liegt

| Was                                                               | Wo                                       |
| ----------------------------------------------------------------- | ---------------------------------------- |
| Chatverlauf, Notizen, Statistik, Giveaways, Einstellungen, Sounds | `%LOCALAPPDATA%\de.lukas.streamilo`      |
| Anmeldung bei Twitch, OBS-Passwort, Overlay-Adresse               | Windows-Anmeldeinformationsverwaltung    |
| Logdateien, ohne Zugangsdaten, 14 Tage lang                       | `%LOCALAPPDATA%\de.lukas.streamilo\logs` |

Unter Ubuntu ist der Ordner `~/.local/share/de.lukas.streamilo`, und die Zugangsdaten liegen im Schlüsselbund.

Der Chatverlauf enthält Namen und Nachrichten deiner Zuschauer. Ab Werk bleibt er 30 Tage, die Frist
stellst du unter **Einstellungen → Live Chat** ein. Daten eines einzelnen Nutzers löschst du in dessen
Profil. Eine Sicherung enthält alles davon außer den Zugangsdaten. Gib sie nicht weiter.

## Womit sich die App verbindet

| Dienst                       | Wofür                                                         | Wann                                                          |
| ---------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| Twitch                       | Anmeldung, Chat, Moderation, Bilder, alles rund um den Kanal  | sobald du dein Konto verbindest                               |
| Twitch-Player                | Livestream neben dem Chat, mit Werbung und Cookies von Twitch | nur solange er eingeblendet ist                               |
| BetterTTV, FrankerFaceZ, 7TV | Emotes. Sie erfahren Kanalnummer und IP-Adresse               | nur wenn du sie einschaltest                                  |
| GitHub                       | Suche nach Updates und Laden. GitHub erfährt die IP-Adresse   | nach dem Start und alle sechs Stunden, abschaltbar            |
| OBS Studio                   | Steuerung und Overlay                                         | nur wenn du es einrichtest, auf dem Rechner, den du einträgst |

Unter Ubuntu sucht die App nicht nach Updates und verbindet sich deshalb nicht mit GitHub.

Für Twitch, GitHub und die Emote-Anbieter gelten deren eigene Bestimmungen.

## Alles löschen

1. Trenne das Konto unter **Einstellungen → Twitch**. Die App widerruft dabei ihren Zugang bei Twitch.
2. Lösche deine OBS-Profile, damit deren Passwörter verschwinden.
3. Hak beim Deinstallieren **Lösche die Anwendungsdaten** an. Unter Ubuntu löschst du nach dem
   Deinstallieren den Ordner `~/.local/share/de.lukas.streamilo`.
