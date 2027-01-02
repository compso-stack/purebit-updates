# Purebit – Musik aus Jellyfin auf Handy, Tablet und Fire TV

Purebit (früher „Klang“) spielt die Musik vom eigenen Jellyfin-Server und zeigt, wie gut sie wirklich klingt
(Format, Bit, kHz und die ganze Kette von der Datei bis zum Lautsprecher).

**➡ [Purebit herunterladen (neueste Version)](https://github.com/compso-stack/purebit-updates/releases/latest/download/purebit.apk)**

Installieren: [Handy/Tablet](#1-auf-handy-oder-tablet-installieren) · [Fire TV](#2-auf-dem-fire-tv-installieren) · [Datenschutz](DATENSCHUTZ.md)

---

## 1. Auf Handy oder Tablet installieren

1. Den Link oben **auf dem Handy/Tablet** antippen. Die Datei `purebit.apk` wird heruntergeladen.
2. Unten erscheint „Download abgeschlossen“ → **Öffnen** antippen
   (oder in der App *Dateien* › *Downloads* › `purebit.apk`).
3. Android fragt: *„Aus Sicherheitsgründen ist die Installation unbekannter Apps … nicht erlaubt“*
   → **Einstellungen** → Schalter **„Dieser Quelle vertrauen“** (bzw. „Aus dieser Quelle zulassen“) einschalten → zurück.
4. **Installieren** antippen. Falls Google Play Protect warnt: **Trotzdem installieren**
   (Purebit ist nicht im Play Store, deshalb kennt Google die App nicht).
5. Purebit öffnen. Benachrichtigungen **erlauben** – sonst fehlen die Wiedergabe-Knöpfe auf dem Sperrbildschirm.

> Samsung: Schritt 3 heißt dort *Einstellungen › Apps › ⋮ › Besonderer Zugriff › Unbekannte Apps installieren*
> – dort den Browser (z. B. Chrome oder Samsung Internet) erlauben.

## 2. Auf dem Fire TV installieren

Getestet mit dem **Fire TV Stick 4K Max**; andere Fire-TV-Geräte gehen genauso.
Einmal ca. 10 Minuten – danach aktualisiert sich Purebit selbst.

### Am einfachsten: vom Handy aus

Geht, wenn Purebit schon auf einem Android-Handy oder -Tablet ist (ab Version 0.25). Kein Computer, nichts abtippen.

1. Am Fire TV: **Einstellungen › Mein Fire TV › Info**, oberste Zeile (Name des Geräts) markieren und **7-mal schnell die Mitte-Taste**
   drücken, bis *„Du bist jetzt Entwickler“* erscheint. Einmal **Zurück**.
2. **Entwickleroptionen › ADB-Debugging** → **AN**.
3. Am Handy (im selben WLAN): Purebit › **Einstellungen › Auf Fire TV installieren** → das gefundene Gerät antippen.
4. Am Fernseher fragt Fire TV, ob es das Debugging zulassen soll: **Immer von diesem Computer zulassen** ankreuzen → **OK**.
5. Purebit wird übertragen und öffnet sich. Updates und das Wiederöffnen danach sind dann schon erlaubt.
6. Zum Schluss **ADB-Debugging** wieder **AUS**, das ist sicherer.

Weiter mit 2.4. Ohne Handy geht es so:

### 2.1 Die App „Downloader“ holen

1. Auf der Startseite **Suchen** (Lupe) → **Downloader** eintippen (orangefarbenes Symbol, von *AFTVnews*).
2. **Herunterladen** bzw. **Laden** → warten, bis „Öffnen“ erscheint. Noch **nicht** öffnen.

### 2.2 Installation aus „unbekannten Quellen“ erlauben

1. **Einstellungen** (Zahnrad ganz rechts) → **Mein Fire TV**.
2. Steht dort schon **Entwickleroptionen**, weiter mit Schritt 4.
3. Sonst: **Info** öffnen, die oberste Zeile (Name des Geräts, z. B. *Fire TV Stick 4K Max*) markieren
   und **7-mal schnell die Mitte-Taste** drücken, bis *„Du bist jetzt Entwickler“* erscheint. Einmal **Zurück**.
4. **Entwickleroptionen** → **Apps unbekannter Herkunft installieren** → **Downloader** auf **AN**.

### 2.3 Purebit herunterladen und installieren

1. **Downloader** öffnen. Fragt er nach Zugriff auf Dateien/Medien: **Zulassen**. Hinweise mit **OK** wegklicken.
2. Ins Adressfeld (bei „Home“) genau das eintippen:

   `github.com/compso-stack/purebit-updates/releases/latest/download/purebit.apk`

   → **Los** (Go). Die Datei wird geladen (ca. 14 MB).
3. Es erscheint die Installation von **Purebit** → **Installieren** → danach **Fertig** (nicht „Öffnen“).
4. Downloader fragt, ob die Datei gelöscht werden soll → **Löschen** → noch einmal **Löschen**.
5. Damit Purebit sich später **selbst aktualisieren** kann: **Einstellungen › Mein Fire TV › Entwickleroptionen ›
   Apps unbekannter Herkunft installieren** → **Purebit** auf **AN**.

### 2.4 Purebit auf die Startseite legen

1. Auf der Startseite **Apps** (Symbol mit den drei Quadraten) öffnen.
2. **Purebit** markieren → **Menü-Taste** (☰) → **Verschieben** → ganz nach vorne → Mitte-Taste.
   Jetzt liegt Purebit in der Leiste auf der Startseite.

### 2.5 Bedienen mit der Fernbedienung

- **Steuerkreuz** = bewegen, **Mitte** = auswählen/abspielen, **Zurück** = eine Ebene zurück
  (Purebit merkt sich dabei, wo man in der Liste war).
- **Mitte lang drücken** auf einem Lied = Menü (Warteschlange, Favorit, ähnliche Lieder …).
- **Mikrofon-Taste gedrückt halten** und sprechen (z. B. „Madonna“) → Purebit sucht sofort.
- **Läuft gerade:** Mit Rechts kommst du von der linken Hälfte immer zuerst zu **Signalweg**, von dort weiter zu Warteschlange, Liedtext und Ähnlich.
- **Play/Pause, ⏪ ⏩** auf der Fernbedienung steuern die Musik, auch wenn Purebit nicht im Vordergrund ist.
- Solange Musik läuft, geht der Fire TV nicht schlafen. Nach 3 Minuten ohne Tastendruck erscheint das **Cover des Lieds als Bildschirmschoner**,
  dazu der Speicherort und, falls vorhanden, der mitlaufende Liedtext (ohne Zeitangaben läuft er gleichmäßig mit);
  **Rechts** springt zum nächsten Lied, auch Pause, Lautstärke und Stumm lassen ihn an. Jede andere Taste beendet ihn. Abschalten: **Einstellungen › Cover als Bildschirmschoner**, dann bleibt das normale Bild stehen.
  Der eigene Bildschirmschoner von Fire TV kommt nur, wenn Purebit nicht im Vordergrund ist; die Musik läuft auch dann weiter.
- Anderer Server oder Benutzer: Abmelden-Symbol oben rechts › **Server oder Benutzer wechseln**. Mit **Zurück** bleibst du angemeldet.
  Die Warteschlange gehört dem Benutzer: Ein anderer beginnt leer. Meldest du dich wieder an, ist deine noch da, solange inzwischen niemand anders auf dem Gerät Musik gestartet hat.
  Auch nach einem Neustart der App geht es an derselben Stelle weiter, bei Zufall in derselben Reihenfolge. Wiederholen, ein laufendes Radio und ein noch nicht abgelaufener Einschlaf-Timer bleiben an.
- Anmelden am besten mit **Quick Connect** (siehe unten) – dann muss man kein Passwort eintippen.

> Nach einem Update öffnet sich Purebit von selbst wieder, wenn es das darf. Am Fire TV geht diese Erlaubnis
> („über anderen Apps einblenden“) nur mit **Auf Fire TV installieren** vom Handy oder per Computer; ohne sie startet man Purebit nach dem Update einfach selbst.

## 3. Anmelden

1. **Server-Adresse** eintragen: die Adresse des Jellyfin-Servers (dieselbe wie in der Jellyfin-App,
   z. B. `http://<Server>:8096`).
2. Am einfachsten mit **Quick Connect**: Purebit zeigt einen 6-stelligen Code.
   In einer anderen Jellyfin-App oder im Browser, in der man schon angemeldet ist:
   **Profil › Quick Connect** → Code eingeben → **Autorisieren**.
   Der Code bleibt gültig, auch wenn du zum Freigeben kurz in den Browser wechselst.
   Kommt „antwortet nicht“: Adresse prüfen, und unterwegs das VPN einschalten.
3. Oder mit **Benutzer + Passwort** anmelden.

Beim ersten Start lädt Purebit die ganze Bibliothek (über 50.000 Titel, ca. 30 Sekunden). Danach geht es sofort.

## 4. Updates

> Wer noch **Klang** (bis Version 0.9) hat: das Update auf **Purebit** kommt ganz normal über die Update-Funktion –
> Einstellungen, Anmeldung und Position bleiben erhalten. Nichts neu installieren.

Purebit sucht selbst nach Updates (auch über **Einstellungen › Nach Update suchen**).
Ein Update wird nur installiert, wenn gerade nichts spielt. Android fragt dabei einmal **„Installieren?“**
– und beim allerersten Update, ob Purebit Apps installieren darf: **erlauben**.

Beim ersten Tippen auf **Installieren** fragt Purebit, ob es sich nach Updates **von selbst wieder öffnen** darf: **Erlauben** → Purebit
in der Liste suchen und einschalten → zurück. Geht auch später unter **Einstellungen › App**. Ist der Schalter grau: *Einstellungen › Apps › Purebit › ⋮ ›
Eingeschränkte Einstellungen zulassen*. Ohne die Erlaubnis kommt nach dem Update eine Benachrichtigung zum Antippen.

## 5. Bedienung kurz

- **Start**: **Dein Mix für heute**, zuletzt gehört, zuletzt hinzugefügt, **Hör-Statistik**. **Mein Mix** unter **Playlists**, ähnliche Lieder unter **Läuft gerade › Ähnlich** (geht ohne Zusatzprogramm).
- **Titel / Alben / Interpreten / Genres / Ordner / Playlists / Übersicht**: oben wischen oder antippen.
- Lied antippen = abspielen. **Lange drücken** = Menü (Warteschlange, Favorit, Playlist, ähnliche Lieder).
- 🎤 oben = **Sprachsuche**: antippen und Titel, Interpret oder Album sagen. Tippen geht im Suchfeld unter **Titel**, **Alben** usw. Unten die Wiedergabeleiste antippen = großer Player mit Signalweg, Warteschlange, Liedtext und ähnlichen Liedern.
- **Schnell durch lange Listen:** kurz scrollen, dann erscheint rechts die Buchstabenleiste **A–Z**. Finger darauf halten und ziehen: Purebit springt von Buchstabe zu Buchstabe. Bei Sortierung nach **Qualität** oder **Speicherort** (Knöpfe „↓ …“ oben) gibt es stattdessen einen Griff zum Ziehen.
- **Einstellungen** (Zahnrad): Anzeigegröße, Lautstärke angleichen, USB-DAC, AudioMuse, Updates.
- **Weitergeben:** Einstellungen › **Purebit teilen** – Link senden oder den QR-Code scannen lassen (auch vom Fernseher).

---

### Ein Gerät vom anderen aus steuern

Läuft Musik z. B. auf dem Fire TV, kannst du sie vom Handy oder Tablet aus steuern (und umgekehrt).
Beide Geräte müssen mit **demselben Jellyfin-Konto** angemeldet sein und Purebit ab Version 0.35 haben. Sie müssen nicht im selben WLAN sein.

- Auf dem anderen Gerät erscheint unten ein Balken: „*Lied* läuft auf *Gerät*“. **Steuern** antippen.
- Dann gilt alles für das andere Gerät: Pause, Weiter, Suchleiste, Zufall, Wiederholen, Lautstärke, Warteschlange, Einschlaf-Timer. Auch ein neues Lied antippen spielt dort.
- Schickst du Musik auf ein anderes Gerät mit Purebit oder holst sie zurück, kommen Wiederholen, Radio und Einschlaf-Timer mit.
- **Herz** und **Zu Playlist hinzufügen** gehen für das laufende Lied wie gewohnt; Liedtext und Signalweg siehst du auch.
- **Lautstärke:** Auf Handys und Tablets ändert sich die normale Lautstärke des Geräts, wie mit seinen Tasten. Der Fire TV spielt immer mit 100 %;
  lauter und leiser geht dort nur am Verstärker oder Fernseher, mit deren Fernbedienung oder der des Fire TV.
- **Hierher holen** = die Musik geht auf diesem Gerät an derselben Stelle weiter. **Nicht mehr steuern** / **Beenden** = sie läuft dort einfach weiter.
- Andersherum: im großen Player auf das **Cast-Symbol** tippen und ein Gerät wählen, dann spielt die Musik dort weiter, in derselben Reihenfolge.
- Ältere Purebit-Versionen und andere Jellyfin-Apps gehen auch, aber ohne Warteschlange, Zufall und Wiederholen.
- Nicht gewünscht? **Einstellungen › Von anderen Geräten steuern lassen** ausschalten. Andere Jellyfin-Benutzer können deine Geräte nicht steuern, außer der Verwalter des Servers.

### Dein Mix, deine Statistik und was Purebit lernt

- **Dein Mix für heute** (Start): 50 Lieder aus deinen Hörgewohnheiten, jeden Tag andere. **Liste** zeigt alle, dort kannst du sie als Playlist speichern.
- **Purebit lernt beim Hören:** In den ersten 30 Sekunden weitergeschaltet = weniger interessant. Über 2 Minuten gehört (bei kurzen Liedern das meiste davon) = interessant.
  Wechselt ein Lied mittendrin zum Verstärker oder auf ein anderes Gerät mit Purebit, zählt es trotzdem nur einmal.
  Ein Lied, das du **gesucht** und dann gehört hast, zählt dreifach und bleibt viel länger interessant. Gesucht heißt: aus den Treffern gestartet, auch über ein Album oder einen Interpreten aus den Treffern. Alles andere verblasst langsam über Monate.
  Einmal weiterschalten zählt nur wenig, schnelles Durchschalten beim Suchen gar nicht. Dein Mix nimmt mehr von dem, was du magst.
  Was du mit **♥** magst, bleibt immer interessant: Weiterschalten hat darauf keinen Einfluss. Ein Like für ein **Album** oder eine **Playlist** gibt allen Liedern darin ein ♥.
  Nimmst du es zurück, verschwinden nur diese ♥; die du einzeln vergeben hast, bleiben.
  Andere mehrmals weitergeschaltete Lieder kommen eine Zeit lang weder im Mix noch im Radio. Die Bibliothek bleibt unverändert.
- **Hör-Statistik** (Start): Stunden, Lieder und Interpreten für 30 Tage, ein Jahr (mit Rückblick) oder alles. Ganz unten steht, **was Purebit gelernt hat**.
  Dort kannst du das Lernen ausschalten oder alles vergessen lassen. Gespeichert ist es in deinem Jellyfin-Konto: Es gilt für alle deine Geräte und ist nach einer Neuinstallation wieder da. Jeder Benutzer hat sein eigenes.
  Monate und Jahre brauchen das Jellyfin-Plugin **„Playback Reporting“** und ein Administrator-Konto, sonst zeigt Purebit die Abspielzahlen von Jellyfin.
- **Interpret öffnen:** Foto, Text und ähnliche Interpreten aus deiner Bibliothek, soweit Jellyfin sie kennt. Im Bildschirmschoner des Fire TV wechselt das Foto mit dem Cover.

### Ähnliche Lieder nach Klang

Unter **Playlists › Klang lernen** auf **Starten** tippen: Purebit hört von jedem Lied zweimal 12 Sekunden auf dem Gerät an
und findet danach Lieder, die ähnlich klingen. Vorher und zum Auffüllen nimmt es das gleiche Genre.

- Das geht nur im WLAN und dauert bei großen Bibliotheken lange: rund 2.000 Lieder pro Stunde, je nach Gerät. Pause geht jederzeit.
- Ab ungefähr 300 gelernten Liedern wird der Klang benutzt. Es wird mit jedem Lied besser.
- Konnten Lieder nicht angehört werden, steht dort, wie viele. **Alle neu anhören** oder **Auswählen** versucht es noch einmal; ohne Tipp bleibt es, wie es ist.
- Ist die Musik-Freigabe eingerichtet, liegt das Ergebnis dort als kleine Datei und gilt für alle deine Geräte.
- Hat dein Server AudioMuse, bietet Purebit „Klang lernen“ nicht an und nimmt dessen Analyse. Lief es schon, hört es auf; was schon gelernt ist, bleibt.

### Lieder prüfen, umbenennen und aufräumen

- **Prüfen:** Lied oder Album gedrückt halten › **Mit Shazam prüfen**. Die ganze Bibliothek startest du im Reiter **Prüfen**.
  Shazam erlaubt nur ungefähr 100 Anfragen pro Stunde, eine große Bibliothek dauert also Tage. Pause geht jederzeit.
- **Freigabe einrichten** (nur zum Ändern nötig): Einstellungen › **Musik-Freigabe (SMB)**, z. B. `192.168.1.10/Musik`,
  dazu Benutzer und Passwort mit Schreibrecht. Geht mit Unraid, CasaOS, Synology, Windows und jedem Samba.
- **Umbenennen** ändert Dateiname und Tags. **Rückgängig** steht unter **Erledigt**.
  Kommt „Datei nicht gefunden, Bibliothek aktualisieren“, wurde die Datei verschoben oder umbenannt: Bibliothek in Jellyfin aktualisieren, dann in Purebit oben auf ⟳ tippen.
- **Doppelt** zeigt gleiche Lieder in mehreren Dateien, die beste Qualität zuerst. Die anderen kommen in den Ordner
  „Purebit aussortiert“ auf der Freigabe. Gelöscht wird nichts, unter **Aussortiert** holst du sie zurück.
  Ist eine Datei wahrscheinlich eine Live-Aufnahme und die andere nicht, steht das dabei, genauso bei einem **Remaster** neben einer anderen Fassung. Solche Lieder gelten nie als eindeutig: erst mit ▶ anhören, dann entscheiden.

Mach vorher eine Sicherung deiner Musik, wenn du viele Lieder auf einmal änderst.

## 6. Über einen DAC an den Verstärker

So kommt die Musik **digital und unverändert** vom Handy/Tablet zum Verstärker – besser als Bluetooth
(Bluetooth komprimiert immer neu) und besser als der Kopfhörer-Ausgang.

### Was man braucht

| Verstärker hat … | Das kaufen | Kabel zum Verstärker |
|---|---|---|
| **Optisch** (Toslink) oder **Koax** digital (z. B. Sony STR-DN1000) | **USB-C → Optisch/Koax-Wandler** („USB DAC mit S/PDIF-Ausgang“, z. B. von Fiio, Topping, Douk/Nobsound; ca. 20–60 €) | Toslink- oder Cinch-Digitalkabel (Koax) |
| nur **analoge** Eingänge (Cinch, AUX) | **USB-C-DAC mit Line-Ausgang** (z. B. Fiio, Topping, Apple USB-C-Kopfhöreradapter) | Klinke → 2× Cinch |

Wichtig: der Wandler muss **„USB Audio Class 2“ / „treiberlos“ / „Android kompatibel“** sein.
Bei optisch/Koax macht der Verstärker die Wandlung – dann zählt nur, dass das Signal sauber ankommt.
Der STR-DN1000 nimmt über optisch/Koax bis **96 kHz** an.

### Anschließen

1. **Zuerst den Verstärker leise drehen!**
2. Wandler/DAC per USB-C ans Handy/Tablet, Kabel in den digitalen Eingang des Verstärkers
   (beim Sony z. B. „OPTICAL“ oder „COAXIAL“ – am Verstärker diesen Eingang wählen).
3. Purebit öffnen → **Einstellungen › USB-DAC → Verstärker**: Schalter **an** (ist er von Anfang an).
   Darunter steht der erkannte DAC, z. B. *„Aktiv: USB Audio · 44,1–192 kHz · bis 24 bit · bit-perfekt möglich“*.
4. Abspielen. Im großen Player zeigt der **Signalweg** bei „Ausgang“, ob es bit-perfekt ankommt.

### Was Purebit dann macht

- Die Musik geht **nur an den DAC**, auch wenn gleichzeitig ein Bluetooth-Lautsprecher verbunden ist.
- **Android 14 und neuer:** **bit-perfekt** – jedes Lied geht in seiner eigenen Abtastrate
  (44,1 kHz bleibt 44,1 kHz) an den DAC, Android rechnet und mischt nichts.
  Andere Töne (Benachrichtigungen, Tastentöne) sind dann **stumm**, solange Purebit spielt.
- **Android 13 und älter** (z. B. das Galaxy Tab A mit Android 8.1): der Ton geht an den DAC,
  aber Android rechnet vorher auf seine feste Rate um (meist 48 kHz). Klingt trotzdem gut – nur nicht bit-perfekt.
- **Lautstärke angleichen** ist mit DAC automatisch aus (sie würde das Signal verändern).

### Lautstärke

- **Am Verstärker regeln.** Bei bit-perfekt gibt Android die volle Lautstärke weiter –
  der Lautstärkeregler am Handy wirkt dann evtl. nicht. Deshalb Schritt 1: Verstärker vorher leise.
- Ohne bit-perfekt (älteres Android): Handy-Lautstärke auf **Maximum**, sonst wird das digitale Signal leiser gerechnet.

### Musik nach Klang finden (mit AudioMuse)

Läuft auf deinem Jellyfin-Server das Plugin „AudioMuse AI“, zeigt Purebit zusätzlich:

- **Musik beschreiben** (Start und Playlists): „ruhige Musik zum Einschlafen“, „trauriges Klavier“, „harter Rock zum Sport“.
  Purebit übersetzt gängige deutsche Wörter selbst ins Englische, denn AudioMuse versteht nur Englisch. Unter dem Titel steht, wonach gesucht wurde.
  Nach einer normalen Suche unter **Titel** geht es auch mit **✨ Musik suchen, die so klingt**.
- **Song-Pfad**: ein sanfter Übergang von einem Lied zum anderen. Beim Ziel-Lied das Menü öffnen (gedrückt halten oder ≡) ›
  **Song-Pfad hierher**. Er beginnt beim laufenden Lied. Anderer Anfang: erst dort **Song-Pfad ab hier** wählen.

**Radio ab diesem Lied** (Lied-Menü oder **Läuft gerade › Ähnlich**) spielt endlos ähnliche Lieder und bleibt nah am ersten Lied.
Unter **Warteschlange** steht, dass es läuft, dort kannst du es beenden. Das Radio geht auch ohne AudioMuse, dann weniger genau.

Die Listen kannst du mit **Als Playlist speichern** behalten. Hörspiele, Kapitel und sehr kurze Stücke lässt Purebit dabei weg.

### Qualität und Pfad beim Blättern

Bleibst du mit der Fernbedienung **1 Sekunde auf einem Lied oder Album** stehen, auch auf den Kacheln der Startseite, zeigt ein kleines Fenster Qualität, Pfad auf dem Server
und den Signalweg, den das Lied an diesem Gerät nehmen würde. Bei Alben stehen dort auch die Anzahl der Titel und alle Formate. Beim Weitergehen verschwindet es.
Am Handy: Lied antippen und **Signalweg** öffnen.

### Fire TV

Der Fire TV hängt per HDMI schon am Verstärker – ein DAC bringt dort nichts.
Normal rechnet Fire TV alle Musik auf 48 kHz um. Ohne Umrechnung geht es mit **Einstellungen › HDMI direkt zum Verstärker**
(geprüft mit dem Fire TV Stick 4K Max). Unter dem Schalter steht, ob dein Verstärker es annimmt. Wenn nicht: Verstärker einschalten,
in den Fire-TV-Einstellungen unter Audio den **Surround-Sound** auf Automatisch oder Beste Qualität stellen und Purebit neu öffnen.
Ausprobieren geht auch ohne Bestätigung, dann zählt die Anzeige am Verstärker.


- Jedes Lied kommt in seiner eigenen Abtastrate an, CD-Musik also mit **16 bit / 44,1 kHz**. 24-bit-Dateien werden auf 16 bit gekürzt.
- Der Verstärker zeigt **5.1** oder „Multichannel PCM“ an. Die Musik kommt nur vorne links und rechts, die anderen Kanäle bleiben leer.
- Beim Wechsel der Abtastrate schaltet der Verstärker um, der Liedanfang kann dann kurz fehlen.
- **HDMI kurz weg** (Verstärker oder Fernseher schaltet um): Purebit wartet und spielt an derselben Stelle weiter,
  sobald HDMI seit 3 Sekunden wieder da ist. Dauert es länger als eine Minute, bleibt es bei Pause.
  Bleibt der Player danach hängen, startet ihn Purebit nach einigen Sekunden von selbst neu.
- Überblenden und Lautstärkeangleichung sind dabei aus.

### Ohne Kabel: Streamer oder Verstärker mit DLNA

Viele neuere Verstärker, Netzwerk-Lautsprecher und Streamer (z. B. WiiM) können **DLNA/UPnP**. Dann geht es ohne Kabel am Handy:

1. Gerät ins gleiche WLAN bringen und einschalten. Ein Streamer kommt per Optisch oder Koax an den Verstärker.
2. In Purebit ein Lied abspielen, dann im großen Player auf **Abspielen auf …** › **🔊 Name · DLNA**.
3. Warteschlange, Lautstärketasten, Sperrbildschirm und Einschlaf-Timer funktionieren wie sonst.
   Mit **Abspielen auf … › Zurück auf dieses Gerät** spielt wieder das Handy.

Das Gerät holt sich die **Originaldatei direkt vom Jellyfin-Server**, also verlustfrei. Nur was es nicht kann, wandelt der Server um
(der **Signalweg** zeigt es). Für unveränderten Klang am Streamer: Equalizer und Lautstärkeangleichung aus,
feste Ausgangslautstärke, und höchstens die Abtastrate, die der Verstärker annimmt.

- Das Handy muss im WLAN bleiben, es gibt die nächsten Lieder weiter.
- **Server-Adresse:** Purebit sucht deinen Jellyfin im WLAN und gibt dem Gerät diese Adresse, auch wenn du über ein VPN (z. B. Tailscale) angemeldet bist.
  Steht der Server **in einem anderen Haus**, reicht dein Handy die Originaldatei unverändert an das Gerät weiter. Das VPN muss dann anbleiben.
- Purebit ändert die Lautstärke des Geräts nur, wenn du sie verstellst, nie von selbst.
- **Lautstärke-Grenze:** Lauter als „Höchstens …“ unter dem Regler stellt Purebit das Gerät nicht, auch nicht aus Versehen. **Ändern** geht mit einem Tipp darauf.
- **Yamaha mit MusicCast:** Purebit zeigt die echte Lautstärke in dB und im Signalweg, was der Verstärker am Klang ändert.
  **Pure Direct** schaltet es erst ein, wenn du die Rückfrage bestätigst. Holst du die Musik zurück, fragt Purebit, ob der vorherige Eingang (z. B. AV5) wieder eingestellt werden soll.
- Manche Geräte antworten langsam und erscheinen erst nach 10–20 Sekunden in der Liste.
- *Gerät wird nicht gefunden:* gleiches WLAN? Kein Gast-WLAN? Bei manchen Geräten muss DLNA erst eingeschaltet werden.

### Wenn es nicht klappt

- *„Kein USB-DAC angeschlossen“*: anderes USB-C-Kabel/Adapter probieren; manche Wandler brauchen ein
  USB-C-auf-USB-C-Kabel mit Daten (reine Ladekabel gehen nicht).
- Kein Ton am Verstärker: richtigen Eingang gewählt? Leuchtet das optische Kabel rot am Ende?
- *„USB-DAC kann 192 kHz nicht bit-perfekt“*: die Datei hat eine Rate, die der DAC nicht kann –
  Android rechnet um, es spielt trotzdem.
- Knackser beim Liedwechsel mit verschiedener Rate (44,1 ↔ 48 kHz) sind normal: der DAC schaltet um.

---

[Datenschutzerklärung](DATENSCHUTZ.md)

## 7. Freie Software in Purebit

- [YAMNet](https://github.com/tensorflow/models/tree/master/research/audioset/yamnet) (Google; für Purebit verkleinert), LiteRT, AndroidX Media3,
  Jetpack Compose, Kotlin, OkHttp, ZXing und smbj: [Apache-Lizenz 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- [Bouncy Castle](https://www.bouncycastle.org/about/license/): MIT-Lizenz
- [TagLib](https://taglib.org/): [MPL 1.1](https://www.mozilla.org/MPL/1.1/)

Purebit gehört nicht zu Jellyfin, Shazam oder Apple.
