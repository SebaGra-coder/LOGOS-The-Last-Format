# Panoramica tecnica

## Ambiente di sviluppo verificato

I file di configurazione presenti nella repository indicano:

- Unity Editor: **6000.3.16f1**
- Universal Render Pipeline: **17.3.0**
- Input System: **1.19.0**
- AI Navigation: **2.0.12**
- C# come linguaggio di scripting del progetto.

La configurazione dei pacchetti è consultabile in [Packages/manifest.json](../Packages/manifest.json), mentre la versione esatta dell'editor è riportata in [ProjectSettings/ProjectVersion.txt](../ProjectSettings/ProjectVersion.txt).

## Sorgente analizzato

Per approfondire la documentazione è stato analizzato il pacchetto privato `Scripts.zip`, che contiene 36 file C# della cartella `Assets/Scripts`. Il pacchetto non viene distribuito nella repository pubblica.

L'analisi ha permesso di documentare classi, responsabilità e flussi tra sistemi. Le configurazioni dei prefab, delle scene, degli Animator Controller e degli Inspector non erano incluse: i comportamenti che dipendono da esse sono indicati come da verificare.

- [Architettura dei sistemi di gioco](SYSTEM_ARCHITECTURE.md): flussi e dettagli tecnici dei sistemi principali.
- [Mappa del codice C#](CODEBASE_MAP.md): inventario dei 36 file analizzati e delle relazioni principali.

## Sistemi verificati nel codice

### Player e combattimento

- `PlayerMovement` usa il nuovo Unity Input System e un `Rigidbody` per il movimento relativo alla telecamera.
- `PlayerStateManager` gestisce energia, stato glitch, cadute e Game Over; nel pacchetto analizzato non è presente un sistema generico di HP del giocatore.
- `Stylus` implementa una combo a tre attacchi, input buffer e hitbox che applica danno attraverso `IDamageable`.
- `Vettore` realizza il dash offensivo e consuma energia; `HitBoxVettore` evita di colpire più volte lo stesso nemico nello stesso dash.

### Nemici e arene

- `NemicoBase` centralizza danno, integrità, feedback visivo, attivazione a distanza e morte.
- `LogicErrorAI`, `MemoryLeakAI`, `RuntimeAI` e `CriticalAI` implementano comportamenti distinti.
- `BugSpawner` e `GestoreArenaOndate` creano i nemici con `Instantiate`.
- Il comportamento finale alla morte viene delegato a un `UnityEvent` configurato sul componente `Deallocazione`; senza i prefab non è possibile stabilire se l'evento distrugga, disattivi o restituisca l'oggetto a un eventuale pool.

### Pooling e ambiente

Nel pacchetto sono verificati due pool espliciti:
- pool di piastrelle tramite `Stack<GameObject>` in `GeneratorePavimento`;
- pool di `AudioSource` 3D in `AudioManagerGlobale`.

Non è stato individuato un pool di nemici nei metodi di spawn inclusi. La de-allocazione del pavimento opera sulle singole piastrelle, che attraversano gli stati `Stabile`, `Instabile` e `Deallocato`, per poi ricomparire e risalire.

### Audio e servizi

- `AudioManagerGlobale` crea un pool di sorgenti audio spaziali e gestisce routing e pitch.
- `PlayerAudioManager` e `BossAudioManager` controllano sorgenti locali e sequenze con fade.
- `SistemaManager` e `SessionDataManager` sono singleton persistenti.
- Il sistema di transizione CRT gestisce boot, respawn e uscita dalla scena.

## Limiti tecnici noti

- Il sistema completo di progressione non è stato implementato.
- UI/HUD e menu sono parziali.
- Sono presenti bug non bloccanti.
- Non sono state effettuate ottimizzazioni specifiche delle prestazioni.
- Il codice gameplay non è distribuito nella repository pubblica.
- I collegamenti dei `UnityEvent`, gli Animation Event e i valori effettivi nei prefab/Inspector non sono verificabili dal solo pacchetto Scripts.

