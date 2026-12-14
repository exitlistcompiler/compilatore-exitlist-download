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

Il compilatore riconosce stagione e linea dal codice. Per il confronto carica le Gestioni linea pertinenti. Sono supportate sia le colonne Codice/Colore sia MP/Codice Colore.

## Usare il telefono

Apri una lista sul PC e premi **Collega telefono**. Scegli la rete e inquadra il QR con il telefono. Se il browser segnala il certificato locale, confronta indirizzo e impronta SHA-256 con quelli mostrati sul PC prima di proseguire. Il QR dà accesso alla lista e va tenuto privato.

### Fuori casa con Tailscale

1. Attiva [Tailscale su entrambi i dispositivi](https://tailscale.com/docs/how-to/connect-to-devices) nella stessa rete privata, con accesso consentito dal telefono al PC. Se lo hai attivato dopo aver aperto il pannello, premi **Interrompi collegamento** e riapri **Collega telefono**.
2. Scegli **Tailscale · anche fuori casa**. Prima di uscire inquadra il QR e verifica che si apra il lookbook. Per provare il collegamento a distanza, apri un look con i dati mobili e il Wi-Fi del telefono spento.
3. Per ritrovare la pagina anche se chiudi la scheda, attiva **Ricorda su questo telefono** su un dispositivo fidato e salva la pagina nei preferiti dello stesso browser. Evita la navigazione privata.
4. Lascia il compilatore aperto sul PC con Tailscale connesso. Puoi nascondere la finestra del QR. Il primo telefono abbinato può modificare la lista attiva. Se la cambi sul PC, premi **Aggiorna** sul telefono.

Il collegamento Tailscale resta attivo senza scadenza per inattività. Premi **Interrompi collegamento** o chiudi il compilatore per revocarlo. Per una nuova sessione inquadra il nuovo QR e aggiorna il preferito. L'app lascia invariate le impostazioni del PC. Usa solo dispositivi e reti autorizzati per i dati di lavoro.

### Sulla stessa rete locale

Scegli il Wi-Fi privato o un hotspot che consenta ai due dispositivi di comunicare. Questa modalità si chiude al cambio lista o dopo 45 minuti di inattività.

### Foto e cartellini

Apri un look e scegli **Scatta codice** per leggere un cartellino o **Foto look** per sostituire la foto. Controlla l'anteprima e premi **Invia al PC**. Sul PC premi **Apri foto** per trovare i JPEG in `Foto`, suddivisi per lista e posizione del look al momento dell'invio. Ogni invio crea un file distinto. Annullare la modifica in Excel lascia il JPEG in archivio.

### Controllare e riordinare gli articoli

Tocca un articolo per modificare la descrizione o il codice MPC. Per i codici inseriti con OCR, la scheda mostra la foto del cartellino e il dettaglio del codice prima delle tre letture. Tocca una delle immagini per aprirla a schermo intero. Premi **2×** per ingrandirla e trascina l'immagine per esaminarla. Le anteprime sono disponibili quando lo storico sul PC conserva le immagini associate all'articolo.

Per riordinare tieni premuta la riga finché si solleva. Trascinala tra gli altri articoli e rilascia per salvare sul PC. Se la lista è lunga, avvicina il dito al bordo superiore o inferiore per scorrere. Puoi anche toccare la riga e scegliere **Sposta articolo**.

## Aggiornamenti

Completa i lavori in coda, chiudi l'app e conserva una copia di sicurezza dell'intera cartella. Estrai lo ZIP in una cartella nuova. Prima di aprire il programma copia accanto all'eseguibile le tue cartelle `dati`, `runtime` e, se presente, `Foto`. In questo modo conservi liste, Gestioni linea, impostazioni e scatti.

Il pacchetto contiene l'applicazione, le risorse necessarie e le licenze dei componenti. I manuali e i rapporti di sviluppo restano fuori dallo ZIP.

Questa repository distribuisce soltanto l'app e le istruzioni. Le foto di lavoro, le liste compilate, i database personali e le credenziali restano esclusi dai pacchetti pubblicati.

Le nuove versioni vengono pubblicate dopo i controlli del pacchetto. I componenti di terze parti e le relative licenze sono inclusi nello ZIP.
