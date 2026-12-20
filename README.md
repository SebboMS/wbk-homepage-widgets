# WBK Homepage-Widgets

Widgets für die Homepage des Weiterbildungskollegs Münster (wbk.ms). Jede Datei ist ein
eigenständiger HTML-Fragment-Widget (Style + Markup + Script), der per Loader-Snippet
live von GitHub in WordPress eingebunden wird. Änderungen hier landen nach dem Push
automatisch auf der Homepage – kein manuelles Copy-Paste in WordPress mehr nötig.

## Enthaltene Widgets

- `aufnahmeberatung-widget.html` – "Finde deine Beratungssprechstunde"-Assistent
  (Aufnahmeberatung, Sprechstunden, Ferienmodus).

## Einbindung in WordPress

Einmalig im "Benutzerdefiniertes HTML"-Block auf der Homepage folgenden Loader
einfügen (Datei- und Widget-Namen ggf. anpassen):

```html
<div id="wbk-remote-widget">Lädt …</div>
<script>
(function () {
  var target = document.getElementById('wbk-remote-widget');
  var url = 'https://raw.githubusercontent.com/SebboMS/wbk-homepage-widgets/main/aufnahmeberatung-widget.html'
    + '?v=' + Date.now(); // Cache-Busting, damit Änderungen sofort sichtbar sind

  fetch(url)
    .then(function (r) { if (!r.ok) throw new Error(r.status); return r.text(); })
    .then(function (html) {
      target.innerHTML = html;
      // <script>-Tags werden von innerHTML nicht ausgeführt -> manuell ersetzen
      target.querySelectorAll('script').forEach(function (old) {
        var s = document.createElement('script');
        if (old.src) { s.src = old.src; } else { s.textContent = old.textContent; }
        old.parentNode.replaceChild(s, old);
      });
    })
    .catch(function () {
      target.innerHTML = '<p style="font-size:14px;color:#666;">Aktuell nicht verfügbar. '
        + 'Infos zur Aufnahmeberatung unter <a href="https://wbk.ms">wbk.ms</a>.</p>';
    });
})();
</script>
```

Danach genügt es, die Widget-Datei hier im Repo zu ändern und zu pushen – die
Homepage lädt bei jedem Seitenaufruf den Stand, den GitHub gerade ausliefert.

**Verzögerung bis zu ~5 Minuten:** `raw.githubusercontent.com` speichert die Datei je
CDN-Server zwischen (`cache-control: max-age=300`). Das `?v=`-Cache-Busting im Loader hilft
dagegen nicht. Nach einem Push liefern einzelne Server noch einige Minuten die alte Fassung,
auch nach Neuladen und auf anderen Geräten (beobachtet 08.10.2026: Push 08:46, im Browser
bis 08:50 alt, ab 08:50:33 neu). Erst nach 5 Minuten auf der Homepage nachsehen.

## Datendatei für die neue Homepage (seit 10.11.2026)

Die Sprechzeiten pflegst du weiter nur hier im Widget. Beim Commit schreibt `daten.py` daraus `sprechzeiten.json`:
regelmäßige Sprechzeiten (Münster mit der Sprechstunde für Geflüchtete, Rheine mit Buchungslink), Semester, Ausfälle
(`ausfaelle` mit Zeitfenster, Art und Hinweistext), Ferienhinweise (`ferienBanner`) und die Sommerpause. Die neue
Homepage (Repo `SebboMS/wbk-homepage`, Entwurf auf wbkneu.wbk.ms) lädt sie vom eigenen Server: Das
Verwaltungsportal legt die Datei stündlich dorthin. Die Homepage zeigt Sprechzeiten, Ausfälle und Ferien in ihrer
eigenen Gestaltung. Klappt das Laden nicht, zeigt sie ihre feste Liste. Eine Reserve direkt von GitHub gibt es seit
13.11.2026 nicht mehr, weil die Datenschutzerklärung der Homepage „keine fremden Dienste“ zusagt.

- Die Datei nie von Hand ändern; sie entsteht im pre-commit-Hook (`.githooks/pre-commit`: erst `pruefen.py`, dann
  `daten.py`, dann `git add sprechzeiten.json`). Von Hand: `python3 daten.py`, Abgleich: `python3 daten.py --pruefen`.
- Gelesen wird aus dem Endscreen `wbk-alg-ms` (Zeile „Zeiten“, markierbare Zeilen `wbk-alg-ms-xx-line`),
  `wbk-flu` (Geflüchtete), `wbk-alg-rh` (Rheine), den Hinweis-Boxen (`nw-text`), den Bannern (`db-text`) und den
  Listen `ausfaelle` und `ferienBanner` im Script. Wird eine dieser Stellen umgebaut, bricht `daten.py` mit einer
  Meldung ab und der Commit geht nicht durch, bis das Skript angepasst ist.
- Ein Ausfall nennt auf der Homepage die Person über die `lineIds` (`wbk-alg-ms-xx-line`). Ohne Hinweis-Box
  (`line-hidden`) verschwindet die Zeile dort einfach, wie im Widget.
- Verzögerung: bis zu einer Stunde, bis das Verwaltungsportal die neue Datei auf den Server der Homepage legt.
- **Reine Hinweise (seit 20.12.2026):** Einträge in `ausfaelle` mit `"art": "hinweis"` und leerem `betrifft` sperren
  keinen Termin; die Homepage zeigt nur den Text über den Sprechzeiten. `daten.py` erzeugt sie aus den Termin-Bannern
  (`terminBanner`, z. B. Info- und Beratungsabend) und aus `zeigenAb` der Ferien-Banner (Ferienhinweis vor dem
  Ferienbeginn). So geht es ohne Änderung am Homepage-Skript (dessen Prüfsumme steht in der CSP der `.htaccess`).

Warum so und nicht umgekehrt: Das Widget läuft live auf wbk.ms. Es aus einer Datendatei aufzubauen, hätte es
umgebaut; so bleibt es unverändert, und die Homepage folgt ihm. Eine Datenbank (Martins MySQL) wäre erst nötig, wenn
mehrere Personen über ein Formular eintragen sollen; die Homepage könnte dann dieselbe Datei von dort lesen.

## Update-Workflow

1. Widget-HTML hier im Repo anpassen.
2. Commit + Push auf `main` (der Hook schreibt `sprechzeiten.json`).
3. Seit dem 01.12.2026 läuft auf wbk.ms die neue Homepage; die alte WordPress-Seite mit dem Widget
   (`/was-zeichnet-uns-aus/`) leitet auf `https://wbk.ms/#beratung` um. Sichtbar wird eine Änderung also nur über die
   Datendatei: nach bis zu einer Stunde `https://wbk.ms/sprechzeiten.json` und den Abschnitt Beratung der Startseite
   prüfen. Vorher lokal testen: Startseite aus dem AG-Repo mit der neuen Datei servieren und mit `?jetzt=2026-12-21T10:30`
   die Zeitpunkte durchgehen.

## Ferienmodus: vor den Sommerferien anpassen

Zwischen `holidayFrom` und `holidayUntil` zeigt das Widget statt des Frage-Assistenten den
Screen `wbk-holiday` (Ferien-Hinweise). Der Screen bleibt das Jahr über stehen, seine Inhalte
sind aber jahresspezifisch. **Stand der Angaben: Sommer 2026** — vor den nächsten Sommerferien
diese Stellen durchgehen:

**Im Markup (Screen `wbk-holiday`)**

| Stelle | Was aktualisiert werden muss |
| --- | --- |
| Karte `hc-pause` | Ende der Anmeldephase (zuletzt 15. Juli 2026) und NRW-Ferienzeitraum (zuletzt 20. Juli – 1. September 2026) |
| `wbk-holiday-nachreichen` | Sondersprechstunde zum Nachreichen: Termin, Beratungsperson, Raum. War 2026 ein einmaliger Mittwochstermin — gibt es sie nicht wieder, den ganzen Block löschen |
| `wbk-newtimes-soon` | Semester, für das dann angemeldet wird (zuletzt: Sommersemester 2027, Start Februar 2027) |
| `wbk-newtimes` | Startdatum der neuen Sprechzeiten, die Sprechzeiten selbst (Münster + Rheine) und wieder die Semesterangabe |

**Im Script**

| Variable | Bedeutung |
| --- | --- |
| `holidayFrom` / `holidayUntil` | Zeitfenster des Ferienmodus (zuletzt 16. Juli – 1. September 2026) |
| `newtimesFrom` | Ab wann statt „Termine folgen" die konkreten neuen Sprechzeiten stehen (zuletzt 1. August 2026) |
| `nachreichenHideAfter` | Ab wann die Sondersprechstunde ausgeblendet wird (zuletzt 27. August 2026) |
| Überschrift + Intro | Werden im Ferienmodus per Script überschrieben (`wbk-heading`, `wbk-intro`) |

**Monate sind 0-basiert** — `new Date(2027, 6, 15)` ist der 15. Juli 2027.

Ändern sich dabei die Sprechzeiten, stehen sie an **drei** Stellen: in `wbk-newtimes`, im Endscreen
`wbk-alg-ms` (Zeile „Zeiten") und im Endscreen `wbk-beg-ms` (Schritt 1). Alle drei anpassen.

Zum Schuljahresstart ist außerdem meist ein Banner sinnvoll, dass in der ersten Schulwoche noch
keine Beratung stattfindet — Vorlage dafür im Abschnitt oben.

## Info-Banner oben (Gerüst)

Für Hinweise, die über dem gesamten Widget stehen (z. B. „Beratung startet erst ab …"), gibt es
das CSS-Gerüst `.deadline-banner`. Es ist bewusst ohne Beispiel im Markup, damit keine
abgelaufenen Termine in der Datei liegen bleiben. Zum Einsetzen direkt nach dem `<p id="wbk-intro">`:

```html
<div id="wbk-startinfo" class="deadline-banner">
  <span class="db-icon">&#128197;</span>
  <span class="db-text">Text mit <strong>hervorgehobenem Termin</strong>.</span>
</div>
```

Dazu im Script ein Zeitfenster ergänzen (`if (now >= von && now < bis) { …style.display = 'flex'; }`)
und beides nach Ablauf wieder entfernen.

**Termin-Banner** (Veranstaltungen) laufen über dieselbe Klasse mit eigenem Script-Array `terminBanner`
(`id`, `von`, `bis`), das wie `ferienBanner` abgearbeitet wird. Sie stehen im Markup **vor** den
Ferien-Bannern, damit die Veranstaltung oben steht, wenn beide zugleich sichtbar sind. `daten.py` liest
sie seit 20.12.2026 als reine Hinweise (siehe „Datendatei“), die Homepage zeigt sie im selben Zeitfenster über den
Sprechzeiten (Sebastian: der Abend gehört auch zu den Beratungszeiten). Uhrzeiten im Text als „18.00 Uhr“ schreiben, sonst
blockiert `pruefen.py` („ab 18 Uhr“ gilt dort als unvollständige Uhrzeit).

**Aktuell (Stand 12.11.2026):** `wbk-infoabend-2701`, Info- und Beratungsabend Do 14.01.2027 ab 18.00 Uhr
in Münster (Terminplan WS 2026/27, dort „Informations- und Anmeldesprechstunde (Aufnahmeberatung)“).
Sichtbar ab 12.11.2026 bis einschließlich 14.01.2027. Text durch den Humanizer; „ohne Termin“ bewusst
weggelassen, weil nicht bestätigt. Geprüft per headless Chrome an 12.11., 22.12. 18.30 (zusammen mit
dem Weihnachtsbanner), 07.01., 14.01. 23.59 (an), 15.01. 00.00 (aus). Danach Banner und Eintrag entfernen.

**Ferienhinweise** (keine Sprechstunden in den Ferien) laufen über dieses Banner, nicht über
`ausfaelle`: Es steht über allen Screens und gilt damit für Münster, Rheine und die Sprechstunde
für Geflüchtete zugleich. Je Ferien ein eigenes Banner (`id`) plus ein Eintrag im Script-Array
`ferienBanner` (`id`, `zeigenAb`, `von`, `bis`). `von` ist das **Ende der letzten Sprechstunde vor den
Ferien**: Ab da sperrt die Homepage alle Termine und zeigt kein „heute“ mehr. `bis` ist der Beginn des
ersten Tages mit Sprechstunde danach. `zeigenAb` (seit 20.12.2026) zeigt den Hinweis schon vorher, ohne
die letzten Sprechstunden zu sperren. Anlass: Sebastian, 20.12.2026: Ohne Hinweis sah es aus, als fände
am Freitag in den Ferien noch Beratung statt. Damit ist die frühere Regel (15.10.2026: Hinweis erst ab
dem Ende der letzten Sprechstunde, sonst stehe er im Weg) aufgehoben; der Hinweis nennt die Ferientage und
stört die Termine davor nicht. **`zeigenAb` liegt zwei Wochen vor dem ersten Ferientag** (Sebastian, 20.12.2026),
z. B. erster Ferientag Mi 23.12.2026 → `zeigenAb: new Date(2026, 11, 9)` (bei Weihnachten 2026 kam die Regel zu
spät, dort steht der 20.12.).
Im Text die Werktage der Ferien nennen und den ersten Tag mit regulären Sprechzeiten. Ferientermine aus
`unterrichtsplanung/semester-*.md` (Abschnitt „Rahmentermine“) im WBK-Ordner.

**Aktueller Eintrag (Stand 20.12.2026):** `wbk-weihnachtsferien`, Ferien Mi 23.12.2026–Mi 06.01.2027,
Text „23. Dezember 2026 bis 6. Januar 2027“, ab Do 7. Januar. `zeigenAb` 20.12.2026 (sofort), `von` Mo
21.12.2026, 11.30 Uhr (Ende der Montags-Sprechstunde; die Dienstags-Sprechstunde am 22.12. fällt aus),
`bis` 07.01.2027. Geprüft mit der Startseite aus dem AG-Repo und `?jetzt=` an 20.12. 12.00, 21.12. 10.30
(„Jetzt geöffnet“), 21.12. 12.00 und 22.12. 19.00 (nächste Sprechstunde 7. Januar), 07.01. (aus). Der
Herbstferien-Eintrag ist gelöscht.

Nach Ablauf Banner und Array-Eintrag per Klartext-Ersetzung entfernen.

## Datumsgesteuerte Ausfall- und Änderungs-Hinweise

Kurzfristige Abweichungen bei den Sprechzeiten (Ausfall, Vertretung, verkürzte Sprechstunde)
werden **nicht** in die Sprechzeiten-Zeilen eingerechnet, sondern als eigene Hinweis-Box über
der Beratungskarte eingeblendet — automatisch nur in einem festgelegten Zeitfenster. So kann
der Hinweis mit Vorlauf eingebaut werden und verschwindet danach ohne weiteres Zutun.

So wird ein Hinweis ergänzt:

1. In **jedes** betroffene Endscreen (z. B. `wbk-alg-ms` *und* `wbk-beg-ms` — dort stehen die
   Münsteraner Sprechzeiten doppelt) eine Box `<div id="…" class="notice-warn">` direkt vor
   `<div class="card">` einsetzen.
2. Die betroffene Sprechzeit-Zeile in ein `<span id="…">` klammern, damit sie markiert werden kann.
3. Im Script unten einen Eintrag im Array `ausfaelle` ergänzen:
   - `noticeIds` – ids der Hinweis-Boxen
   - `lineIds` – (optional) ids der markierten Zeilen
   - `lineClass` – `line-cancelled` (durchgestrichen, fällt aus), `line-hidden` (ganz
     ausgeblendet, entfällt ohne Hinweis; dann keine Hinweis-Box nötig) oder `line-changed`
     (gelb hinterlegt, findet geändert statt)
   - `textSwaps` – (optional) `[{ id, text }]`: ersetzt im Zeitfenster den Text einzelner
     Elemente. Damit steht in der Sprechzeit-Zeile direkt die geänderte Uhrzeit. Dafür ist die
     Endzeit in ein eigenes `<span>` gefasst (`wbk-alg-ms-ns-end`, `wbk-beg-ms-ns-end`) —
     bei anderen Zeilen ebenso vorgehen.
   - `showFrom` / `hideAfter` – Zeitfenster `[showFrom .. hideAfter)`; **Monate sind 0-basiert**
     (`new Date(2026, 8, 18)` = 18. September 2026)

Abgelaufene Einträge samt ihrer Hinweis-Boxen wieder löschen, damit die Datei nicht zuwächst.
Beim Löschen auch die `id`-Spans um die Zeilen (`…-line`, `…-end`) wieder auflösen, und zwar
**per Klartext-Ersetzung, nicht per Regex**.

### Automatische Prüfung vor jedem Commit (`pruefen.py`)

Anlass: Am 06.10.2026 hat eine Regex-Ersetzung beim Auflösen dieser Spans die Sprechzeit von
Nicole Schneider zerstört (`\1` direkt vor einer Ziffer, `\114.30`, wurde als Oktal-Escape
gelesen). Im Widget stand zwei Tage „.30 Uhr" mit einem unsichtbaren Steuerzeichen (U+008C)
statt „Do, 13.00 – 14.30 Uhr"; Sebastian hat es am 08.10.2026 auf der Homepage entdeckt.

Seitdem läuft `pruefen.py` als **pre-commit-Hook** (`.githooks/pre-commit`) und blockiert den
Commit, wenn

1. Steuerzeichen in der Datei stehen,
2. eine Sprechzeit-Zeile „… Uhr (Name)" nicht die Form „Tag, HH.MM – HH.MM Uhr" hat,
3. vor „Uhr" keine vollständige Uhrzeit steht,
4. dieselbe Person an verschiedenen Stellen verschiedene Sprechzeiten hat.

Ändert sich eine reguläre Sprechzeit, also **alle** Stellen ändern, sonst schlägt Punkt 4 an.

Der Hook ist **nur aktiv, wenn `core.hooksPath` gesetzt ist** (gilt je Klon, wird nicht mit
übertragen). Nach einem neuen Klon einmal ausführen:

```bash
git config core.hooksPath .githooks
```

Von Hand prüfen: `python3 pruefen.py`. Getestet gegen den kaputten Stand `ab88f49` (schlägt an)
und gegen `d77ed61` und den heutigen Stand (OK).

Bei `textSwaps` (geänderte Uhrzeit in der Zeile) und bei `line-cancelled` `showFrom` so legen,
dass **kein regulärer Termin derselben Berater\*in** mehr ins Fenster fällt — sonst wird dieser
Termin mit falscher Zeit angezeigt oder durchgestrichen.

`showFrom` darf auch eine Uhrzeit tragen (`new Date(2026, 8, 10, 14, 30)`). Sinnvoll ist als
Startpunkt das Ende der **vorangehenden** Sprechstunde derselben Berater\*in: Wer vorher auf die
Seite schaut, plant ohnehin für den früheren Termin, und der Hinweis stünde nur unnötig im Weg.

**Markierbare Zeilen:** Jede Münsteraner Sprechzeit außer der von Philipp Terwey stand schon einmal in einem
`…-line`-Span; seit 20.12.2026 hat auch seine einen (`wbk-alg-ms-pt-line`, `wbk-beg-ms-pt-line`). Diese Spans
bleiben stehen, auch wenn der Eintrag abgelaufen ist: `daten.py` liest daraus die Kennung der Person, und der
nächste Ausfall braucht sie wieder. Die Elternzeit-Einträge (Freitag, 13.11.–18.12.2026) sind am 20.12.2026
gelöscht.

**Montags-Sprechstunde Annabelle Aufdemkamp (Stand 12.11.2026):** Mo 10.00 – 11.30 Uhr, vom
**30. November 2026 bis 25. Januar 2027** (Semesterende; zum Sommersemester legt Sebastian die Sprechzeiten
neu fest). Die Zeile steht im Markup (`wbk-alg-ms-adk-line`, `wbk-beg-ms-adk-line`, `<br>` innerhalb der
Spans) und wird ab Mo 25.01.2027, 11.30 Uhr, über einen `line-hidden`-Eintrag ausgeblendet (offenes Ende
31.12.2027 als Platzhalter); der Eintrag setzt per `textSwap` die Berater-Zeile ohne sie („Nicole Schneider,
Sebastian Aufdemkamp oder Philipp Terwey“). Der Eintrag für die Zeit vor dem 23.11.2026 ist gelöscht.
**Zum Sommersemester:** Zeile, Spans und den Eintrag entfernen bzw. auflösen (Klartext-Ersetzung)
und die Berater-Zeile im Markup auf die neuen Namen setzen.
Der abgelaufene Eintrag zum 07.10.2026 (Cylia Büsching) ist samt Box und Span gelöscht.

**Zweiter Eintrag (Stand 20.12.2026):** Die Dienstags-Sprechstunde von Philipp Terwey fällt am
**Di 22.12.2026** aus (Sebastian, 20.12.2026). Hinweis-Boxen `wbk-alg-ms-pt-2212` und `wbk-beg-ms-pt-2212`,
die Dienstagszeilen `…-pt-line` werden durchgestrichen. Fenster ab Di 15.12.2026, 18.30 Uhr (Ende seiner
Sprechstunde davor, eingetragen am 20.12.) bis Di 22.12.2026, 18.30 Uhr. Weil das die letzte Sprechstunde vor
den Weihnachtsferien war, beginnt das Ferienfenster (`von`) seitdem schon Mo 21.12., 11.30 Uhr. Danach Boxen
und Array-Eintrag entfernen; die `…-pt-line`-Spans bleiben. Der abgelaufene Eintrag zum 30.11.2026 (Annabelle
Aufdemkamp) ist samt Boxen gelöscht.

**Dritter Eintrag (Stand 12.11.2026):** Am **Do 14.01.2027** fällt die Sprechstunde von Nicole Schneider
aus, weil am Abend der Info- und Beratungsabend stattfindet (Sebastian, 12.11.2026). Hinweis-Boxen
`wbk-alg-ms-ns-1401` und `wbk-beg-ms-ns-1401` verweisen auf den Abend ab 18.00 Uhr (Text durch den
Humanizer), die Donnerstagszeilen werden durchgestrichen. Fenster Do 07.01.2027, 14.30 Uhr, bis Do
14.01.2027, 14.30 Uhr. Geprüft an 07.01. 14.29 (aus), 14.30 (an), 12.01., 14.01. 14.29 (an), 14.30 (aus)
und am 24.11.2026 (nur der Eintrag zum 26.11. aktiv). Nach Ablauf Boxen, Array-Eintrag und die
`…-ns-line`-Spans bleiben (siehe „Markierbare Zeilen“).

Getestet wird mit `preview.html` (lokal, nicht im Repo): dort lässt sich ein beliebiges Datum
simulieren, ohne die Systemuhr zu stellen. Die Seite setzt die Uhrzeit fest auf 12.00 Uhr; für
Grenzzeiten wie 14.29/14.30 die Widget-Datei per `javascript_tool` mit eigener Uhrzeit in ein
iframe schreiben (Mock wie `mockScript` in `preview.html`, nur mit Stunde und Minute).

**Falle Vorschau-Server (09.11.2026):** Ein über `preview_start` gestarteter Server darf den
Ordner unter `~/Documents` nicht lesen (`getcwd: Operation not permitted`). Ausweg: Widget und
`preview.html` in den Scratchpad der Sitzung kopieren und von dort servieren
(`/bin/sh -c "cd <scratchpad>/widget-vorschau && python3 -m http.server ${PORT}"` als
launch.json-Eintrag). Der Browser-Pane öffnet nur den Port, den `preview_start` zurückmeldet,
deshalb `${PORT}` statt einer festen Zahl.

## E-Mail-Vorlage an Katja Klein (Beratung mit Begleitperson)

Die beiden Links „E-Mail an Katja Klein schreiben" (Ferienkarte + Begleitperson-Schritt)
bekommen ihren `mailto:`-Link **per Script** (`var kkBody` im Script-Block, gesucht über
die Klasse `.wbk-kk-mail`) — nicht im HTML-Attribut. Grund: Betreff und Fließtext werden
so mit `encodeURIComponent` kodiert, damit Umlaute und Zeilenumbrüche im Mailprogramm
sauber ankommen. Das `href` im Markup ist nur der Fallback ohne Vorlage.

Abgefragte Felder (Stand 02.09.2026):

1. Name (Bewerber\*in)
2. Name der Begleitperson
3. Letzter Schulabschluss — mit Beispielen, weil Bewerber\*innen die aktuellen
   Bezeichnungen oft nicht kennen
4. Angestrebter Schulabschluss am WBK — Wunschziel, damit die Beratung vorbereitet ist
5. Gewünschte Sprechstunde (Berater\*in / Wochentag)

Beim Ändern: Text in `kkBody` anpassen, `\n` für Zeilenumbrüche, Umlaute als
`\uXXXX`-Escapes schreiben (Rest der Datei macht es genauso). Vorlage nicht zu lang
werden lassen — manche Mailprogramme kürzen sehr lange `mailto:`-Links.
