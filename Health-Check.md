# Health Check

Il **Health Check** verifica lo stato di configurazione di SHRI-Tools e la raggiungibilità di tutti i servizi e strumenti esterni.

---

## Come accedere

Clicca sull'icona **⚕ Health Check** nella barra degli strumenti (in alto a destra).

---

## Cosa viene verificato

| Voce | Cosa controlla | Requisito |
|---|---|---|
| **API ShareIsland** | Connessione e validità dell'API Key | API Key configurata nelle [[Impostazioni]] |
| **MediaInfo CLI** | Presenza ed eseguibilità del binario | Percorso configurato nelle [[Impostazioni]] |
| **BDInfo** | Presenza ed eseguibilità del binario | Percorso configurato (opzionale, solo Full Disc) |
| **FFmpeg** | Presenza ed eseguibilità del binario | Percorso configurato (necessario per screenshot) |
| **mkbrr / create-torrent** | Presenza ed eseguibilità del binario | Percorso configurato (necessario per creare `.torrent`) |
| **Servizio upload screenshot** | Connessione e validità API Key (imgBB/PTScreens) | Configurato nelle [[Impostazioni]] |

---

## Interpretazione degli stati

| Icona | Stato | Significato |
|---|---|---|
| ✅ | **OK** | Il componente è configurato e funzionante |
| ⚠️ | **Avviso** | Il componente è configurato ma non raggiungibile o risponde con errore |
| ❌ | **Errore** | Il componente non è configurato o il binario non è trovato |
| ⏭️ | **Saltato** | Il componente non è configurato (opzionale) |

---

## Problemi comuni

### API Key non valida

**Sintomo:** API ShareIsland → ❌ o ⚠️  
**Soluzione:**
1. Vai su ShareIsland → Profilo → Impostazioni → API
2. Rigenera la chiave se necessario
3. Aggiorna il campo nelle [[Impostazioni]] di SHRI-Tools

### MediaInfo non trovato

**Sintomo:** MediaInfo CLI → ❌  
**Soluzione:**
1. Scarica MediaInfo CLI da [mediaarea.net](https://mediaarea.net/en/MediaInfo/Download)
2. Imposta il percorso di `MediaInfo.exe` nelle [[Impostazioni]]

### FFmpeg non trovato

**Sintomo:** FFmpeg → ❌  
**Soluzione:**
1. Scarica FFmpeg da [ffmpeg.org](https://ffmpeg.org/download.html)
2. Estrai e imposta il percorso di `ffmpeg.exe` nelle [[Impostazioni]]

### BDInfo non trovato

**Sintomo:** BDInfo → ❌  
**Soluzione:** Necessario solo per Full Disc Blu-ray. Lascia vuoto se non usi questo formato.

---

## Nota

Il Health Check non modifica configurazioni — è puramente diagnostico. Dopo aver corretto un problema, clicca di nuovo **⚕ Health Check** per verificare che sia risolto.
