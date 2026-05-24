# Rinomina

SHRI-Tools suggerisce e applica automaticamente la rinomina di file e cartelle secondo le [[Convenzioni-Titoli]] ufficiali di ShareIsland.

---

## Flusso di Rinomina

```
1. Trascina file/cartella (o seleziona con il pulsante)
2. Auto-detect metadati (titolo, anno, episodio, formato, codec...)
3. Suggerimento nome finale visualizzato in anteprima
4. Verifica regole (rules-check) — badge colorati sui token
5. Correzioni manuali (se necessario)
6. Rinomina con un click
```

---

## Drag & Drop

Trascina direttamente nella finestra:
- un **file** singolo (`.mkv`, `.mp4`, `.iso`, ecc.)
- una **cartella** (Season Pack, Full Disc, ecc.)

L'app riconosce automaticamente il tipo di contenuto.

---

## Auto-detect

L'auto-detect analizza il nome esistente e i dati MediaInfo per estrarre:

| Token | Fonte |
|---|---|
| Titolo, anno | TMDb / IMDb / TVDb (ricerca online) |
| Stagione / Episodio | Nome file (parsing regex) |
| Formato (WEB-DL, WEBRip, Encode…) | Nome file + MediaInfo (Writing Application) |
| Codec video (H.264, H.265, x264…) | MediaInfo |
| Codec audio, canali | MediaInfo |
| HDR (HDR, HDR10+, DV) | MediaInfo |
| Servizio streaming (NF, AMZN, DSNP…) | Nome file |
| Lingua (ITA, ENG, MULTI…) | MediaInfo tracce audio |
| Risoluzione | MediaInfo |

### Logica formato (WEB-DL vs WEBRip)

- Presenza di **codice servizio** (NF, HMAX, AMZN, CR…) **+ `WEB-DL` nel nome** → sempre **WEB-DL**, indipendentemente da MediaInfo
- In assenza di codice servizio: si usa `Writing_Application` di MediaInfo (tool di encoding = WEBRip/Encode)

### Popup disambiguazione formato

Quando il formato non è determinabile con certezza (campo formato vuoto o rilevato come Encode su contenuto che potrebbe essere WEB-DL), appare un **popup** che chiede di scegliere manualmente:

| Scelta | Quando usarla |
|---|---|
| **WEB-DL** | Sorgente da piattaforma streaming, nessuna ricodifica |
| **WEBRip** | Sorgente streaming ma con ricodifica |
| **Encode** | Ricodifica da Blu-ray, UHD o altra sorgente fisica |
| **Remux** | Demux diretto da disco senza ricodifica |
| **Full Disc** | ISO / struttura BDMV completa |

Se si sceglie **Encode** e la sorgente non è rilevabile dal nome o da MediaInfo, compare un secondo popup per la sorgente (BluRay, UHD BluRay, WEBRip, DVD, HDTV).

> Il popup non ricompare per lo stesso file finché non si ricarica un nuovo file o si preme Reset.

---

## Rules Check

Ogni token del nome viene verificato secondo le regole del tracker e visualizzato con un badge:

| Colore | Significato |
|---|---|
| 🟢 Verde | Token valido e nella posizione corretta |
| 🟡 Giallo | Avviso — token presente ma in posizione anomala o opzionale mancante |
| 🔴 Rosso | Errore — token obbligatorio assente, valore non valido o incoerente con MediaInfo |

### Esempi di errori comuni

- Codec video `x264` su una release WEB-DL (dovrebbe essere `H.264`)
- Audio `DDP5.1` ma MediaInfo riporta DTS
- Anno mancante per contenuto TV richiesto da TVDb
- Canali audio incongruenti con MediaInfo

---

## Rinomina Manuale

È possibile modificare qualsiasi campo manualmente prima di applicare la rinomina:
- Titolo, anno, stagione, episodio
- Formato, servizio, risoluzione
- Codec video e audio
- Edizione, REPACK/PROPER, Hybrid

Il nome finale in anteprima si aggiorna in tempo reale.

---

## Rinomina File vs Cartella

| Modalità | Comportamento |
|---|---|
| **File singolo** | Rinomina solo il file selezionato |
| **Cartella (Season Pack)** | Rinomina la cartella e, opzionalmente, tutti gli episodi al suo interno |
| **Full Disc** | Rinomina la cartella (struttura BDMV/CERTIFICATE) |

> **Nota**: le spunte **Rinomina file** e **Rinomina cartella** non vengono attivate automaticamente al caricamento. L'utente deve abilitarle manualmente prima di procedere.
