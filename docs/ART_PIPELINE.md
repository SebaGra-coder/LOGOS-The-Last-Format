# Pipeline di modellazione, rigging e animazione 3D

## Panoramica

La produzione 3D di **LOGOS – The Last Format** è stata svolta principalmente in **Blender**, con l'uso di **Mixamo** per il rigging della maggior parte dei personaggi e per alcune animazioni di base.

La pipeline distingue quattro attività: modellazione, creazione dei materiali, rigging e animazione. Non tutti i personaggi seguono lo stesso flusso.

## Modellazione di personaggi e nemici

- **Aster:** la mesh di base del corpo è stata reperita online e successivamente adattata. Sono stati modificati il corpo e la testa e modellato/adattato il vestiario per ottenere il design finale.
- **Critical Failure:** anche per questo personaggio è stata utilizzata una mesh di base del corpo reperita online, poi adattata intervenendo su corpo, testa e vestiario.
- **Altri nemici:** modellati manualmente in Blender.

Le eccezioni relative alle basi di Aster e Critical Failure non cambiano il fatto che l'adattamento dei personaggi e la realizzazione del resto dei modelli siano parte del lavoro svolto per il progetto.

## Materiali e texture

I materiali sono stati creati manualmente. Per i modelli descritti non sono state utilizzate texture: l'aspetto visivo è ottenuto attraverso i materiali applicati agli oggetti.

## Rigging

Il rigging dei personaggi è stato realizzato tramite **Mixamo**, con un'eccezione:

- **Memory Leak:** rigging realizzato manualmente.
- **Altri personaggi:** rigging realizzato tramite Mixamo.

## Animazioni

Le animazioni combinano clip ottenute da Mixamo e animazioni realizzate manualmente. La provenienza varia in base al personaggio e al tipo di movimento.

- **Aster:** animazioni di camminata e idle ottenute da Mixamo. L'animazione di attacco non è stata realizzata manualmente; la sua provenienza non viene specificata in questa documentazione.
- **Critical Failure:** camminata e idle ottenute da Mixamo; attacco realizzato manualmente.
- **Logic Error:** camminata e idle ottenute da Mixamo; attacco realizzato manualmente.
- **Memory Leak:** rigging, camminata e attacco realizzati manualmente in Blender.
- **Runtime Exception:** animazione di attacco realizzata manualmente. La provenienza delle animazioni di camminata e idle non viene specificata in questa documentazione.

La distinzione tra rigging e animazione è intenzionale: ad esempio, Memory Leak ha sia rigging sia animazioni di camminata e attacco realizzati manualmente.

## Altri asset del gioco

Anche gli altri asset 3D presenti nel gioco, inclusi gli elementi ambientali e gli oggetti di scena, sono stati modellati manualmente in Blender.

## Nota sulle risorse reperite online e sulle licenze

Le mesh base utilizzate per il corpo di Aster e Critical Failure sono state reperite online con una licenza che, secondo le informazioni disponibili all'autore, ne consentiva l'utilizzo non commerciale ma escludeva quello commerciale.

Il nome esatto della licenza e i riferimenti alle pagine originali non sono ancora riportati in questa documentazione. Prima di un'eventuale distribuzione commerciale del gioco o degli asset derivati, occorre recuperare la licenza specifica e verificarne le condizioni, comprese quelle relative alle modifiche e alla redistribuzione.

La repository pubblica documenta la pipeline ma non distribuisce i modelli originali o gli asset completi del gioco.
