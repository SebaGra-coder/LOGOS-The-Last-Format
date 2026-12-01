# Flussi di gameplay e sequenze operative

## Scopo

Questa pagina descrive cosa accade durante le principali sequenze della demo, dalla ricezione dell'input fino alla risposta dei sistemi di gioco.

I diagrammi sono ricostruzioni funzionali basate sui 36 script C#, sui prefab e sulle scene forniti, integrate con le conferme dell'autore. I valori vengono indicati distinguendo i default del codice dai valori effettivi serializzati nei prefab e nelle scene.

## 1. Attacco con lo Stylus

L'attacco viene gestito da `Stylus` e sincronizzato con l'Animator. L'input viene bufferizzato per evitare che la pressione del giocatore vada persa mentre il sistema sta completando il colpo precedente.

```mermaid
flowchart TD
    A[Input Attack] --> B[Registra scadenza buffer]
    B --> C{Buffer valido e input sbloccato?}
    C -- No --> B
    C -- Si --> D[Avanza combo 1-2-3]
    D --> E[Imposta ComboStep e trigger EseguiColpo]
    E --> F[Avvia GestisciFendente]
    F --> G[Attiva hitbox e rallenta Aster]
    G --> H[OnTriggerEnter sul bersaglio]
    H --> I{Implementa IDamageable?}
    I -- No --> J[Ignora collisione]
    I -- Si --> K{Gia colpito in questo fendente?}
    K -- Si --> J
    K -- No --> L[Applica danno e ricarica energia]
    L --> M[Termina fendente e pulisce bersagli]
    M --> N{Terzo colpo?}
    N -- No --> O[Attende nuovo input o reset combo]
    N -- Si --> P[Consolidamento e stato Sovraccarico]
    P --> Q[Reset combo e ritorno a Stabile]
```

### Comportamento verificato

- La combo avanza ciclicamente da 1 a 3.
- L'input buffer del codice è **0,25 s**.
- Il tempo massimo tra due attacchi è **0,8 s** come default C#, ma nel prefab Aster è impostato a **0,5 s**.
- La durata del fendente nel codice è **0,6 s**.
- Il danno configurato è **1** per bersaglio.
- Ogni bersaglio `IDamageable` può essere colpito una sola volta nello stesso fendente: viene tracciato tramite `HashSet<IDamageable>`.
- Ogni bersaglio colpito restituisce **20** unità di energia, entro il limite massimo.
- Il terzo colpo attiva il consolidamento per **1,5 s** e lo stato cromatico `Sovraccarico`.

### Sincronizzazione delle hitbox

Il componente `PlayerMovement` espone i metodi `AttivaCollider()` e `DisattivaCollider()`, che a loro volta richiamano i metodi corrispondenti di `Stylus`. L'autore conferma che questi metodi vengono richiamati tramite Animation Events durante l'attacco.

Nel codice di `Stylus`, anche la coroutine `GestisciFendente` attiva e disattiva il collider all'inizio e alla fine del proprio intervallo. La finestra effettiva di collisione dipende quindi sia dal controllo della coroutine sia dagli eventi collegati alle animazioni. La clip e il controller effettivamente utilizzati per i tre fendenti devono restare coerenti con questa configurazione.

## 2. Vettore di Collisione

Il Vettore è un dash offensivo che consuma energia, sostituisce temporaneamente modello e collider di Aster e applica danno attraverso una hitbox dedicata.

```mermaid
flowchart TD
    A[Input Dash] --> B{Aster non e in consolidamento o dash?}
    B -- No --> Z[Ignora input]
    B -- Si --> C{Energia sufficiente?}
    C -- No --> D[Feedback cromatico]
    C -- Si --> E[Interrompe eventuale attacco Stylus]
    E --> F[Consuma energia]
    F --> G[Attiva collider dardo e disattiva collider umano]
    G --> H[Mostra modello Vettore e particelle]
    H --> I[Attende trasformazione]
    I --> J[Calcola direzione e blocca asse Y]
    J --> K[Dash fisico per durata configurata]
    K --> L[Hitbox rileva nemici]
    L --> M[Applica danno una volta per nemico]
    M --> N[Arresta movimento e ripristina vincoli]
    N --> O[Mostra Aster e ripristina collider]
```

### Valori nel prefab Aster

| Parametro | Valore |
|---|---:|
| Velocità dash | 40 |
| Durata dash | 0,35 s |
| Costo energia | 40 |
| Danno del Vettore | 2 |

I valori del prefab differiscono dai default C# (velocità 10, durata 0,2 s e costo 35). Per descrivere la configurazione della demo vengono utilizzati i valori del prefab.

La direzione deriva dall'ultima direzione di movimento/mira; se non è disponibile, viene usato `transform.forward`. Il dash congela temporaneamente la posizione verticale del Rigidbody.

### Rilevamento dei colpi

`HitBoxVettore` usa un trigger e conserva una lista dei componenti `NemicoBase` già colpiti. La lista viene svuotata quando la hitbox viene riattivata, quindi lo stesso nemico non riceve più colpi durante il medesimo dash.

## 3. Danno e morte di un nemico

Il danno dello Stylus passa attraverso l'interfaccia `IDamageable`; il Vettore identifica invece `NemicoBase` direttamente tramite la hitbox. Entrambi convergono nella gestione dell'integrità della classe base.

```mermaid
flowchart TD
    A[Stylus o Vettore colpisce] --> B[PrendiDanno]
    B --> C[Decrementa integrita]
    C --> D[Flash emissivo]
    D --> E{Integrita <= 0?}
    E -- No --> F[Nemico continua AI]
    E -- Si --> G[Protezione da doppia morte]
    G --> H[Marca nemico come morto]
    H --> I[Arresta coroutine e riproduce suono]
    I --> J[Avvia Deallocazione]
    J --> K[Congela Animator]
    K --> L[Tremolio e sfarfallio]
    L --> M[Disattiva renderer]
    M --> N[Invoca eventoFineMorte]
    N --> O[Destroy(gameObject) nella build finale]
```

### Sequenza di de-allocazione

`NemicoBase.Morte()` impedisce che la morte venga avviata più volte, ferma le coroutine dell'AI, riproduce il suono e avvia `Deallocazione`.

Il componente di de-allocazione:
1. congela l'Animator;
2. alterna la visibilità dei renderer e applica un tremolio;
3. mantiene la sequenza per la durata configurata (default C# **1,2 s**);
4. disabilita definitivamente i renderer;
5. invoca `eventoFineMorte`.

**Comportamento della build finale:** l'autore conferma che il callback elimina definitivamente il nemico con `Destroy(gameObject)`.

**Differenza nei file allegati:** i prefab contenuti nell'archivio Unity serializzano `SetActive(false)` come callback dei nemici. La build finale descritta dall'autore utilizza invece `Destroy(gameObject)`. La discrepanza è mantenuta nella pagina [Scene, prefab e configurazioni Unity](SCENES_AND_PREFABS.md), perché il codice C# demanda la scelta al `UnityEvent` dell'Inspector.

## 4. Ciclo di una piattaforma de-allocabile

Ogni piastrella con `FloorDeallocation` reagisce alla collisione con Aster soltanto quando il proprio stato è `Stabile`.

```mermaid
stateDiagram-v2
    [*] --> Stabile
    Stabile --> Instabile: Collisione con Player
    Instabile --> Deallocato: Vibrazione e caduta
renderer/collider off
    Deallocato --> Riallocazione: Timer completato
renderer/collider on
    Riallocazione --> Assestamento: Risalita completata
    Assestamento --> Stabile: Posizione iniziale ripristinata
```

### Sequenza temporale

1. **Attivazione:** collisione con il Player e passaggio a `Instabile`.
2. **Preavviso:** vibrazione per **1,5 s**, con intensità predefinita **0,05**, e riproduzione del relativo suono.
3. **Caduta:** la piattaforma scende di circa **15 unità**.
4. **De-allocazione:** renderer e collider vengono disabilitati e lo stato diventa `Deallocato`.
5. **Attesa:** il tempo dipende dal prefab della piattaforma.
6. **Riallocazione:** renderer e collider vengono riattivati e la piastrella risale.
7. **Assestamento:** vibrazione finale per **0,5 s**, ripristino esatto della posizione e stato `Stabile`.

### Differenze per livello

| Prefab | Attesa nel vuoto | Velocità di caduta/risalita |
|---|---:|---:|
| Livello 1 | 1 s | 10 |
| Livello 2 | 0,5 s | 10 |
| Livello 3 | 0,5 s | 20 |
| Arena finale | 1 s | 10 |

Il ciclo è gestito dalla singola piastrella e non da un generatore procedurale dell'intero livello. Il metodo di restituzione allo stack del `GeneratorePavimento` non risulta chiamato dal ciclo `FloorDeallocation`: non viene quindi descritto come un riciclo tramite object pool.

## 5. Attivazione e completamento di un'arena

`GestoreArenaOndate` governa l'avvio dell'incontro, le barriere, le ondate configurate e il passaggio alla scena successiva.

```mermaid
flowchart TD
    A[Aster entra nel trigger] --> B[Blocca riavvio arena]
    B --> C[Attende 0,6 s]
    C --> D[Attiva barriere]
    D --> E[Attende 0,5 s]
    E --> F[Genera prima ondata]
    F --> G[Monitora lista nemici attivi]
    G --> H[Rimuove riferimenti null o inattivi]
    H --> I{Restano nemici?}
    I -- Si --> G
    I -- No, ci sono altre ondate --> J[Attende 2 s]
    J --> K[Incrementa indice ondata]
    K --> F
    I -- No, ultima ondata --> L[Segna arena completata]
    L --> M[Attende 2 s]
    M --> N[Carica scena successiva]
```

Ogni voce di un'ondata definisce un centro di spawn, un prefab, una quantità e un raggio. Per ciascun nemico il gestore:
- genera un offset casuale all'interno di un cerchio;
- parte da **5 unità** sopra la posizione candidata;
- lancia un raycast verso il basso per trovare il layer del pavimento entro **10 unità**;
- effettua fino a **10 tentativi**;
- crea il prefab con `Instantiate` e lo aggiunge alla lista dei nemici attivi.

Se nessuno dei dieci raycast individua una piastrella, `TrovaPosizioneValida` restituisce il centro del punto di spawn come fallback. Il gestore può quindi istanziare il nemico al centro anche quando non è stato trovato un punto di appoggio valido.

Il controllo dell'ondata considera concluso l'incontro quando la lista non contiene più riferimenti validi e attivi. Per questo la rimozione definitiva dei nemici con `Destroy` nella build finale consente al gestore di riconoscere che l'ondata è terminata.

## 6. Glitch, cadute e respawn di Aster

Aster non utilizza un sistema tradizionale di HP. Il rischio è governato dallo stato glitch e dal numero di cadute.

```mermaid
flowchart TD
    A[Riceve un attacco che applica glitch] --> B{Glitch gia attivo?}
    B -- Si --> X[Game Over]
    B -- No --> C[Attiva glitch e feedback cromatico]
    C --> D[Avvia timer di 3 s]
    D --> E[Glitch si resetta se il tempo scade]
    F[Aster cade sotto Y = -10] --> G[Blocca comandi e fisica]
    G --> H[Cerca piastrella stabile vicino ultima posizione sicura]
    H --> I{Era in glitch?}
    I -- Si --> X
    I -- No --> J[Incrementa contatore cadute]
    J --> K{Terza caduta?}
    K -- Si --> X
    K -- No --> L[Transizione CRT e respawn]
    L --> M[Attende 2 s e sblocca movimento]
    X --> N[De-allocazione di Aster e uscita livello]
```

La posizione sicura viene aggiornata quando Aster tocca una piastrella stabile e non è in dash. Durante il respawn, il codice cerca una piastrella stabile entro un raggio di **10 unità** dalla posizione memorizzata. Se non ne trova una, usa la posizione di fallback `(0, 1, 0)`.

Sono consentite due cadute recuperabili; la terza conduce al Game Over. Cadere mentre il glitch è attivo conduce direttamente al Game Over. Anche ricevere un nuovo glitch mentre quello precedente è ancora attivo porta al Game Over.

## 7. Sequenza conclusiva Tabula Rasa

Nella scena `ArenaFinale`, `TabulaRasaManager` è collegato alla conclusione del gioco. Quando viene invocato `IniziaTabulaRasa()`:
1. imposta `Time.timeScale = 0`;
2. attiva lo snapshot audio di silenzio con una transizione;
3. disabilita il componente `PlayerMovement` di Aster;
4. mostra il prompt di ricarica;
5. richiede di mantenere premuto il tasto sinistro del mouse per **3 s**, valore serializzato nella scena finale;
6. se il pulsante viene rilasciato prima, azzera il caricamento; se viene rilasciato dopo la carica completa, avvia il Format;
7. esegue il white-out, mostra il terminale e scrive il messaggio carattere per carattere.

Il prompt viene aggiornato quando la carica è completa: `[ RILASCIA PER ESEGUIRE IL FORMAT ]`.

Il messaggio serializzato nella scena è:

> ASSIOMA RIPRISTINATO.  
> SISTEMA PRONTO.

La durata di ricarica predefinita nello script è **3,5 s**, ma il valore effettivo nella scena `ArenaFinale` è **3 s**.

## 8. Parametri: default C# e valori di scena

Per evitare ambiguità, la documentazione usa il valore effettivo della configurazione quando il prefab o la scena sovrascrivono un default.

| Sistema | Default script | Configurazione fornita |
|---|---:|---:|
| Vettore – velocità | 10 | 40 |
| Vettore – durata | 0,2 s | 0,35 s |
| Vettore – costo energia | 35 | 40 |
| Stylus – tempo tra colpi | 0,8 s | 0,5 s |
| Tabula Rasa – carica richiesta | 3,5 s | 3 s |
| AudioManager – sorgenti pool | 15 | 35 / 35 / 40 nei tre livelli; 15 nell'arena finale |

---

*I flussi descrivono le logiche effettivamente ricostruite dai sorgenti, dalle scene e dai prefab allegati, integrate con le conferme dell'autore. I callback serializzati nei prefab possono divergere dalla build finale, come specificato per la morte dei nemici.*
