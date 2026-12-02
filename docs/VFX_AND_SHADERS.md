# Effetti visivi, particellari e shader

## Panoramica

Gli effetti visivi di **LOGOS – The Last Format** sono stati realizzati principalmente all'interno di Unity, utilizzando gli strumenti e i sistemi integrati nel motore. La produzione comprende effetti particellari associati alle azioni di gioco e alcuni effetti/materiali specifici per la resa degli ambienti.

## Effetti particellari

Gli effetti particellari sono stati creati direttamente in Unity, senza ricorrere a una pipeline esterna dedicata. Tra gli esempi ricordati dall'autore:

- **Trasformazione Vettore/Aster:** effetto particellare associato alla trasformazione tra la forma di Vettore e quella di Aster.
- **Effetti secondari:** piccoli effetti particellari separati, utilizzati per accompagnare altri momenti e azioni del gameplay.

La realizzazione è stata effettuata utilizzando i sistemi e gli effetti particellari disponibili in Unity. Non viene attribuito l'uso di una specifica tecnologia aggiuntiva, come VFX Graph, perché non è stato confermato.

## Shader e resa del Void

Per quanto ricordato dall'autore, l'effetto shader specifico più caratteristico era legato al **Void**, l'ampia area sottostante ai livelli.

Il Void è rappresentato da un grande elemento geometrico posto sotto le piattaforme e utilizzato per ricreare visivamente la nebbia e la profondità del vuoto al di sotto del percorso giocabile. Lo script `Void.cs` ne gestisce il posizionamento: all'avvio colloca l'oggetto sulla posizione del target e memorizza la quota verticale; durante `LateUpdate` segue il target soltanto sugli assi X e Z, mantenendo invariata la Y. In questo modo il fondale si sposta orizzontalmente con Aster senza salire o scendere insieme al personaggio.

La documentazione non attribuisce altri shader personalizzati specifici, poiché non sono stati identificati con certezza.

## Ambito e limiti della ricostruzione

Questa pagina descrive gli elementi ricordati e confermati dall'autore. Non costituisce un inventario completo di tutti i materiali, shader, Particle System o impostazioni dell'Inspector presenti nel progetto Unity.

Per le informazioni sulla pipeline 3D consulta [Pipeline di modellazione, rigging e animazione 3D](ART_PIPELINE.md); per il processo di costruzione degli ambienti consulta [Level design e costruzione degli ambienti](LEVEL_DESIGN.md).
