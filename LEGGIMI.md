# Race Analysis 44Cup Cartagena · Phi!Number® — sito con più regate

```
index.html                                           l'app
data/races.json                                      l'elenco delle regate (i pulsanti della home)
data/race-2026-11-15-44cup-cartagena-2026-race-10.json   una regata (un file per regata)
data/onboard.json                                    le partenze lette dai log di bordo, di tutti i giorni
```

Password per Load KML, Load log raw, Load log clean, Load history, Publish e Delete: **Phi-spinnaker-259**

---

## Aggiornare il sito già pubblicato (passaggio a questa versione)

1. Nel repository su GitHub carica, sostituendo i vecchi, **index.html** e tutto il contenuto della cartella **data** di questo zip (**Add file → Upload files**, poi **Commit changes**).
2. Se vuoi, cancella i file vecchi che non servono più: `data/race.json` e `data/example-cartagena-r10.json`.

## Aggiungere una nuova regata

1. Apri il sito e premi **Load KML** (password). Carica i KML della regata, uno per barca.
2. Se hai il log di bordo completo di quel giorno, premi **Load log raw** e caricalo (tabella delle partenze). Un solo log per giorno basta per tutte le regate del giorno.
3. Controlla ora di partenza, TWD e numero di lati.
   Se le boe o la linea di partenza non sono nel punto giusto: nella sezione **Map and replay** premi **Edit marks**, trascina Pin, RC e le boe nella posizione corretta e premi **Done editing**. In alternativa, sotto la mappa compare una tabella con latitudine e longitudine di Pin, RC, boe e arrivo: scrivi gradi e primi con decimali, come sulla carta (`37° 32.316' N` e `1° 1.710' W`: gradi nel primo campo, primi nel secondo, N/S o E/W dal menu) e premi Invio. L'analisi si ricalcola. **Reset marks** torna alle posizioni automatiche.
   Il segno tra L2 e L3 (e in generale alla fine di ogni lato di poppa che non è l'arrivo) è un **cancello** con due boe, *Gate 2 · left* e *Gate 2 · right*, sinistra e destra guardando sottovento (come le vede chi arriva in poppa). Sulla mappa, orientata con il vento dall'alto, la boa sinistra appare quindi a destra.
   **Arrivo:** finché non tocchi la boa d'arrivo, l'ordine d'arrivo è stimato dal calo di velocità dopo il traguardo. Se sposti o scrivi la posizione di *Finish · mark*, l'arrivo diventa il momento in cui ogni barca taglia la linea d'arrivo. Per avere la linea esatta inserisci anche *Finish · committee boat*; senza, la linea passa dalla boa perpendicolare all'ultimo lato. Una barca che non taglia la linea risulta non arrivata.
4. Premi **Publish**. Si apre un riquadro con un pulsante **Download** per ogni file: premili tutti.
   - `race-<data>-<nome>.json` → la nuova regata
   - `races.json` → l'elenco aggiornato (con le regate di prima più la nuova): **senza questo il pulsante non compare**
   - `onboard.json` → solo se hai caricato un log
   Con Chrome o Edge sul computer puoi usare invece **Save all to a folder…**: scegli una volta la tua cartella `data` (per esempio una copia sul computer) e i file vengono scritti lì con il nome esatto, sostituendo i vecchi, senza copie "(1)".
5. Su GitHub apri la cartella **data**, poi **Add file → Upload files**, trascina tutti i file scaricati e premi **Commit changes**.
6. Dopo qualche minuto (GitHub può impiegare fino a 10 minuti ad aggiornare) la home mostra un pulsante in più. Le regate di prima restano. Se non lo vedi, ricarica con Ctrl+F5 (Cmd+Shift+R su Mac).

Se aggiungi più regate di fila senza ricaricare la pagina, carica su GitHub i file dell'**ultimo** Export: il `races.json` più recente le contiene tutte.

## Eliminare una regata

1. Apri la home del sito e premi **Manage races (owner)** in fondo alla pagina, poi inserisci la password.
2. Sotto la regata da togliere premi **Remove from site** e conferma.
3. Premi **Download**: scarica il nuovo `races.json` senza quella regata.
4. Su GitHub, nella cartella **data**: **Add file → Upload files**, carica `races.json` (sostituisce il vecchio), **Commit changes**.
5. Facoltativo: apri il file della regata (`race-….json`), premi **…** in alto a destra → **Delete file** → **Commit changes**.

## Correggere una regata già pubblicata

Aprila dalla home, inserisci la password (per esempio premendo Load KML e poi Annulla), correggi ora di partenza, TWD o lati e premi **Publish**. Ricarica i due file su GitHub.

## Come vengono usati i log

Il log di un giorno contiene tutte le partenze di quel giorno: l'app le trova dal timer di regata. In ogni regata la tabella "Onboard start data" mostra le partenze di quel giorno ed evidenzia quella con l'ora più vicina (entro 10 minuti). Se l'ora di partenza della regata era solo stimata dalle tracce, viene sostituita con quella esatta del log.

## Daily report e database dei log di bordo

In home le regate sono raggruppate per giorno. Accanto alle regate di un giorno compare **Daily report** quando il database contiene il log di quel giorno.

**Caricare lo storico (una volta sola):**
1. Premi **Load history**, inserisci la password e scegli **Choose files** (uno o più .csv) oppure **Choose a folder** (tutti i .csv della cartella, sottocartelle comprese).
2. L'app li legge (può volerci qualche minuto), li riduce a un valore al secondo e li divide per giorno. I dati non vengono filtrati: si usano così come sono.
3. Premi **Publish** e carica su GitHub, nella cartella **data**, i file `history.json` e `logs.json`.

**Ogni giorno di regata:**
1. **Load log raw** con il log completo del giorno: serve solo per la tabella delle partenze e l'ora esatta dello sparo.
2. **Load log clean** con il log pulito (colonne Andatura, Tratto, SeaState): crea il daily report e aggiunge il giorno al database.

Se scegli il file sbagliato, la web app lo scarta e ti dice quale pulsante usare.

`history.json` contiene tutto il database, quindi va ricaricato ogni volta. Un giorno pesa circa 300 KB. Se carichi di nuovo un giorno già presente, viene sostituito.

## Cartelle: anni, eventi, giorni

**All races** apre le cartelle 2026 e 2027. Dentro ci sono gli eventi (Cartagena; Antigua 1st e 2nd, Sardinia Match Race, Marstrand, Porto Cervo - Worlds, La Palma, Canary Islands) e in ogni evento sei giorni: Training day, Practice Race, Race Day 1–4. Sotto ogni evento è scritto quante regate contiene, oppure "Empty".

**Dove finisce quello che carichi.** La web app riconosce la cartella da sola e te la mostra nella finestra di conferma, dove puoi correggerla. Per spostare una regata pubblicata usa **Move to…** sotto la regata, poi Export e carica `races.json`.

**All data** mostra, con le stesse cartelle, tutto quello che il sito usa: per ogni regata la cartella con i kml caricati e le tracce delle barche, i log completi (partenze), i giorni del database (log puliti) con i nomi dei file, e in "Not assigned" i giorni dello storico senza evento. La pagina si aggiorna da sola a ogni caricamento. Per renderla visibile a tutti, carica anche `files.json` insieme agli altri file dell'Export.

## Archivio completo dei log

Ogni log caricato (Load log raw, Load log clean, Load history) viene conservato per intero, con **tutte le colonne**, un valore al secondo, in `data/logs/raw-AAAA-MM-GG.json.gz` e `data/logs/clean-AAAA-MM-GG.json.gz` (compressi: circa 2 MB per un log completo, 0.7 MB per uno pulito). Si pubblicano insieme agli altri file con Publish. In **All data**, nella cartella del giorno, ogni archivio ha **Download** e **Delete**. Così le analisi future potranno usare qualsiasi colonna senza ricaricare i file.

## Daily report: intervalli, replay e target

Il daily report di un giorno mostra in alto la **lista degli intervalli** (orario, titolo, condizioni). Cliccandone uno si apre la sua analisi:
- **testata**: titolo, numeri principali (durata, TWS, boat speed, TWA, AWA, heel, TTAB) e i setting dell'albero e delle vele (V1, D1, D2, Rake, Jib, Spi, Main, Battens, Choke);
- **Today**: il replay della regata con lo slider (Charisma in rosso, le altre barche in grigio) e la tabella **Data by wind range**: righe ogni 2 nodi da 4 a 30 kn (il TWS di ogni secondo è la media dei 5 secondi intorno), colonne TTAB, Rudder, Heel, SOG, COG, Heading, Boat speed, TWA, AWA, Forestay. Cliccando il nome di una colonna la si sceglie per il confronto con lo storico; con ‹ › o trascinandola la si sposta (TWS resta fissa);
- **Vote beat**: chiunque apra il sito può votare **Save for target** o **Discard** (al primo voto scrive il suo nome);
- **History**: una tabella per ogni intervallo del database dei target con lo stesso stato del mare, la stessa andatura (bolina / poppa) e fasce di vento in comune, anche di altri eventi o di giorni precedenti dello stesso evento: TWS, il dato scelto (target, oggi, differenza) e i setting di quell'intervallo, in rosso quelli diversi da oggi.

**Da dove vengono i dati.** Nessun file nuovo da caricare: i valori al secondo vengono dal database del daily report (`history.json`), la posizione GPS di Charisma dall'archivio del log (`logs/clean-AAAA-MM-GG.json.gz`), le altre barche dalle regate pubblicate per quella data (Load KML). I pulsanti di caricamento sono quelli di sempre.

**Cosa fa solo il proprietario (pulsante Admin, con la password).**
1. **+ Add interval**: titolo, orario di inizio e fine (ora locale della località), stato del mare (dal log o scelto a mano) e setting. **Edit** e **Delete** sotto il titolo di ogni intervallo.
2. Sotto Vote beat vede i **risultati dei voti** (quanti e chi) e decide con **Add to the target database** se l'intervallo entra nei target.
3. Poi **Publish**: vengono pubblicati `intervals.json` (intervalli e setting) e `targets.json` (database dei target).

**Foto di bordo.** Con **Load photos** si sceglie la cartella delle foto del giorno: muovendo lo slider del replay compare la foto di quel secondo (cliccandola si ingrandisce). Le foto restano sul computer, non vengono pubblicate.

## Voti, note ed email delle 23:59: aggiornare lo script Google (una volta sola)

Sotto **Vote beat** chiunque può votare (**Save for target** / **Discard**) e scrivere commenti o correzioni in **Send notes**. Voti e note vanno allo stesso script Google del crew survey (stesso indirizzo). Ogni sera alle **23:59** lo script manda a arancina@phi-number.com un'email con i voti e le note della giornata, e per ogni intervallo votato il totale dei voti. Se nella giornata non è arrivato nulla, l'email lo dice. Nella parte admin del sito vedi comunque i risultati in ogni momento.

Per attivarlo:
1. Apri lo script su script.google.com, sostituisci tutto il codice con quello di `invio-automatico.gs` e salva.
2. In **Project Settings** (ingranaggio) controlla che il **Time zone** sia il tuo (es. `(GMT+01:00) Zurich`): le 23:59 sono in quel fuso.
3. Esegui una volta **setupDailyEmail** (accetta le autorizzazioni che chiede): attiva l'email di ogni sera.
4. Facoltativo: esegui **testDaily** per ricevere subito un'email di prova.
5. **Deploy › Manage deployments**, matita sul deployment esistente, **Version: New version**, **Deploy**. L'indirizzo resta lo stesso, quindi nel sito non va cambiato nulla.

Finché lo script non è aggiornato, nella parte admin compare “The vote results could not be read” e voti e note non arrivano. Il crew survey continua a funzionare come prima.

## Caricare: il flusso automatico

1. Premi **Load KML**, **Load log raw** o **Load log clean** e scegli i file.
2. La web app riconosce da sola la cartella: l'evento dal nome nel file (per esempio "Cartagena") o dai dati dei giorni vicini; il giorno dalla data, confrontandola con i giorni già noti (15 nov = Race Day 4, quindi 14 nov = Race Day 3…). Se trova già dati della stessa data, usa la stessa cartella.
3. Si apre una finestra con la cartella proposta e il motivo della scelta: se serve correggila con i due menu.
4. Premi **Upload and publish**: i dati vengono caricati e, se la pubblicazione diretta è collegata, pubblicati subito sul sito. All races e All data si aggiornano da soli.

## Reset

Il pulsante **Reset** (visibile dopo la password) cancella tutti i dati: regate, partenze, database dei log e l'elenco dei file, sia nella pagina sia su GitHub (cartella data). Restano solo le cartelle vuote. Chiede una seconda password: **6969**. Non si può annullare.

## Pubblicare direttamente dalla web app (consigliato)

Il pulsante **Publish** può scrivere i file direttamente su GitHub, senza scaricarli e ricaricarli. Serve una chiave di accesso, da creare una volta sola:

1. Su github.com, in alto a destra, apri la tua foto → **Settings** → in fondo al menu a sinistra **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. Token name: `race-analysis`. Expiration: la durata che preferisci (alla scadenza se ne crea un'altra).
3. **Repository access** → **Only select repositories** → scegli `race-analysis`.
4. **Permissions** → **Repository permissions** → **Contents** → **Read and write**.
5. **Generate token** e copia la chiave (inizia con `github_pat_`). GitHub la mostra una sola volta.
6. Nella web app: password → **Publish** → **Set up direct publishing** → incolla la chiave → **Save and test**. Utente e repository sono già compilati.

La chiave resta solo nel browser di quel computer: non è scritta nel sito. Su un altro computer va inserita di nuovo. Con **Forget key** la cancelli dal browser; su GitHub puoi revocarla in qualsiasi momento.

Da quel momento: carichi i dati → **Publish** → **Publish now**. Dopo 1–2 minuti ricarica la pagina e i cambiamenti sono visibili a tutti.

## Eliminare dati

In **All data** (con la password) ogni elemento ha **Delete**: regate, singole partenze, log completi di un giorno, giorni del database. Anche sotto ogni regata in All races c'è **Delete**. L'eliminazione diventa definitiva sul sito quando premi **Publish**. Con la pubblicazione diretta anche il file della regata viene cancellato da GitHub.

All data controlla ogni volta che i file elencati esistano davvero sul sito. Se un file è stato cancellato a mano da GitHub, compare in rosso "missing on the site".

## Prima pubblicazione su GitHub Pages

1. Account su github.com (il nome utente entra nel link).
2. **New repository** → nome `race-analysis`, **Public** → **Create repository**.
3. **Add file → Upload files**: index.html e la cartella data → **Commit changes**.
4. **Settings → Pages** (se Settings non si vede, è nel menu "…") → Source: **Deploy from a branch** → **main** / **(root)** → **Save**.
5. Link: `https://NOMEUTENTE.github.io/race-analysis/`

## Da sapere

- La password blocca i pulsanti, ma in un sito statico il codice è leggibile. Quello che vedono gli altri cambia solo quando **tu** carichi i file su GitHub.
- Con un repository pubblico, i file delle regate sono scaricabili da chi conosce il link.
