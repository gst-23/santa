# SANTA — Il regno di ghiaccio

Prototipo 3D del capitolo I, realizzato in JavaScript e Three.js r160. Non richiede npm, Node.js, database, API key o compilazione. Tutti i modelli sono costruiti proceduralmente nel codice. Licenza della libreria Three.js: MIT (caricata dal CDN jsDelivr).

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
- Sconfiggi tre guardiani (pupazzo di neve, lupo, spirito), apri il forziere nella foresta per sbloccare la lanterna, usala vicino al muro di ghiaccio.
- CAMBIA: alterna neve e lanterna. Entra nella grotta, sciogli l'armatura dello Yeti con la lanterna e schiva le sue cariche. Sconfiggilo per completare il capitolo.
- PC: WASD o frecce, J attacco (anche pressione prolungata), K magia, Spazio scatto, E interazione, Q cambio magia, Esc pausa.
- Checkpoint dopo lo sblocco della lanterna, dopo lo scioglimento della barriera e alla vittoria. La salute torna al massimo quando si riparte. Le stelle sono il punteggio, non ancora una valuta spendibile.

## Struttura

- `index.html`: schermate e interfaccia accessibile.
- `style.css`: layout responsive per telefono orizzontale, HUD, comandi.
- `game.js`: scena, geometrie, collisioni, animazioni, nemici, poteri, audio sintetizzato, checkpoint.
- `manifest.webmanifest`, `sw.js`, `icons/`: supporto PWA.

## Stato della versione

Il codice è un prototipo verticale: ambiente unico suddiviso in tre zone, grafica stilizzata generata da primitive 3D, ombre semplificate, collisioni circolari, effetti sonori sintetizzati. Non sono ancora presenti modelli animati GLB, musica di sottofondo, negozi, ulteriori magie, dungeon complessi o una slitta guidabile. I controlli sintattici JavaScript e la struttura dei file sono stati verificati; il rendering e il gameplay completi non sono stati testati con Three.js reale in questa sessione per indisponibilità del CDN nell'ambiente di test.
