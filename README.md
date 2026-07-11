# HLS Universal Downloader (Android + ChromeOS/Chromebook)

App Android nativa (Kotlin) per scaricare stream **HLS / m3u8** (master
playlist con più qualità, playlist dirette, segmenti AES-128 cifrati) e
salvarli come singolo file `.ts` riproducibile con VLC/MX Player.

Funziona su:
- Qualsiasi telefono/tablet Android (minSdk 24, praticamente tutti i
  dispositivi in uso).
- **Chromebook/ChromeOS**: i Chromebook con supporto Play Store eseguono le
  app Android tramite ARC++/ARCVM senza bisogno di codice separato. Il
  manifest dichiara già `touchscreen`/`camera`/`telephony` come **non
  richiesti** e l'activity è `resizeableActivity`, così l'app si comporta
  bene in una finestra ridimensionabile sul desktop di ChromeOS.

## Perché niente FFmpeg

`ffmpeg-kit` (la libreria storicamente usata per questo) è stata **ritirata
dal maintainer nell'aprile 2025** e i suoi binari sono stati rimossi da Maven
Central: includerla oggi significa dipendere da fork non ufficiali o
compilare FFmpeg da sorgente con l'NDK (build CI lente e fragili). Questa app
evita il problema alla radice: parsa la playlist HLS da sola, scarica e
decifra (AES-128) i segmenti `.ts` e li concatena in un unico file — un
approccio robusto, legale da distribuire (nessuna libreria GPL) e compilabile
con una semplice build Gradle, senza NDK.

Se in futuro vuoi anche la conversione automatica in `.mp4`, il modo più
semplice resta rimuxare il `.ts` risultante con VLC o con `ffmpeg` sul PC
(`ffmpeg -i input.ts -c copy output.mp4`, nessuna ricodifica necessaria).

## Come compilare l'APK con GitHub (senza Android Studio)

1. Crea un nuovo repository su GitHub (es. `hls-universal-downloader`) e
   carica **tutto** il contenuto di questa cartella (compresi i file
   nascosti `.github/`, `gradlew`, `gradle/`).

   ```bash
   cd hls-downloader
   git init
   git add -A
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/TUO-USERNAME/hls-universal-downloader.git
   git push -u origin main
   ```

2. Vai nella tab **Actions** del repository: il workflow "Build APK" parte
   automaticamente ad ogni push (o lancialo a mano con "Run workflow").

3. A fine build, apri l'esecuzione conclusa e scarica l'artifact
   **hls-universal-downloader-debug** dalla sezione "Artifacts": dentro
   trovi `app-debug.apk`, pronto da installare.

L'APK di debug è firmato con la chiave di debug automatica di Gradle: va
benissimo per uso personale (installazione diretta), ma **non può essere
pubblicato sul Play Store** così com'è — per quello servirebbe una firma di
release con una tua keystore.

## Installazione su Chromebook

1. Attiva "Google Play Store" nelle impostazioni di ChromeOS, se non è già
   attivo.
2. Copia `app-debug.apk` nella cartella "Download" del Chromebook (es.
   scaricandolo direttamente dal link dell'artifact di GitHub Actions con
   Chrome).
3. Apri l'app **Files**, tocca l'APK: ChromeOS chiederà di confermare
   l'installazione da sorgente sconosciuta la prima volta.
4. L'app comparirà nel launcher come una normale app Android, ridimensionabile
   in finestra.

## Uso dell'app

1. Incolla l'URL della playlist `.m3u8`.
2. (Opzionale) inserisci un `Referer` se lo stream lo richiede (molti siti
   bloccano il download senza questo header).
3. Premi **Analizza**: se è una master playlist, scegli la qualità dallo
   spinner; se è già una playlist diretta, salta subito al download.
4. Premi **Scarica**: i segmenti vengono scaricati, decifrati se necessario
   e concatenati in `Download/<nome>.ts`.

## Nota legale

Questo strumento scarica solo contenuti il cui URL ti è già accessibile
(stream pubblici, contenuti tuoi, corsi/materiali che hai il diritto di
salvare, ecc.). Rispetta sempre i termini di servizio della piattaforma da
cui scarichi e le leggi sul diritto d'autore applicabili: usarlo per
scaricare contenuti protetti da copyright senza autorizzazione non è
legale in molte giurisdizioni.

## Limiti noti

- Gli stream **live** (senza `#EXT-X-ENDLIST`) vengono scaricati come
  "istantanea" dei segmenti attualmente disponibili in playlist, non come
  registrazione continua in tempo reale.
- La cifratura `SAMPLE-AES` (usata per contenuti con DRM, es. FairPlay)
  **non** è supportata: per progettazione, questa app non prova ad aggirare
  sistemi DRM.
