# Ambito della repository

Questa repository pubblica è destinata alla **documentazione e alla presentazione di LOGOS – The Last Format**. Non distribuisce la build Windows né il progetto Unity completo.

## Cosa è incluso

- README e documentazione descrittiva del progetto.
- Galleria in [`docs/images/`](images/), con render dei personaggi, panoramiche dei tre livelli e dell'arena finale, e screenshot catturati durante la demo.
- File selezionati di configurazione Unity.
- `Packages/manifest.json`, `Packages/packages-lock.json` e versione dell'Editor, utili a identificare l'ambiente di sviluppo.
- Alcuni asset di configurazione URP nella cartella `Assets/Settings`.

Le immagini hanno provenienze differenti: i render mostrano i modelli dei personaggi, le panoramiche documentano il level design e gli screenshot mostrano momenti della demo in esecuzione (de-allocazione del mondo, camminata e combattimento).

## Cosa non è incluso

- Codice sorgente completo dei sistemi gameplay.
- Scene di gioco, prefab, Animator Controller e asset di animazione analizzati privatamente per approfondire la documentazione.
- Asset 3D e audio originali del gioco.
- Build eseguibile Windows e installer.
- Filmato gameplay, mantenuto privatamente.

La cartella `Assets` conserva soltanto alcuni asset di configurazione URP: non contiene i contenuti di gioco. La scena dimostrativa `SampleScene`, l'asset Input System generico e i file `TutorialInfo` del template Unity sono stati rimossi perché non appartenevano a LOGOS e potevano creare confusione. Di conseguenza, la repository **non è una copia completa del progetto Unity e non consente di ricostruire o generare la demo**.

Scene, prefab e controller esaminati per la documentazione provengono da un archivio separato e non sono pubblicati in questa repository.

## Stato

LOGOS ha raggiunto una demo giocabile sviluppata individualmente in circa cinque mesi. Il progetto non è attualmente in sviluppo attivo. La documentazione distingue le funzionalità presenti nella demo dagli elementi parziali o non implementati.

## Licenze e risorse di terze parti

Non è presente un file `LICENSE`: la repository non concede quindi una licenza open source esplicita né un'autorizzazione generale al riutilizzo dei contenuti originali. Le risorse di terze parti restano soggette alle rispettive licenze e condizioni d'uso.

Le fonti e le licenze esatte di alcune mesh e risorse audio non sono ancora state identificate nella documentazione. Prima di redistribuire il gioco o i relativi asset, è necessario verificare le fonti originali e i relativi diritti.
