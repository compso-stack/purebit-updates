# Datenschutzerklärung für die App „Purebit“

Stand: 2. Januar 2027

## 1. Verantwortlicher

Anders Pomp
Brüchkoppel 21
24576 Hitzhusen, Deutschland
E-Mail: kipa.info.app@gmail.com

Einen Datenschutzbeauftragten gibt es nicht; er ist für diese App nicht vorgeschrieben.

## 2. Das Wichtigste in Kürze

- Purebit ist ein Musik-Player für den **eigenen Jellyfin-Server**. Die App spricht nur mit dem Server,
  den du selbst einträgst, für Updates mit GitHub und – nur wenn du Lieder prüfen lässt – mit Shazam (Ziffer 6a).
- Es gibt **kein Konto bei uns**, **keine Werbung**, **keine Analyse- oder Tracking-Dienste** und
  **keine Absturzberichte**, die an uns gehen. Wir (der Entwickler) bekommen keine Daten von dir.
- Alles, was Purebit speichert, liegt **auf deinem Gerät** oder auf **deinem Jellyfin-Server**.

## 3. Daten auf deinem Gerät

Purebit speichert in seinem privaten App-Speicher:

- die **Server-Adresse**, den **Benutzernamen** und einen **Zugangsschlüssel** (Token) von Jellyfin –
  das Passwort selbst wird **nicht** gespeichert;
- nur bei „Direkt verbinden“: Adresse und Schlüssel eines **AudioMuse**-Servers (Ziffer 5);
- eine zufällige **Geräte-ID**, damit der Jellyfin-Server das Gerät wiedererkennt;
- Einstellungen und Ansicht: gewählter Reiter, Sortierung, Filter, letzte Suche, geöffneter Ordner,
  Anzeigegröße, USB-DAC- und Lautstärke-Einstellungen;
- die aktuelle **Warteschlange** mit ihrer Reihenfolge, Wiederholen, Radio, Einschlaf-Timer, wie lange das laufende Lied schon gehört ist, Server-Adresse und Namen des Benutzers, dem sie gehört (damit die Musik nach einem Neustart weiterlaufen kann, aber nicht bei einem anderen Benutzer). Sie bleibt auch nach dem Abmelden, bis jemand neue Musik startet;
- wenn du sie einrichtest: Adresse, Benutzer und **Passwort deiner Musik-Freigabe** (das Passwort verschlüsselt mit einem
  Schlüssel, der das Gerät nicht verlässt);
- nur bei „Klang lernen“: je Lied einen kleinen Zahlenwert, der den Klang beschreibt. Er wird auf dem Gerät berechnet und
  nur auf deiner eigenen Musik-Freigabe abgelegt, falls du eine eingerichtet hast;
- die Ergebnisse der Lied-Prüfung und was umbenannt oder aussortiert wurde (zum Zurücknehmen);
- eine Zwischenkopie dessen, was Purebit beim Hören gelernt hat (das Original liegt in deinem Jellyfin-Konto, siehe Ziffer 4).
  Beim Abmelden wird sie gelöscht; nur was noch nicht übertragen werden konnte, wartet auf deine nächste Anmeldung;
- den Zeitpunkt der letzten Update-Prüfung;
- eine Zwischenspeicherung der Musikbibliothek (Titel, Interpreten, Alben, Format), damit die App schnell startet.

Diese Daten verlassen das Gerät nicht (außer an deinen eigenen Server, siehe Ziffer 4).
**Abmelden** in Purebit löscht den Zugangsschlüssel (Server-Adresse und Benutzername bleiben fürs nächste Anmelden stehen); **Deinstallieren** löscht alles.

## 4. Dein Jellyfin-Server

Purebit verbindet sich nur mit dem Jellyfin-Server, dessen Adresse du einträgst. Dabei werden übertragen:

- bei der Anmeldung Benutzername und Passwort (oder ein Quick-Connect-Code);
- Abrufe der Bibliothek, Cover, Liedtexte und Playlists;
- das Abspielen selbst (die Musik wird vom Server gestreamt);
- **was du gerade hörst** (Wiedergabe-Meldungen) – dadurch erscheinen die Lieder auf dem Server unter
  „Zuletzt gehört“ und als gespielt;
- **was Purebit beim Hören lernt**: Interpret, Titel, Genre und wie oft du ein Lied gehört, gesucht oder weitergeschaltet hast. Es wird in deinem
  Jellyfin-Konto gespeichert, damit alle deine Geräte es kennen (abschaltbar und löschbar unter **Hör-Statistik**);
- wenn du die Musik eines anderen Purebit-Geräts steuerst oder sie dorthin schickst: Warteschlange, laufendes Lied, wie lange es schon gehört
  und ob es gesucht wurde, Wiederholen, Radio und Einschlaf-Timer. Der Server reicht das an deine anderen Geräte weiter;
- Favoriten und Änderungen an Playlists, wenn du sie in Purebit setzt, und welche Lieder ihr ♥ durch ein Album oder eine Playlist bekamen;
- Gerätename/-typ, App-Name und -Version sowie die Geräte-ID.

Bei **„Abspielen auf …“** sucht Purebit im WLAN nach Musikgeräten (DLNA). Wählst du eins aus, bekommt es Titel, Interpret, Album,
Cover und die Adresse des Liedes auf deinem Jellyfin-Server (ohne Zugangsschlüssel) und holt sich die Musik dort selbst.

Für diesen Server ist **dessen Betreiber** verantwortlich (bei einem eigenen Server also du selbst bzw.
die Person, die ihn betreibt). Der Entwickler von Purebit hat darauf keinen Zugriff.

## 5. AudioMuse (optional)

Ist auf dem Jellyfin-Server das Plugin **„AudioMuse AI“** installiert, fragt Purebit darüber nach **ähnlichen Liedern**
und **Mixen** – mit der normalen Jellyfin-Anmeldung. Übertragen werden dabei die Kennungen der Lieder (Jellyfin-IDs)
und für „Mein Mix“ der Jellyfin-Benutzer. Der Jellyfin-Server reicht die Anfrage an den AudioMuse-Server weiter,
den der Betreiber des Jellyfin-Servers selbst betreibt.
Nur wer in den Einstellungen „Direkt verbinden“ einschaltet, spricht mit einem eingetragenen AudioMuse-Server direkt
(dann mit dessen API-Token, das nur auf dem Gerät gespeichert wird).

## 6. Updates über GitHub

Purebit prüft gelegentlich (beim Öffnen, höchstens alle paar Stunden, und wenn du „Nach Update suchen“ tippst),
ob es eine neue Version gibt, und lädt sie bei Bedarf herunter. Dazu ruft die App zwei Dateien ab:
`version.json` und `purebit.apk` aus dem öffentlichen Projekt
[github.com/compso-stack/purebit-updates](https://github.com/compso-stack/purebit-updates).

Dabei sieht GitHub – wie bei jedem Aufruf einer Webseite – deine **IP-Adresse**, die Uhrzeit und technische
Angaben zur Anfrage. Es werden keine weiteren Daten von dir mitgeschickt.

Anbieter: GitHub, Inc., 88 Colin P. Kelly Jr. Street, San Francisco, CA 94107, USA (ein Unternehmen von Microsoft).
Eine Übermittlung in die USA ist möglich; GitHub ist nach dem EU-US Data Privacy Framework zertifiziert.
Datenschutz bei GitHub: https://docs.github.com/de/site-policy/privacy-policies/github-general-privacy-statement

Rechtsgrundlage ist unser berechtigtes Interesse, die App aktuell und sicher zu halten
(Art. 6 Abs. 1 lit. f DSGVO).

Wenn du Purebit selbst über den Download-Link holst, gilt für diesen Abruf dasselbe.

## 6a. Lieder mit Shazam prüfen (nur wenn du es startest)

Startest du „Mit Shazam prüfen“, berechnet Purebit **auf deinem Gerät** aus kurzen Ausschnitten (12 Sekunden) einen
**Fingerabdruck** und fragt damit bei Shazam nach, welches Lied es ist. Die Musik selbst, Dateinamen und deine
Bibliothek werden **nicht** übertragen, und das Mikrofon wird nicht benutzt.

Shazam sieht dabei den Fingerabdruck, deine **IP-Adresse**, die Uhrzeit, die eingestellte Zeitzone und Angaben zu
Android-Version und Gerätemodell. Aus den Fingerabdrücken lässt sich erkennen, welche Lieder geprüft werden.
Anbieter: Shazam gehört zu Apple (Apple Distribution International Ltd., Hollyhill Industrial Estate, Cork, Irland).
Datenschutz bei Apple: https://www.apple.com/de/legal/privacy/
Purebit gehört nicht zu Shazam oder Apple. Rechtsgrundlage ist deine Einwilligung durch das Starten der Prüfung
(Art. 6 Abs. 1 lit. a DSGVO); mit „Pause“ oder „Abbrechen“ endet sie sofort.

## 6b. Deine Musik-Freigabe (nur wenn du sie einrichtest)

Bei „Auf Fire TV installieren“ sucht Purebit in deinem WLAN nach Geräten mit eingeschaltetem ADB-Debugging und schickt seine eigene
App-Datei direkt an das Gerät, das du antippst. Dafür liegt ein Schlüssel nur auf deinem Handy. Ins Internet geht dabei nichts.

Bei „Abspielen auf …“ mit einem DLNA-Gerät sucht Purebit in deinem WLAN nach dem Gerät und nach deinem Jellyfin-Server. Zugangsdaten werden dabei nicht verschickt.
Ist der Server nicht in diesem WLAN, reicht dein Handy die Lieder und Cover weiter: nur an das gewählte Gerät, nur solange dort gespielt wird.
Yamaha-Verstärker fragt Purebit nach Lautstärke, Eingang und Klangeinstellungen. Das bleibt alles in deinem Netz.

Zum Umbenennen und Aussortieren verbindet sich Purebit direkt mit der Netzwerkfreigabe (SMB), die du einträgst.
Dort liegt auch die Datei `.purebit-klang.bin` mit den Klangwerten (Ziffer 3). Die Dateien gehen nur zwischen deinem Gerät und dieser Freigabe hin und her.

## 7. Berechtigungen der App

| Berechtigung | Wofür |
|---|---|
| Internet | Verbindung zu deinem Jellyfin-/AudioMuse-Server und zu GitHub (Updates) |
| Benachrichtigungen | Wiedergabe-Knöpfe in der Benachrichtigung und auf dem Sperrbildschirm |
| Vordergrund-Dienst (Datenabgleich) | Lied-Prüfung und „Klang lernen“ laufen weiter, wenn der Bildschirm aus ist |
| Vordergrund-Dienst (Medienwiedergabe), Wach bleiben | Musik spielt weiter, wenn der Bildschirm aus ist oder du eine andere App nutzt |
| Apps installieren | Purebit kann seine eigenen Updates installieren – nur nach deiner Bestätigung |
| Über anderen Apps einblenden | nur, damit sich Purebit nach einem eigenen Update wieder öffnet |

Purebit nutzt **kein Mikrofon**, **keinen Standort**, **keine Kontakte**, **keine Kamera** und liest
**keine Dateien** auf deinem Gerät. Die Sprachsuche auf dem Fire TV ist eine Funktion des Fire TV selbst
(Amazon Alexa). Am Handy öffnet 🎤 die Spracherkennung des Geräts (meistens von Google), für die deren Anbieter verantwortlich ist.
Purebit bekommt in beiden Fällen nur den erkannten Text.

## 8. Deine Rechte

Du hast das Recht auf Auskunft (Art. 15 DSGVO), Berichtigung (Art. 16), Löschung (Art. 17),
Einschränkung der Verarbeitung (Art. 18), Datenübertragbarkeit (Art. 20) und Widerspruch (Art. 21).
Da wir selbst keine Daten von dir speichern, betrifft das vor allem die Anbieter in Ziffer 4–6.
Schreib uns gern an die oben genannte E-Mail-Adresse.

Du kannst dich außerdem bei einer Datenschutz-Aufsichtsbehörde beschweren, z. B. beim
Unabhängigen Landeszentrum für Datenschutz Schleswig-Holstein (ULD), Holstenstraße 98, 24103 Kiel.

## 9. Änderungen

Ändert sich die App so, dass andere Daten verarbeitet werden, passen wir diese Erklärung an.
Die aktuelle Fassung steht immer hier.
