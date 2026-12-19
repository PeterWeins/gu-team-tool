# GU-Team-Tool

Arbeitswerkzeug für das Team Gemeinsames Lernen (GU-Team) der Kupferstädter Gesamtschule Stolberg (KUGESA).

Konzept & Design: P. Weins · realisiert mit Claude (Anthropic) · ©w1pet

Stand dieser Notiz: 19.12.2026 · Version 8.1.1

---

## Was das Tool macht

- Team: Mitglieder, Rollen, Fachrichtungen, Zuordnung zu den Jahrgängen 5–10
- Förderplankonferenzen: Checklisten und Termine
- Jahresplanung nach Monaten
- Inklusionspauschale
- Teamsitzungen: Themenspeicher, Tagesordnung, Protokolle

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

Empfehlung für das Team: Eine Person führt den Stand. Sie exportiert ihn nach jeder Sitzung und legt die Datei in Teams unter „Dateien“ ab. Die anderen importieren sie bei Bedarf.

Vor jedem größeren Schritt (neue Version, Umzug, Schuljahreswechsel) exportieren.

## Themen für die Teamsitzung einreichen

- Jede*r trägt Themen unter **Teamsitzungen → Themenspeicher** ein. Neue Themen sind zunächst „noch nicht eingereicht“.
- **Meine Themen einreichen** lädt eine kleine Datei herunter (`GU-Themen_Kürzel_Datum.json`). Sie gehört in den Ordner **GU-Team Themen-Eingang**.
- Die Sitzungsleitung wählt **Eingereichte Themen einlesen** und markiert alle Dateien im Ordner auf einmal. Neue Themen kommen in den Themenspeicher, schon bekannte werden übersprungen.
- Vor dem Import eines Gesamtstands zuerst die eigenen Themen einreichen, sonst gehen sie verloren. Das Tool warnt davor.

## Neue Version einspielen

1. Alle exportieren vorsorglich ihren Stand.
2. Die neue Datei in `index.html` umbenennen.
3. In diesem Repository die alte `index.html` ersetzen (Add file → Upload files) und speichern (Commit).
4. Nach ein bis zwei Minuten ist die neue Version online. Die Daten in den Browsern bleiben erhalten, solange die Adresse gleich bleibt.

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
