# Pipeline audio e sound design

## Panoramica

Il sound design di **LOGOS – The Last Format** combina registrazioni realizzate direttamente dall'autore, risorse audio reperite online e composizioni sonore create tramite sovrapposizione di più sorgenti. La composizione e il montaggio dei suoni sono stati svolti con **Adobe Audition**.

La progettazione audio distingue due ambiti:
- effetti sonori legati a personaggi, nemici e azioni di gioco, costruiti combinando più suoni;
- audio ambientale e musica, generati con il supporto di strumenti di intelligenza artificiale.

## Raccolta delle sorgenti

Le sorgenti audio utilizzate appartengono a due categorie principali:

- **Registrazioni originali:** alcuni suoni sono stati creati registrando direttamente oggetti o situazioni reali tramite un registratore.
- **Risorse esterne:** altri suoni sono stati scaricati da una piattaforma online che mette a disposizione raccolte e pacchetti audio presentati come liberamente utilizzabili.

La piattaforma specifica e le licenze associate alle singole risorse non sono ancora identificate in questa documentazione.

## Sound design composito

Gli effetti di gioco non sono stati scelti necessariamente come singoli suoni già corrispondenti all'azione rappresentata. In diversi casi, piccole sorgenti sonore sono state assemblate e sovrapposte per creare un effetto originale, più coerente con l'identità visiva e narrativa del mondo di LOGOS.

Alcuni esempi descritti dall'autore:

| Effetto nel gioco | Sorgenti sonore combinate | Risultato ricercato |
|---|---|---|
| Attacco di Logic Error | Suono di un compressore durante la ricarica, un kick potente per l'impatto dei pugni sul pavimento e lo sfiato del compressore | Rappresentare le diverse fasi dell'attacco con un suono meccanico e d'impatto |
| Morte dei nemici (Bug) | Esplosione di una lampadina e interferenza sonora | Creare un effetto di disattivazione/rottura digitale |
| Camminata di Aster | Tasti di tastiera e un suono cristallino | Dare ai passi una qualità artificiale e un senso di ampiezza e vuoto |
| Proiettile/attacco a distanza di Runtime Exception | Due magneti ovali che si scontrano | Ottenere un suono distintivo per il colpo lanciato dal nemico |

Questi esempi mostrano il metodo adottato: partire da sorgenti riconoscibili, anche lontane dal loro contesto originale, e combinarle per evocare un evento specifico del gioco. Il risultato finale è una libreria di effetti sonori costruita su misura, non una semplice associazione tra azione e singolo file audio.

## Montaggio e composizione

Le registrazioni originali e i suoni scaricati sono stati assemblati e combinati tramite **Adobe Audition** per creare gli effetti audio utilizzati nel gioco.

Il risultato è quindi un sound design ibrido: alcune sorgenti sono state registrate appositamente, altre provengono da librerie audio esterne, mentre la composizione finale degli effetti è stata curata dall'autore.

## Audio ambientale e musica

Gli effetti ambientali e le musiche sono stati creati con il supporto di strumenti di intelligenza artificiale. Questa produzione è distinta dagli effetti sonori compositi di combattimento e dei personaggi descritti sopra.

Lo strumento o servizio di generazione utilizzato non è specificato nella documentazione attuale.

## Integrazione nel gioco

L'audio è stato integrato in Unity attraverso i manager dedicati al comparto sonoro. La documentazione tecnica descrive il pool globale di sorgenti audio 3D e i manager dedicati al giocatore, al boss e alla musica.

Per i dettagli sull'architettura runtime consulta [Architettura dei sistemi di gioco](SYSTEM_ARCHITECTURE.md) e [Mappa del codice C#](CODEBASE_MAP.md).

## Nota sulle licenze

La provenienza da una piattaforma che offre audio utilizzabili liberamente non identifica automaticamente la licenza applicabile a ogni singolo file. Prima di redistribuire la build o i file audio, occorre recuperare il nome della piattaforma, le pagine delle risorse utilizzate e le relative condizioni di licenza, incluse eventuali restrizioni di attribuzione, modifica o uso commerciale.
