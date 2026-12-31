# RSSrd Parser Studio

[English](../README.md) · [العربية](README.ar.md) · **Deutsch** · [Español](README.es.md) · [فارسی](README.fa.md) · [Français](README.fr.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [Italiano](README.it.md) · [日本語](README.ja.md)  
[한국어](README.ko.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

![Symbol von RSSrd Parser Studio](../icons/icon-128.png)

**Visueller Editor für Vorlagen zur Artikelextraktion für [RSSrd](https://github.com/ipbatman/RSSrd).**

Parser Studio hilft, die Verarbeitung von Webseiten einzelner Ressourcen zu konfigurieren, ohne HTML manuell untersuchen zu müssen. Der Benutzer wählt den Artikelcontainer, markiert unerwünschte Blöcke, prüft das Ergebnis und exportiert die Regeln nach JSON. RSSrd verwendet diese Vorlage beim Laden des vollständigen Textes von Artikeln der entsprechenden Website.

Die Erweiterung funktioniert in Google Chrome und Microsoft Edge auf Basis von Manifest V3. Ein separater Server ist nicht erforderlich.

## Funktionen

- Visuelle Auswahl des Artikelinhalts und auszuschließender Elemente.
- Navigation zwischen übergeordneten und untergeordneten HTML-Elementen.
- Automatische Erstellung von CSS-Selektoren unter Berücksichtigung des Kontexts übergeordneter Elemente.
- Manuelle Bearbeitung von Selektoren.
- Diagnose der Anzahl der Übereinstimmungen und Vorschau des Inhalts gefundener Container.
- Präzisierung zu weit gefasster Selektoren.
- Erkennung von Konflikten zwischen ausgewählten Containern und ausgeschlossenen Vorfahrenelementen.
- Textvorschau anhand des aktuellen DOM und separat anhand des ursprünglichen HTML.
- Lokale Speicherung von Entwürfen für jede Domain.
- Import und Export von Vorlagen im JSON-v1-Format.

## Installation

**Aktuelle Version: 0.2.0.**

1. Entpacken Sie das Archiv `RSSrd-Parser-Studio-v0.2.0.zip` in einen separaten Ordner. Das Archiv enthält nur die Browsererweiterung, nicht die Android-Anwendung RSSrd.
2. Öffnen Sie die Seite zur Erweiterungsverwaltung:
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. Aktivieren Sie den **Entwicklermodus**.
4. Klicken Sie auf **Entpackte Erweiterung laden**.
5. Wählen Sie den Ordner `parser-studio` aus, in dem sich die Datei `manifest.json` befindet.
6. Heften Sie bei Bedarf das Symbol von RSSrd Parser Studio an die Browser-Symbolleiste an.

Ersetzen Sie zur Aktualisierung die Dateien der installierten Erweiterung durch die neue Version, klicken Sie auf die Schaltfläche zum Neuladen der Erweiterung und aktualisieren Sie die geöffnete Webseite.

Eine Veröffentlichung im offiziellen Erweiterungs-Store steht noch aus.

## Erstellen einer Vorlage

### 1. Öffnen Sie einen Artikel

Rufen Sie die Veröffentlichungsseite der gewünschten Ressource auf und klicken Sie auf das Symbol von Parser Studio. Der Editor erscheint über der geöffneten Seite. Durch erneutes Klicken auf das Symbol oder auf die Schaltfläche zum Schließen wird der Editor deaktiviert.

### 2. Legen Sie den Geltungsbereich fest

Geben Sie den Namen der Vorlage, die Domains und das URL-Pfadmuster an.

| Feld | Beispiel | Zweck |
| --- | --- | --- |
| Name | Smart-Lab | Name der Vorlage |
| Domains | `smart-lab.ru` | Exakte Hostnamen |
| URL-Muster | `/blog/news/*` | Bereich der Website, für den die Regel gilt |

Das Muster `/*` umfasst alle Pfade der Website. Wenn die Ressource unterschiedliche Layouts für Nachrichten und Rezensionen verwendet, erstellen Sie separate Vorlagendateien für diese Bereiche.

### 3. Wählen Sie den Artikelinhalt aus

1. Klicken Sie auf **+ Artikelinhalt**.
2. Bewegen Sie den Mauszeiger über den Haupttext und klicken Sie auf das gewünschte Element.
3. Verwenden Sie bei Bedarf die Schaltflächen **↑ Übergeordnet** und **↓ Untergeordnet**, um die Grenzen des Blocks zu präzisieren.
4. Klicken Sie auf **Hinzufügen**.

Die Erweiterung erzeugt einen CSS-Selektor und trägt ihn in das Feld „Artikelinhalt“ ein. Sie können mehrere Container auswählen; verschachtelte Übereinstimmungen sollen den Text nicht duplizieren.

### 4. Schließen Sie unerwünschte Blöcke aus

Klicken Sie auf **− Ausschluss**, wählen Sie einen Werbeblock, Empfehlungen, ein Anmeldeformular oder ein anderes unerwünschtes Element aus und klicken Sie auf **Hinzufügen**.

Wiederholen Sie den Vorgang für die übrigen Blöcke. Sie können CSS-Selektoren auch manuell eingeben, einen pro Zeile.

| Selektor | Was er auswählt |
| --- | --- |
| `.advertisement` | Elemente mit der Klasse advertisement |
| `#login-form` | Element mit der ID login-form |
| `form[action="/login/"]` | Formulare mit dem angegebenen Attribut action |
| `div.topic > div.content` | Container content direkt innerhalb von topic |

Ausschlüsse gelten innerhalb des ausgewählten Inhalts. Wenn das ausgeschlossene Element ein Vorfahrenelement des ausgewählten Containers ist, schlägt der Editor zur Kompatibilität mit RSSrd eine präzisere Auswahl vor.

### 5. Prüfen Sie die Selektoren

Im Bereich **Selektorprüfung** zeigt der Editor:

- die Anzahl der Übereinstimmungen jedes Selektors;
- gefundene Container und Ausschnitte ihrer Texte;
- ein- und ausgeschlossene Container;
- Ausschlüsse, die sich mit dem Artikelinhalt überschneiden;
- Kompatibilitätskonflikte.

Wenn ein Selektor mehrere Blöcke findet, verwenden Sie die Schaltfläche **Nur diesen Block behalten** neben dem gewünschten Container. Der Editor versucht, einen präziseren Selektor zu finden.

Bei einem Konflikt durch den Ausschluss eines Vorfahrenelements präzisieren Sie den Selektor des Artikelinhalts oder klicken Sie auf **Container direkt ausschließen**. Der Export wird bei einem ungelösten Konflikt blockiert.

### 6. Prüfen Sie das Ergebnis

Klicken Sie auf **Vorschau**, um den aus dem aktuellen DOM der Seite extrahierten Text anzuzeigen.

Klicken Sie dann auf **Quell-HTML**. Die Erweiterung versucht, die Seite ohne Übermittlung von Anmeldedaten erneut zu laden und die Selektoren anhand des erhaltenen HTML zu prüfen, ohne JavaScript auszuführen.

Dies ist besonders wichtig bei Websites mit dynamischem Layout: Einige Elemente sind im Browser vorhanden, fehlen aber im HTML, das RSSrd erhält.

Prüfen Sie die Vorlage anhand mehrerer Veröffentlichungen der Ressource. Der Entwurf wird lokal für die aktuelle Domain gespeichert.

### 7. Exportieren Sie JSON

Klicken Sie auf **JSON exportieren**. Der Browser lädt eine Datei wie `smart-lab.ru.rssrd.json` herunter.

Der Editor blockiert den Export, wenn er einen Konflikt durch den Ausschluss eines Vorfahrenelements, ein leeres Ergebnis der aktuellen Seite oder fehlenden Text im bereits geprüften Quell-HTML feststellt. Bei mehreren resultierenden Containern bittet die Erweiterung um Bestätigung des Exports.

Um eine zuvor erstellte Vorlage zu ändern, klicken Sie auf **JSON importieren** und wählen Sie eine Datei mit einer Regel im Format v1 aus.

## Anwenden der Vorlage in RSSrd

In einer RSSrd-Version, die benutzerdefinierte Vorlagen unterstützt:

1. Übertragen Sie die JSON-Datei auf das Android-Gerät.
2. Öffnen Sie **Einstellungen → Parsing-Vorlagen**.
3. Wählen Sie **JSON importieren**.
4. Geben Sie die Datei an und laden Sie den vollständigen Artikeltext erneut, sofern diese Funktion in Ihrer Anwendungsversion verfügbar ist.

RSSrd gleicht Domain und Pfad des Artikels mit den Regeln der Vorlagen ab, extrahiert die ausgewählten Container und entfernt ausgeschlossene Elemente. Wenn keine passende Regel oder kein brauchbares Ergebnis vorliegt, kann die Anwendung den integrierten automatischen Parser verwenden.

> Parser Studio ersetzt RSSrd nicht und verändert die RSS-Feeds selbst nicht. Für die Nutzung von JSON ist eine RSSrd-Version erforderlich, die das Vorlagenformat v1 unterstützt. Die Verfügbarkeit von erneutem Parsing, Sicherung und Vorlagenverwaltung hängt von der Version der Android-Anwendung ab.

## JSON-v1-Format

Beispielvorlage für Smart-Lab:

```json
{
  "version": 1,
  "name": "smart-lab.ru",
  "hosts": ["smart-lab.ru"],
  "rules": [
    {
      "path": "/*",
      "body": ["div.topic > div.content"],
      "exclude": [
        "div.lock-card",
        "div.login-popup",
        "#login-form"
      ]
    }
  ]
}
```

| Feld | Typ | Zweck |
| --- | --- | --- |
| `version` | Zahl | Formatversion, derzeit 1 |
| `name` | Zeichenkette | Name der Vorlage |
| `hosts` | Array von Zeichenketten | Zulässige Hostnamen |
| `rules` | Array von Objekten | Regeln für Websitebereiche |
| `rules[].path` | Zeichenkette | URL-Pfadmuster |
| `rules[].body` | Array von Zeichenketten | CSS-Selektoren für Inhalte |
| `rules[].exclude` | Array von Zeichenketten | CSS-Selektoren für Ausschlüsse, kann leer sein |

Domains müssen exakt übereinstimmen. Das Zeichen `*` im Pfadmuster steht für eine beliebige Zeichenfolge. URL-Abfrageparameter und Fragment sind nicht Teil des Musters.

Im aktuellen Editor kann jeweils eine Regel importiert und exportiert werden. JSON v1 erlaubt mehrere Regeln, der Editor überschreibt jedoch keine Datei mit mehreren Regeln: Er lehnt einen solchen Import ohne Datenverlust ab.

Beispiele:

- [Allgemeines Beispiel](example.rssrd.json)
- [Vorlage für Smart-Lab](smart-lab.example.rssrd.json)

## Lösung häufiger Probleme

### Ein Anmeldeformular erscheint im Artikel

Bei Smart-Lab trifft der allgemeine Selektor `div.content` sowohl auf den Artikelinhalt als auch auf den Anmeldeblock zu.

Verwenden Sie einen präziseren Selektor:

```css
div.topic > div.content
```

Im Diagnosebereich können Sie beide Übereinstimmungen sehen und den gewünschten Container behalten. Der zusätzliche Ausschluss `#login-form` ist nur dann nützlich, wenn der entsprechende Block sich tatsächlich mit dem ausgewählten Artikelinhalt überschneidet.

### Der Text ist im Browser vorhanden, RSSrd erhält ihn aber nicht

Prüfen Sie das Quell-HTML. Wenn die Veröffentlichung über JavaScript geladen wird oder eine Anmeldung erfordert, kann die Struktur des für RSSrd verfügbaren HTML vom Browser-DOM abweichen. Die Vorlage führt kein JavaScript aus und ermöglicht keinen Zugriff auf geschützte Inhalte.

## Überprüfung auf VirusTotal

Stand 31. Dezember 2026 hat keine der 65 Scan-Engines die Datei als schädlich eingestuft (0/65).

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60.407 Byte
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`