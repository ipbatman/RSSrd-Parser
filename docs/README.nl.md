# RSSrd Parser Studio

[English](../README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [فارسی](README.fa.md) · [Français](README.fr.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · [Italiano](README.it.md) · [日本語](README.ja.md)  
[한국어](README.ko.md) · **Nederlands** · [Polski](README.pl.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

![Pictogram van RSSrd Parser Studio](../icons/icon-128.png)

**Visuele editor voor sjablonen voor artikelextractie voor [RSSrd](https://github.com/ipbatman/RSSrd).**

Parser Studio helpt de verwerking van webpagina’s van afzonderlijke bronnen te configureren zonder de HTML handmatig te onderzoeken. De gebruiker selecteert de artikelcontainer, markeert ongewenste blokken, controleert het resultaat en exporteert de regels naar JSON. RSSrd gebruikt dit sjabloon bij het laden van de volledige tekst van artikelen van de betreffende website.

De extensie werkt in Google Chrome en Microsoft Edge op basis van Manifest V3. Er is geen aparte server nodig.

## Functies

- Visuele selectie van de artikeltekst en uit te sluiten elementen.
- Navigatie tussen bovenliggende en onderliggende HTML-elementen.
- Automatisch genereren van CSS-selectors rekening houdend met de context van bovenliggende elementen.
- Handmatig bewerken van selectors.
- Diagnose van het aantal overeenkomsten en voorbeeldweergave van de inhoud van gevonden containers.
- Verfijning van te brede selectors.
- Detectie van conflicten tussen geselecteerde containers en uitgesloten voorouderelementen.
- Voorbeeldweergave van tekst op basis van het huidige DOM en afzonderlijk op basis van de bron-HTML.
- Lokale opslag van concepten voor elk domein.
- Import en export van sjablonen in JSON v1-formaat.

## Installatie

**Huidige versie: 0.2.0.**

1. Pak het archief `RSSrd-Parser-Studio-v0.2.0.zip` uit in een aparte map. Het archief bevat alleen de browserextensie, zonder de Android-applicatie RSSrd.
2. Open de pagina voor extensiebeheer:
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. Schakel de **Ontwikkelaarsmodus** in.
4. Klik op **Uitgepakte extensie laden**.
5. Selecteer de map `parser-studio` waarin het bestand `manifest.json` staat.
6. Zet indien nodig het RSSrd Parser Studio-pictogram vast op de browserwerkbalk.

Vervang bij een update de bestanden van de geïnstalleerde extensie door de nieuwe versie, klik op de knop om de extensie opnieuw te laden en vernieuw de geopende webpagina.

Er is nog geen release in de officiële extensiewinkel.

## Een sjabloon maken

### 1. Open een artikel

Ga naar de publicatiepagina van de gewenste bron en klik op het Parser Studio-pictogram. De editor verschijnt boven de geopende pagina. Door opnieuw op het pictogram of op de sluitknop te klikken wordt de editor uitgeschakeld.

### 2. Stel het toepassingsgebied in

Geef de sjabloonnaam, domeinen en het URL-padpatroon op.

| Veld | Voorbeeld | Doel |
| --- | --- | --- |
| Naam | Smart-Lab | Sjabloonnaam |
| Domeinen | `smart-lab.ru` | Exacte hostnamen |
| Adrespatroon | `/blog/news/*` | Onderdeel van de website waarvoor de regel geldt |

Het patroon `/*` omvat alle paden van de website. Gebruikt de bron verschillende lay-outs voor nieuws en recensies, maak dan afzonderlijke sjabloonbestanden voor die onderdelen.

### 3. Selecteer de artikeltekst

1. Klik op **+ Artikeltekst**.
2. Beweeg de cursor over de hoofdtekst en klik op het gewenste element.
3. Gebruik indien nodig de knoppen **↑ Bovenliggend** en **↓ Onderliggend** om de grenzen van het blok te verfijnen.
4. Klik op **Toevoegen**.

De extensie genereert een CSS-selector en plaatst deze in het veld ‘Artikeltekst’. U kunt meerdere containers selecteren; geneste overeenkomsten mogen de tekst niet dupliceren.

### 4. Sluit ongewenste blokken uit

Klik op **− Uitsluiting**, selecteer een advertentieblok, aanbevelingen, een aanmeldformulier of een ander ongewenst element en klik op **Toevoegen**.

Herhaal dit voor de overige blokken. U kunt ook handmatig CSS-selectors invoeren, één per regel.

| Selector | Wat deze selecteert |
| --- | --- |
| `.advertisement` | Elementen met de klasse advertisement |
| `#login-form` | Element met de ID login-form |
| `form[action="/login/"]` | Formulieren met het opgegeven action-attribuut |
| `div.topic > div.content` | De container content direct binnen topic |

Uitsluitingen gelden binnen de geselecteerde inhoud. Als het uitgesloten element een voorouder van de geselecteerde container is, stelt de editor voor de selectie te verfijnen voor compatibiliteit met RSSrd.

### 5. Controleer de selectors

In het onderdeel **Selectorcontrole** toont de editor:

- het aantal overeenkomsten per selector;
- gevonden containers en fragmenten van hun tekst;
- opgenomen en uitgesloten containers;
- uitsluitingen die de artikeltekst overlappen;
- compatibiliteitsconflicten.

Als een selector meerdere blokken vindt, gebruikt u de knop **Alleen dit blok behouden** naast de gewenste container. De editor probeert een nauwkeurigere selector te vinden.

Verfijn bij een conflict door uitsluiting van een voorouder de selector van de artikeltekst of klik op **Container rechtstreeks uitsluiten**. Export wordt geblokkeerd zolang een conflict niet is opgelost.

### 6. Controleer het resultaat

Klik op **Voorbeeldweergave** om de tekst te zien die uit het huidige DOM van de pagina wordt gehaald.

Klik vervolgens op **Bron-HTML**. De extensie probeert de pagina zonder inloggegevens opnieuw te laden en de selectors te controleren op de verkregen HTML zonder JavaScript uit te voeren.

Dit is vooral belangrijk voor websites met een dynamische lay-out: sommige elementen bestaan in de browser maar ontbreken in de HTML die RSSrd ontvangt.

Controleer het sjabloon op meerdere publicaties van de bron. Het concept wordt lokaal opgeslagen voor het huidige domein.

### 7. Exporteer JSON

Klik op **JSON exporteren**. De browser downloadt een bestand zoals `smart-lab.ru.rssrd.json`.

De editor blokkeert export als er een conflict door uitsluiting van een voorouder, een leeg resultaat op de huidige pagina of ontbrekende tekst in de al gecontroleerde bron-HTML wordt vastgesteld. Bij meerdere resulterende containers vraagt de extensie om bevestiging van de export.

Om een eerder gemaakt sjabloon te wijzigen, klikt u op **JSON importeren** en selecteert u een bestand met één regel in v1-formaat.

## Het sjabloon toepassen in RSSrd

In een versie van RSSrd die aangepaste sjablonen ondersteunt:

1. Zet het JSON-bestand over naar het Android-apparaat.
2. Open **Instellingen → Parsingsjablonen**.
3. Selecteer **JSON importeren**.
4. Geef het bestand op en laad de volledige artikeltekst opnieuw als deze functie beschikbaar is in uw versie van de applicatie.

RSSrd vergelijkt het domein en pad van het artikel met de sjabloonregels, extraheert de geselecteerde containers en verwijdert uitgesloten elementen. Als er geen geschikte regel of bruikbaar resultaat is, kan de applicatie de ingebouwde automatische parser gebruiken.

> Parser Studio vervangt RSSrd niet en wijzigt de RSS-feeds zelf niet. Voor gebruik van JSON is een versie van RSSrd nodig die sjabloonformaat v1 ondersteunt. De beschikbaarheid van opnieuw parsen, back-ups en sjabloonbeheer hangt af van de versie van de Android-applicatie.

## JSON v1-formaat

Voorbeeldsjabloon voor Smart-Lab:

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

| Veld | Type | Doel |
| --- | --- | --- |
| `version` | Getal | Formaatversie, momenteel 1 |
| `name` | Tekenreeks | Sjabloonnaam |
| `hosts` | Array van tekenreeksen | Toegestane hostnamen |
| `rules` | Array van objecten | Regels voor websiteonderdelen |
| `rules[].path` | Tekenreeks | URL-padpatroon |
| `rules[].body` | Array van tekenreeksen | CSS-selectors voor inhoud |
| `rules[].exclude` | Array van tekenreeksen | CSS-selectors voor uitsluitingen, mag leeg zijn |

Domeinen moeten exact overeenkomen. Het teken `*` in het padpatroon komt overeen met elke tekenreeks. Queryparameters en het fragment van de URL maken geen deel uit van het patroon.

In de huidige editor kan telkens één regel worden geïmporteerd en geëxporteerd. JSON v1 staat meerdere regels toe, maar de editor overschrijft een bestand met meerdere regels niet: een dergelijke import wordt zonder gegevensverlies geweigerd.

Voorbeelden:

- [Algemeen voorbeeld](example.rssrd.json)
- [Sjabloon voor Smart-Lab](smart-lab.example.rssrd.json)

## Veelvoorkomende problemen oplossen

### Een aanmeldformulier verschijnt in het artikel

Op Smart-Lab komt de algemene selector `div.content` overeen met zowel de artikeltekst als het aanmeldblok.

Gebruik een nauwkeurigere selector:

```css
div.topic > div.content
```

In het diagnosegedeelte kunt u beide overeenkomsten zien en de gewenste container behouden. De extra uitsluiting `#login-form` is alleen nuttig wanneer het betreffende blok de geselecteerde artikeltekst daadwerkelijk overlapt.

### De tekst staat in de browser, maar RSSrd ontvangt deze niet

Controleer de bron-HTML. Als de publicatie via JavaScript wordt geladen of authenticatie vereist, kan de structuur van de voor RSSrd beschikbare HTML verschillen van het DOM van de browser. Het sjabloon voert geen JavaScript uit en geeft geen toegang tot afgeschermde inhoud.

## Verificatie op VirusTotal

Op 31 december 2026 had geen van de 65 scanengines het bestand als schadelijk aangemerkt (0/65).

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60.407 bytes
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`