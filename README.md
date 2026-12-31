# VisitLordran.com

**VisitLordran.com** è un sito web statico multipagina dedicato alla prenotazione di esperienze di viaggio tematiche nel mondo di Lordran. Il progetto è sviluppato interamente in **HTML5**, **CSS** e **JavaScript**, senza l'uso di framework esterni.

---

## Funzionalità principali

- **Navigazione e gestione sessione globale**
  - Header responsive con menu *drawer* per dispositivi mobili (`< 768px`).
  - Indicatore di stato utente (`Guest` o nome utente) sincronizzato su tutte le pagine.
  - Link al profilo visibile solo agli utenti autenticati.

- **Home page (`index.html`)**
  - Carosello responsive delle esperienze (`1` card su mobile, `2` su tablet, `3` su desktop) con controlli `Prev`/`Next`.
  - Sezione dettagli espandibile (`Show more` / `Show less`) su ogni card esperienza.
  - Collegamento diretto alla pagina di prenotazione con passaggio dell'esperienza selezionata tramite query string (`booking.html?exp=...`).
  - Anteprima dinamica delle recensioni caricata da JSON esterno (GitHub Gist) con salvataggio in `localStorage`.

- **Login e sessione (`login.html`)**
  - Accesso con validazione dei campi (HTML5 e JavaScript).
  - Riquadro di riepilogo della sessione attiva con pulsante di logout.

- **Profilo utente (`profile.html`)**
  - Accesso protetto: da sloggati viene mostrato solo l'avviso di login.
  - Riepilogo e modifica dei dati personali (email, data di nascita, indirizzo, esperienza preferita).
  - Sfondo dinamico della pagina basato sull'esperienza preferita selezionata (con velo semitrasparente per mantenere la leggibilità), isolato esclusivamente a `profile.html`.
  - Conservazione dello storico delle prenotazioni effettuate all'interno dell'oggetto utente.

- **Recensioni (`reviews.html`)**
  - Caricamento dinamico delle recensioni da `localStorage` o da API esterna (Gist).
  - Filtri per valutazione (`Positive` / `Negative`) e ordinamento (`Newest` / `Oldest`).
  - Form di inserimento nuova recensione accessibile solo agli utenti loggati, con selezione dell'esperienza, voto e validazione sulla lunghezza minima del commento.

- **Prenotazioni (`booking.html`)**
  - Catalogo completo delle esperienze in formato elenco con pulsanti `Add` / `Remove` sincronizzati con la sezione **Current package**.
  - Pre-selezione automatica di un'esperienza se si arriva dalla home tramite `?exp=...`.
  - Calcolo in tempo reale del totale in base al numero di viaggiatori e all'eventuale assicurazione viaggio (`129€`).
  - Nascondimento della sezione **Reservation details** agli utenti non autenticati.
  - Schermata finale di conferma prenotazione a tutta pagina con codice casuale univoco (`VL-XXXXXX`), email di contatto reale inserita e riepilogo del totale.

---

## Struttura del progetto

```text
visitlordran.com/
├── index.html          # Home page (carosello esperienze e anteprima recensioni)
├── login.html          # Accesso e gestione sessione
├── profile.html        # Profilo utente e sfondo dinamico
├── reviews.html        # Elenco, filtri e inserimento recensioni
├── booking.html        # Composizione pacchetto, calcolo totale e conferma
├── css/
│   ├── reset.css       # Reset degli stili di default del browser
│   └── style.css       # Stili del tema, layout responsive (Flexbox) e stati UI
├── js/
│   └── script.js       # Logica dell'applicazione suddivisa in 8 sezioni modulari
└── assets/             # Immagini delle esperienze, icone voto e favicon
```

---

## Gestione dei dati (`localStorage`)

L'applicazione utilizza tre chiavi principali in `localStorage`:

- `vl_user`: dati dell'utente autenticato e storico prenotazioni.
- `vl_reviews`: elenco delle recensioni caricate dal Gist e aggiunte localmente.
- `vl_bookings`: esperienze attualmente inserite nel pacchetto di prenotazione.

---

## Come avviare il progetto in locale

1. Apri la cartella del progetto con **Visual Studio Code** (o un altro editor).
2. Avvia un server locale (es. estensione **Live Server**) aprendo `index.html`.
   > È consigliabile usare un server locale anziché aprire i file con `file://`, così `fetch()`, favicon e parametri URL funzionano correttamente.

---

## Tecnologie utilizzate

- **HTML5** semantico
- **CSS3** (approccio *mobile-first*, Flexbox, media query)
- **JavaScript** (manipolazione del DOM, `fetch`, `URLSearchParams`, `localStorage`)
