# LOGOS – The Last Format

**LOGOS – The Last Format** è un action game 3D isometrico sviluppato individualmente con **Unity 6 e C#** nell'ambito di un progetto universitario.

Ambientato in **SYNTÁXIS**, un'architettura digitale prossima al collasso, il gioco segue Aster, un protocollo di sanitizzazione incaricato di eseguire il Format Totale. L'esperienza combina combattimento ravvicinato, movimento offensivo, nemici con comportamenti distinti e ambienti soggetti a de-allocazione.

> **Stato:** demo giocabile completata; progetto non attualmente in sviluppo attivo.

## Panoramica

| | |
|---|---|
| Genere | Action 3D isometrico |
| Engine | Unity 6 — **6000.3.16f1** |
| Linguaggio | C# |
| Piattaforma della demo | Windows PC · tastiera e mouse |
| Sviluppo | Individuale – MONAD STUDIO |
| Durata di sviluppo | Circa 5 mesi |
| Durata media della demo | 15–30 minuti |

## La demo

La demo realizzata per l'esame comprende **tre livelli e un'arena finale**. I livelli includono corridoi, tutorial, differenti tipologie di nemici e un'arena da completare per accedere all'area successiva. La durata indicativa è di 15–30 minuti, in base all'abilità del giocatore.

La build Windows e il video gameplay sono conservati privatamente e non sono distribuiti da questa repository.

## Galleria

### Protagonista

<p align="center">
  <img src="docs/images/Aster.png" alt="Aster, protagonista di LOGOS – The Last Format" width="360">
</p>

### Nemici

| Logic Error | Memory Leak | Runtime Exception | Critical Failure |
|:---:|:---:|:---:|:---:|
| <img src="docs/images/Logic-Error.png" alt="Logic Error" width="190"> | <img src="docs/images/Memory-Leak.png" alt="Memory Leak" width="190"> | <img src="docs/images/Runtime-Exception.png" alt="Runtime Exception" width="190"> | <img src="docs/images/Critical-Failure.png" alt="Critical Failure" width="190"> |

### Level design

**Livello 1 – Tutorial**

<p align="center">
  <img src="docs/images/Livello-1.png" alt="Primo livello e area tutorial" width="850">
</p>

**Livello 2 – Area viola**

<p align="center">
  <img src="docs/images/Livello-2.png" alt="Secondo livello con piattaforme sospese" width="850">
</p>

**Livello 3 – Area dorata**

<p align="center">
  <img src="docs/images/Livello-3.png" alt="Terzo livello con elementi dorati" width="850">
</p>

### Arena finale

<p align="center">
  <img src="docs/images/Arena-Finale.png" alt="Arena finale dello scontro con Critical Failure" width="850">
</p>

### Sequenza di gameplay

Le seguenti schermate mostrano tre momenti della demo, nell'ordine: distruzione del mondo, movimento di Aster e combattimento.

**01 — Distruzione del mondo**

<p align="center">
  <img src="docs/images/World-Deallocation.png" alt="Sequenza di distruzione e de-allocazione del mondo" width="850">
</p>

**02 — Camminata**

<p align="center">
  <img src="docs/images/Aster-Walking.png" alt="Aster mentre cammina nell'ambiente di gioco" width="850">
</p>

**03 — Combattimento**

<p align="center">
  <img src="docs/images/Aster-Combat.png" alt="Aster durante un combattimento" width="850">
</p>

## Piattaforma e controlli

La demo Windows è stata progettata esclusivamente per **tastiera e mouse**; non è previsto il supporto al controller/gamepad. La telecamera isometrica utilizza **Cinemachine**; gli ostacoli che coprono Aster vengono resi temporaneamente `ShadowsOnly` per mantenere il protagonista visibile. Per i dettagli consulta [Piattaforma e controlli](docs/INPUT_AND_CONTROLS.md) e [Panoramica tecnica](docs/TECHNICAL_OVERVIEW.md).

## Sistemi implementati

- Movimento del protagonista tramite Unity Input System.
- Combattimento ravvicinato con Stylus e sistema di combo.
- **Vettore di Collisione:** dash offensivo che attraversa e danneggia i nemici.
- Gestione dell'energia, dello stato glitch, delle cadute e del Game Over di Aster.
- AI dei nemici basata su NavMesh.
- Spawn randomico dei nemici tramite punti, quantità e raggi configurabili.
- Object Pooling per piastrelle e sorgenti audio.
- Lock-in arenas e gestione delle ondate.
- Boss fight contro Critical Failure.
- Gestione della telecamera.
- Audio Manager, mixer e sound design contestuale.
- De-allocazione dinamica del pavimento: le singole piattaforme si disattivano/scompaiono e successivamente ricompaiono e risalgono.
- Sincronizzazione di hitbox, attacchi, scansioni e spari tramite Animation Events.
- Sequenza conclusiva Tabula Rasa, con white-out e terminale testuale.

## Art direction e asset

Il gioco adotta uno stile low-poly / poly-art, con architetture geometriche, piattaforme modulari e contrasti cromatici. **Blender** è stato utilizzato per modellare manualmente i nemici (ad eccezione delle mesh base di Aster e Critical Failure), gli asset ambientali e gli altri oggetti presenti nel gioco. Le mesh base di Aster e Critical Failure sono state reperite online e successivamente adattate, intervenendo su corpo, testa e vestiario.

Gli effetti particellari sono stati realizzati direttamente in Unity, inclusi quelli della trasformazione Vettore/Aster. Per la resa ambientale, il Void è rappresentato da un grande elemento posto sotto i livelli per simulare la nebbia e il senso di profondità. Per i dettagli consulta la [documentazione degli effetti visivi](docs/VFX_AND_SHADERS.md).

I materiali sono stati creati manualmente e non sono state utilizzate texture per i modelli descritti. Il rigging è stato realizzato tramite **Mixamo**, tranne quello di Memory Leak, eseguito manualmente. Per le animazioni, camminata e idle di Aster, Critical Failure e Logic Error provengono da Mixamo; gli attacchi, tranne quello di Aster, sono stati realizzati manualmente. Camminata e attacco di Memory Leak sono stati animati manualmente in Blender. Per i dettagli consulta la [pipeline di modellazione, rigging e animazione 3D](docs/ART_PIPELINE.md).

I livelli sono stati costruiti manualmente combinando asset 3D, prefab e strumenti Tilemap. Le concept art e le palette cromatiche sono state pianificate con il supporto di Gemini; distribuzione delle piattaforme, percorsi, ostacoli, posizionamento dei nemici e asset di costruzione sono stati realizzati manualmente. Approfondisci il [processo di level design](docs/LEVEL_DESIGN.md).

## Interfaccia

Menu, finestre tutorial, schede informative dei nemici e gli altri elementi UI sono stati realizzati direttamente con **Unity UI**. L'interfaccia è stata completata nella fase finale del progetto, dando priorità alla presenza e alla funzionalità degli elementi rispetto alla rifinitura visiva. Per approfondire, consulta la [documentazione dell'interfaccia](docs/UI_AND_UX.md).

## Audio

Gli effetti sonori di personaggi e nemici sono stati costruiti combinando registrazioni originali e suoni scaricati da una libreria audio, montati con **Adobe Audition**. Musica ed effetti ambientali sono stati invece generati con il supporto di **Gemini**. Per gli esempi e i dettagli consulta la [pipeline audio e sound design](docs/AUDIO_PIPELINE.md). Un sistema contestuale regola il volume dei nemici in base alla distanza dal giocatore; il comparto è gestito anche tramite un mixer principale.

## Tecnologie

Unity 6 · C# · Blender · Mixamo · Cinemachine 3.1.6 · Adobe Audition · Unity UI · Unity Particle System · Unity Input System · AI Navigation / NavMesh · Coroutine · Object Pooling · Prefab · Tilemap · Shader · Inno Setup.

## Test e valutazione

La demo è stata fatta provare ad alcuni amici in poche sessioni informali di utilizzo. Durante l'esame, il progetto è stato presentato con una presentazione PowerPoint e l'autore ha giocato personalmente alla demo in tempo reale davanti al professore. Non è stata condotta una campagna strutturata di QA o playtesting. Per i dettagli consulta [Test e valutazione della demo](docs/TESTING_AND_FEEDBACK.md).

## Stato e limitazioni

Il sistema completo di progressione e potenziamento previsto dal Game Design Document non è stato implementato. UI/HUD, menu e alcuni shader/VFX sono parziali. Il menu disponibile è minimale. La demo presenta alcuni bug non bloccanti; non sono state svolte ottimizzazioni specifiche delle prestazioni.

## Documentazione

- [Gameplay e sistemi](docs/GAMEPLAY.md)
- [Panoramica tecnica](docs/TECHNICAL_OVERVIEW.md)
- [Architettura dei sistemi di gioco](docs/SYSTEM_ARCHITECTURE.md)
- [Flussi di gameplay](docs/GAMEPLAY_FLOWS.md)
- [Mappa del codice C#](docs/CODEBASE_MAP.md)
- [Scene, prefab e configurazioni Unity](docs/SCENES_AND_PREFABS.md)
- [Processo di sviluppo](docs/DEVELOPMENT.md)
- [Pipeline di modellazione e asset 3D](docs/ART_PIPELINE.md)
- [Pipeline audio e sound design](docs/AUDIO_PIPELINE.md)
- [Effetti visivi, particellari e shader](docs/VFX_AND_SHADERS.md)
- [Interfaccia e UI](docs/UI_AND_UX.md)
- [Piattaforma e controlli](docs/INPUT_AND_CONTROLS.md)
- [Level design e costruzione degli ambienti](docs/LEVEL_DESIGN.md)
- [Stato del progetto](docs/PROJECT_STATUS.md)
- [Concept e obiettivi originari](docs/ORIGINAL_DESIGN.md)
- [Test e valutazione della demo](docs/TESTING_AND_FEEDBACK.md)
- [Crediti e risorse](docs/CREDITS.md)
- [Ambito della repository](docs/REPOSITORY_SCOPE.md)

## Autore

**Sebastiano Gravili – MONAD STUDIO**

Game design, programmazione, modellazione e adattamento degli asset 3D, level design, integrazione delle animazioni e sound design.

---

*Progetto indipendente realizzato a fini universitari e presentato sotto forma di demo giocabile.*
