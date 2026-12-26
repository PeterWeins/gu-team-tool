# GU-Team-Tool

Arbeitswerkzeug für das Team Gemeinsames Lernen (GU-Team) der Kupferstädter Gesamtschule Stolberg (KUGESA).

Konzept & Design: P. Weins · realisiert mit Claude (Anthropic) · ©w1pet

Stand dieser Notiz: 26.12.2026 · Version 8.2

---

## Was das Tool macht

- Team: Mitglieder, Rollen, Fachrichtungen, Zuordnung zu den Jahrgängen 5–10
- Förderplankonferenzen: Checklisten und Termine
- Jahresplanung nach Monaten
- Teamsitzungen: Themenspeicher, Tagesordnung, Protokoll-Archiv, Protokoll als Word-Datei
- Inklusionspauschale (Menüpunkt „Pauschale“): Wünsche, Budget, Haushaltsjahre, Bestellmail vorbereiten

Das Tool besteht aus **einer einzigen Datei** (`index.html`). Es braucht keinen Server, keine Installation und keine Anmeldung. Es ruft keine fremden Server auf, auch die Schrift ist in die Datei eingebettet.

## Wo die Daten liegen

Alle Eingaben speichert der Browser der jeweiligen Person (localStorage). Das Tool sendet nichts nach außen.

Daraus folgt:

- Jede Person hat ihren eigenen Stand. Es gibt keinen automatischen gemeinsamen Stand.
- Wer den Browserverlauf samt Website-Daten löscht, löscht auch die Eingaben.
- Die Daten gehören zur **Adresse**, unter der das Tool geöffnet wird. Unter einer anderen Adresse ist das Tool leer.
- Für Schüler*innen nur Kürzel verwenden, keine vollen Namen.

## Nutzung

- Im Browser: die Adresse dieses Tools öffnen.
- In Microsoft Teams: im Kanal des GU-Teams oben auf **+** → **Website** → Name „GU-Team-Tool“ → Adresse einfügen.

## Datenstand sichern und teilen

In den **Einstellungen** des Tools, Abschnitt **Cloud-Synchronisation**:

- **Lokalen Stand als JSON exportieren** speichert alles in einer Datei.
- **JSON importieren** lädt so eine Datei wieder ein.

Der Gesamtstand heißt `GU-Team-Stand_JJJJ-MM-TT_HHMM_KÜRZEL.json` und liegt im Ordner **GU-Team**. Beim Import zeigt das Tool, von wann und von wem die Datei ist, und warnt, wenn sie älter ist als der letzte Stand im eigenen Browser.

War es die falsche Datei: **Stand vor dem letzten Einlesen zurückholen** im selben Abschnitt. Der vorige Stand bleibt dafür bis zu 30 Tage im Browser.

**Staffelstab für alle, die schreiben** (Peter Weins, Schulleitung, Vertretung, Protokollführung):

1. Vorher die neueste Datei aus „GU-Team“ importieren.
2. Änderungen machen.
3. Exportieren und die Datei nach „GU-Team“ legen.
4. Die ältere Datei nach „GU-Team/Archiv“ verschieben.

In „GU-Team“ liegt so immer genau eine Datei. Alle anderen importieren nur.

Tipp: In Safari unter Einstellungen → Allgemein → „Speicherort für Downloads“ die Option „Bei jedem Download nachfragen“ wählen, dann lässt sich direkt in den OneDrive-Ordner speichern.

Vor jedem größeren Schritt (neue Version, Umzug, Schuljahreswechsel) exportieren.

## Themen für die Teamsitzung einreichen

- Jede*r trägt Themen unter **Teamsitzungen → Themenspeicher** ein. Neue Themen sind zunächst „noch nicht eingereicht“.
- **Meine Themen einreichen** lädt eine kleine Datei herunter (`GU-Themen_Kürzel_Datum.json`). Sie gehört in den Ordner **GU-Team Themen-Eingang**.
- Die Sitzungsleitung wählt **Eingereichte Themen einlesen** und markiert alle Dateien im Ordner auf einmal. Neue Themen kommen in den Themenspeicher, schon bekannte werden übersprungen.
- Vor dem Import eines Gesamtstands zuerst die eigenen Themen einreichen, sonst gehen sie verloren. Das Tool warnt davor.

## Teamsitzung abschließen

- **Sitzung abschließen** legt das vollständige Protokoll ins Archiv. Nicht abgehakte Punkte gehen mit dem Vermerk „offen aus Sitzung vom …“ zurück in den Themenspeicher.
- Im Protokoll-Archiv lädt **Protokoll als Word** die Datei `GU-Protokoll_JJJJ-MM-TT.docx` herunter. In den Teams-Ordner legt ihr sie selbst.

## Schuljahr zurückstellen

Wurde das Schuljahr versehentlich gewechselt: **Einstellungen → Schuljahreswechsel**. Dort lässt sich der letzte Wechsel rückgängig machen oder das Schuljahr zurückstellen.

## Neue Version einspielen

1. Alle exportieren vorsorglich ihren Stand.
2. Die neue Datei in `index.html` umbenennen.
3. In diesem Repository die alte `index.html` ersetzen (Add file → Upload files) und speichern (Commit).
4. Nach ein bis zwei Minuten ist die neue Version online. Die Daten in den Browsern bleiben erhalten, solange die Adresse gleich bleibt.

Danach laden alle die Seite einmal neu. Bis dahin arbeitet ein offenes Fenster mit der alten Version weiter.

## Neu in 8.2

- Zwei offene Fenster überschreiben sich nicht mehr.
- Angefangene Notizen, Aufgaben und Themen bleiben stehen, wenn man anderswo etwas abhakt.
- Das Zusammenführen über SharePoint erfasst alle Bereiche.
- Eine beschädigte Stand-Datei legt das Tool nicht mehr lahm.
- Entschiedene AO-SF-Verfahren gelten nicht mehr als überfällig; Sitzungen fallen nicht mehr auf Feiertage.
- Gestaltung nach „Ein Licht“: Erhaben heißt bedienbar, eingedrückt heißt gewählt.

## Umzug an eine andere Adresse

Zum Beispiel vom Konto PeterWeins in eine GitHub-Organisation der Schule. Dabei ändert sich die Adresse des Tools (`…github.io/…`). Deshalb:

1. Alle exportieren ihren Stand **vor** dem Umzug.
2. Repository übertragen (Settings → Transfer) und unter Settings → Pages die Veröffentlichung prüfen.
3. Alle öffnen die **neue** Adresse und importieren ihren Stand.
4. Den Teams-Reiter auf die neue Adresse umstellen.

## Verantwortung

| Aufgabe | Zuständig |
|---|---|
| Repository verwalten | Peter Weins; nach Übergabe: Schulleitung und Schul-IT (mindestens zwei Personen) |
| Fachliche Pflege | GU-Team |
| Datenschutz | Datenschutzbeauftragte*r der Schule |

## Lizenz

MIT-Lizenz, siehe `LICENSE`. Die Schule und alle anderen dürfen das Tool dauerhaft nutzen, verändern und weitergeben, wenn der Urheberhinweis erhalten bleibt. Der Name „Le.pApP“ ist von der Lizenz nicht erfasst.
