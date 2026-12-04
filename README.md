# MicroSquirt Table Generator

A lightweight, single-file browser tool for building starter AFR, VE, and ignition tables for TunerStudio / MicroSquirt. The interface is available in Italian and English.

## Use

Open [`index.html`](index.html) in a modern browser. No installation, server, or external dependencies are required.

1. Enter the engine and operating limits.
2. Select naturally aspirated or boosted operation and set the RPM and MAP axes.
3. Generate and review the AFR, VE, and ignition tables.
4. Edit cells as needed, then export an individual `.table` file or all three tables.
5. Save presets in the browser or as `.preset` files.

The Garrett catalog lists manufacturer power and displacement ranges as references. Turbo selection does not predict spool or change generated VE, this was inserted for future tool upgrades or if any other developer would like to improve it adding the Turbo selection to the calculation. The compression-ratio adjustment to ignition timing is a conservative empirical estimate, not a substitute for engine-specific calibration.

## Important safety note

These maps are starting points, not validated engine calibrations. Their shape reflects both my practical experience and empirical calculations. Always use sound judgment, inspect the axes and every value, and have the tables checked and calibrated for the specific engine and setup before testing them on a real engine. Do not rely on generated values alone to protect an engine from knock, excessive temperature, or damage.

## MicroSquirt Table Generator

Generatore leggero, in un singolo file HTML, per creare mappe iniziali AFR, VE e anticipo per TunerStudio / MicroSquirt. L'interfaccia è disponibile in italiano e inglese.

### Utilizzo

Apri [`index.html`](index.html) con un browser moderno. Non servono installazione, server o dipendenze esterne.

1. Inserisci i dati e i limiti del motore.
2. Seleziona aspirato o sovralimentato e imposta gli assi RPM e MAP.
3. Genera e controlla le mappe AFR, VE e anticipo.
4. Modifica i valori se necessario, poi esporta una tabella `.table` o tutte e tre.
5. Salva i preset nel browser oppure come file `.preset`.

Il catalogo Garrett mostra intervalli di potenza e cilindrata dichiarati dal produttore come riferimento. La selezione del turbo non prevede lo spool e non modifica la VE generata, questo menù è stato inserito in previsione di futuri upgrade miei o di qualunque altro sviluppatore che abbia voglia di implementarlo. La correzione dell'anticipo in funzione del rapporto di compressione è una stima empirica prudenziale, non sostituisce la calibrazione specifica del motore.

### Avvertenza importante

Queste mappe sono punti di partenza, non calibrazioni validate. La loro forma deriva anche dalla mia esperienza pratica e da calcoli empirici. Usa sempre il buonsenso, controlla assi e singoli valori e fai verificare e calibrare le mappe sul motore e sulla configurazione specifici prima di provarle su un motore reale. Non affidarti ai valori generati per proteggere da detonazione, temperature eccessive o danni.
