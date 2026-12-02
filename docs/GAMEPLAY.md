# Gameplay e sistemi

## Struttura della demo

La demo giocabile è composta da **tre livelli e un'arena finale**. Ogni livello introduce un'area distinta, con corridoi, piattaforme e incontri con i nemici. Le arene bloccano temporaneamente l'area e gestiscono le ondate da completare per proseguire. La durata media indicativa della demo è di 15–30 minuti e varia in base all'abilità del giocatore.

## Sequenza di gameplay

Le tre schermate seguenti documentano, nell'ordine, la distruzione del mondo, la camminata di Aster e una situazione di combattimento.

### 1. Distruzione del mondo

<p align="center">
  <img src="images/World-Deallocation.png" alt="Distruzione e de-allocazione del mondo" width="900">
</p>

### 2. Camminata

<p align="center">
  <img src="images/Aster-Walking.png" alt="Aster mentre cammina nell'ambiente di gioco" width="900">
</p>

### 3. Combattimento

<p align="center">
  <img src="images/Aster-Combat.png" alt="Aster durante un combattimento" width="900">
</p>

## Piattaforma e controlli

La demo è progettata per essere giocata esclusivamente con tastiera e mouse su PC Windows. Il supporto al controller non rientra tra le funzionalità previste. La mappatura puntuale dei tasti non viene riportata in assenza di una verifica completa. Consulta [Piattaforma e controlli](INPUT_AND_CONTROLS.md).

## Piattaforma e controlli

La demo è progettata per essere giocata esclusivamente con tastiera e mouse su PC Windows. Il supporto al controller non rientra tra le funzionalità previste. La mappatura puntuale dei tasti non viene riportata in assenza di una verifica completa. Consulta [Piattaforma e controlli](INPUT_AND_CONTROLS.md).

## Aster e combattimento

Aster è il protagonista controllato dal giocatore.

<p align="center">
  <img src="images/Aster.png" alt="Aster, protagonista di LOGOS – The Last Format" width="380">
</p>

I sistemi implementati comprendono movimento, gestione dell'energia, stato glitch, contatore delle cadute, combattimento e combo. Aster non utilizza un sistema tradizionale di punti vita.

Lo **Stylus** è l'arma da combattimento ravvicinato. Il sistema supporta attacchi concatenati e gestione dei danni.

Il **Vettore di Collisione** è un dash offensivo: Aster attraversa lo spazio e può danneggiare i nemici.

## Nemici e boss

La navigazione dei nemici utilizza Unity NavMesh. Lo spawn nel mondo è randomizzato a partire da punti predefiniti, con parametri per quantità e raggio.

La demo presenta quattro avversari identificati nella documentazione visiva:

| Nemico | Identità visiva |
|---|---|
| **Logic Error** | Creatura grande, nera e corazzata. |
| **Memory Leak** | Piccola creatura simile a un cane. |
| **Runtime Exception** | Creatura dalle forme e tonalità viola. |
| **Critical Failure** | Boss finale, rappresentato come una figura imponente e contrapposta ad Aster. |

<p align="center">
  <img src="images/Logic-Error.png" alt="Logic Error, creatura nera corazzata" width="210">
  <img src="images/Memory-Leak.png" alt="Memory Leak, piccolo nemico simile a un cane" width="210">
  <img src="images/Runtime-Exception.png" alt="Runtime Exception, creatura viola" width="210">
  <img src="images/Critical-Failure.png" alt="Critical Failure, boss finale" width="210">
</p>

**Critical Failure** è il boss finale. È stato realizzato come controparte di Aster e utilizza il dash come attacco e comportamento di inseguimento; non dispone dello Stylus.

## Livelli e ambienti

Le concept art e le palette cromatiche dei livelli sono state pianificate con il supporto di Gemini. La disposizione delle piattaforme, i percorsi, gli ostacoli, il posizionamento dei nemici e gli asset impiegati nella costruzione sono stati invece progettati e realizzati manualmente dall'autore. Gli asset ambientali sono stati modellati in Blender e assemblati in Unity.

Per una descrizione del processo, consulta [Level design e costruzione degli ambienti](LEVEL_DESIGN.md).

### Livello 1 – Tutorial

La prima area introduce il giocatore al percorso e alle meccaniche di base. È caratterizzata da una palette prevalentemente celeste.

<p align="center">
  <img src="images/Livello-1.png" alt="Panoramica del primo livello, area tutorial celeste" width="900">
</p>

### Livello 2 – Percorso viola

Il secondo livello è caratterizzato da un lungo percorso viola e da blocchi sospesi e piattaforme separate.

<p align="center">
  <img src="images/Livello-2.png" alt="Panoramica del secondo livello con percorso viola e blocchi sospesi" width="900">
</p>

### Livello 3 – Percorso dorato

Il terzo livello introduce una palette con elementi dorati e una diversa configurazione del percorso.

<p align="center">
  <img src="images/Livello-3.png" alt="Panoramica del terzo livello con blocchi ed elementi dorati" width="900">
</p>

### Arena finale

L'arena finale ospita lo scontro conclusivo contro Critical Failure.

<p align="center">
  <img src="images/Arena-Finale.png" alt="Arena finale nella quale si affronta Critical Failure" width="900">
</p>

## Arene e ambiente

Le arene sono configurate in anticipo e gestiscono il blocco dell'area e le ondate di nemici. La distribuzione dei nemici nel resto del mondo utilizza punti di spawn e parametri configurabili.

La de-allocazione dinamica agisce sulle singole piattaforme: queste si disattivano/scompaiono e in seguito ricompaiono e risalgono.

## Fallimento e respawn

È presente il respawn quando Aster cade fuori dal mondo e in seguito al Game Over. Non sono presenti checkpoint intermedi.

## Conclusione – Tabula Rasa

La demo termina con la sequenza **Tabula Rasa**, gestita da `TabulaRasaManager`: l'input mantenuto attiva la sequenza conclusiva, seguita dal white-out e dalla comparsa del terminale testuale.

## Interfaccia e tutorial

Il menu, le finestre tutorial, le schede informative dei nemici e gli altri elementi dell'interfaccia sono stati realizzati con Unity UI. Questi elementi sono stati sviluppati nella fase conclusiva del progetto e hanno ricevuto una rifinitura visiva limitata rispetto ad altri sistemi. Per i dettagli consulta [Interfaccia e UI](UI_AND_UX.md).

## Approfondimento tecnico

Per i diagrammi delle sequenze operative di combattimento, Vettore, morte nemici, piattaforme, arene, respawn e Tabula Rasa, consulta [Flussi di gameplay](GAMEPLAY_FLOWS.md).

## Elementi non completati

Il sistema completo di progressione previsto dal GDD non è stato implementato. UI/HUD, menu e alcuni shader/VFX sono parziali. Il menu disponibile è minimale e consente di mettere in pausa, iniziare o uscire.
