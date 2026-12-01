# Mappa del codice C#

## Pacchetto analizzato

Archivio: `Scripts.zip`  
Percorso al suo interno: `Scripts/`  
File C# analizzati: **36**

La mappa segue i nomi effettivi dei file nel pacchetto. Le descrizioni sono ricavate dal codice sorgente, non da una supposizione basata sul nome.

## Script principali

| File | Responsabilità individuata |
|---|---|
| `PlayerMovement.cs` | Input di movimento/mira/attacco, movimento Rigidbody camera-relative, rotazione, rallentamento e knockback |
| `PlayerStateManager.cs` | Energia, stato glitch, contatore cadute, Game Over, ricerca della piastrella sicura e ricarica energia |
| `PlayerCollision.cs` | Registra l'ultima posizione sicura quando Aster tocca una piastrella stabile fuori dal dash |
| `Stylus.cs` | Combo a tre attacchi, input buffer, hitbox melee, danno via IDamageable, ricarica energia e consolidamento |
| `Vettore.cs` | Dash offensivo, consumo energia, swap di modello e collider |
| `HitBoxVettore.cs` | Rilevamento dei nemici colpiti dal dash e deduplicazione per singolo dash |
| `FlussoCromaticoManager.cs` | Stati cromatici e controllo dell'emissione del materiale |
| `Deallocazione.cs` | Effetto di morte/de-allocazione visiva di un'entità e invocazione dell'UnityEvent; nella build finale l'evento elimina il nemico con `Destroy(gameObject)` |
| `FloorDeallocation.cs` | Ciclo di vibrazione, caduta, disattivazione, riapparizione e risalita di una singola piastrella |
| `GeneratorePavimento.cs` | Generazione della griglia e pool di piastrelle tramite Stack; usato anche in una scena di test per verificare zone con e senza de-allocazione |
| `GestoreArenaOndate.cs` | Barriere, generazione configurata delle ondate, controllo dei nemici attivi e cambio scena |
| `ObstacleCamera.cs` | Classe `OstacoliTrasparenti`: BoxCast/SphereCast per nascondere gli ostacoli che coprono Aster |
| `TransizioneGlitchAster.cs` | Boot CRT, respawn glitch e transizione di uscita dal livello |
| `SistemaManager.cs` | Singleton persistente per pausa, ripresa, riavvio e uscita |
| `SessioneDataManager.cs` | Classe `SessionDataManager`: registro persistente degli ID tutorial già attivati |
| `EnemyCardManager.cs` | Visualizzazione temporizzata della scheda informativa di un nemico |
| `TutorialTrigger.cs` | Trigger che presenta un tutorial e registra il relativo ID di sessione |
| `TutorialWindowManager.cs` | Finestra tutorial, pausa, testo typewriter e chiusura tramite tastiera |
| `TabulaRasaManager.cs` | Sequenza conclusiva della demo: input mantenuto, white-out e comparsa del terminale testuale |
| `Void.cs` | Mantiene un oggetto allineato al Player su X/Z con quota Y fissa |
| `BoccaMemory.cs` | Trigger della bocca di Memory Leak con intervallo di 0,3 s prima di poter riattivare il glitch |

## Cartella `Bug/`

| File | Responsabilità individuata |
|---|---|
| `IDamageable.cs` | Interfaccia comune con `PrendiDanno(int quantita)` |
| `NemicoBase.cs` | Base nemici: NavMeshAgent, attivazione a distanza, integrità, flash, audio e morte |
| `BugSpawner.cs` | Spawn iniziale da punti trovati tramite tag o zone configurate manualmente |
| `LogicErrorAI.cs` | Inseguimento e attacco ad area con glitch e knockback tramite `Scansion()` |
| `MemoryLeakAI.cs` | Inseguimento ravvicinato, cooldown morso e gestione del collider bocca |
| `RuntimeAI.cs` | Inseguimento, mira, sparo dal punto di fuoco e gestione audio del movimento |
| `CriticalAI.cs` | AI del boss, caricamento, dash, doppio scatto e fase Frenesia |
| `ProiettileAI.cs` | Movimento, timeout e impatto del proiettile di Runtime Exception |
| `DeathZone.cs` | Trigger del dash del boss, con eccezione quando Aster sta usando Vettore |

## Cartella `Audio/`

| File | Responsabilità individuata |
|---|---|
| `AudioManagerGlobale.cs` | Singleton e pool di AudioSource 3D con routing verso AudioMixerGroup |
| `PlayerAudioManager.cs` | Suoni locali di Aster, Stylus, glitch, consolidamento e timeline audio del dash |
| `BossAudioManager.cs` | Suoni locali del boss e sequenze audio temporizzate del consolidamento/dash |
| `MusicManager.cs` | Classe `MusicaLivello`: fade-in dell'AudioSource della musica |

## Script di test o varianti

| File | Responsabilità individuata |
|---|---|
| `TestGeneratorePavimento.cs` | Variante di test del generatore di pavimento, con funzionalità di generazione e verifica in Editor |
| `TestMemoryAttacco.cs` | Generazione ripetuta di ondate di Memory Leak attorno al Player per test; non prova dell'utilizzo dello stesso sistema nelle scene della demo |

## Relazioni chiave

- `PlayerMovement` recupera `Rigidbody`, `Stylus`, `Vettore`, `Animator` e la camera principale.
- `Stylus` individua i bersagli tramite `IDamageable`; `NemicoBase` implementa l'interfaccia.
- `Vettore` abilita la propria hitbox; `HitBoxVettore` applica il danno ai `NemicoBase`.
- `NemicoBase` delega il feedback di morte a `Deallocazione`.
- `BugSpawner` e `GestoreArenaOndate` creano prefab nemici tramite `Instantiate`.
- `GeneratorePavimento` gestisce un pool separato di prefab piastrella.
- `AudioManagerGlobale` gestisce un pool separato di AudioSource 3D.
- `PlayerStateManager` e `TransizioneGlitchAster` cooperano per il respawn.

## Limiti della mappa

Questa mappa è stata integrata con il controllo di scene, prefab e Animator Controller. Per i dettagli sui collegamenti serializzati, le ondate e i valori effettivi Inspector, consulta [Scene, prefab e configurazioni Unity](SCENES_AND_PREFABS.md). Le scene, i prefab e gli asset non inclusi nei due archivi restano fuori dall'analisi.

## Animation Events confermati dall'autore

- `LogicErrorAI.Scansion()`: richiamato durante l'attacco di Logic Error.
- Metodi di attivazione/disattivazione del collider di Memory Leak: richiamati nell'animazione del morso.
- `RuntimeAI.SparaDallaMano()`: richiamato durante l'attacco di Runtime Exception.
- `PlayerMovement.AttivaCollider()` e `PlayerMovement.DisattivaCollider()`: gestiscono la finestra attiva della hitbox dello Stylus nell'attacco di Aster.

## Comportamento di morte confermato

Il nemico esegue l'effetto di de-allocazione e al termine viene invocato l'UnityEvent. Nella build finale confermata dall'autore il callback elimina definitivamente il GameObject tramite `Destroy(gameObject)`. I prefab dell'archivio Unity fornito serializzano invece `SetActive(false)`: sono quindi una configurazione non coincidente con quella della build finale. Nei metodi di spawn inclusi non è presente un pool di nemici.

## Incongruenza nota nelle schede

Le schede informative di Logic Error e Runtime Exception risultano scambiate nella programmazione originale. La discrepanza è stata confermata dall'autore e viene registrata come bug noto della demo.
