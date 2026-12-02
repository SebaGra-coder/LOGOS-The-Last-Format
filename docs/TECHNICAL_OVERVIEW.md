# Panoramica tecnica

## Ambiente di sviluppo verificato

I file di configurazione del progetto originale, ora sincronizzati nella repository, indicano:

- Unity Editor: **6000.3.16f1**
- Universal Render Pipeline: **17.3.0**
- Input System: **1.19.0**
- AI Navigation: **2.0.12**
- Cinemachine: **3.1.6**
- C# come linguaggio di scripting del progetto.

Il manifest del progetto dichiara **17 pacchetti aggiuntivi** oltre ai moduli Unity integrati:

| Pacchetto | Versione / sorgente | Ambito |
|---|---|---|
| URP Volumetric Fog (`com.cqf.urpvolumetricfog`) | Repository Git | Effetto volumetrico per URP |
| 2D Tilemap Extras | 6.0.2 | Strumenti aggiuntivi per Tilemap |
| Unity AI Assistant | 2.13.0-pre.2 | Strumenti AI nell'Editor |
| Unity AI Inference | 2.6.1 | Inference AI |
| AI Navigation | 2.0.12 | Navigazione e NavMesh |
| Cinemachine | 3.1.6 | Sistema di telecamera |
| Collaborate Proxy | 2.12.4 | Integrazione Collaborate |
| Rider Editor | 3.0.40 | Integrazione IDE Rider |
| Visual Studio Editor | 2.0.26 | Integrazione Visual Studio |
| Input System | 1.19.0 | Gestione input |
| Multiplayer Center | 1.0.1 | Strumenti multiplayer nell'Editor |
| ProBuilder | 6.0.9 | Modellazione e modifica geometrica in Unity |
| Universal Render Pipeline | 17.3.0 | Rendering |
| Test Framework | 1.6.0 | Strumenti di test |
| Timeline | 1.8.12 | Sequenze e timeline |
| Unity UI (uGUI) | 2.0.0 | Interfaccia utente |
| Visual Scripting | 1.9.11 | Visual scripting |

Il manifest contiene inoltre **34 moduli Unity** dichiarati esplicitamente, mentre il lock file registra **69 voci risolte**, includendo pacchetti diretti, dipendenze indirette e moduli integrati.

Questa tabella documenta la configurazione dei pacchetti presente nel progetto originale. La presenza di una dipendenza nel manifest non viene usata, da sola, per attribuire al gameplay una funzionalità specifica: l'effettivo utilizzo delle tecnologie viene descritto nelle sezioni dedicate e quando è confermato dai file o dall'autore.

La configurazione dei pacchetti è consultabile in [Packages/manifest.json](../Packages/manifest.json) e la risoluzione delle versioni in [Packages/packages-lock.json](../Packages/packages-lock.json). La versione esatta dell'editor è riportata in [ProjectSettings/ProjectVersion.txt](../ProjectSettings/ProjectVersion.txt).

## Sorgente analizzato

Per approfondire la documentazione è stato analizzato il pacchetto privato `Scripts.zip`, che contiene 36 file C# della cartella `Assets/Scripts`. Il pacchetto non viene distribuito nella repository pubblica.

L'analisi è stata integrata con le conferme dell'autore sui collegamenti di scena e sulle Animation Events. I prefab, le scene e gli Animator Controller non sono inclusi nell'archivio: i comportamenti che dipendono da componenti aggiunti nell'Inspector restano descritti nei limiti di quanto confermato.

- [Architettura dei sistemi di gioco](SYSTEM_ARCHITECTURE.md): flussi e dettagli tecnici dei sistemi principali.
- [Mappa del codice C#](CODEBASE_MAP.md): inventario dei 36 file analizzati e delle relazioni principali.
- [Flussi di gameplay](GAMEPLAY_FLOWS.md): sequenze operative di combattimento, dash, morte, piattaforme, arene e finale.
- [Scene, prefab e configurazioni Unity](SCENES_AND_PREFABS.md): collegamenti serializzati, valori effettivi, ondate e Animation Controller.

## Sistemi verificati

### Player e combattimento

- `PlayerMovement` usa il nuovo Unity Input System e un `Rigidbody` per il movimento relativo alla telecamera. La demo è progettata per tastiera e mouse; non è previsto supporto al gamepad.
- `PlayerStateManager` gestisce energia, stato glitch, cadute e Game Over. Aster non usa un sistema tradizionale di HP: la sopravvivenza si basa su queste meccaniche.
- `Stylus` implementa una combo a tre attacchi, input buffer e hitbox che applica danno attraverso `IDamageable`.
- `Vettore` realizza il dash offensivo e consuma energia; `HitBoxVettore` evita di colpire più volte lo stesso nemico nello stesso dash.
- Le Animation Events sincronizzano l'attivazione delle hitbox e specifici momenti di attacco con le animazioni.

### Nemici e arene

- `NemicoBase` centralizza danno, integrità, feedback visivo, attivazione a distanza e morte.
- `LogicErrorAI`, `MemoryLeakAI`, `RuntimeAI` e `CriticalAI` implementano comportamenti distinti.
- `BugSpawner` e `GestoreArenaOndate` creano i nemici con `Instantiate`.
- Alla morte viene eseguito l'effetto di de-allocazione visiva e, nella build finale confermata dall'autore, il relativo `UnityEvent` richiama `Destroy(gameObject)`, eliminando definitivamente il nemico. I prefab dell'archivio Unity allegato serializzano invece `SetActive(false)`: la configurazione archiviata differisce da quella della build finale.

### Pooling e ambiente

Nel pacchetto sono verificati due pool espliciti:
- pool di piastrelle tramite `Stack<GameObject>` in `GeneratorePavimento`;
- pool di `AudioSource` 3D in `AudioManagerGlobale`.

`TestGeneratorePavimento` è una variante di test. `GeneratorePavimento` è utilizzato anche in una scena di test che configura una zona centrale senza de-allocazione e una zona esterna con de-allocazione delle piastrelle. La disposizione è una configurazione di test, non una generazione procedurale dei livelli della demo.

### Animazioni ed eventi

Le Animation Events collegano i frame dell'animazione all'attivazione dei comportamenti:
- `LogicErrorAI.Scansion()` durante l'animazione di attacco di Logic Error;
- attivazione e disattivazione del collider della bocca di Memory Leak durante il morso;
- `RuntimeAI.SparaDallaMano()` durante l'attacco di Runtime Exception;
- `PlayerMovement.AttivaCollider()` e `PlayerMovement.DisattivaCollider()` per la hitbox dello Stylus durante l'attacco di Aster.

### Telecamera

La telecamera delle scene di gioco utilizza **Cinemachine**. Nei file Unity sono presenti un `CinemachineBrain` sulla camera di output e una `CinemachineCamera` con `CinemachinePositionComposer` sul GameObject `VCam`.

La Virtual Camera usa come `TrackingTarget` il Transform radice del prefab Aster; il campo `LookAtTarget` è vuoto. La configurazione serializzata del Position Composer è:
- distanza camera: **20**;
- posizione sullo schermo: **X 0, Y 0,08**;
- dead zone attiva: **0,05 × 0,05**;
- damping: **X 0,2, Y 0, Z 0,2**;
- lookahead attivo: **0,2 s**, smoothing **17,4**, asse Y ignorato.

La rotazione della VCam è **X 30°, Y 45°, Z 0°** in Livello 1, Livello 3 e Arena Finale; nel Livello 2 è **X 30°, Y 30°, Z 0°**. La configurazione serializzata varia tra le scene e non va appiattita in un unico valore generale.

Lo script `OstacoliTrasparenti` contribuisce alla leggibilità della scena: combina un BoxCast largo che si arresta prima del protagonista e uno SphereCast più stretto che arriva fino al target. Gli ostacoli intercettati vengono impostati su `ShadowCastingMode.ShadowsOnly`, così il personaggio resta visibile senza eliminare le ombre; quando non sono più sulla traiettoria, i renderer vengono ripristinati.

**Dipendenza verificata:** `Packages/manifest.json` dichiara `com.unity.cinemachine` **3.1.6** e il `packages-lock.json` aggiornato registra la stessa versione come dipendenza proveniente dal registry Unity, insieme alle dipendenze richieste. I due file sono stati sincronizzati con quelli forniti dall'autore dal progetto Unity originale.

### Piattaforma e input

Il target della demo è Windows PC con utilizzo esclusivo di tastiera e mouse. Non è previsto il supporto al controller/gamepad. Il sistema di input è basato su Unity Input System; non viene riportata una mappatura dei singoli tasti perché non è stata ricostruita e verificata in questa documentazione.

Per il perimetro dei dispositivi supportati consulta [Piattaforma e controlli](INPUT_AND_CONTROLS.md).


## Interfaccia

L'interfaccia è stata realizzata con Unity UI. Il progetto include script dedicati a finestre tutorial e schede informative dei nemici, tra cui `TutorialTrigger`, `TutorialWindowManager` ed `EnemyCardManager`. L'autore conferma che menu, finestre tutorial, schede informative e altri elementi UI sono stati creati in Unity. La UI è stata completata nella fase finale e presenta una rifinitura visiva limitata.

Per una descrizione del perimetro e dello stato dell'interfaccia consulta [Interfaccia e UI](UI_AND_UX.md).

## Effetti visivi e ambienti

Gli effetti particellari ricordati dall'autore, inclusa la trasformazione Vettore/Aster, sono stati realizzati direttamente in Unity con i sistemi integrati. Il Void è un grande elemento geometrico posto sotto i livelli, utilizzato per ricreare l'effetto visivo della nebbia e della profondità sottostante. Non vengono attribuiti altri shader personalizzati specifici senza conferma.

Per la descrizione della pipeline visiva consulta [Effetti visivi, particellari e shader](VFX_AND_SHADERS.md).

## Finale

`TabulaRasaManager` è integrato nella conclusione del gioco. La sequenza finale comprende l'input mantenuto, il white-out e la comparsa del terminale testuale.

## Incongruenza nota nelle schede dei nemici

L'autore ha confermato un errore presente nella programmazione originale: le descrizioni/nominazioni associate a `LogicErrorAI` e `RuntimeAI` nelle schede informative risultano scambiate. La documentazione conserva i nomi delle classi e i comportamenti effettivi, segnalando l'incongruenza invece di correggere retroattivamente il contenuto della demo.

## Limiti tecnici noti

- Il sistema completo di progressione non è stato implementato.
- UI/HUD e menu sono parziali.
- Sono presenti bug non bloccanti, tra cui l'incongruenza delle schede di Logic Error e Runtime Exception.
- Non sono state effettuate ottimizzazioni specifiche delle prestazioni.
- Il codice gameplay non è distribuito nella repository pubblica.
- I valori effettivi dei componenti dipendono anche dai prefab e dall'Inspector; per esempio, il prefab Aster sovrascrive i default di dash e Stylus.
- Gli Animation Event sono verificati nei file di animazione, ma l'evento dello Stylus va confrontato con i clip effettivamente assegnati al controller attivo.

