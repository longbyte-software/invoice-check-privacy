# PageSafe PDF - Informativa sulla privacy

PageSafe PDF ("PageSafe" nell'app) si chiamava Invoice Check fino alla versione 1.0.1. È la stessa app.

[English](README.md) · [Deutsch](de.md) · [Español](es.md) · [Français](fr.md) · **Italiano** · [Nederlands](nl.md) · [Polski](pl.md) · [Português](pt.md) · [Tiếng Việt](vi.md) · [日本語](ja.md)

**Editore:** LongByte Software
**Ultimo aggiornamento:** 25 dicembre 2026
**Contatto:** longle.152.work@gmail.com

## I Suoi file

PageSafe apre e modifica i Suoi PDF, immagini e fatture sul Suo computer. File, testo delle pagine, password, nomi di file, nomi di cartelle, nomi dei fornitori, importi, coordinate bancarie e partite IVA non vengono mai inviati altrove.

Alcuni dati vengono salvati sul Suo computer, nella cartella propria dell'app (`%APPDATA%\com.invoicecheck.app`):

- le coordinate bancarie che ha scelto di considerare attendibili, per fornitore;
- i numeri e gli importi totali delle fatture controllate, per individuare i duplicati;
- il numero di file controllati in questo mese (piano Free);
- le Sue impostazioni;
- i percorsi degli ultimi file aperti (mostrati come file recenti; può svuotare l'elenco);
- le firme che ha creato (come immagini, per poterle riutilizzare; può rimuoverle una per una nell'app);
- le pagine che ha scansionato e non ancora salvato come PDF, con ordine, rotazioni e ritagli, così un arresto imprevisto non le fa perdere (nella cartella `scans`). Vengono eliminate quando salva il PDF o elimina la scansione;
- l'ultimo scanner e le ultime impostazioni di scansione usati, e gli scanner aggiunti tramite indirizzo;
- le copie degli allegati delle fatture ricevute via e-mail che ha controllato, in modo che possano essere mostrate. Vengono eliminate al successivo avvio dell'app.

La disinstallazione dell'app rimuove questa cartella.

## Scansione

La scansione avviene solo tra il Suo computer e il Suo scanner. Mentre la vista di scansione è aperta, l'app chiede a Windows quali scanner sono installati e chiede alla Sua rete locale quali scanner sono presenti (una normale richiesta mDNS, visibile ai dispositivi della stessa rete). Poi comunica direttamente con lo scanner che sceglie, per leggere le sue funzioni, avviare la scansione e ricevere le pagine.

L'app si collega solo a indirizzi della Sua rete locale. Rifiuta gli indirizzi internet. Le pagine scansionate vanno dallo scanner al Suo computer e da nessun'altra parte. Prima che apra la vista di scansione, l'app non cerca scanner.

## Controllo IVA online facoltativo (disattivato per impostazione predefinita)

Se attiva l'opzione "Controlla online le partite IVA dell'UE (VIES)" ("Check EU VAT numbers online (VIES)") nelle Impostazioni, l'app invia le partite IVA che trova in una fattura al servizio VIES della Commissione europea per verificare se sono registrate. Non viene inviato nient'altro: nessun file, nessun importo, nessuna coordinata bancaria. Consulti l'[informativa sulla privacy di VIES](https://ec.europa.eu/taxation_customs/vies/).

## Controllo ABN online facoltativo (disattivato per impostazione predefinita)

Se attiva l'opzione "Controlla online gli ABN australiani (ABN Lookup)" ("Check Australian ABNs online (ABN Lookup)") nelle Impostazioni, l'app invia gli Australian Business Number che trova in una fattura al servizio ABN Lookup dell'Australian Business Register, per verificare se sono attivi e a chi appartengono. Non viene inviato nient'altro. Consulti le [informazioni sulla privacy di ABN Lookup](https://abr.business.gov.au/).

## Aspetto delle fatture

Per segnalare quando una fattura ha un aspetto diverso da quelle precedenti di un fornitore, l'app salva, per ciascun fornitore, il nome del programma che ha creato ogni fattura, i nomi dei caratteri e il formato della carta. Questi dati restano nella cartella dell'app (o nella Sua cartella condivisa), come gli altri dati dei fornitori.

## Riga di comando (Pro)

La riga di comando funziona come l'app: legge i file sul Suo computer e mostra o salva il risultato sul Suo computer. Non invia nulla.

## Cartella condivisa (facoltativa)

Se sceglie una cartella condivisa nelle Impostazioni, le coordinate bancarie attendibili, la cronologia delle fatture e le note di richiamata vengono archiviate in quella cartella invece che solo su questo computer. Chiunque possa aprire quella cartella può leggerli. L'app non carica la cartella in alcun luogo; lo fa il Suo servizio di sincronizzazione (ad esempio OneDrive), secondo le proprie condizioni.

## Dati di utilizzo anonimi (facoltativi, disattivati per impostazione predefinita)

L'app chiede il consenso prima di inviare qualsiasi dato. Se acconsente, invia eventi anonimi come "un controllo è terminato", "un controllo non è riuscito", "non è stato possibile aprire l'anteprima", "un PDF è stato aperto" (con il numero di pagine), "uno strumento è stato usato" (con il nome dello strumento) o "l'app si è chiusa in modo anomalo nel file X, riga Y". Ci aiutano a individuare e correggere i problemi.

Ogni evento può includere: il nome dell'evento, la versione dell'app, l'impostazione della lingua di Windows, un numero di sessione casuale che cambia a ogni avvio dell'app e brevi codici, come il colore del risultato, il tipo di file (ad esempio `pdf`) o un codice di errore.

Gli eventi non includono mai il contenuto dei file, nomi di file, percorsi, nomi, importi, numeri bancari o fiscali. Prima dell'invio, l'app rimuove ogni valore che non abbia l'aspetto di un breve codice.

Gli eventi vengono inviati ad Aptabase ([aptabase.com](https://aptabase.com)), ospitato nell'UE o negli Stati Uniti. Aptabase non utilizza cookie né identificatori del dispositivo.

Può disattivare questa funzione in qualsiasi momento con l'interruttore "Invia dati di utilizzo anonimi" ("Send anonymous usage data") in basso a sinistra nell'app.

## Aggiornamenti

Gli aggiornamenti provengono dal Microsoft Store. L'app può chiedere allo Store se è disponibile un aggiornamento. A tale riguardo si applica l'informativa sulla privacy di Microsoft.

## Acquisti

Gli acquisti avvengono tramite il Microsoft Store. Noi non vediamo i Suoi dati di pagamento.

## Feedback

Il pulsante "Feedback" ("Feedback") apre la Sua app di posta elettronica con il Suo messaggio, la Sua valutazione in stelle, la versione dell'app e la lingua dell'app già compilati. Non viene inviato nulla finché non preme Invia nella Sua app di posta elettronica. Non viene allegata alcuna fattura né alcun file. Utilizziamo il Suo indirizzo e-mail solo per risponderLe e per migliorare l'app.

Se i dati di utilizzo anonimi sono attivi, l'app registra inoltre che è stato fornito un feedback, con la sola valutazione in stelle e l'argomento (ad esempio "idea"), mai il Suo messaggio.

Valutazioni e recensioni passano attraverso il Microsoft Store, secondo le condizioni di Microsoft.

## Minori

PageSafe non è destinato ai minori. Non raccogliamo consapevolmente dati di minori.

## Modifiche

Se questa informativa cambia, la nuova versione sarà pubblicata a questo indirizzo con una nuova data.

## Contatti

Domande? Scriva a longle.152.work@gmail.com.
