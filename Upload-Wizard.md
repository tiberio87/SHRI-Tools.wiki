# Upload Wizard

L'Upload Wizard è il flusso guidato per pubblicare una release su ShareIsland direttamente da SHRI-Tools, senza aprire il browser.

---

## Modalità disponibili

| Modalità | Descrizione |
|---|---|
| **Integrata** | Upload diretto al tracker via API + invio al client torrent (raccomandato) |
| **UA (Upload Assistant)** | Genera i parametri per [Upload Assistant](https://github.com/HDVinnie/TrackersTools) e li copia negli appunti |

---

## Flusso Modalità Integrata

### Step 1 — Caricamento file

1. Trascina o seleziona il file/cartella
2. SHRI-Tools esegue automaticamente **MediaInfo** (o **BDInfo** per Full Disc)
3. I metadati vengono estratti e i campi precompilati

### Step 2 — Dati release

Verifica e completa i campi:
- **Titolo**, anno, stagione/episodio
- **Categoria** (Film, Serie TV, Anime…)
- **Formato** (WEB-DL, WEBRip, Encode, Remux, Full Disc)
- **Codec**, risoluzione, HDR
- **Note interne** (opzionale)

Il **Dupe Check** viene eseguito automaticamente al cambio del titolo: se esiste già una release uguale o simile, viene mostrato un avviso.

### Step 3 — Screenshot

1. Clicca **Genera Screenshot**
2. FFmpeg cattura automaticamente N screenshot dal file video
3. Gli screenshot vengono caricati su imgBB o PTScreens
4. I link vengono inseriti automaticamente nel BBCode

### Step 4 — BBCode Descrizione

SHRI-Tools genera il **BBCode** completo per il campo descrizione del tracker:
- Header MediaInfo (o BDInfo per Full Disc) in tag `[mediainfo]`
- Screenshot con tag `[img]`
- Eventuali note aggiuntive

Puoi modificare il BBCode manualmente prima dell'upload.

### Step 5 — Creazione Torrent

1. Clicca **Crea Torrent**
2. L'app crea il file `.torrent` con l'announce URL configurato
3. Il torrent viene salvato nella cartella output configurata nelle [[Impostazioni]]

### Step 6 — Upload

1. Clicca **Pubblica** per inviare la release al tracker via API
2. In caso di successo, il torrent viene inviato automaticamente al client (se configurato)
3. Viene mostrato il link alla release appena pubblicata

---

## Modalità UA (Upload Assistant)

In alternativa all'upload diretto:

1. Seleziona modalità **UA** nel pannello
2. SHRI-Tools compila tutti i parametri nel formato atteso da Upload Assistant
3. Il comando viene copiato negli appunti — incollalo nel terminale

---

## Note importanti

- L'upload diretto richiede **API Key** configurata nelle [[Impostazioni]]
- Il **Dupe Check** richiede connessione al tracker
- Per Full Disc Blu-ray è obbligatorio **BDInfo** per generare il Quick Summary
- Per il campo MediaInfo nei Season Pack, viene usato il MediaInfo del primo episodio
