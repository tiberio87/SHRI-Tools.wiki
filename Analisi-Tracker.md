# Analisi Tracker

La funzione **Analisi Tracker** permette di analizzare un torrent già pubblicato su ShareIsland, estrarne i metadati e usarli come base per una nuova release (es. REPACK, upgrade di qualità, versione in altra lingua).

---

## Come si usa

1. Copia il **link** di un torrent su ShareIsland (es. `https://shareisland.org/torrents/12345`)
2. Incollalo nel campo **URL Torrent** in SHRI-Tools
3. Clicca **Analizza**

---

## Cosa viene estratto

SHRI-Tools interroga l'API Unit3D del tracker e recupera:

| Campo | Descrizione |
|---|---|
| **Titolo** | Il nome della release |
| **Categoria** | Film, Serie TV, Anime, ecc. |
| **Formato** | WEB-DL, WEBRip, Encode, Remux, Full Disc |
| **Risoluzione** | 1080p, 2160p, ecc. |
| **Codec video/audio** | Dal nome o dai metadati del tracker |
| **HDR** | HDR, HDR10+, DV |
| **Anno, stagione, episodio** | Se presenti |
| **Servizio** | NF, AMZN, DSNP, ecc. |

---

## Utilizzo tipico

### Scenario 1 — REPACK / PROPER

Hai una release esistente da correggere:

1. Analizza il link della release originale
2. I campi vengono precompilati con i dati esistenti
3. Aggiungi il tag `REPACK` o `PROPER`
4. Procedi con il normale flusso di [[Upload-Wizard]]

### Scenario 2 — Upgrade qualità

Vuoi pubblicare un WEB-DL dove esiste solo un WEBRip:

1. Analizza il link del WEBRip esistente
2. Cambia formato e codec
3. Verifica il Dupe Check — il sistema distingue tra qualità diverse (slot)

### Scenario 3 — Altra lingua

Vuoi aggiungere ITA dove esiste solo ENG:

1. Analizza il link della release originale
2. Modifica il campo lingua (es. aggiungi `ITA`)
3. Il Dupe Check verifica compatibilità con le regole di slot

---

## Dupe Check

Il Dupe Check confronta la release in preparazione con quelle esistenti sul tracker:

- 🟢 **Nessun duplicato** — la release può essere pubblicata
- 🟡 **Possibile duplicato** — esiste una release simile, valuta le regole di Slot/Trump
- 🔴 **Duplicato rilevato** — la release è già presente e non può essere ripubblicata identica

Per le regole di Slot e Trump consulta le regole ufficiali del tracker.
