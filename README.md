# SANTA — Il regno di ghiaccio | V0.2 Nordic

Prototipo 3D del capitolo I, realizzato in JavaScript e Three.js r160. Non richiede npm, Node.js, database, API key o compilazione. Tutti i modelli e le texture sono costruiti proceduralmente nel codice. Direzione artistica nordica adulta, semirealistica, non fotorealistica. Licenza della libreria Three.js: MIT (caricata dal CDN jsDelivr).

## Aggiornamento dalla V0.1

Estrai lo ZIP e carica tutti i file nella radice del repository GitHub pubblico già esistente, sovrascrivendo quelli della versione precedente. Fai il commit e apri il medesimo link di GitHub Pages. La cache del service worker è stata aggiornata; se vedi ancora V0.1, ricarica nuovamente dopo l'attivazione del nuovo service worker. Mantieni lo stesso dominio e percorso per conservare i checkpoint esistenti: la chiave localStorage non cambia. Non cancellare i dati del sito se vuoi conservarli.

## Pubblicazione su GitHub Pages (solo browser)

1. Estrai questo ZIP. Crea un repository GitHub pubblico, ad esempio `santa`.
2. Apri **Add file > Upload files**. Carica i file contenuti nella cartella estratta, inclusa la cartella `icons`, mantenendo la struttura. `index.html` deve essere nella radice del repository. Fai Commit changes.
3. Vai in **Settings > Pages**. In Source scegli **Deploy from a branch**; in Branch seleziona `main` e `/ (root)`, quindi Save.
4. Quando GitHub Pages pubblica il sito, apri il collegamento mostrato nella pagina Settings > Pages (normalmente `https://TUO-USERNAME.github.io/santa/`). Non aprire `index.html` direttamente dal file manager: il progetto richiede un server HTTP/HTTPS.
5. Su iPhone, apri il link con Safari > Condividi > Aggiungi alla schermata Home. Su Android usa il menu di Chrome per installare o aggiungere alla schermata Home. Ruota il telefono in orizzontale.

La prima apertura richiede internet per caricare la libreria Three.js. La modalità offline dipende dalla riuscita dell'installazione del service worker e della cache del modulo CDN; il gioco salva i checkpoint in localStorage. Nessuna sincronizzazione tra dispositivi. La compatibilità effettiva e le prestazioni devono ancora essere verificate su dispositivi reali.

## Come giocare

- Joystick sinistro: movimento. Attacco a destra: tocca per la combo di tre colpi, tieni premuto almeno mezzo secondo per l'attacco rotante.
- NEVE: proiettile con mira assistita e consumo di magia. SCATTO: schivata rapida con breve invulnerabilità e tempo di ricarica.
- USA: compare vicino all'elfo e al forziere. L'elfo ripristina la salute e spiega l'obiettivo.
- Sconfiggi tre guardiani (guardiano di ghiaccio, lupo, spirito), apri il forziere nella foresta per sbloccare la lanterna, usala vicino al muro di ghiaccio.
- CAMBIA: alterna neve e lanterna. Entra nella grotta, sciogli l'armatura dello Yeti con la lanterna e schiva le sue cariche. Sconfiggilo per completare il capitolo.
- PC: WASD o frecce, J attacco (anche pressione prolungata), K magia, Spazio scatto, E interazione, Q cambio magia, Esc pausa.
- Checkpoint dopo lo sblocco della lanterna, dopo lo scioglimento della barriera e alla vittoria. La salute torna al massimo quando si riparte. Le stelle sono il punteggio, non ancora una valuta spendibile.

## Struttura

- `index.html`: schermate e interfaccia accessibile.
- `style.css`: layout responsive per telefono orizzontale, HUD, comandi.
- `game.js`: scena, geometrie, collisioni, animazioni, nemici, poteri, audio sintetizzato, checkpoint.
- `manifest.webmanifest`, `sw.js`, `icons/`: supporto PWA.

## Stato della versione V0.2

Revisione artistica del prototipo V0.1: protagonista e nemici con proporzioni più adulte, abiti in stoffa e pelliccia, bastone in legno e metallo, case in pietra e legno con tetti a due falde, abeti irregolari, terreno con texture procedurali e sentiero continuo, nebbia, ombre dinamiche, camera più bassa e ravvicinata, HUD sobrio. I comandi e il sistema di gioco restano invariati. Le ombre hanno risoluzione e frequenza inferiori su mobile; la fluidità effettiva non è garantita finché non viene provata su dispositivi reali.

La grafica è ancora realizzata con geometrie procedurali: non equivale a modelli umani fotorealistici o alla qualità di Assassin's Creed. Per il successivo salto qualitativo servono asset GLB professionali, materiali PBR con mappe ad alta qualità e animazioni scheletriche.

Verifica: sintassi JavaScript e integrità del pacchetto controllate. Impossibile testare il rendering effettivo perché il CDN della libreria Three.js non è raggiungibile dall'ambiente di test. Non è stato eseguito un test end-to-end del gioco, né un benchmark mobile. La V0.1 resta separata e disponibile per eventuale ripristino.
