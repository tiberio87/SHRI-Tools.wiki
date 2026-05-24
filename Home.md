# SHRI-Tools — Wiki

Benvenuto nella documentazione ufficiale di **SHRI-Tools**, l'applicazione desktop (Electron) per la gestione completa delle release su tracker **Unit3D** (ShareIsland).

---

## Indice

| Pagina | Descrizione |
|---|---|
| [[Installazione-Dipendenze]] | Prerequisiti, dipendenze esterne e avvio dell'applicazione |
| [[Impostazioni]] | Configurazione API key, percorsi e preferenze |
| [[Rinomina]] | Rinomina file e cartelle secondo le rules del tracker |
| [[Upload-Wizard]] | Workflow guidato upload: BBCode, torrent, screenshot |
| [[Analisi-Tracker]] | Analisi di un torrent già pubblicato sul tracker |
| [[Convenzioni-Titoli]] | Regole di denominazione (RULES.txt sintetizzato) |
| [[Health-Check]] | Verifica stato configurazione e API key |

---

## Panoramica

SHRI-Tools automatizza il workflow di pubblicazione su tracker Unit3D:

```
File/Cartella
    │
    ├─► Auto-detect titolo, anno, stagione, episodio (TMDb/TVDb/OMDb)
    ├─► Parsing MediaInfo/BDInfo → codec, audio, HDR, risoluzione
    ├─► Suggerimento formato (WEB-DL, WEBRip, Encode, Remux, Full Disc)
    ├─► Rinomina secondo le rules del tracker
    │
    └─► Upload Wizard
            ├─► Generazione BBCode descrizione
            ├─► Screenshot automatici (FFmpeg) + upload (imgBB/PTScreens)
            ├─► Creazione .torrent (mkbrr/create-torrent)
            ├─► Dupe check sul tracker
            └─► Upload diretto + invio al client torrent
```

## Versione corrente

**v4.0.1** — [Changelog completo nelle Releases](https://github.com/tiberio87/SHRI-Tools/releases)

### Novità v4.0.x
- **Popup disambiguazione formato**: quando il formato non è rilevabile (o è ambiguo, es. NF/HMAX rilevato come Encode), appare una modal per scegliere tra WEB-DL, WEBRip, Encode, Remux, Full Disc. Se si sceglie Encode e la sorgente non è nota, viene chiesta anche la sorgente (BluRay, UHD BluRay, WEBRip, DVD, HDTV).
- **Screenshot nominati con titolo + anno**: i file screenshot vengono salvati come `Titolo_Anno_01.png` invece del generico `shot_01.png`.
- **Distribuzione Docker via GHCR**: l'immagine ufficiale è pubblicata automaticamente su `ghcr.io/tiberio87/shri-tools:latest` ad ogni release — nessun build locale necessario.

### Novità v3.1.0
- Rilevamento sorgente **BDrip** → mappato automaticamente come BluRay + Encode
- **Popup scelta sorgente**: quando la sorgente non è determinabile (Encode senza token nel nome né in MediaInfo), appare una modal per selezionarla manualmente
- **Fix GPU encode**: file con `x264`/`x265` nel nome ma senza firme encoder in MediaInfo non vengono più classificati come Remux
- **Checkbox rinomina non più attive di default**: l'utente attiva manualmente le spunte Rinomina file / Rinomina cartella
- **Formato senza valore predefinito**: il campo Formato parte vuoto invece di mostrare WEB-DL di default

### Novità v3.0.0 – v3.0.1
- **RE-PACK stagione TV**: popup dedicato al caricamento di una cartella stagione; genera automaticamente la nota RE-PACK nel BBCode con il nome della cartella
- Fix nota tonemapping per release DV/HDR senza screenshot generati
- Fix combinazione RE-PACK + Island + tonemapping nelle Release Notes BBCode

### Novità v2.4.0
- **Titolo Upload bidirezionale**: il titolo nella sezione Upload principale si aggiorna in sincronia con l'Upload Wizard (e viceversa)
