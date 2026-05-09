# Convenzioni Titoli

Questa pagina riassume le regole di denominazione ufficiali di ShareIsland.  
Per il testo completo e aggiornato, fare sempre riferimento alle **RULES ufficiali** sul sito del tracker.

---

## Struttura generale del nome

Il nome di una release segue sempre questo schema (i campi opzionali sono tra parentesi):

```
Titolo (Anno) (S## ) (Tit_Ep) (Parte) (3D) LINGUA (Edizione) (Hybrid) (REPACK)
  Risoluzione (UHD) (Regione) (Servizio) Formato (REMUX) (HDR) (VCodec) ACodec Canali (Meta)-Tag
```

---

## Per formato

### WEB-DL / WEBRip

```
Titolo Anno [S##[E##] [Tit_Ep]] LINGUA [Edizione] [Hybrid] [REPACK]
  Risoluzione [UHD] Servizio WEB-DL|WEBRip ACodec Canali [Meta] [HDR] VCodec-Tag
```

**Esempi:**
```
Invincible 2021 S02 ITA REPACK 2160p UHD AMZN WEB-DL DD+ 5.1 Atmos DV HDR H.265-Kitsune
Invincible 2021 S02E01 A Lesson for Your Next Life ITA 2160p UHD AMZN WEB-DL DD+ 5.1 Atmos HDR H.265-Kitsune
```

### Encode

```
Titolo Anno [S##[E##] [Tit_Ep]] LINGUA [Edizione] [Hybrid] [REPACK]
  Risoluzione [UHD] Src ACodec Canali [Meta] [HDR] VCodec-Tag
```

**Esempi:**
```
Oppenheimer 2023 ITA IMAX 2160p UHD BluRay DTS-HD MA 5.1 DV HDR x265-iSlaNd
Halo 2022 S01 ITA 2160p UHD BluRay TrueHD 7.1 Atmos DV HDR x265-Stelks
```

### Remux

```
Titolo Anno [S##[E##] [Tit_Ep]] [3D] LINGUA [Edizione] [Hybrid] [REPACK]
  Risoluzione [UHD] Src REMUX [HDR] VCodec ACodec Canali [Meta]-Tag
```

**Esempi:**
```
Avatar 2009 3D ITA Extended 2160p UHD BluRay REMUX DV HDR HEVC DTS-HD MA 7.1 Atmos-FraMeSToR
House of the Dragon S01 ITA 2160p UHD BluRay REMUX HDR DV HEVC TrueHD 7.1 Atmos-TekMUX
```

### Full Disc

```
Titolo Anno [S##] [3D] [Edizione] [REPACK] Risoluzione Regione [UHD] Src [HDR] VCodec ACodec Canali [Meta]-Tag
```

**Esempi:**
```
Avatar 2009 3D IMAX 2160p EUR UHD Blu-ray HDR DV HEVC TrueHD 7.1 Atmos-B0MBARDiERS
Game of Thrones S07 2160p USA UHD Blu-ray DV HDR10+ HEVC TrueHD 7.1 Atmos-FraMeSToR
```

---

## Token principali

| Token | Valori possibili | Note |
|---|---|---|
| **LINGUA** | `ITA`, `ENG`, `FRA`, `GER`, `ITA - ENG`, `ITA - MULTI`… | Maiuscolo; più lingue separate da ` - ` |
| **Risoluzione** | `480p`, `576p`, `720p`, `1080p`, `1080i`, `2160p` | |
| **UHD** | `UHD` | Solo con `2160p`; facoltativo |
| **Servizio** | `NF`, `AMZN`, `DSNP`, `HMAX`, `ATVP`, `PCOK`, `CR`, `iT`… | Solo per WEB |
| **Formato** | `WEB-DL`, `WEBRip`, `BluRay` (Encode), `BluRay REMUX`, `Blu-ray` (Full Disc) | `BluRay` senza trattino per Encode/Remux; `Blu-ray` con trattino per Full Disc |
| **HDR** | `HDR`, `HDR10+`, `DV`, `DoVi` | Combinabili (`DV HDR`, `DV HDR10+`) |
| **VCodec** | `H.264`, `H.265` (WEB-DL); `x264`, `x265` (WEBRip/Encode); `AVC`, `HEVC` (Remux/Full Disc); `VC-1`, `MPEG-2`, `AV1` | |
| **ACodec** | `AAC`, `DD`, `DD-EX`, `DD+`, `TrueHD`, `DTS`, `DTS-ES`, `DTS-HD MA`, `DTS-HD HRA`, `DTS:X`, `FLAC`, `OPUS` | Della traccia italiana di migliore qualità |
| **Canali** | `1.0`, `2.0`, `2.1`, `5.1`, `6.1`, `7.1`… | Della traccia italiana di migliore qualità |
| **Meta** | `Atmos`, `Auro3D` | Metadati aggiuntivi audio |
| **Edizione** | `Director's Cut`, `Extended`, `Unrated`, `IMAX`, `Open Matte`, `Remastered`, `4K Remaster`… | |
| **REPACK** | `REPACK`, `PROPER`, `RERIP` | Solo se si corregge una release precedente |
| **Hybrid** | `Hybrid` | Solo se video e audio vengono da sorgenti diverse |
| **Tag** | Libero (crew/gruppo/utente) | Sempre dopo il trattino finale |

---

## Anno

- **Film**: sempre presente (da TMDb/IMDb)
- **Serie TV**: incluso **solo se presente nel titolo su TVDb**

## Stagione/Episodio

- Stagione: `S01`, `S02`…
- Episodio: `S01E01`, `S01E02`…
- Titolo episodio: dopo il codice episodio, prima della lingua

## Anime

Stesse regole delle Serie TV (stagione o episodio).
