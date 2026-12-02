# Architettura dei sistemi di gioco

## Scopo e provenienza

Questa pagina descrive l'architettura tecnica ricostruita dal pacchetto sorgente `Assets/Scripts` fornito per l'analisi, insieme alle informazioni documentate sul progetto.

I dettagli qui riportati sono quindi più specifici della precedente vista funzionale. La repository pubblica continua a non distribuire il codice gameplay completo: nomi di classi, metodi e parametri provengono dal pacchetto analizzato, non da file C# pubblicati su GitHub.

La documentazione distingue:
- **verificato nel codice:** implementazione visibile nei 36 file C# analizzati;
- **configurazione esterna:** comportamenti dipendenti da Prefab, Animator Controller, UnityEvent o valori assegnati nell'Inspector, non inclusi nel pacchetto;
- **non verificato:** dettagli che richiedono scene, prefab o conferma dell'autore.

## 1. Vista d'insieme

Il diagramma rappresenta i principali flussi funzionali. Le frecce indicano dipendenze o passaggi di responsabilità ricostruiti dal codice; non sono una promessa di chiamate dirette tra ogni coppia di componenti.

```mermaid
flowchart TD
    Input[Unity Input System]
    Movement[PlayerMovement]
    State[PlayerStateManager]
    Chromatic[FlussoCromaticoManager]
    Stylus[Stylus]
    Dash[Vettore]
    DashHit[HitBoxVettore]
    Damage[IDamageable]
    EnemyBase[NemicoBase]
    EnemyAI[AI nemici]
    Projectile[ProiettileAI]
    Arena[GestoreArenaOndate]
    Spawn[BugSpawner]

    FloorGen[GeneratorePavimento]
    TilePool[Pool Stack piastrelle]
    TileLife[FloorDeallocation]
    DeathFx[Deallocazione]
    AudioPool[AudioManagerGlobale]
    LocalAudio[PlayerAudioManager / BossAudioManager]

    Input --> Movement
    Movement --> Stylus
    Movement --> Dash
    State --> Movement
    State --> Chromatic
    Stylus --> Chromatic
    Dash --> Chromatic
    Stylus --> Damage
    EnemyBase -. implements .-> Damage
    Dash --> DashHit
    DashHit --> EnemyBase
    EnemyBase --> DeathFx
    EnemyAI --> EnemyBase
    EnemyAI --> Projectile
    Spawn --> EnemyBase
    Arena --> EnemyBase

    FloorGen --> TilePool
    TilePool --> TileLife
    State --> TileLife
    State --> Transition[TransizioneGlitchAster]
    Transition --> Movement
    FloorTile[FloorDeallocation] --> AudioPool
    EnemyBase --> AudioPool
    AudioPool --> AudioSources[Pool AudioSource 3D]
    Stylus --> PlayerAudio[PlayerAudioManager]
    Dash --> PlayerAudio
    CriticalAI[CriticalAI] --> BossAudio[BossAudioManager]
```

## 2. Organizzazione del codice

Il pacchetto analizzato contiene 36 file C#.

| Area | Responsabilità |
|---|---|
| Script principali | Player, movimento, combattimento, stati, mondo, pavimento, telecamera e UI |
| `Bug/` | Classe base nemici, AI specializzate, spawn, proiettili, danno e Death Zone |
| `Audio/` | Pool audio globale e manager audio specifici per Player, boss e musica |

La maggior parte dei sistemi è implementata come componenti `MonoBehaviour` applicati ai GameObject. Il collegamento tra componenti avviene soprattutto tramite riferimenti serializzati e ricerche con `GetComponent`, `GetComponentInChildren` e `GetComponentInParent`. Sono presenti anche singleton, l'interfaccia `IDamageable`, un `UnityEvent` per la conclusione della de-allocazione e la sottoscrizione all'evento `SceneManager.sceneLoaded` per rigenerare il pavimento.

Nel pacchetto analizzato non risultano classi `ScriptableObject` dedicate ai dati di gameplay.

Per l'inventario dei file e le responsabilità individuate, consulta [Mappa del codice](CODEBASE_MAP.md). Per le sequenze operative dei sistemi, consulta [Flussi di gameplay](GAMEPLAY_FLOWS.md).

## 3. Player: input, movimento e stati

### Telecamera Cinemachine

Le scene della demo contengono un `CinemachineBrain` sulla camera di output e una Virtual Camera composta da `CinemachineCamera` e `CinemachinePositionComposer`. Il tracking target è il Transform radice di Aster; non è assegnato un LookAt target separato. Il Position Composer mantiene il framing con distanza serializzata pari a 20, dead zone 0,05 × 0,05, damping X/Z pari a 0,2 e lookahead di 0,2 s. Le rotazioni cambiano per scena: Livello 1, Livello 3 e Arena Finale usano X 30° / Y 45°, mentre Livello 2 usa X 30° / Y 30°.

Il componente `OstacoliTrasparenti` completa la gestione visiva degli ostacoli: combina un BoxCast largo, che si ferma prima del giocatore, con uno SphereCast di precisione che raggiunge il target. I MeshRenderer degli ostacoli che coprono Aster vengono impostati su `ShadowCastingMode.ShadowsOnly`, conservando le ombre; quando un ostacolo non è più sulla traiettoria, il renderer viene ripristinato.

### Input e locomozione

`PlayerMovement` legge le action `Move`, `Attack` e `Aim` da un `InputActionAsset`. Il movimento è relativo alla telecamera: i vettori forward e right della camera vengono proiettati sul piano orizzontale, normalizzati e combinati con l'input.

La fisica è gestita con un `Rigidbody`:
- il movimento aggiorna la velocità orizzontale in `FixedUpdate`;
- la componente verticale della velocità viene mantenuta durante la normale locomozione;
- la rotazione usa `Rigidbody.MoveRotation` e interpolazione;
- la rotazione fisica automatica è bloccata.

Quando è attivo il puntamento, la direzione viene calcolata proiettando un ray dal mouse su un piano orizzontale all'altezza del Rigidbody. Il personaggio conserva inoltre l'ultima direzione utile, riutilizzata dal dash.

Il movimento viene sospeso durante il consolidamento dello Stylus, il dash, il knockback o quando `comandiBloccati` è attivo. Sono presenti coroutine per rallentamento e knockback.

### Energia e condizione di fallimento

`PlayerStateManager` contiene una risorsa energetica inizializzata a **100/100**. Il codice mostra:
- costo del Vettore: **35** unità;
- ricarica per ogni bersaglio colpito con lo Stylus: **20** unità;
- limite massimo pari a `energiaMassima`.

Nel pacchetto non è presente un campo HP del giocatore né una sottrazione di punti vita generica. L'autore conferma che questa è la gestione effettiva della sopravvivenza di Aster: non esiste un sistema tradizionale di HP. Il fallimento è governato soprattutto dal glitch e dalle cadute:
- una caduta sotto la quota Y = **-10** avvia la procedura di respawn;
- il contatore consente due cadute recuperabili; al raggiungimento della terza viene avviato il Game Over;
- cadere mentre lo stato glitch è attivo provoca direttamente il Game Over;
- ricevere un nuovo glitch mentre `statoGlitch` è già attivo richiama il Game Over;
- lo stato glitch viene normalmente resettato dopo **3 secondi**.

Per il respawn viene conservata l'ultima posizione registrata sopra una piastrella stabile. La ricerca usa `Physics.OverlapSphere` sul layer `Piastrella` e seleziona il componente `FloorDeallocation` più vicino nello stato `Stabile`. Se non viene trovata una piastrella, il codice usa una posizione di fallback (0, 1, 0).

`PlayerCollision` registra la posizione sicura quando Aster collide con una piastrella stabile e non è in dash. Nel file analizzato è presente anche il campo `cooldownDanno`, ma non viene utilizzato nel codice fornito.

### Feedback cromatico

`FlussoCromaticoManager` gestisce tre stati: `Stabile`, `Sovraccarico` e `Glitch`. Ogni stato seleziona un colore HDR applicato alla proprietà `_EmissionColor` del materiale. Il componente espone anche coroutine per flash e picchi luminosi.

## 4. Combattimento di Aster

### Stylus

`Stylus` gestisce una combo ciclica di tre attacchi:
- finestra massima tra attacchi: **0,8 s**;
- input buffer: **0,25 s**;
- durata del fendente: **0,6 s**;
- consolidamento dopo il terzo attacco: **1,5 s**;
- danno configurato per colpo: **1**;
- energia recuperata per bersaglio colpito: **20**.

L'animator viene pilotato tramite il parametro intero `ComboStep` e il trigger `EseguiColpo`. Il collider dell'arma viene attivato/disattivato tramite metodi pubblici. Durante un fendente, un `HashSet<IDamageable>` impedisce di danneggiare più volte lo stesso bersaglio nello stesso attacco. Il danno passa attraverso l'interfaccia `IDamageable`, implementata dalla classe base dei nemici.

Il terzo colpo avvia il consolidamento: Aster entra nello stato cromatico `Sovraccarico`, viene riprodotta la sequenza audio dedicata e, alla fine, combo e stato vengono ripristinati.

### Vettore di Collisione

`Vettore` usa l'ultima direzione di movimento/mira di Aster, con fallback verso `transform.forward`. Il dash:
1. verifica la disponibilità di almeno **35** unità di energia;
2. interrompe un eventuale attacco Stylus in corso;
3. disattiva il collider umano e abilita quello del modello-dardo;
4. attiva particelle e una trasformazione visiva;
5. applica una velocità di dash configurata a **10** per **0,2 s**;
6. blocca temporaneamente la posizione verticale del Rigidbody;
7. ripristina modello e collider al termine.

Il danno del dash è configurato a **2**. `HitBoxVettore` rileva i nemici tramite trigger e mantiene una lista dei `NemicoBase` già colpiti, svuotata quando la hitbox viene riattivata: lo stesso nemico non riceve più colpi durante il medesimo dash.

### Sincronizzazione tramite Animation Events

L'autore conferma che i seguenti metodi sono richiamati tramite Animation Events, per allineare la logica di gioco ai frame delle animazioni:

- `LogicErrorAI.Scansion()`: attiva la scansione durante l'animazione di attacco di Logic Error;
- i metodi di attivazione e disattivazione del collider di Memory Leak: delimitano la finestra attiva del morso;
- `RuntimeAI.SparaDallaMano()`: genera il proiettile nel momento previsto dall'animazione di attacco;
- `PlayerMovement.AttivaCollider()` e `PlayerMovement.DisattivaCollider()`: attivano e disattivano la hitbox dello Stylus durante l'attacco di Aster.

## 5. Nemici e combattimento avversario

### Classe base e contratto danno

`NemicoBase` implementa `IDamageable` e centralizza:
- recupero di `NavMeshAgent` e Animator;
- ricerca del Player tramite tag;
- attivazione dell'AI quando il Player entra nel raggio configurato (default **15**);
- integrità del nemico e sottrazione del danno;
- flash emissivo;
- morte, arresto delle coroutine, suono e avvio di `Deallocazione`.

Le AI specializzate derivano da questa classe.

### Logic Error

`LogicErrorAI` insegue Aster fino alla distanza di arresto del NavMeshAgent. L'attacco viene eseguito tramite coroutine e Animator. La durata viene ricavata dalla clip configurata (default nome `Attack`); se non è trovata, viene mantenuto il valore predefinito di **1,5 s**.

Il metodo pubblico `Scansion()` cerca il Player entro un raggio configurato (default **3,5**) sul layer `Player`: applica lo stato glitch e il knockback (forza predefinita **15**).

### Memory Leak

`MemoryLeakAI` insegue il Player e attacca quando la distanza raggiunge la stopping distance del NavMeshAgent più **0,2**. Il cooldown tra gli attacchi è configurato a **1,5 s**. Durante l'attacco si ferma e continua a orientarsi verso Aster.

Il collider della bocca viene disabilitato all'avvio e sono esposti metodi pubblici per abilitarlo/disabilitarlo. `BoccaMemory` gestisce il trigger della bocca e applica il glitch al Player con un intervallo minimo di **0,3 s** tra attivazioni.

### Runtime Exception

`RuntimeAI` insegue Aster con NavMesh e passa all'attacco quando il percorso è completato e la distanza residua raggiunge la stopping distance. Durante la mira ruota gradualmente verso il bersaglio, mirando a un punto circa un metro sopra la posizione del Player.

Il metodo pubblico `SparaDallaMano()` genera il prefab del dardo dal punto di fuoco, orientandolo verso il bersaglio. `ProiettileAI` muove il dardo in avanti, ha una durata predefinita di **3 s** e, quando colpisce il Player, applica un rallentamento di **2 s**, attiva il glitch e distrugge il proiettile.

### Critical Failure

`CriticalAI` usa una macchina a stati con inseguimento, caricamento, scatto e recupero. L'attacco parte entro un raggio configurato a **7**:
- caricamento standard: **0,6 s**;
- dash: circa **0,35 s**;
- probabilità standard di doppio scatto: **40%**;
- la Death Zone è abilitata durante lo scatto;
- il movimento usa NavMesh, incrementando temporaneamente velocità e accelerazione;
- il boss cambia modello e attiva particelle durante la trasformazione.

Sotto il **50% degli HP iniziali** entra nella fase Frenesia: il tempo di caricamento e quello di vulnerabilità vengono moltiplicati per **0,2**, la probabilità di doppio scatto sale al **75%**, la forza d'attacco aumenta di **15** e il materiale passa a un'emissione viola HDR.

`DeathZone` attiva il glitch di Aster al contatto, ma ignora il contatto quando il Player è nel dash Vettore.

## 6. Spawn, arene e ondate

### BugSpawner

`BugSpawner` supporta aree configurate manualmente e ricerca automatica di punti di spawn tramite tag. Le regole automatiche associano un tag a un prefab, numero massimo di nemici e raggio.

Per ogni nemico viene scelta una posizione casuale all'interno di un cerchio; un raycast parte da **5 unità** sopra il candidato e cerca il layer del pavimento entro **10 unità**. Vengono effettuati fino a **10 tentativi**. Il codice crea i nemici con `Instantiate`.

### GestoreArenaOndate

`GestoreArenaOndate` usa un trigger per avviare l'arena. All'ingresso di Aster attende, attiva le barriere fisiche, poi genera l'ondata configurata. Ogni ondata contiene una lista di punti con prefab, quantità e raggio di dispersione.

Durante l'arena il gestore rimuove dalla lista i riferimenti null o non attivi. Quando non restano nemici:
- attende il tempo configurato tra ondate (default **2 s**) e genera quella successiva;
- dopo l'ultima ondata attende il ritardo finale (default **2 s**) e carica la scena successiva.

Anche questo gestore crea i nemici tramite `Instantiate`.

## 7. Pavimento: generazione e ciclo delle piastrelle

### Generatore e pool

`GeneratorePavimento` è un singleton che genera una griglia e riutilizza le piastrelle tramite uno `Stack<GameObject>`. Il pool viene inizializzato con **300** prefab di piastrella (default dello script, confermato anche nella scena SampleScene). Il campo `initFloorSize` ha default **30**, da cui derivano **15 × 15** posizioni potenziali; nella scena `SampleScene.unity` il valore è sovrascritto a **40**, quindi la griglia di prova runtime è **20 × 20**. Il sistema evita di generare una piastrella se rileva già un collider sul layer `Piastrella`.

Il generatore si iscrive a `SceneManager.sceneLoaded` e rigenera il pavimento al caricamento delle scene. Quando una piastrella viene restituita tramite `RitornaPiastrella`, viene spostata a Y = **60**, disattivata e reinserita nello stack. Nel pacchetto non compare un richiamo a questo metodo da `FloorDeallocation`: non è quindi verificabile che le piastrelle che completano il ciclo di de-allocazione vengano rimesse nel pool.

`TestGeneratorePavimento` è una variante di test del generatore. `GeneratorePavimento` viene inoltre utilizzato in una scena di test dedicata alla disposizione delle piastrelle: zona centrale senza de-allocazione e zona esterna con de-allocazione. Questa configurazione serve a verificare il comportamento del pavimento e non descrive la generazione dei livelli della demo.

### De-allocazione di una piastrella

`FloorDeallocation` gestisce ogni piastrella individualmente tramite gli stati `Stabile`, `Instabile` e `Deallocato`. Quando Aster vi entra in collisione:
1. la piastrella vibra per **1,5 s** con intensità predefinita **0,05**;
2. scende di circa **15 unità** a velocità **10**;
3. disattiva renderer e collider;
4. resta disattivata per **2 s**;
5. riattiva renderer e collider;
6. risale fino alla posizione iniziale e completa un assestamento di **0,5 s**.

Il comportamento è quindi una de-allocazione e riallocazione di singole piattaforme, non la generazione procedurale dell'intero livello.

## 8. Morte visiva e transizioni

`Deallocazione` è distinta da `FloorDeallocation`: la prima gestisce la scomparsa visiva di un personaggio/entità. Congela l'Animator, alterna i renderer e applica un tremolio locale per la durata configurata (default **1,2 s**), poi invoca un `UnityEvent` chiamato `eventoFineMorte`.

`NemicoBase.Morte()` avvia questo effetto. Nella build finale confermata dall'autore, al termine dell'animazione il `UnityEvent` richiama `Destroy(gameObject)`: il GameObject del nemico viene eliminato definitivamente. Nei prefab contenuti nell'archivio Unity analizzato è invece serializzato `GameObject.SetActive(false)`. Questa differenza indica che la configurazione dei prefab forniti non coincide con quella effettivamente utilizzata nella build finale; per descrivere il comportamento del gioco prevale la conferma dell'autore.

`TransizioneGlitchAster` gestisce boot, respawn e uscita dal livello con una schermata CRT creata dinamicamente. Per il respawn blocca i comandi, rende invisibile Aster, imposta il Rigidbody in modalità kinematic, teletrasporta il Player sulla posizione sicura, esegue lo sfarfallio e ripristina la fisica.

## 9. Audio e servizi globali

`AudioManagerGlobale` è un singleton con un pool di `AudioSource` 3D. Il default dello script è **15** sorgenti, ma i valori effettivi sono sovrascritti nelle scene: **35** in Livello 1, **35** in Livello 2, **40** in Livello 3, **15** in Arena Finale e **15** nella scena PlayTesting. Le sorgenti sono riutilizzate quando non stanno riproducendo audio; supportano pitch casuale e routing verso un AudioMixerGroup. Le sorgenti hanno rolloff lineare e distanze predefinite di 3 e 20 unità. Se tutte le sorgenti sono occupate, il manager segnala che il pool è pieno.

`PlayerAudioManager` e `BossAudioManager` gestiscono sorgenti locali e sequenze audio temporizzate, tra cui fade-in/fade-out del suono del dash e del consolidamento. `MusicaLivello` applica un fade-in alla musica all'avvio della scena.

## 10. UI, tutorial e gestione scena

- `SistemaManager`: singleton persistente per pausa, ripresa, riavvio scena e uscita; la pausa imposta `Time.timeScale = 0`.
- `SessionDataManager`: singleton persistente con un `HashSet<string>` di ID tutorial già attivati nella sessione.
- `TutorialTrigger` e `TutorialWindowManager`: trigger con ID univoco, finestra testuale, effetto typewriter e pausa del tempo; Enter o Space chiudono la finestra.
- `EnemyCardManager`: pannello UI che presenta nome e descrizione di un nemico, con animazione di entrata/uscita.
  - È presente un'incongruenza confermata dall'autore: le etichette/descrizioni di Logic Error e Runtime Exception risultano scambiate nelle schede informative. Le classi AI e i rispettivi comportamenti descritti in questa pagina seguono invece il codice sorgente.
- `OstacoliTrasparenti` (file `ObstacleCamera.cs`): usa BoxCast e SphereCast dalla telecamera verso Aster per trasformare in `ShadowsOnly` i MeshRenderer degli ostacoli che nascondono il personaggio.
- `TabulaRasaManager`: gestisce la sequenza conclusiva della demo, con input mantenuto, white-out e comparsa di un terminale testuale. L'autore conferma che la sequenza viene effettivamente eseguita alla fine del gioco.

## 11. Pooling: cosa è verificato e cosa no

Nel codice analizzato sono verificati due meccanismi espliciti basati su pool:
- stack pre-istanziato di piastrelle gestito da `GeneratorePavimento`, con metodi per prelevare e restituire gli oggetti;
- pool fisso di `AudioSource` 3D gestito da `AudioManagerGlobale`.

Per le piastrelle, il codice analizzato non mostra un collegamento tra il completamento del ciclo `FloorDeallocation` e il metodo `RitornaPiastrella`: il riutilizzo delle piastrelle de-allocate non è quindi dimostrato dal solo pacchetto.

Non è presente un pool di nemici nei metodi di spawn inclusi: `BugSpawner` e `GestoreArenaOndate` utilizzano `Instantiate`. Nella build finale, dopo l'effetto di de-allocazione, il `UnityEvent` richiama `Destroy(gameObject)` e il nemico viene eliminato definitivamente. I prefab dell'archivio allegato serializzano invece `SetActive(false)`: la configurazione archiviata differisce quindi da quella della build finale confermata dall'autore. In nessuno dei due casi emerge un sistema di riutilizzo dei nemici tramite pooling.

## Incongruenza nota nelle schede dei nemici

L'autore conferma che, nella programmazione originale, le etichette e le descrizioni delle schede informative di `LogicErrorAI` e `RuntimeAI` sono state associate in modo incrociato: Logic Error e Runtime Exception risultano scambiati nella presentazione delle rispettive schede. Si tratta di un errore effettivamente presente nella demo, non di una scelta intenzionale di design. Le classi e i comportamenti descritti in questa pagina mantengono invece la corrispondenza ricavata dal codice.

## 12. Collegamento con scene e prefab

Le scene, i prefab, gli Animator Controller e i file di animazione sono analizzati separatamente in [Scene, prefab e configurazioni Unity](SCENES_AND_PREFABS.md). Questo documento distingue i comportamenti ricostruiti dal codice dai valori effettivamente serializzati nei prefab.

La build finale utilizza `Destroy(gameObject)` al termine della de-allocazione dei nemici, come confermato dall'autore. I prefab contenuti nell'archivio analizzato serializzano invece `SetActive(false)` per i nemici: la configurazione dei prefab forniti non coincide quindi con il comportamento effettivo dichiarato per la build finale. Il codice C# invoca il `UnityEvent` e lascia la callback alla configurazione del prefab.

*Analisi basata sui 36 file C# di Scripts.zip e incrociata con scene, prefab, Animator Controller e clip contenuti in Quello-richiesto.zip. I dettagli non presenti negli archivi sono indicati come non verificati.*
