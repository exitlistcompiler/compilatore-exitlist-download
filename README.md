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

1. Collega il PC e il telefono a una rete privata che consenta ai dispositivi di comunicare.
2. Sul PC apri una lista e premi **Collega telefono**. Inquadra il QR e apri il link nel browser. In caso di avviso sul certificato locale, confronta indirizzo e impronta SHA-256 con quelli sul PC prima di procedere.
3. Apri un look e scegli **Scatta codice** per leggere un cartellino o **Foto look** per sostituire la foto. Controlla l'anteprima e premi **Invia al PC**.
4. Sul PC premi **Apri foto** per trovare i JPEG nella cartella `Foto`, suddivisi per lista e posizione del look al momento dell'invio. Ogni invio crea un file distinto. Annullare la modifica in Excel lascia il JPEG in archivio.

Tieni il programma aperto e condividi il QR solo con chi può modificare la lista. Premi **Interrompi collegamento** al termine. La sessione termina anche al cambio lista o dopo 45 minuti di inattività.

## Aggiornamenti

Completa i lavori in coda, chiudi l'app e conserva una copia di sicurezza dell'intera cartella. Estrai lo ZIP in una cartella nuova. Prima di aprire il programma copia accanto all'eseguibile le tue cartelle `dati`, `runtime` e, se presente, `Foto`. In questo modo conservi liste, Gestioni linea, impostazioni e scatti.

Il pacchetto contiene l'applicazione, le risorse necessarie e le licenze dei componenti. I manuali e i rapporti di sviluppo restano fuori dallo ZIP.

Questa repository distribuisce soltanto l'app e le istruzioni. Le foto di lavoro, le liste compilate, i database personali e le credenziali restano esclusi dai pacchetti pubblicati.

Le nuove versioni vengono pubblicate dopo i controlli del pacchetto. I componenti di terze parti e le relative licenze sono inclusi nello ZIP.
