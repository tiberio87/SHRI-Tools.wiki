# Impostazioni

Le impostazioni sono accessibili dal pannello laterale o dalla barra degli strumenti. Vengono salvate in `localStorage` e persistono tra un avvio e l'altro.

---

## API Key

| Campo | Descrizione |
|---|---|
| **API Key ShareIsland** | Necessaria per Dupe Check, Upload diretto, Analisi Tracker. Si trova nel profilo utente su ShareIsland → Impostazioni → API. |

---

## Percorsi Strumenti Esterni

> Tutti i percorsi sono facoltativi, ma le funzionalità corrispondenti saranno disabilitate se non configurati.

| Campo | Strumento | Note |
|---|---|---|
| **MediaInfo CLI** | `mediainfo.exe` | Richiesto per analisi tracce audio/video |
| **BDInfo** | `BDInfo.exe` / `BDInfo.exe (CLI)` | Richiesto per Full Disc Blu-ray |
| **FFmpeg** | `ffmpeg.exe` | Richiesto per screenshot automatici |
| **mkbrr** / **create-torrent** | Eseguibile creazione torrent | Richiesto per creazione `.torrent` |

### Come impostare un percorso

1. Clicca sull'icona cartella accanto al campo
2. Seleziona l'eseguibile
3. Salva — il campo viene validato automaticamente

---

## Impostazioni Screenshot

| Opzione | Descrizione |
|---|---|
| **Servizio upload** | `imgBB` o `PTScreens` per l'upload automatico degli screenshot |
| **API Key imgBB** | Necessaria se si usa imgBB ([ottieni qui](https://api.imgbb.com/)) |
| **Numero screenshot** | Quanti screenshot generare per ogni file |
| **Formato** | JPEG o PNG |

---

## Opzioni Avanzate

| Opzione | Descrizione |
|---|---|
| **Tema** | Light / Dark — viene applicato immediatamente |
| **Tag personale** | Il tuo tag crew/gruppo, usato nella rinomina (es. `-Kitsune`) |
| **Announce URL** | URL announce per la creazione del `.torrent` |
| **Cartella output torrent** | Dove salvare i `.torrent` generati |

---

## Health Check

Il pulsante **Health Check** (⚕) verifica automaticamente:
- Raggiungibilità dell'API ShareIsland
- Presenza e funzionamento di ogni strumento esterno configurato

Vedi [[Health-Check]] per i dettagli.
