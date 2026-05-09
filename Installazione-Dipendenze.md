# Installazione Dipendenze

## Prerequisiti

> SHRI-Tools è un'app desktop **Electron**. Non richiede un browser, ma soltanto i seguenti strumenti esterni per le funzionalità avanzate.

| Strumento | Richiesto per | Download |
|---|---|---|
| **MediaInfo CLI** | Analisi tracce audio/video | [mediaarea.net](https://mediaarea.net/en/MediaInfo/Download) |
| **BDInfo** | Analisi Full Disc Blu-ray | [BDInfo GitHub](https://github.com/zoff99/BDInfo) |
| **FFmpeg** | Screenshot automatici | [ffmpeg.org](https://ffmpeg.org/download.html) |
| **mkbrr** / **create-torrent** | Creazione file `.torrent` | vedi Impostazioni |

Nessun runtime aggiuntivo (Node.js, Python ecc.) è necessario per usare l'app distribuita.

---

## Download

Scarica l'ultima versione dalla pagina [Releases](../../releases):

- **`SHRI-Tools-win32-x64-portable.exe`** — eseguibile Windows portabile (nessuna installazione richiesta)

### Avvio

1. Scarica l'eseguibile
2. Avvialo direttamente — non richiede installazione
3. Al primo avvio, vai su [[Impostazioni]] per configurare i percorsi degli strumenti e l'API key

---

## Per sviluppatori

Clona il repository e avvia in modalità sviluppo:

```bash
git clone https://github.com/tiberio87/SHRI-Tools.git
cd SHRI-Tools
npm install
npm start
```

Per la struttura del codice e l'architettura, consulta il file [`docs/DEVELOPMENT.md`](../blob/main/docs/DEVELOPMENT.md).
