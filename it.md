# PageSafe PDF - Informativa sulla privacy

PageSafe PDF ("PageSafe" nell'app) si chiamava Invoice Check fino alla versione 1.0.1. È la stessa app.

[English](README.md) · [Deutsch](de.md) · [Español](es.md) · [Français](fr.md) · **Italiano** · [Nederlands](nl.md) · [Polski](pl.md) · [Português](pt.md) · [Tiếng Việt](vi.md) · [日本語](ja.md)

**Editore:** LongByte Software
**Ultimo aggiornamento:** 26 dicembre 2026
**Contatto:** longle.152.work@gmail.com

## I Suoi file

PageSafe apre e modifica i Suoi PDF, immagini e fatture sul Suo computer. File, testo delle pagine, password, nomi di file, nomi di cartelle, nomi dei fornitori, importi, coordinate bancarie e numeri fiscali non vengono mai inviati altrove. L'unica eccezione sono i numeri fiscali nei due controlli online descritti sotto, se Lei li attiva.

Alcuni dati vengono salvati sul Suo computer, nelle cartelle proprie dell'app (`com.invoicecheck.app` in `%APPDATA%` e `%LOCALAPPDATA%`):

- le coordinate bancarie che ha scelto di considerare attendibili, per fornitore, e i domini e-mail da cui provenivano le fatture attendibili del fornitore;
- i nomi dei fornitori e i numeri, le date e gli importi totali delle fatture controllate, per individuare i duplicati;
- le Sue note sulle chiamate ai fornitori: data, numero di telefono, persona, risultato e nota;
- il numero di file controllati in questo mese (piano Free), con un breve codice per ogni file al posto del nome;
- le Sue impostazioni, con il nome che ha inserito per i rapporti, se presente;
- in quanti giorni l'app è stata utile e quando ha chiesto una valutazione l'ultima volta;
- i percorsi degli ultimi file aperti (mostrati come file recenti; può svuotare l'elenco);
- le firme che ha creato (come immagini, per poterle riutilizzare; può rimuoverle una per una nell'app);
- le pagine che ha scansionato e non ancora salvato come PDF, con ordine, rotazioni e ritagli, così un arresto imprevisto non le fa perdere (nella cartella `scans`). Vengono eliminate quando salva il PDF o elimina la scansione;
- l'ultimo scanner e le ultime impostazioni di scansione usati, e gli scanner aggiunti tramite indirizzo;
- le copie degli allegati delle fatture ricevute via e-mail che ha controllato, in modo che possano essere mostrate. Vengono eliminate al successivo avvio dell'app;
- un registro errori (vedere sotto).

La disinstallazione dell'app rimuove queste cartelle. I file che ha salvato Lei, una cartella condivisa e l'icona sul Suo desktop restano finché non li elimina.

## Registro errori

Quando qualcosa va storto, l'app scrive una riga in un piccolo file sul Suo computer (`crash.log`): l'ora, la versione dell'app, il punto del programma e il messaggio di errore. I percorsi dei file, il testo tra virgolette doppie e gli indirizzi e-mail vengono rimossi dai messaggi dell'interfaccia dell'app. L'app non invia mai questo file. "Copia registro" ("Copy error log") nelle Impostazioni copia le ultime righe, con la Sua versione di Windows, in modo che possa incollarle in un messaggio per noi, se lo desidera.

## Icona sul desktop e Appunti

Al primo avvio, l'app del Microsoft Store mette una sola volta la sua icona sul Suo desktop. Può eliminarla o disattivarla nelle Impostazioni.

L'app copia testo negli Appunti solo quando Lei sceglie di copiare qualcosa. Non legge gli Appunti da sola. Non utilizza il microfono né la fotocamera.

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

## Cartella controllata (facoltativa, Pro)

Se sceglie una cartella da controllare nelle Impostazioni, l'app vi cerca nuove fatture mentre è aperta e le controlla sul Suo computer.

## Dati di utilizzo anonimi (facoltativi, disattivati per impostazione predefinita)

L'app chiede il consenso prima di inviare qualsiasi dato. Se acconsente, invia eventi anonimi come "un controllo è terminato", "un controllo non è riuscito", "non è stato possibile aprire l'anteprima", "un PDF è stato aperto" (con il numero di pagine), "uno strumento è stato usato" (con il nome dello strumento) o "l'app si è chiusa in modo anomalo nel file X, riga Y". Ci aiutano a individuare e correggere i problemi.

Ogni evento può includere: il nome dell'evento, la versione dell'app, l'impostazione della lingua di Windows, un numero di sessione casuale che cambia a ogni avvio dell'app e brevi codici o numeri, come il colore del risultato, il tipo di file (ad esempio `pdf`), il numero di file, se ha Pro o un codice di errore.

Gli eventi non includono mai il contenuto dei file, nomi di file, percorsi, nomi, importi, numeri bancari o fiscali. Prima dell'invio, l'app rimuove ogni valore che non abbia l'aspetto di un breve codice.

Gli eventi vengono inviati ad Aptabase ([aptabase.com](https://aptabase.com)), ospitato nell'UE o negli Stati Uniti. Aptabase non utilizza cookie né identificatori del dispositivo.

Può disattivare questa funzione in qualsiasi momento con l'interruttore "Invia dati di utilizzo anonimi" ("Send anonymous usage data") in basso a sinistra nell'app.

## Aggiornamenti

Gli aggiornamenti provengono dal Microsoft Store. L'app può chiedere allo Store se è disponibile un aggiornamento. A tale riguardo si applica l'informativa sulla privacy di Microsoft.

## Acquisti

Gli acquisti avvengono tramite il Microsoft Store. L'app chiede allo Store se possiede Pro e quanti controlli aggiuntivi Le restano. Noi non vediamo i Suoi dati di pagamento.

## Feedback

Il pulsante "Feedback" ("Feedback") apre la Sua app di posta elettronica con il Suo messaggio, la Sua valutazione in stelle, la versione dell'app e la lingua dell'app già compilati. Non viene inviato nulla finché non preme Invia nella Sua app di posta elettronica. Non viene allegata alcuna fattura né alcun file. Utilizziamo il Suo indirizzo e-mail solo per risponderLe e per migliorare l'app.

Se i dati di utilizzo anonimi sono attivi, l'app registra inoltre che è stato fornito un feedback, con la sola valutazione in stelle e l'argomento (ad esempio "idea"), mai il Suo messaggio.

L'app può chiederLe una valutazione, al massimo due volte. Valutazioni e recensioni passano attraverso il Microsoft Store, secondo le condizioni di Microsoft. Se i dati di utilizzo anonimi sono attivi, l'app registra solo se la finestra di valutazione dello Store è stata usata o chiusa, mai la Sua valutazione.

## Minori

PageSafe non è destinato ai minori. Non raccogliamo consapevolmente dati di minori.

## Modifiche

Se questa informativa cambia, la nuova versione sarà pubblicata all'indirizzo https://github.com/longbyte-software/invoice-check-privacy con una nuova data. La copia all'interno dell'app cambia con l'aggiornamento successivo.

## Contatti

Domande? Scriva a longle.152.work@gmail.com.
