# Architettura dei sistemi di gioco

## Scopo e livello di dettaglio

Questo documento descrive l'architettura **funzionale** della demo di LOGOS – The Last Format: responsabilità dei principali sistemi e loro relazioni osservabili a livello di gameplay.

Non è una mappa delle classi C# né un diagramma delle dipendenze reali tra script. Il codice gameplay completo non è pubblicato in questa repository; per questo motivo non vengono attribuiti nomi di classi, metodi, eventi o interfacce che non possano essere verificati.

## Vista d'insieme

Il diagramma rappresenta i sistemi documentati e le relazioni funzionali tra di essi. Le frecce indicano un rapporto di utilizzo o di responsabilità, non necessariamente una chiamata diretta tra componenti.

```mermaid
flowchart TD
    Input[Unity Input System]
    Aster[Aster: movimento e stato]
    Combat[Combattimento]
    Stylus[Stylus e combo]
    Dash[Vettore di Collisione]
    Damage[Gestione vita e danni]

    Spawn[Spawn dei nemici<br/>punti, quantità, raggio]
    AI[AI e navigazione<br/>Unity NavMesh]
    Enemies[Nemici e boss]
    Pool[Object Pooling]
    Arena[Lock-in arenas]
    Waves[Gestione ondate]

    World[Ambiente di gioco]
    Platforms[De-allocazione piattaforme]
    Respawn[Respawn]
    Camera[Gestione telecamera]

    Audio[Audio Manager]
    Mixer[Audio Mixer]
    Context[Volume contestuale<br/>in base alla distanza]

    Input --> Aster
    Aster --> Combat
    Combat --> Stylus
    Combat --> Dash
    Stylus --> Damage
    Dash --> Damage
    Damage --> Aster
    Damage --> Enemies

    Spawn --> Enemies
    AI --> Enemies
    Pool -. riutilizzo degli oggetti .-> Enemies
    Arena --> Waves
    Waves --> Enemies

    World --> Platforms
    Platforms --> Respawn
    Aster --> Respawn
    Aster --> Camera

    Audio --> Mixer
    Mixer --> Context
    Enemies --> Context
```

## Sistemi del protagonista

### Input e movimento

Il controllo di Aster utilizza Unity Input System. Il movimento del personaggio è separato dai sistemi di combattimento e dalla gestione degli stati del protagonista.

### Combattimento

Il sistema di combattimento ravvicinato si basa su due strumenti:

- **Stylus:** arma per gli attacchi corpo a corpo e le combo.
- **Vettore di Collisione:** dash offensivo che attraversa lo spazio e danneggia i nemici.

La demo comprende anche la gestione della vita, dei danni e degli stati cromatici di Aster. Sono presenti effetti particellari associati al dash.

## Sistema nemici

### Navigazione e comportamento

La navigazione dei nemici utilizza Unity NavMesh. I nemici hanno comportamenti distinti; per **Critical Failure**, il comportamento documentato comprende inseguimento e dash offensivo. Il boss è una controparte di Aster e non utilizza lo Stylus.

### Spawn

Lo spawn randomico nel mondo utilizza punti predefiniti e parametri configurabili per quantità e raggio. Questa descrizione riguarda il sistema di spawn documentato e non implica che l'intero livello venga generato proceduralmente.

### Object Pooling

È implementato un sistema di Object Pooling per riutilizzare gli oggetti, incluso il ciclo di gestione dei nemici. La repository non contiene il codice necessario per descrivere in dettaglio le politiche di creazione, attivazione, disattivazione o dimensionamento del pool.

## Arene e progressione della demo

Le arene sono predisposte e utilizzano un sistema di **lock-in** e gestione delle ondate. Il completamento dell'arena consente di proseguire verso l'area successiva.

La demo comprende tre livelli e un'arena finale dedicata allo scontro con Critical Failure. Il sistema completo di progressione e potenziamento descritto nel Game Design Document non è stato implementato.

## Ambiente dinamico

La de-allocazione ambientale agisce sulle singole piattaforme. Il ciclo visibile nella demo è:

1. Le piattaforme sono presenti nell'ambiente.
2. Le singole piattaforme si disattivano e scompaiono.
3. Successivamente ricompaiono e risalgono.

Non si tratta di generazione o distruzione procedurale dell'intero livello. Le piattaforme sono elementi dei livelli costruiti manualmente.

## Vita, fallimento e respawn

Il respawn è previsto in due casi documentati:

- Aster cade fuori dal mondo.
- Si verifica il Game Over.

Non sono presenti checkpoint intermedi.

## Telecamera, rendering e audio

### Telecamera

La demo include un sistema di gestione della telecamera.

### Rendering e VFX

Sono presenti shader utilizzate per la resa cromatica di elementi dell'altare e delle colonne nell'arena finale. Gli effetti particellari sono associati anche al dash del giocatore. Il comparto shader e VFX nel complesso è parziale.

### Audio

Il progetto include un Audio Manager e un mixer principale. Il volume dei nemici viene regolato in funzione della distanza dal giocatore. Il sound design combina risorse esterne con suoni creati, modificati e mixati dall'autore.

## Limiti e aspetti non documentati

I seguenti dettagli non sono ricostruibili dalla versione pubblica della repository e non vengono quindi assunti in questo documento:

- nomi e responsabilità delle singole classi C#;
- API, eventi, delegate e interfacce tra script;
- algoritmo preciso dello spawn e distribuzione dei punti;
- struttura interna e dimensionamento dell'Object Pool;
- valori numerici di danno, velocità, cooldown e parametri AI;
- dettagli di serializzazione, salvataggio e gestione delle scene.

Il sistema completo di progressione non è implementato; UI/HUD e menu sono parziali. Sono presenti alcuni bug non bloccanti e non sono state effettuate ottimizzazioni specifiche delle prestazioni.

## Ambiente tecnico

La configurazione del progetto pubblicata indica:

- Unity Editor **6000.3.16f1**;
- Universal Render Pipeline **17.3.0**;
- Input System **1.19.0**;
- AI Navigation **2.0.12**;
- C#.

I riferimenti di configurazione sono disponibili in [Packages/manifest.json](../Packages/manifest.json) e [ProjectVersion.txt](../ProjectSettings/ProjectVersion.txt).

---

*Questa vista è una sintesi funzionale basata sulla documentazione del progetto e sulle informazioni di implementazione fornite dall'autore; non sostituisce un'analisi del sorgente gameplay.*
