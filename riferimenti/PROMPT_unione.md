Nel progetto c'è `riferimenti/visual_lab_morph_vero.html`: è un'altra versione di NPF Visual Lab con un motore di "morphing vero". Non sostituire il nostro file con quello: porta dentro `NPF_visual_lab.html` le parti indicate qui sotto e tieni tutto quello che abbiamo già (export MP4 diretto, live multicanale, preset a slot, Sorprendimi, modo live, miniature, zone sicure, @scena nella tracklist ecc.).

## 1. Preset: devono esserci TUTTI
Alla fine la lista dei visual deve contenere tutti questi, ognuno con il suo tasto rapido e la miniatura:
- dal nostro file: Fluido, Tunnel, Mandala, Stelle, Onde, Aurora, Foto/Video, Radici, Cristalli, Fioritura, Turing, Filamenti, Sfocato, Vortice, Iridescente
- dal riferimento: Portale, Cristallo, Galassia (Cristallo e Cristalli sono due effetti diversi: tienili tutti e due)

## 2. Morphing vero
Nel riferimento c'è un unico shader (`const UBER`) con 16 parametri (uniform Q0..Q3) e una tabella `PRESETS`: ogni preset è un vettore di parametri. Durante il passaggio i parametri e i colori vengono interpolati (`target()`, `lerpS()`, `startMorph()`, `stepState()`, `renderGL()`), quindi le forme si trasformano davvero, non si dissolvono.
- Aggiungi UBER come programma in più accanto ai nostri shader.
- Fluido, Tunnel, Mandala, Stelle, Onde, Aurora, Foto/Video, Portale, Cristallo e Galassia girano su UBER con i vettori del riferimento. Tra due di questi il passaggio è morphing vero.
- Gli altri 8 (Radici, Cristalli, Fioritura, Turing, Filamenti, Sfocato, Vortice, Iridescente) restano shader separati. Quando si passa da o verso uno di loro, usa il morphing a dissolvenza che c'è già (FBO + stili Rumore/Dal centro/A strisce).
- Il morphing vero deve interpolare anche palette, simmetria, velocità, reazione, variazione e grana, come fa il riferimento.
- Il tempo del morphing deve usare `nowS()`, così funziona anche nell'export diretto. Azzera lo stato del morphing all'inizio e alla fine dell'export.
- Cambio automatico, "Morph adesso", tasti rapidi, @scena nella tracklist e preset a slot devono funzionare con tutti i 18 effetti.

## 3. Bug da sistemare
1. Export di "Tutta la traccia" su file lunghi: oggi `ArrayBufferTarget` + `fastStart:'in-memory'` tiene tutto in RAM (un set da 39 min sono circa 2,4 GB). Quando c'è `window.showSaveFilePicker`, chiedi dove salvare e scrivi in streaming con `Mp4Muxer.FileSystemWritableFileStreamTarget` e `fastStart:false`. Senza quella funzione, sopra i 5 minuti avvisa e proponi la qualità Leggera.
2. "Registra clip" in live: oggi registra la traccia grezza di `liveStream`, con tutti i canali. Registra invece il mix scelto nel menu canali: collega `liveMix`, o una coppia stereo, a un `MediaStreamDestination` e aggiungi quella traccia allo stream.
3. Export con video come sfondo: l'attesa di `seeked` a ogni fotogramma non ha un limite. Aggiungi un timeout di circa 500 ms e fai il seek solo se la scena attuale (o quella da cui sta partendo il morphing) usa la foto/video.
4. Durante l'export disabilita i controlli di formato, qualità e fps (cambiarli manda in errore l'encoder), poi riattivali alla fine.
5. Con "Tutta la traccia", se `au.duration` non è ancora pronta, aspetta `loadedmetadata` o usa `buf.duration` dall'audio decodificato.
6. Libera con `URL.revokeObjectURL` i link dei download e dei video di anteprima quando non servono più.

## 4. Prova prima di fare commit
- Apri il file in Chrome: nessun errore in console e nessun avviso "uno shader non compila".
- Fluido → Portale e Onde → Tunnel: a metà passaggio si deve vedere lo spazio che si piega, non due immagini sovrapposte.
- Radici → Galassia: dissolvenza, senza errori.
- Export diretto di 10 secondi in 9:16 a 1080: il file si apre, si sente l'audio ed è a tempo.
Poi fai un commit con un messaggio chiaro e il push su GitHub.
