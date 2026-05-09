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

**v2.2.0** — [Changelog completo nelle Releases](https://github.com/tiberio87/SHRI-Tools/releases/tag/v2.2.0)
