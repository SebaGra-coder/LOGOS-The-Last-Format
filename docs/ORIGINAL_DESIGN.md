# Concept e obiettivi originari

## Provenienza e scopo

Questa pagina ricostruisce la visione progettuale descritta nella presentazione PowerPoint utilizzata per l'esame universitario di **LOGOS – The Last Format**. Il documento conserva il punto di vista del pitch: obiettivi di design, intenzioni narrative, meccaniche previste e posizionamento immaginato.

**Nota importante:** una funzionalità descritta nella presentazione non è automaticamente una funzionalità presente nella demo finale. Per lo stato effettivo dei sistemi fanno fede le pagine [Stato del progetto](PROJECT_STATUS.md), [Gameplay e sistemi](GAMEPLAY.md) e [Architettura dei sistemi di gioco](SYSTEM_ARCHITECTURE.md). Le parti non confermate come implementate sono indicate come intenzioni o obiettivi originari.

## Struttura della presentazione d'esame

Il PowerPoint utilizzato durante l'esame è composto da **15 slide** e include note del relatore. Il percorso espositivo passa dall'ambientazione e dal conflitto narrativo alla presentazione di Aster e dei Bug, quindi affronta direzione artistica, vocabolario sonoro, level design e narrazione diegetica, obiettivi di sistema, meccaniche di precisione, progressione, strategia produttiva, architettura tecnica e mercato di riferimento.

Questa pagina conserva anche le informazioni presenti nelle note del relatore, che approfondiscono alcune meccaniche non descritte estesamente nel testo visibile delle slide.

## Ambientazione e tema narrativo

La storia è ambientata in **SYNTÁXIS**, un'architettura logica che in passato funzionava come archivio di dati e memorie. La corruzione accumulata — dati obsoleti, memorie frammentate e processi incompiuti — ha portato il sistema a un collasso irreversibile.

Il protocollo **LOGOS** viene attivato quando il sistema raggiunge il punto di non ritorno. Il protagonista, **Aster**, è concepito come un protocollo di sanitizzazione finale: non deve salvare SYNTÁXIS, ma attraversarlo e portare a termine il **Format Totale**.

Il conflitto centrale è rappresentato come uno scontro tra **Logica e Memoria**. I Bug non sono semplicemente mostri malvagi: incarnano residui di dati, ricordi e processi che resistono alla cancellazione. La presentazione associa, per esempio, i Memory Leak a frammenti di vecchie foto o documenti e i Logic Error alle fondamenta corrotte del sistema.

Il Critical Failure è descritto come un ex protocollo di sicurezza, diventato l'ultimo custode della memoria e avversario di Aster nel percorso verso il nucleo.

## Linguaggio visivo e feedback

La direzione artistica proposta ruota attorno a uno stile **poly-art** geometrico e minimale. La presentazione contrappone la silhouette pulita di Aster alle forme asimmetriche e corrotte dei Bug, così che il disegno dei personaggi contribuisca alla leggibilità degli scontri.

Un elemento centrale è il **Flusso Cromatico** sulla testa di Aster: ciano, oro e glitch sono pensati come segnali diegetici per comunicare lo stato del protagonista e alcuni feedback di gioco senza dipendere esclusivamente da un HUD invasivo.

La presentazione definisce inoltre un “Vocabolario Sonoro”: azioni e cambiamenti di stato dovrebbero essere riconoscibili attraverso segnali acustici specifici. Viene proposta la sovrapposizione di sorgenti Foley e suoni elettronici, oltre all'abbassamento e all'ovattamento della musica nei momenti in cui Aster subisce danno, come feedback della rottura del flusso operativo. Questo specifico comportamento è riportato come intenzione di design e non viene assunto come implementato nella build senza una verifica separata. La pipeline audio effettivamente realizzata è descritta in [Pipeline audio e sound design](AUDIO_PIPELINE.md).

## Narrazione integrata nell'ambiente

Il pitch propone di evitare cutscene tradizionali e di mantenere il controllo del personaggio durante la narrazione. La storia dovrebbe emergere da elementi ambientali e brevi messaggi di sistema.

Le forme narrative descritte sono:

- **Terminali dell'Assioma:** monoliti interattivi collocati nelle safe zone, concepiti per mostrare log testuali e informazioni più estese sul collasso di SYNTÁXIS.
- **Interferenze a schermo:** brevi messaggi e anomalie testuali integrati nell'interfaccia, pensati per comparire durante l'azione in corrispondenza di eventi o luoghi significativi.
- **De-allocazione dinamica:** il collasso del pavimento è concepito anche come racconto ambientale in tempo reale, non soltanto come ostacolo.

Questi elementi descrivono l'intenzione narrativa riportata nella presentazione; la loro presenza puntuale nella build non viene dedotta dal solo pitch.

## Meccaniche e ciclo di gioco immaginato

Il principio di sopravvivenza proposto è il **Movimento Perpetuo**: la de-allocazione del terreno rende pericolosa la stasi e spinge il giocatore ad avanzare.

Il combattimento è costruito intorno a due strumenti:

- **Incisione – Stylus:** attacchi concatenati che richiedono tempismo. Le note della presentazione descrivono un input ritmato: una pressione avvia un fendente e le pressioni successive fanno avanzare la sequenza. Tra i colpi è prevista una finestra di recupero vulnerabile; un input fuori tempo interrompe e resetta la combo. Il completamento della sequenza comporta un recupero finale più lungo.
- **Vettore di Collisione:** movimento offensivo che sostituisce la schivata tradizionale. Il giocatore attraversa i nemici infliggendo danno, ma non ottiene invulnerabilità durante il tragitto. Il pitch descrive il consumo di una riserva energetica associata allo Stylus, ricaricata colpendo i nemici.

La presentazione lega inoltre il combattimento alla progressione: eliminare i Bug dovrebbe fornire risorse da spendere per migliorare Aster.

## Progressione e bilanciamento previsti

Il pitch descrive un sistema di progressione basato su:

- **Sorgenti di Codice**, ottenute eliminando i nemici;
- **Punti di Accesso all'Assioma**, presentati come punti di interazione per potenziare il protocollo;
- statistiche di **Forza**, **Destrezza** e **Integrità**;
- potenziamenti che rendono Aster più efficace, mentre la de-allocazione ambientale e l'aggressività dei nemici aumentano per mantenere la pressione.

Le note dettagliano anche gli effetti immaginati dei potenziamenti: la Destrezza ridurrebbe i tempi della combo e il recupero finale, mentre la Rapidità aumenterebbe velocità e distanza del Vettore.

**Questa progressione completa non è stata implementata nella demo finale.** La presentazione documenta quindi il sistema progettato, non una funzionalità disponibile nella build. Per il perimetro effettivo consulta [Stato del progetto](PROJECT_STATUS.md).

## Direzione tecnica indicata nel pitch

La presentazione indica Unity 6000+ e C# per il nucleo del gioco, URP per il comparto grafico, Mixamo per il rigging/retargeting e Cinemachine per la regia della telecamera isometrica, con angoli indicati di X: 30° e Y: 30° e sistemi di smorzamento. Descrive inoltre un approccio modulare e procedurale alla costruzione degli ambienti e agli effetti di glitch e de-allocazione.

L'uso di **Cinemachine** nella telecamera isometrica della build finale è confermato dall'autore e risulta anche serializzato nelle quattro scene della demo. I file mostrano una rotazione X 30° / Y 30° nel Livello 2 e X 30° / Y 45° negli altri livelli e nell'arena finale; il pitch riporta quindi il valore adottato in una delle aree, non una configurazione unica per tutta la demo. I parametri effettivi del Position Composer sono riportati nella [Panoramica tecnica](TECHNICAL_OVERVIEW.md) e in [Scene, prefab e configurazioni Unity](SCENES_AND_PREFABS.md). La presentazione da sola non viene usata per attribuire alla build sistemi procedurali o shader specifici non verificati.

## Posizionamento immaginato

La presentazione colloca LOGOS nell'area dei giochi indie action isometrici con influenze soulslike, rivolgendosi a un pubblico mid-core e hardcore interessato a sfide impegnative. La piattaforma individuata è PC, scelta per la precisione degli input.

Il pitch ipotizza sessioni autoconclusive di circa 15 minuti e indica come pubblico di riferimento la fascia 18–35 anni. Questi dati esprimono il posizionamento immaginato in fase di presentazione: non rappresentano risultati di una ricerca di mercato o dati raccolti da utenti. La durata indicativa documentata per la demo finale è invece di 15–30 minuti.

## Riferimento alla demo finale

La demo documentata nel repository comprende tre livelli, un'arena finale e la sequenza conclusiva Tabula Rasa. La progressione completa descritta nel pitch non è stata realizzata; altre funzionalità e dettagli vanno valutati sulla base delle pagine tecniche e dello stato effettivo del progetto, non della sola presentazione.

- [Gameplay e sistemi](GAMEPLAY.md)
- [Stato del progetto](PROJECT_STATUS.md)
- [Panoramica tecnica](TECHNICAL_OVERVIEW.md)
- [Processo di sviluppo](DEVELOPMENT.md)
