# hellobarrio-grafica

Strumenti per i lavori di grafica hellobarrio.

## Skill

- **revisione-testi**: controlla i testi di un PDF impaginato (menu, brochure, volantini) prima della stampa. Fa il controllo ortografico e di coerenza, il confronto voce per voce con i testi inviati dal cliente (prezzi e allergeni compresi) e il confronto con la versione precedente del PDF. Restituisce una tabella degli errori e gli elenchi di cosa va confermato col cliente. Si attiva da sola quando chiedi di controllare un PDF, oppure con `/hellobarrio-grafica:revisione-testi`.

## Installazione

```bash
claude plugin marketplace add hellobarrio/claude-marketplace
claude plugin install hellobarrio-grafica@hellobarrio
```

Se il marketplace è già aggiunto, aggiorna prima l'elenco con `claude plugin marketplace update hellobarrio`.
