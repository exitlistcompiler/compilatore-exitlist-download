# Compilatore ExitList

Applicazione portatile per Windows x64 di **Andrea Stretti**.

## Download

**[Scarica l'ultima versione per Windows](https://github.com/exitlistcompiler/compilatore-exitlist-download/releases/latest/download/CompilatoreExitList-Windows-x64-portable.zip)**

[Dettagli e versione corrente](https://github.com/exitlistcompiler/compilatore-exitlist-download/releases/latest) · [Checksum SHA256](https://github.com/exitlistcompiler/compilatore-exitlist-download/releases/latest/download/CompilatoreExitList-Windows-x64-portable.zip.sha256)

Il link resta lo stesso quando viene pubblicato un aggiornamento. Il download non richiede un account GitHub.

## Avvio

1. Scarica lo ZIP ed estrailo completamente in una cartella scrivibile.
2. Avvia **Compilatore ExitList.exe** dalla cartella estratta.
3. Conserva insieme l'eseguibile e tutte le sottocartelle del programma.

Il pacchetto contiene i modelli OCR e i componenti necessari. Puoi compilare le liste anche senza Excel installato. Le letture OCR avvengono sul PC.

## Importare i file Excel

In **Strumenti → Carica Gestione linea o offerta** scegli un file Excel con una colonna **Codice**, **Codice articolo** o **MP** e una colonna **Colore**, **Variante Colore** o **Codice Colore**. Il compilatore ricava stagione e linea dai codici e riconosce anche i modelli con una lettera in quinta posizione.

Puoi caricare più consegne della stessa stagione e linea in qualsiasi ordine. Usa nomi diversi per le consegne complementari e lo stesso nome per aggiornare una consegna. L’app cerca l’intero MPC in tutti i file pertinenti e conta una sola volta le varianti duplicate. Per aggiornare i colori della lista aperta, usa **Strumenti → Controlla codici della lista**.

Se alcune righe sono incomplete o ambigue, nel registro trovi il totale delle righe escluse e il motivo delle prime dieci. Puoi usare **Indietro** per ripristinare il catalogo precedente.

Con **Lista → Carica lista** puoi aprire direttamente un Lookbook già compilato. Se i separatori mancano o ci sono righe vuote in eccesso tra i look, il compilatore riallinea i blocchi riconoscibili nella copia di lavoro, anche quando sono già presenti i fogli tecnici. Il file originale rimane invariato.

## Aggiornare le foto e rinominare i look

Se vedi ancora una vecchia foto nella galleria, premi **Aggiorna**. L’app rilegge il file Excel e ricrea le miniature. Il comando è disponibile anche nella pagina aperta sul telefono.

Per ripristinare i nomi dopo un riordino, premi prima **Salva ordine**, poi **Rinomina tutti**. Dopo la conferma, il primo look si chiamerà `LOOK_1`, il secondo `LOOK_2` e così via. Anche i titoli personalizzati e quelli dei look vuoti vengono sostituiti. Le foto e gli articoli rimangono al loro posto. Con **Indietro** puoi ripristinare tutti i titoli precedenti in un solo passaggio.

## Gestire le fonti e confermare i verdi

Apri **Catalogo** per vedere i file in uso. Seleziona un file e scegli **Rimuovi dal database** per disattivare quella fonte e le aggiunte manuali associate. L’originale e le liste restano intatti. Puoi annullare con **Indietro**. Dopo una modifica al catalogo, ripeti **Controlla codici**.

Un MPC giallo da OCR passa al verde chiaro quando ha una struttura valida e coincide esattamente con una variante dei file caricati. Passa il mouse sulla cella per consultare le letture e la foto, se disponibile.

Usa **Conferma verdi del look** nel look aperto o **Conferma verdi della lista** dalla galleria. Entrambe le opzioni sono anche in **Strumenti**. Solo i verdi diventano bianchi e risultano verificati manualmente. Le letture restano nelle note.

## Esportare le foto dei look

Apri la lista e scegli **Esporta → Esporta foto**. Il programma crea sul Desktop una nuova cartella con il nome della lista e al termine propone di aprirla. Se hai già esportato la stessa lista, la nuova cartella ha un numero progressivo.

Ogni file riporta la posizione e il nome del look. Una foto usata in più look viene salvata per ciascuna posizione. I segnaposto **NEW LOOK** e le immagini dei cartellini sono esclusi. La lista e le esportazioni precedenti restano intatte.

## Usare il telefono

Apri una lista sul PC e premi **Collega telefono**. Scegli la rete e inquadra il QR con il telefono. Se il browser segnala il certificato locale, confronta indirizzo e impronta SHA-256 con quelli mostrati sul PC prima di proseguire. Il QR dà accesso alla lista e va tenuto privato.

### Fuori casa con Tailscale

1. Attiva [Tailscale su entrambi i dispositivi](https://tailscale.com/docs/how-to/connect-to-devices) nella stessa rete privata, con accesso consentito dal telefono al PC. Se lo hai attivato dopo aver aperto il pannello, premi **Interrompi collegamento** e riapri **Collega telefono**.
2. Scegli **Tailscale · anche fuori casa**. Prima di uscire inquadra il QR e verifica che si apra il lookbook. Per provare il collegamento a distanza, apri un look con i dati mobili e il Wi-Fi del telefono spento.
3. Attiva **Ricorda su questo telefono** su un dispositivo fidato e salva la pagina nei preferiti dello stesso browser. Evita la navigazione privata. Se arrivi da una versione precedente alla 1.1.4, esegui questo primo abbinamento con il nuovo QR e sostituisci il vecchio preferito.
4. Quando riapri il compilatore, attendi **Telefono · Tailscale** e apri il preferito. Il primo telefono abbinato può modificare la lista attiva. Se la cambi sul PC, premi **Aggiorna** sul telefono.

Il collegamento funziona mentre il PC è acceso, il compilatore è aperto e Tailscale è attivo su entrambi i dispositivi. Chiudendo il programma sospendi l'accesso. Alla riapertura il PC recupera l'abbinamento dalla cartella `runtime` con lo stesso account Windows. Puoi nascondere la finestra del QR.

Per disattivare il ripristino o cambiare telefono, apri il pannello **Telefono** sul PC e premi **Revoca abbinamento**. Se hai cancellato i dati del browser puoi inquadrare di nuovo il QR sul telefono abbinato. Se gli indirizzi Tailscale sono cambiati, revoca l'abbinamento e creane uno nuovo. Usa solo dispositivi e reti autorizzati per i dati di lavoro.

### Sulla stessa rete locale

Scegli il Wi-Fi privato o un hotspot che consenta ai due dispositivi di comunicare. Questa modalità si chiude al cambio lista o dopo 45 minuti di inattività.

### Gestire i look dal telefono

Tocca **Aggiungi look** nella galleria per aprire una nuova scheda in fondo alla lista.

Per togliere un look, aprilo e tocca **Svuota o elimina look** sotto gli articoli. Scegli un'opzione e conferma.

- **Svuota e mantieni la scheda** toglie gli articoli e ripristina la foto NEW LOOK. Il nome e la posizione restano invariati.
- **Elimina la scheda dal lookbook** rimuove il look da Excel. I successivi salgono di una posizione insieme ad articoli, foto e note. I nomi personalizzati restano invariati. Se rimane una sola scheda puoi svuotarla.

Per annullare l'ultima operazione usa **Indietro** sul PC.

Nella galleria, cancella l'eventuale ricerca e tieni premuta la scheda del look finché si solleva. Trascinala nella nuova posizione. Avvicina il dito al bordo per scorrere e rilascialo per salvare l'ordine in Excel. La foto e gli articoli seguono il look.

Per cambiare il nome, apri il look, tocca la matita accanto al titolo e premi **Salva sul PC**.

### Foto e cartellini

Apri un look e scegli **Scatta codice** per leggere un cartellino o **Foto look** per sostituire la foto. Controlla l'anteprima e premi **Invia al PC**. Sul PC premi **Apri foto** per trovare i JPEG in `Foto`, suddivisi per lista e posizione del look al momento dell'invio. Ogni invio crea un file distinto. Annullare la modifica in Excel lascia il JPEG in archivio.

### Controllare e riordinare gli articoli

Tocca un articolo per modificare la descrizione o il codice MPC. Per i codici inseriti con OCR, la scheda mostra la foto del cartellino e il dettaglio del codice prima delle tre letture. Tocca una delle immagini per aprirla a schermo intero. Premi **2×** per ingrandirla e trascina l'immagine per esaminarla. Le anteprime sono disponibili quando lo storico sul PC conserva le immagini associate all'articolo.

Confronta il codice con il cartellino e tocca **Codice verificato? Salva.** anche se il valore è già giusto. Quando il PC conferma il salvataggio, la cella MPC diventa bianca in Excel e sul telefono compare **Verificato manualmente**. Sul PC trovi la stessa dicitura passando il mouse sulla cella nell'anteprima.

Il codice deve avere una struttura valida. La conferma vale solo per quell'articolo e non aggiunge codici al database. Un successivo controllo della Gestione linea può evidenziare di nuovo l'articolo. Con **Indietro** sul PC puoi annullare la conferma.

Per riordinare tieni premuta la riga finché si solleva. Trascinala tra gli altri articoli e rilascia per salvare sul PC. Se la lista è lunga, avvicina il dito al bordo superiore o inferiore per scorrere. Puoi anche toccare la riga e scegliere **Sposta articolo**.

## Aggiornamenti

Completa i lavori in coda, chiudi l'app e conserva una copia di sicurezza dell'intera cartella. Estrai lo ZIP in una cartella nuova. Prima di aprire il programma copia accanto all'eseguibile le tue cartelle `dati`, `runtime` e, se presente, `Foto`. In questo modo conservi liste, Gestioni linea, impostazioni e scatti.

Il pacchetto contiene l'applicazione, le risorse necessarie e le licenze dei componenti. I manuali e i rapporti di sviluppo restano fuori dallo ZIP.

Questa repository distribuisce soltanto l'app e le istruzioni. Le foto di lavoro, le liste compilate, i database personali e le credenziali restano esclusi dai pacchetti pubblicati.

Le nuove versioni vengono pubblicate dopo i controlli del pacchetto. I componenti di terze parti e le relative licenze sono inclusi nello ZIP.
