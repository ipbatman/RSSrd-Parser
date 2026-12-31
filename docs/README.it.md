# RSSrd Parser Studio

[English](../README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [فارسی](README.fa.md) · [Français](README.fr.md) · [עברית](README.he.md) · [हिन्दी](README.hi.md) · [Bahasa Indonesia](README.id.md) · **Italiano** · [日本語](README.ja.md)  
[한국어](README.ko.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [ไทย](README.th.md) · [Türkçe](README.tr.md) · [Українська](README.uk.md) · [Tiếng Việt](README.vi.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

![Icona di RSSrd Parser Studio](../icons/icon-128.png)

**Editor visuale di modelli per l’estrazione di articoli per [RSSrd](https://github.com/ipbatman/RSSrd).**

Parser Studio aiuta a configurare l’elaborazione delle pagine web di singole risorse senza esaminare manualmente l’HTML. L’utente seleziona il contenitore dell’articolo, contrassegna i blocchi indesiderati, verifica il risultato ed esporta le regole in JSON. RSSrd usa questo modello durante il caricamento del testo integrale degli articoli del sito corrispondente.

L’estensione funziona in Google Chrome e Microsoft Edge basandosi su Manifest V3. Non è necessario un server separato.

## Funzionalità

- Selezione visuale del corpo dell’articolo e degli elementi da escludere.
- Navigazione tra elementi HTML genitori e figli.
- Generazione automatica di selettori CSS tenendo conto del contesto degli elementi genitori.
- Modifica manuale dei selettori.
- Diagnostica del numero di corrispondenze e anteprima del contenuto dei contenitori individuati.
- Perfezionamento dei selettori troppo ampi.
- Rilevamento dei conflitti tra contenitori selezionati ed elementi antenati esclusi.
- Anteprima del testo in base al DOM corrente e separatamente all’HTML sorgente.
- Salvataggio locale delle bozze per ciascun dominio.
- Importazione ed esportazione di modelli in formato JSON v1.

## Installazione

**Versione attuale: 0.2.0.**

1. Estrai l’archivio `RSSrd-Parser-Studio-v0.2.0.zip` in una cartella separata. L’archivio contiene soltanto l’estensione del browser, senza l’applicazione Android RSSrd.
2. Apri la pagina di gestione delle estensioni:
   - Chrome: `chrome://extensions`;
   - Edge: `edge://extensions`.
3. Attiva la **Modalità sviluppatore**.
4. Fai clic su **Carica estensione non pacchettizzata**.
5. Seleziona la cartella `parser-studio` contenente il file `manifest.json`.
6. Se necessario, aggiungi l’icona di RSSrd Parser Studio alla barra del browser.

Per aggiornare, sostituisci i file dell’estensione installata con la nuova versione, premi il pulsante di ricaricamento dell’estensione e aggiorna la pagina web aperta.

Non è ancora disponibile una pubblicazione nello store ufficiale delle estensioni.

## Creazione di un modello

### 1. Apri un articolo

Vai alla pagina della pubblicazione della risorsa desiderata e fai clic sull’icona di Parser Studio. L’editor apparirà sopra la pagina aperta. Un nuovo clic sull’icona o sul pulsante di chiusura disattiva l’editor.

### 2. Configura l’ambito di applicazione

Indica il nome del modello, i domini e lo schema del percorso URL.

| Campo | Esempio | Scopo |
| --- | --- | --- |
| Nome | Smart-Lab | Nome del modello |
| Domini | `smart-lab.ru` | Nomi host esatti |
| Schema dell’indirizzo | `/blog/news/*` | Sezione del sito a cui si applica la regola |

Lo schema `/*` comprende tutti i percorsi del sito. Se la risorsa utilizza layout diversi per notizie e recensioni, crea file di modello separati per queste sezioni.

### 3. Seleziona il corpo dell’articolo

1. Fai clic su **+ Corpo dell’articolo**.
2. Posiziona il cursore sul testo principale e fai clic sull’elemento desiderato.
3. Se necessario, usa i pulsanti **↑ Genitore** e **↓ Figlio** per precisare i confini del blocco.
4. Fai clic su **Aggiungi**.

L’estensione genererà un selettore CSS e lo inserirà nel campo «Corpo dell’articolo». Puoi selezionare più contenitori; le corrispondenze annidate non devono duplicare il testo.

### 4. Escludi i blocchi indesiderati

Fai clic su **− Esclusione**, seleziona un blocco pubblicitario, consigli, un modulo di accesso o un altro elemento indesiderato e fai clic su **Aggiungi**.

Ripeti l’azione per gli altri blocchi. Puoi anche inserire manualmente selettori CSS, uno per riga.

| Selettore | Cosa seleziona |
| --- | --- |
| `.advertisement` | Elementi con classe advertisement |
| `#login-form` | Elemento con ID login-form |
| `form[action="/login/"]` | Moduli con l’attributo action specificato |
| `div.topic > div.content` | Contenitore content direttamente all’interno di topic |

Le esclusioni si applicano entro il contenuto selezionato. Se l’elemento escluso è un antenato del contenitore selezionato, l’editor suggerirà di precisare la selezione per la compatibilità con RSSrd.

### 5. Verifica i selettori

Nella sezione **Verifica dei selettori**, l’editor mostra:

- il numero di corrispondenze di ogni selettore;
- i contenitori individuati e frammenti del loro testo;
- i contenitori inclusi ed esclusi;
- le esclusioni che si sovrappongono al corpo dell’articolo;
- i conflitti di compatibilità.

Se un selettore trova più blocchi, usa il pulsante **Mantieni solo questo blocco** accanto al contenitore desiderato. L’editor cercherà di trovare un selettore più preciso.

In caso di conflitto dovuto all’esclusione di un antenato, perfeziona il selettore del corpo dell’articolo oppure fai clic su **Escludi direttamente il contenitore**. L’esportazione viene bloccata finché il conflitto non è risolto.

### 6. Verifica il risultato

Fai clic su **Anteprima** per visualizzare il testo estratto dal DOM corrente della pagina.

Quindi fai clic su **HTML sorgente**. L’estensione tenterà di ricaricare la pagina senza trasmettere credenziali e di verificare i selettori sull’HTML ottenuto senza eseguire JavaScript.

Ciò è particolarmente importante per i siti con layout dinamico: alcuni elementi esistono nel browser ma mancano nell’HTML che RSSrd riceve.

Verifica il modello su più pubblicazioni della risorsa. La bozza viene salvata localmente per il dominio corrente.

### 7. Esporta JSON

Fai clic su **Esporta JSON**. Il browser scaricherà un file come `smart-lab.ru.rssrd.json`.

L’editor blocca l’esportazione se rileva un conflitto dovuto all’esclusione di un antenato, un risultato vuoto nella pagina corrente o l’assenza di testo nell’HTML sorgente già verificato. Se ci sono più contenitori risultanti, l’estensione chiederà di confermare l’esportazione.

Per modificare un modello creato in precedenza, fai clic su **Importa JSON** e seleziona un file con una regola in formato v1.

## Applicazione del modello in RSSrd

In una versione di RSSrd che supporta modelli personalizzati:

1. Trasferisci il file JSON sul dispositivo Android.
2. Apri **Impostazioni → Modelli di parsing**.
3. Seleziona **Importa JSON**.
4. Indica il file e ricarica il testo integrale dell’articolo se tale funzione è disponibile nella tua versione dell’applicazione.

RSSrd confronta il dominio e il percorso dell’articolo con le regole dei modelli, estrae i contenitori selezionati e rimuove gli elementi esclusi. In mancanza di una regola appropriata o di un risultato utilizzabile, l’applicazione può utilizzare il parser automatico integrato.

> Parser Studio non sostituisce RSSrd e non modifica i feed RSS stessi. Per utilizzare JSON è necessaria una versione di RSSrd che supporti il formato dei modelli v1. La disponibilità delle funzioni di nuovo parsing, backup e gestione dei modelli dipende dalla versione dell’applicazione Android.

## Formato JSON v1

Esempio di modello per Smart-Lab:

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

| Campo | Tipo | Scopo |
| --- | --- | --- |
| `version` | Numero | Versione del formato, attualmente 1 |
| `name` | Stringa | Nome del modello |
| `hosts` | Array di stringhe | Nomi host consentiti |
| `rules` | Array di oggetti | Regole per le sezioni del sito |
| `rules[].path` | Stringa | Schema del percorso URL |
| `rules[].body` | Array di stringhe | Selettori CSS del contenuto |
| `rules[].exclude` | Array di stringhe | Selettori CSS di esclusione, può essere vuoto |

I domini devono coincidere esattamente. Il carattere `*` nello schema del percorso corrisponde a qualsiasi sequenza di caratteri. I parametri di query e il frammento URL non fanno parte dello schema.

Nell’editor attuale è possibile importare ed esportare una regola alla volta. JSON v1 consente più regole, ma l’editor non sovrascrive un file con più regole: rifiuta tale importazione senza perdita di dati.

Esempi:

- [Esempio generale](example.rssrd.json)
- [Modello Smart-Lab](smart-lab.example.rssrd.json)

## Risoluzione dei problemi comuni

### Nell’articolo compare un modulo di accesso

Su Smart-Lab, il selettore generico `div.content` corrisponde sia al corpo dell’articolo sia al blocco di accesso.

Usa un selettore più preciso:

```css
div.topic > div.content
```

Nella sezione di diagnostica puoi vedere entrambe le corrispondenze e mantenere il contenitore desiderato. L’esclusione aggiuntiva `#login-form` è utile solo quando il blocco corrispondente si sovrappone effettivamente al corpo dell’articolo selezionato.

### Il testo è presente nel browser, ma RSSrd non lo riceve

Verifica l’HTML sorgente. Se la pubblicazione viene caricata tramite JavaScript o richiede autenticazione, la struttura dell’HTML disponibile a RSSrd può differire dal DOM del browser. Il modello non esegue JavaScript e non fornisce accesso a contenuti riservati.

## Verifica su VirusTotal

Al 31 dicembre 2026, nessuno dei 65 motori di scansione ha segnalato il file come dannoso (0/65).

- [VirusTotal – 0/65](https://www.virustotal.com/gui/file/066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a?nocache=1)
- ZIP: `RSSrd-Parser-v0.3.0.zip` · 60.407 byte
- SHA-256: `066629a9921b7fe8aa4a0765e6bfcee80e0b8d4db6eca94a51f50489ca7a915a`