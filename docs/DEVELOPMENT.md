# Processo di sviluppo

## Contesto

LOGOS – The Last Format è stato sviluppato individualmente in circa cinque mesi, dall'ideazione alla realizzazione della demo giocabile per un esame universitario.

## Responsabilità

Il lavoro individuale ha incluso:
- Ideazione e game design.
- Programmazione dei sistemi di gioco in Unity/C#.
- Configurazione dell'esperienza per PC Windows con input da tastiera e mouse.
- Modellazione degli asset 3D.
- Costruzione manuale dei livelli.
- Integrazione delle animazioni.
- Realizzazione del menu, delle finestre tutorial, delle schede informative dei nemici e degli altri elementi di interfaccia tramite Unity UI, nella fase conclusiva del progetto.
- Effetti particellari creati direttamente in Unity, realizzazione e configurazione degli effetti visivi e integrazione tecnica. Tra gli elementi documentati: la trasformazione Vettore/Aster e la resa ambientale del Void; per i dettagli, consulta [Effetti visivi, particellari e shader](VFX_AND_SHADERS.md).
- Registrazione diretta di alcuni effetti, montaggio e composizione di effetti sonori con Adobe Audition, generazione di musica e audio ambientale con strumenti di intelligenza artificiale e integrazione in Unity.
- Creazione della build Windows.

## Workflow

Notion è stato utilizzato come planner. Gemini è stato utilizzato come supporto per la pianificazione delle concept art e delle palette cromatiche dei livelli, oltre che per alcune parti della base del codice e del workflow. La progettazione concreta e la costruzione dei livelli — distribuzione delle piattaforme, percorsi, ostacoli, posizionamento dei nemici e asset ambientali — sono state svolte manualmente dall'autore. Per i dettagli, consulta [Level design e costruzione degli ambienti](LEVEL_DESIGN.md). Il progetto non ha adottato un workflow Git/GitHub durante lo sviluppo originario.

La UI è stata affrontata nella parte finale dello sviluppo; la priorità è stata completare gli elementi necessari alla demo più che rifinirne l'aspetto visivo.

La build Windows è stata realizzata con Unity e confezionata tramite Inno Setup.

La visione progettuale iniziale utilizzata per la presentazione accademica è raccolta in [Concept e obiettivi originari](ORIGINAL_DESIGN.md), che distingue gli obiettivi del pitch dalle funzionalità effettivamente presenti nella demo.

## Test e valutazione

Durante lo sviluppo, la demo è stata fatta provare ad alcuni amici per un numero limitato di test informali di utilizzo. Non si è trattato di una campagna strutturata di QA o playtesting. La versione finale è stata presentata dal vivo durante l'esame: l'autore ha illustrato il progetto con una presentazione PowerPoint e ha giocato personalmente alla demo in tempo reale davanti al professore.

Per maggiori dettagli sui limiti delle prove svolte, consulta [Test e valutazione della demo](TESTING_AND_FEEDBACK.md).

## Stato attuale

La demo è disponibile in una build eseguibile Windows, mantenuta privatamente. Il progetto non è attualmente in sviluppo attivo per mancanza di tempo da dedicare al suo completamento e alla rifinitura. Sono presenti alcuni bug non bloccanti.

Questa repository è destinata alla documentazione e alla presentazione del progetto; il codice sorgente completo e la build non sono distribuiti qui.
