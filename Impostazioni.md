# Impostazioni

Le impostazioni sono accessibili dal pannello laterale o dalla barra degli strumenti. Vengono salvate in `localStorage` e persistono tra un avvio e l'altro.

---

## Cartella Output Job

La prima cosa da configurare è la **cartella di lavoro** dove SHRI-Tools salva tutti i file generati per ogni release:

| Campo | Descrizione |
|---|---|
| **Cartella output job** | Directory dove vengono salvati torrent, screenshot e BBCode per ogni release lavorata |

> È fortemente consigliato impostare questa cartella prima di qualsiasi altra operazione. Senza di essa, i file generati non verranno salvati su disco.

---

## API Key

| Campo | Descrizione |
|---|---|
| **API Key ShareIsland** | Necessaria per Dupe Check, Upload diretto, Analisi Tracker. Si trova nel profilo utente su ShareIsland → Impostazioni → API. |

---

## Percorsi Strumenti Esterni

> I percorsi contrassegnati come opzionali possono essere lasciati vuoti; le funzionalità corrispondenti verranno semplicemente disabilitate.

| Campo | Strumento | Note |
|---|---|---|
| **MediaInfo CLI** | `mediainfo.exe` | Richiesto per analisi tracce audio/video |
| **BDInfo** | `BDInfo.exe` | Richiesto per Full Disc Blu-ray |
| **FFmpeg** | `ffmpeg.exe` | Richiesto per screenshot automatici |
| **mkbrr** | `mkbrr.exe` | Opzionale — creazione file `.torrent` |

### Come impostare un percorso

1. Clicca sull'icona cartella accanto al campo
2. Seleziona l'eseguibile
3. Salva — il campo viene validato automaticamente

---

## Impostazioni Screenshot

| Opzione | Descrizione |
|---|---|
| **Servizio upload primario** | `imgBB` o `PTScreens` per l'upload automatico degli screenshot |
| **Servizio upload fallback** | Servizio alternativo se il primario fallisce |
| **API Key imgBB** | Necessaria se si usa imgBB ([ottieni qui](https://api.imgbb.com/)) |
| **API Key PTScreens** | Necessaria se si usa PTScreens |
| **Numero screenshot** | Quanti screenshot generare per ogni file |

---

## Client Torrent — qBittorrent

SHRI-Tools può inviare automaticamente il `.torrent` a qBittorrent via Web UI dopo l'upload.

| Campo | Descrizione | Note |
|---|---|---|
| **Host** | Indirizzo IP o hostname di qBittorrent Web UI | Es. `127.0.0.1` o `192.168.1.100` |
| **Porta** | Porta Web UI | Default qBittorrent: `8080` |
| **Username** | Utente Web UI | Default: `admin` |
| **Password** | Password Web UI | |
| **HTTPS** | Attiva se la Web UI è esposta in HTTPS | |
| **Cartella di salvataggio** | Percorso dove qBittorrent salverà i file scaricati | Percorso sul sistema dove gira qBittorrent |
| **Categoria** | Categoria da assegnare al torrent in qBittorrent | Opzionale |
| **Avvio automatico** | Avvia il seeding immediatamente dopo l'aggiunta | Attivo per default |
| **Path map — locale** | Prefisso percorso locale da sostituire | Solo se qBittorrent gira su un altro host |
| **Path map — remoto** | Prefisso percorso remoto con cui sostituire | Solo se qBittorrent gira su un altro host |

> **Path map**: utile quando SHRI-Tools e qBittorrent girano su macchine diverse e i percorsi differiscono (es. locale `D:\Media` → remoto `/mnt/media`).

### Come abilitare la Web UI in qBittorrent

1. qBittorrent → Strumenti → Opzioni → Web UI
2. Spunta **Abilita interfaccia Web**
3. Imposta porta, utente e password
4. Salva

---

## Opzioni Avanzate

| Opzione | Descrizione |
|---|---|
| **Tema** | Light / Dark — viene applicato immediatamente |
| **Tag personale** | Il tuo tag crew/gruppo, usato nella rinomina (es. `-Kitsune`) |
| **Announce URL** | URL announce per la creazione del `.torrent` |

---

## Health Check

Il pulsante **Health Check** (⚕) verifica automaticamente:
- Raggiungibilità dell'API ShareIsland
- Presenza e funzionamento di ogni strumento esterno configurato
- Connessione al client torrent

Vedi [[Health-Check]] per i dettagli.
