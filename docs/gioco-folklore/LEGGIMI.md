# Gioco sul folklore italiano: pacchetto di lavoro

Aggiornato al 30 dicembre 2026. Contiene tutto quello che serve per riprendere il progetto in un'altra chat.

## Come riprendere

Allega lo zip alla nuova chat. Se la chat non accetta gli zip, allega solo `TUTTO-IN-UNO.md`. Poi incolla questo messaggio:

> Continuiamo un progetto già avviato: un gioco Android in realtà aumentata sul folklore italiano, in cui si redimono le creature invece di ucciderle. Nel pacchetto allegato leggi prima LEGGIMI.md e decisioni.md, poi gli altri documenti. Rispetta quello che è segnato come deciso. Quello che è segnato [proposta] si può ancora cambiare. Rispondimi in italiano, con parole semplici. Quando hai letto, dimmi in poche righe che cosa hai capito e partiamo dai punti ancora aperti.

## Che cosa c'è dentro

| File | Contenuto |
|---|---|
| [decisioni.md](decisioni.md) | Che cosa è deciso, proposto, ancora aperto |
| [concept.md](concept.md) | Idea, come si gioca, prime 25 creature con le storie, scelte delicate, fattibilità, prototipo |
| [bestiario-esteso.md](bestiario-esteso.md) | Altre 74 creature, controllo delle fonti, elenco di riserva |
| [mostro-finale.md](mostro-finale.md) | La centesima creatura e il finale |
| [sistema-di-gioco.md](sistema-di-gioco.md) | Scontro, dado, mosse, classi, livelli, armi, incantesimi, salvataggi, tono |
| [riserva-appunti.md](riserva-appunti.md) | Dettagli sulle creature non ancora sviluppate |
| [fonti.md](fonti.md) | Tutti i link raccolti, con quali pagine sono state lette |
| `dati/creature.csv` e `creature.json` | Le 100 creature in tabella, pronte per un foglio di calcolo o per il gioco |
| `dati/mosse.csv`, `classi.csv`, `livelli.csv`, `oggetti.csv`, `doni-creature.csv` | Le tabelle del sistema di gioco |
| `TUTTO-IN-UNO.md` | Gli stessi documenti in un file solo (c'è soltanto nello zip) |

I documenti fanno fede. Le tabelle in `dati/` sono ricavate da loro: se cambi un documento, vanno aggiornate.

## A che punto siamo

- Fase di ideazione. **Non è stato scritto codice.**
- 25 creature con storia lunga; 24 sono confermate da più fonti o da una pagina originale, Bérlic ha ancora fonti deboli.
- 74 creature con scheda breve. In gran parte hanno una sola fonte divulgativa e vanno verificate.
- Le prime 25 non hanno ancora un rango (comune, rara, antica), e nella tabella il loro punto debole è descritto nella storia.
- Mosse, classi e numeri sono completi sulla carta, mai provati.

## Prossimi passi consigliati

1. Rispondere ai punti aperti in [decisioni.md](decisioni.md).
2. Progettare nel dettaglio i quattro scontri del prototipo: Linchetto, Buffardello, Mazapégul, Borda.
3. Provare lo scontro su carta, con un dado vero, prima di programmarlo.
4. Prova tecnica su telefono: fotocamera, sagoma e aura colorata. È il rischio maggiore.
5. Verificare le schede partendo dalle fonti originali in [fonti.md](fonti.md).

## Avvertenze

- Le leggende sono riscritte con parole nostre. Il pacchetto non contiene copie dei siti né immagini, che appartengono ai loro autori.
- L'idea di partenza è stata raccontata a voce e poi ricostruita: se qualcosa non corrisponde al ricordo dell'autore, vale il ricordo dell'autore.
- Le informazioni su Google Play, ML Kit e licenze vanno ricontrollate prima di pubblicare, perché cambiano.
