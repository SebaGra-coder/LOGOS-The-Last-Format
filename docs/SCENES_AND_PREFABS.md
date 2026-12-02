# Scene, prefab e configurazioni Unity

## Materiale analizzato

Questa documentazione deriva dall'archivio privato `Quello-richiesto.zip`, che contiene:

- 6 scene Unity;
- 30 prefab;
- 5 Animator Controller;
- clip `.anim`, modelli FBX, maschere Avatar e asset NavMesh;
- file `.meta` necessari a collegare prefab, controller e script tramite GUID.

Il pacchetto è stato incrociato con i 36 script C# di `Scripts.zip`. Non contiene l'intera cartella `Assets`: materiali, texture, audio e alcune altre dipendenze possono essere assenti. I numeri e i valori riportati sotto descrivono la configurazione serializzata nei file forniti.

## Riferimento ai flussi di gioco

Per i diagrammi che illustrano la sequenza di attivazione, completamento delle ondate, de-allocazione delle piattaforme e finale, consulta [Flussi di gameplay](GAMEPLAY_FLOWS.md).

## 1. Scene e progressione

Le tre scene di livello e l'arena finale contengono il prefab di Aster. Il passaggio tra le aree è configurato nel componente `GestoreArenaOndate`:

| Scena corrente | Scena successiva configurata |
|---|---|
| `Livello1.unity` | `Livello2` |
| `Livello2.unity` | `Livello3` |
| `Livello3.unity` | `ArenaFinale` |
| `ArenaFinale.unity` | Sequenza conclusiva Tabula Rasa |

Ogni livello configurato da `GestoreArenaOndate` contiene tre ondate, barriere assegnate nell'Inspector, layer pavimento e un intervallo di **2 secondi** tra le ondate. Il ritardo configurato prima del cambio scena è anch'esso di **2 secondi**.

### Composizione delle ondate

Le quantità seguenti sono quelle serializzate nei campi `ondate` delle scene. Ogni voce di spawn usa un raggio configurato di **5 unità**.

| Scena | Ondata | Composizione configurata | Totale |
|---|---|---|---:|
| Livello 1 | Prima | 2 Memory Leak | 2 |
| Livello 1 | Seconda | 3 Memory Leak | 3 |
| Livello 1 | Finale | 8 Memory Leak | 8 |
| Livello 2 | Prima | 2 Memory Leak, 1 Logic Error | 3 |
| Livello 2 | Seconda | 2 Logic Error, 2 Memory Leak | 4 |
| Livello 2 | Finale | 4 Memory Leak, 2 Logic Error | 6 |
| Livello 3 | Prima | 2 Logic Error | 2 |
| Livello 3 | Seconda | 2 Memory Leak, 1 Logic Error, 2 Runtime Exception | 5 |
| Livello 3 | Finale | 2 Runtime Exception, 2 Logic Error | 4 |

I totali descrivono le quantità richieste dalla configurazione degli spawn, non una misurazione del numero effettivamente apparso in una sessione di gioco.

### Arena finale

`ArenaFinale.unity` contiene istanze dei prefab Aster e Critical Failure, la configurazione NavMesh, il manager audio globale, la musica e il componente `TabulaRasaManager`.

Il manager finale ha riferimenti diretti ad Aster e agli elementi UI della conclusione. I valori serializzati includono:
- fade-out audio: **3 s**;
- durata richiesta dell'input di ricarica: **3 s**;
- velocità di lampeggio: **0,5**;
- velocità del flash bianco: **2**;
- intervallo tra lettere del terminale: **0,08 s**;
- messaggio terminale: **ASSIOMA RIPRISTINATO.**

La presenza del manager e dei riferimenti nella scena conferma che Tabula Rasa non è soltanto uno script sperimentale: è collegato alla scena finale nel pacchetto fornito.

## 2. Composizione delle scene

Le scene di gameplay sono composte da istanze di prefab posizionate nella scena, non da una griglia generata da `GeneratorePavimento` a runtime.

Il numero di istanze prefab di piastrella rilevato nei file scena è:

| Scena | Prefab piastrella istanziati |
|---|---:|
| Livello 1 | 716 |
| Livello 2 | 1.677 |
| Livello 3 | 1.100 |
| Arena finale | 503 |

Questi valori sono conteggi delle istanze serializzate nei rispettivi file `.unity`.

I livelli includono inoltre prefab di muri, pilastri, archi, elementi decorativi e punti di spawn. Le scene fanno riferimento ai prefab di spawn dedicati a Memory Leak, Logic Error e Runtime Exception.


### Dimensione del pool audio per scena

Il componente `AudioManagerGlobale` ha un default di **15** sorgenti nel codice. Nei file scena i valori serializzati sono:

| Scena | `dimensionePool` |
|---|---:|
| Livello 1 | 35 |
| Livello 2 | 35 |
| Livello 3 | 40 |
| Arena finale | 15 |
| PlayTesting | 15 |

Questi sono valori Inspector salvati nelle scene, non il default C#.

## 3. Scene di prova e generatori del pavimento

L'archivio contiene due scene distinte con i due generatori:

### `PlayTesting.unity`

Questa scena contiene `TestGeneratorePavimento`, configurato nell'Inspector con:
- griglia: **20 × 20**;
- dimensione piastrella: **2**;
- spessore bordo: **2**;
- pool iniziale: **300**;
- dimensione iniziale pavimento: **30**.

La variante di test genera la griglia in Editor. Il codice aggiunge `FloorDeallocation` alle piastrelle sui bordi e lo rimuove da quelle centrali. Quindi, in questa scena, la zona centrale non de-alloca, mentre il bordo sì.

### `SampleScene.unity`

Questa scena contiene il generatore standard `GeneratorePavimento`, con:
- pool iniziale: **300**;
- dimensione iniziale pavimento: **40**;
- dimensione piastrella: **2**.

La scena contiene anche `TestMemoryAttacco`, per prove di spawn di Memory Leak.

### Scene della demo

Nei file `Livello1.unity`, `Livello2.unity`, `Livello3.unity` e `ArenaFinale.unity` non è presente un componente `GeneratorePavimento` o `TestGeneratorePavimento`. Le piastrelle sono invece già istanziate come prefab nei file scena. Questo distingue la costruzione dei livelli della demo dagli strumenti di test del pavimento.

## 4. Configurazione serializzata del prefab Aster

Il prefab `Aster.prefab` contiene i componenti principali del Player: movimento, stato, Vettore, collisione, gestione cromatica, audio, transizione glitch, de-allocazione e Stylus.

Valori rilevanti serializzati:

| Componente | Campo | Valore nel prefab |
|---|---|---:|
| PlayerMovement | `moveSpeed` | 6,5 |
| PlayerStateManager | `energiaMassima` | 100 |
| PlayerStateManager | `energiaAttuale` | 100 |
| PlayerStateManager | `durataGlitch` | 3 s |
| Vettore | `dashSpeed` | 40 |
| Vettore | `tempoDash` | 0,35 s |
| Vettore | `costoVettore` | 40 |
| Stylus | `tempoMassimoTraColpi` | 0,5 s |
| Stylus | `tempoDiConsolidamento` | 1,5 s |
| Stylus | `finestraDiBuffer` | 0,25 s |
| Stylus | `danno` | 1 |
| Stylus | `ricaricaIncisione` | 20 |

Questi sono i valori assegnati nel prefab e possono essere diversi dai valori predefiniti dichiarati nei campi C#.

## 5. Configurazione dei prefab nemici

I seguenti valori sono quelli serializzati nei prefab, non i default generali delle classi base.

| Prefab | Integrità | Raggio attivazione | Altri valori rilevanti |
|---|---:|---:|---|
| Logic Error | 5 | 20 | attackRange 7; knockBackForce 30 |
| Memory Leak | 2 | 20 | tempoTraAttacchi 1,5 s; distanzaAttacco 0 |
| Runtime Exception | 2 | 40 | timerRestart 2 s; velocità rotazione mira 8 |
| Critical Failure | 30 | 20 | attackRange 6; attackForce 40 |

### Critical Failure e fase Frenesia

Nel prefab del boss sono inoltre serializzati:
- tempo di caricamento: **3 s**;
- finestra di vulnerabilità/recupero: **3 s**;
- probabilità iniziale di doppio scatto: **15%**;
- moltiplicatore Frenesia: **0,5**.

Il codice di `CriticalAI` definisce il passaggio in Frenesia quando l'integrità scende alla metà degli HP iniziali. In questa fase imposta la probabilità di doppio scatto al **75%** e aumenta `attackForce` di **15**. Il tempo di caricamento e la finestra di vulnerabilità vengono moltiplicati per il valore `moltiplicatoreFrenesia` serializzato nel prefab.

La durata dello scatto è invece fissata nel codice a **0,35 s**.

## 6. Prefab delle piastrelle

I prefab delle piastrelle assegnano valori diversi a seconda dell'area:

| Prefab | Attesa prima della riallocazione | Velocità di caduta |
|---|---:|---:|
| `Piastrella.prefab` (Livello 1) | 1 s | 10 |
| `Piastrella2.prefab` (Livello 2) | 0,5 s | 10 |
| `Piastrella3.prefab` (Livello 3) | 0,5 s | 20 |
| `Piastrella.arena.prefab` | 1 s | 10 |

Tutti e quattro i prefab condividono nei file forniti:
- tempo di vibrazione: **1,5 s**;
- intensità di vibrazione: **0,05**;
- volume vibrazione: **0,2**;
- volume caduta: **0,3**.

Questo introduce una variazione di ritmo ambientale tra le aree: nel Livello 3 la caduta è configurata più velocemente.

## 7. Animator Controller

### Aster

Il prefab usa `PlayerMovement.controller`, strutturato su due layer:
- **LowerBody:** locomozione, con stati `Standing` e `Jogging`;
- **UpperBody:** layer sovrapposto con Avatar Mask `AsterUpperBody`, stati `IdleUpper` e `Fendente1/2/3`.

La separazione dei layer consente di gestire la parte superiore del corpo e gli attacchi in modo distinto dalla locomozione inferiore.

### Nemici

| Personaggio | Animator Controller | Stati principali visibili |
|---|---|---|
| Logic Error | `LogicErrorMovement.controller` | Idle, Walking, Attack |
| Memory Leak | `MemoryMovement.controller` | Idle, Walk, Attack |
| Runtime Exception | `RuntimeMovement.controller` | Floating, Attack |
| Critical Failure | `CriticalMovement.controller` | Walking, Standing W_Briefcase Idle, Hit, Ricarica |

La logica comportamentale del boss è gestita anche dalla macchina a stati interna a `CriticalAI`; gli stati dell'Animator costituiscono il livello di presentazione/animazione.

## 8. Animation Events presenti negli asset

Gli eventi riportati sotto sono presenti nei file di animazione o nei relativi importer meta.

| Personaggio | Evento | Tempo nella clip |
|---|---|---:|
| Logic Error | `Scansion` | 0,402 s |
| Memory Leak (`Attack.anim`) | `AttivaCollider` | 0,662 s |
| Memory Leak (`Attack.anim`) | `DisattivaCollider` | 1,332 s |
| Runtime Exception | `SparaDallaMano` | 0,367 s |
| Aster (`Stable Sword Outward Slash.anim`) | `AttivaCollider` | 0,833 s |
| Aster (`Stable Sword Outward Slash.anim`) | `DisattivaCollider` | 1,167 s |

Sono presenti inoltre eventi per i suoni dei passi nelle clip di Logic Error, Memory Leak, Aster e Critical Failure.

### Verifica della clip Stylus

Nel controller `PlayerMovement.controller`, gli stati `Fendente1`, `Fendente2` e `Fendente3` puntano alle tre clip FBX `AsterFinal@Attacco`, `AsterFinal@Attacco 2` e `AsterFinal@Attacco 3`.

La clip `Stable Sword Outward Slash.anim` contiene gli eventi `AttivaCollider` e `DisattivaCollider`, ma nel pacchetto fornito il suo GUID non risulta referenziato dal controller o dai prefab. Nei meta delle tre clip FBX di attacco non sono presenti gli stessi eventi. Questo punto richiede un controllo nel progetto Unity originale prima di affermare che gli eventi presenti in quella clip siano quelli effettivamente eseguiti durante i tre fendenti.

## 9. Configurazione della telecamera Cinemachine

Le quattro scene della demo (`Livello1`, `Livello2`, `Livello3` e `ArenaFinale`) contengono la stessa architettura di camera:
- `CinemachineBrain` sulla camera di output;
- GameObject `VCam` con `CinemachineCamera` e `CinemachinePositionComposer`;
- `TrackingTarget` collegato al Transform radice di Aster;
- nessun `LookAtTarget` separato assegnato.

I parametri serializzati del Position Composer sono uguali nelle quattro scene:

| Parametro | Valore |
|---|---:|
| Camera Distance | 20 |
| Screen Position | X 0; Y 0,08 |
| Dead Zone | Attiva; 0,05 × 0,05 |
| Damping | X 0,2; Y 0; Z 0,2 |
| Lookahead | Attivo; 0,2 s |
| Lookahead Smoothing | 17,4 |
| Ignore Y | Attivo |

La rotazione serializzata della VCam varia in base alla scena:

| Scena | Rotazione X | Rotazione Y | Rotazione Z |
|---|---:|---:|---:|
| Livello 1 | 30° | 45° | 0° |
| Livello 2 | 30° | 30° | 0° |
| Livello 3 | 30° | 45° | 0° |
| Arena Finale | 30° | 45° | 0° |

Il componente `CinemachineBrain` della camera di output serializza inoltre un tempo di default blend di **2 secondi**.

**Dipendenza da ripristinare:** i componenti nelle scene sono salvati con l'identificativo `Unity.Cinemachine`, ma gli attuali `Packages/manifest.json` e `Packages/packages-lock.json` della repository non dichiarano `com.unity.cinemachine`. La versione del pacchetto usata nell'ambiente originale non è presente nei file esaminati. Prima di aprire il progetto con un'installazione pulita di Unity, recuperare dal progetto originale la versione Cinemachine e ripristinare la dipendenza nel manifest.

## 10. Collegamento finale della de-allocazione

Lo script `Deallocazione.cs` invoca l'evento `eventoFineMorte` dopo la sequenza visiva. I prefab forniti serializzano questi collegamenti:

| Prefab | Callback serializzata nel prefab |
|---|---|
| Aster | `PlayerStateManager.EseguiSchermataMorte` |
| Logic Error | `GameObject.SetActive(false)` sul GameObject LogicError |
| Memory Leak | `GameObject.SetActive(false)` sul GameObject MemoryLeak |
| Runtime Exception | `GameObject.SetActive(false)` sul GameObject Runtime |
| Critical Failure | `GameObject.SetActive(false)` sul GameObject CriticalFailure |

**Differenza tra archivio e build finale:** nei prefab contenuti in questo archivio, il callback serializzato è `SetActive(false)`. L'autore ha confermato che nella build finale, invece, dopo l'animazione il nemico viene eliminato definitivamente tramite `Destroy(gameObject)`. Il codice C# non impone una delle due soluzioni: esegue il `UnityEvent` configurato nell'Inspector. La configurazione serializzata nello ZIP non coincide quindi con quella effettivamente utilizzata nella build finale. Per la descrizione del gameplay, il comportamento effettivo è la distruzione definitiva.

In ogni caso, i metodi di spawn di `BugSpawner` e `GestoreArenaOndate` creano i nemici con `Instantiate`; nei file analizzati non è visibile un pool di nemici che riattivi gli oggetti disabilitati.

---

*Questa pagina descrive la configurazione serializzata nei file di scene, prefab e animazioni forniti. I valori Inspector qui riportati sono distinti dai default dei campi C#; dove i due livelli di configurazione non coincidono, la pagina esplicita la differenza.*
