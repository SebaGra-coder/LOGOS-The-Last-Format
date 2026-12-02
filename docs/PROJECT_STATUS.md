# Stato del progetto e funzionalità

Questa pagina riassume lo stato raggiunto da **LOGOS – The Last Format** nella demo giocabile realizzata per il progetto universitario. Distingue le funzionalità presenti nella demo dagli elementi rimasti parziali o non implementati.

> **Stato generale:** demo Windows giocabile completata. Il progetto non è attualmente in sviluppo attivo.

## Funzionalità presenti nella demo

| Area | Stato | Descrizione |
|---|---|---|
| Struttura di gioco | Presente | Tre livelli e un'arena finale, con progressione fino alla sequenza conclusiva Tabula Rasa. |
| Movimento del protagonista | Presente | Movimento di Aster tramite Unity Input System e fisica con Rigidbody. |
| Combattimento | Presente | Stylus con combo a tre attacchi, gestione dell'energia e Vettore di Collisione come dash offensivo. |
| Nemici | Presente | Quattro avversari con comportamenti distinti: Logic Error, Memory Leak, Runtime Exception e Critical Failure. |
| Arene | Presente | Incontri con barriere e ondate di nemici configurate per i diversi livelli. |
| Ambiente dinamico | Presente | De-allocazione e successiva riallocazione delle singole piattaforme. |
| Audio | Presente | Manager audio dedicati, gestione delle sorgenti e sound design contestuale. |
| Sequenza finale | Presente | Tabula Rasa con white-out e terminale testuale. |
| Build | Realizzata | Build eseguibile per Windows, confezionata tramite Inno Setup e conservata privatamente. |

## Elementi parziali

| Area | Stato raggiunto |
|---|---|
| UI e HUD | Elementi implementati con Unity UI; rifinitura e completezza parziali. Menu, finestre tutorial, schede informative dei nemici e altri elementi sono presenti. |
| Menu | Versione minimale, realizzata con Unity UI: consente di iniziare, mettere in pausa o uscire. |
| Shader e VFX | Alcuni elementi sono parziali. |

## Elementi non implementati

- **Sistema completo di progressione e potenziamento:** previsto dal design originario, ma non realizzato nella demo. La presentazione descriveva Sorgenti di Codice ottenute dai nemici, Punti di Accesso all'Assioma e potenziamenti alle statistiche Forza, Destrezza e Integrità, insieme a un bilanciamento progressivo della difficoltà. Questi elementi non sono funzionalità disponibili nella build finale.
- **Rifinitura dell'interfaccia:** la UI è stata realizzata nella fase finale del progetto, dando priorità alla funzionalità degli elementi rispetto alla rifinitura visiva e alla coerenza complessiva.

## Test e valutazione

- La demo è stata provata da alcuni amici in poche sessioni informali di utilizzo.
- Durante l'esame, il progetto è stato presentato con una presentazione PowerPoint e l'autore ha giocato personalmente alla demo in tempo reale davanti al professore.
- Non è stata condotta una campagna strutturata di QA o playtesting.

Per i dettagli consulta [Test e valutazione della demo](TESTING_AND_FEEDBACK.md). La visione progettuale iniziale e le funzionalità previste ma non realizzate sono raccolte in [Concept e obiettivi originari](ORIGINAL_DESIGN.md).

## Limitazioni note

- La demo presenta alcuni bug non bloccanti.
- Non sono state svolte ottimizzazioni specifiche delle prestazioni.
- La durata media della demo è indicativamente di 15–30 minuti e varia in base all'abilità del giocatore.
- Il progetto non è attualmente in sviluppo attivo.

Queste informazioni descrivono lo stato documentato della demo e non costituiscono una dichiarazione di test prestazionali, certificazione o compatibilità oltre alla piattaforma Windows indicata.

## Distribuzione e repository

La build Windows e il filmato gameplay sono mantenuti privatamente. La repository pubblica è orientata alla presentazione e alla documentazione: non contiene il progetto Unity completo né il codice sorgente gameplay completo.

Per i dettagli sul materiale incluso ed escluso, consulta [Ambito della repository](REPOSITORY_SCOPE.md).
