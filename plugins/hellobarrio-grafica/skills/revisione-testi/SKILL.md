---
name: revisione-testi
description: Revisione testi di PDF grafici (menu, brochure, volantini): ortografia, coerenza, confronto con testi del cliente o con la versione precedente. Usala quando chiedono di controllare testi o prezzi di un PDF.
---

# Revisione testi di materiali grafici

Controllo dei testi di un PDF impaginato (menu, brochure, volantini, schede prodotto) prima della stampa o dell'invio al cliente. Non si usa per bozze, wireframe o mockup in cui i testi sono ancora segnaposto.

## 1. Capire cosa c'è da confrontare

Prima di iniziare, stabilisci quali fonti hai:
- **Solo il PDF**: controllo ortografico, grammaticale e di coerenza interna.
- **PDF + testo del cliente** (mail, documento, messaggio): anche confronto voce per voce.
- **PDF nuovo + versione precedente già revisionata**: anche verifica di cosa è stato corretto, cosa resta aperto e cosa è peggiorato.
- **Più PDF dello stesso cliente o gruppo**: anche coerenza tra i documenti.

Se non è chiaro quale sia la fonte di riferimento (per esempio un testo cliente citato ma non allegato), chiedilo prima di partire.

## 2. Leggere il PDF per intero

- Leggi sia il testo estratto sia le immagini delle pagine. Mai affermare un errore solo sul testo estratto.
- **Artefatti di estrazione, non errori**: lettere spaziate (tracking ampio, es. `A LLERGIE`, `CONGEL ATI`), legature fi/tt/ff/rf che spariscono (`vericasse`, `imboigliamento`, `peea`), testo su tracciato curvo spezzato, spazi mancanti prima del simbolo di prezzo. Verificali sull'immagine. Se l'immagine non è disponibile o non basta, mettili in "Da verificare a occhio", mai negli errori.
- Le legature non mappate in Unicode non sono un problema di stampa, ma rompono copia-incolla e ricerca se il PDF circola in digitale: segnalalo una volta, in nota.

## 3. Controlli

### Ortografia e grammatica
- Accenti: è/é ("Papas è"), francesismi (poché, flambé, cuvée, coulis), marchi (Estathé).
- Apostrofi: "qual è" senza apostrofo, "d'Asti" senza spazio.
- Concordanze: genere dei sostantivi (il gorgonzola → fuso), soggetto misto maschile/femminile → maschile plurale (barriques e tonneaux realizzati).
- Punteggiatura: virgola tra soggetto e verbo, virgola tra due principali (servono due punti o punto e virgola), frasi spezzate o senza verbo, spazio mancante dopo la virgola, doppi spazi.
- Termini stranieri e gastronomici: pico de gallo, picanha, sriracha, coulis.
- Maiuscole: nomi propri, località, produttori, denominazioni (DOP, Riviera), marchi nella grafia ufficiale (Coca-Cola, Sanpellegrino, Philadelphia). I nomi propri messi in minuscolo durante una revisione sono una regressione.

### Coerenza interna
- Stessa entità scritta sempre allo stesso modo: ragione sociale (Srl/SRL), marchi (DIAM/Diam), articolo davanti al nome aziendale ("Belbo Sugheri" contro "la Belbo Sugheri").
- Persona grammaticale unica (terza persona contro "noi").
- Formati uniformi: numerazione (`#1` contro `# 1`), prezzi (punto o virgola decimale, simbolo), decimali (0,10 non 0,1 accanto a 0,05), numeri di telefono spaziati allo stesso modo.
- Note e asterischi: ogni nota deve avere il suo richiamo nel testo, e viceversa.
- Grafici: legende duplicate o non abbinate alle linee, unità di misura sugli assi, fonte dei dati.
- Numeri: unità mancanti ("60 MLN" di cosa?), numeri che si contraddicono tra loro (capacità giornaliera contro volume annuo, tempi diversi per lo stesso fenomeno).
- Messaggi in contraddizione ("azienda leader" e "piccola realtà" nello stesso testo).
- La stessa formula usata per due cose diverse a poche righe di distanza.

### Menu di ristorazione
- Allergeni contro ingredienti, secondo i 14 allergeni del Reg. UE 1169/2011: gamberi → 2 crostacei, nocciole/mandorle/pistacchi/anacardi → 8 frutta a guscio, maionese → 3 uova, formaggi → 7, sesamo → 11, soia/teriyaki → 6. Segnala solo le incoerenze evidenti, come deduzione da confermare col cliente e non come fatto: la ricetta reale la conosce solo il ristorante.
- Prezzi incoerenti (formato piccolo che costa più del medio, stesso prodotto con prezzi diversi in due sezioni).
- Voci senza prezzo, numerazioni duplicate o saltate, asterisco dei prodotti congelati presente dove serve.

### Contenuti e affermazioni
- Nomi di prodotto, URL, date, dati tecnici, claim ("il primo", "leader"): verifica con una ricerca web quando è verificabile, citando la fonte e segnalando se ha più di 6-12 mesi.
- Quello che non riesci a verificare va in "Da verificare col cliente", dichiarato come supposizione.

## 4. Confronto con il testo del cliente

Voce per voce: titolo, descrizione, prezzo, allergeni, ordine delle voci. Conta le voci per sezione su entrambi i lati.

Classifica ogni differenza:
- **Diverso dal cliente**: errore introdotto in impaginazione (prezzo, allergeni, refuso, parola caduta). Bloccante.
- **Errore già nel testo del cliente**: va corretto, ma segnalato come modifica nostra da far riconoscere al cliente.
- **Modifica nostra rispetto al cliente** (correzioni, riordino di parole, allergeni aggiunti): non è un errore, ma serve la conferma del cliente.
- **Senza fonte**: voci, prezzi o sezioni del PDF che non compaiono nel testo del cliente. Elencale come non verificabili, senza dedurre se sono giuste.

## 5. Confronto con la versione precedente

Riparti dall'elenco della revisione precedente e dividi in:
- **Corretti**.
- **Ancora da correggere** (con la stessa tabella degli errori).
- **Errori nuovi**: regressioni introdotte nella nuova versione (nomi propri in minuscolo, correzioni parziali fatte su una sola occorrenza).
- **Novità non verificabili**: voci aggiunte o tolte senza fonte.

Una correzione fatta solo su alcune occorrenze (es. "pico de gallo" corretto in un punto e non in un altro) va segnalata come ancora aperta.

## 6. Formato della risposta

In italiano, conciso. Ordine:

1. **Errori**: tabella `Dove | Attuale | Correzione`. Prima i bloccanti (prezzi e allergeni diversi dal cliente), poi l'ortografia.
2. **Coerenza e stile**: elenco, ognuno con la proposta di correzione.
3. **Da verificare col cliente**: contenuti, numeri, claim e ambiguità che non puoi risolvere tu (es. "confit di cosa?").
4. **Da verificare a occhio**: possibili artefatti di estrazione.
5. **Copertura**: cosa hai controllato e cosa no (sezioni senza fonte, pagine viste solo come testo).

Distingui sempre i fatti verificati dalle deduzioni e dalle supposizioni. Non segnalare scelte di stile come errori: mettile tra le note, come opzionali.

## 7. Condividere la revisione

Se viene chiesto di condividere la revisione con il team ("mettilo su Drive", "crea un file") e il connettore Google Drive è disponibile:
- Crea un Google Doc con Drive `create_file`, `contentMimeType: text/html`, con gli stessi contenuti della risposta (tabelle per gli errori, elenchi per il resto), senza riferimenti alla conversazione. Se c'è una skill `google-workspace`, leggila prima.
- Titolo: `Revisione testi <documento o cliente>`.
- Verifica il contenuto con `read_file_content` dopo la creazione.
- Non condividere il file con nessuno senza un indirizzo email esplicito.
- Per revisioni successive dello stesso materiale, proponi di aggiungere una sezione al documento esistente invece di crearne uno nuovo.

Senza connettore Drive, scrivi la revisione in un file Markdown e dillo.
