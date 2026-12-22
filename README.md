# DropDeck

Console DJ a due deck che gira interamente nel browser: motore audio Web Audio, controller via Web MIDI, gesti delle mani da webcam, installabile come PWA. Nessun server, nessuna build.

Autore: **DJ Fly** · progetto **DropDeck**.

**Presentazione e roadmap:** https://flydj.cdalise.com

> Stato: **in sviluppo · early access aperto**. La console (`dj-live.html`) è distribuita in questo repository per il test pubblico; online c'è la landing in `landing/`.

---

## Indice

1. [Come provarla subito](#come-provarla-subito)
2. [Requisiti](#requisiti)
3. [Caratteristiche complete](#caratteristiche-complete)
4. [Come si usa](#come-si-usa)
5. [Struttura del repository](#struttura-del-repository)
6. [Architettura](#architettura)
7. [Grafo audio](#grafo-audio)
8. [MIDI](#midi)
9. [Persistenza locale](#persistenza-locale)
10. [PWA e offline](#pwa-e-offline)
11. [Landing e deploy](#landing-e-deploy)
12. [Limiti noti](#limiti-noti)
13. [Roadmap](#roadmap)

---

## Come provarla subito

```bash
git clone https://github.com/<utente>/DropDeck.git
cd DropDeck
# apri direttamente dj-live.html in Chrome (doppio clic)
#   oppure servilo in locale:
python -m http.server 8080
#   poi vai a http://localhost:8080/dj-live.html
```

Non serve installare nulla: nessuna build, nessun `npm install`, nessun server obbligatorio. Tutto il codice sta in `dj-live.html`.

## Requisiti

| Voce | Requisito |
|---|---|
| Browser | Chromium recente (Chrome / Edge). Servono Web Audio, Web MIDI, `AudioContext.setSinkId`. |
| Contesto | `file://` per uso locale; **HTTPS** per MIDI su tablet, webcam, microfono, installazione PWA. |
| Controller | Qualsiasi controller DJ MIDI. Preset incorporato per il controller di riferimento (controller FX-2); gli altri si collegano con LEARN. |
| Audio | Stereo, oppure scheda a 4 canali (casse 1-2, cuffia 3-4). |
| Formati | MP3, WAV, M4A/AAC, FLAC, OGG, OPUS; AIFF dove il browser lo decodifica. |

## Caratteristiche complete

### Deck (x2)
- Decodifica Web Audio da file locali (drag & drop o pulsante AGGIUNGI BRANI).
- Analisi **BPM al centesimo** in background, beat grid allineata.
- Waveform a 3 bande colorate (bassi/medi/alti) + overview completa del brano.
- Piatto (jog) con etichetta **DROPDECK · n** e indicatore di posizione.
- Trasporto: Play/Cue, Stop, Reverse, Censor, Slip.
- Pitch fader con escursioni ±8 %, ±16 %, ±50 %; TAP tempo.
- Hot cue (8 slot), Loop auto 1/32 → 32 battute, Beat Roll, Loop manuale IN/OUT.
- Scratch bidirezionale con rilascio morbido.
- Keylock NON presente (vedi Limiti noti).

### Sync e tempo
- Aggancio **tempo + fase** con PLL continuo (correzione max ±0,6 %, non udibile).
- Stato visivo: **blu** = fase agganciata, **oro** = solo tempo.
- Half / Double tempo con un tasto.

### Mixer
- Trim, EQ 3 bande (Low/Mid/High, Kill a −∞).
- Filter / Color FX per canale, manopola centrata.
- Fader di canale, crossfader con curva, master, booth.
- CUE di canale + **CUE MIX software** (dosaggio master/pre-fader in cuffia).
- VU-meter master e di canale.

### Effetti
- **Beat FX** per deck: HPF, LPF, Flanger, Echo, Reverb, Phaser.
- Beats e Wet/Dry sincronizzati al BPM corrente.
- **Color FX** (Dub Echo, Sweep, Noise, Filter) nelle skin Club Mixer e All-in-One.

### Stems (senza IA)
- Separazione approssimata mid/side: voce off, musica off, bassi off.
- Latenza zero, nessun modello da scaricare.

### Sampler
- 4 slot audio, horn integrato, TAP tempo globale.

### Libreria
- Tab Files / Browse / Prepare / History.
- Ricerca testuale, **Auto Gain** (−9…+6 dB), **Instant Doubles** (clona il deck opposto).

### Registrazione
- **REC** del master in WAV 16 bit stereo (~600 MB/h).
- `AudioWorkletNode`; su `file://` fallback a `ScriptProcessorNode`.
- Salvataggio automatico in Download: `DropDeck-mix-<data>.wav`.

### Ingressi alternativi
- **Touch** su tablet (modalità tablet dedicata).
- **Tastiera** (mappatura di default).
- **✋ Gesti delle mani** da webcam (MediaPipe Hands, on-device).
- **🎤 Voce DEMO** (riconoscimento vocale del browser; solo dimostrativo).

### MIDI
- Qualsiasi controller DJ MIDI, 14 bit supportato.
- **LEARN** per singolo controllo, configurazione guidata passo-passo.
- Preset incorporato con pad scene, SHIFT e LED di ritorno.
- Export / import mappa in JSON.

### Interfaccia
- **3 skin**: *Studio* (software classico), *Club Mixer* (mixer metallo + Beat FX con display + Color FX), *All-in-One* (jog da lettore club con anello LED, pad illuminati).
- **Modalità tablet** con bottoni più grandi.
- **Wake Lock** (schermo sempre acceso durante il set).
- Schermo intero, orientamento landscape forzato in PWA.

### PWA / offline
- Installabile come app (Chrome/Edge: icona ⤓ nella barra indirizzi).
- Service worker `network-first` con fallback cache: parte anche senza rete dopo la prima apertura.

## Come si usa

**1. Primo avvio**

```text
1. Chiudi gli altri programmi DJ (su Windows una porta MIDI è usabile da un solo processo).
2. Collega il controller via USB.
3. Apri dj-live.html in Chrome (doppio clic). Evita finestre in incognito: le impostazioni non persistono.
4. 🎛 MIDI → consenti l'accesso MIDI → 🔊 TEST AUDIO.
5. + AGGIUNGI BRANI: l'analisi BPM parte in automatico.
```

**2. Caricare un brano**
Trascina un file audio nel deck, oppure usa **+ AGGIUNGI BRANI** e doppio clic sulla riga della libreria. L'analisi BPM parte sola; quando è finita il brano è pronto per il sync.

**3. Mixare**
- Premi **PLAY** su A, alza il fader, porta il crossfader al centro.
- Carica il secondo brano su B, premi **CUE** per preascolto in cuffia.
- Premi **SYNC** su B: tempo e fase si agganciano ad A.
- Usa EQ (taglia i bassi di uno dei due deck) e crossfader per entrare.

**4. Scheda audio a 4 canali (cuffia separata)**
Vai in **🎛 MIDI → uscita** e scegli la scheda del controller. Se espone 4 canali, master esce su 1-2 e cuffia su 3-4. Regola **CUE MIX** per dosare master/pre-fader in cuffia.

**5. Registrare il set**
Premi **● REC**, suona, ripremi: il WAV finisce nei Download come `DropDeck-mix-<data>.wav`.

**6. Senza controller**
- Tastiera, touch, oppure attiva **✋ MANI** per gesti con la webcam.
- La skin **Studio** è pensata per mouse + tastiera.

**7. Installazione come app**
In Chrome/Edge, icona ⤓ nella barra indirizzi (serve HTTPS, non `file://`).

## Struttura del repository

| Percorso | Contenuto |
|---|---|
| `dj-live.html` | Console completa, file unico (~2.000 righe: HTML + CSS + JS, nessuna dipendenza a runtime oltre a quelle opzionali sotto). |
| `manifest.json`, `sw.js`, `icon.svg` | PWA: manifest, service worker network-first, icona. |
| `code.html` | Prototipo separato "Gravity Touch – Regia LIVE". Non collegato alla console. |
| `landing/` | Landing pubblica bilingue IT/EN (HTML/CSS/JS statico) con screenshot reali. |
| `vercel.json`, `.vercelignore` | Deploy della sola landing, header `noindex`. |
| `docs/SCHEDA_TECNICA.html` | Scheda tecnica e manuale d'uso. |
| `docs/PROMEMORIA_PROGETTO.md` | Stato, decisioni, roadmap (backend, desktop, sync). |

Dipendenze esterne, caricate **solo** quando servono:

| Dipendenza | Uso | Quando |
|---|---|---|
| `@mediapipe/tasks-vision@0.10.14` (jsDelivr) + modello `hand_landmarker` | Riconoscimento mani on-device | Solo attivando ✋ MANI |
| Google Fonts | Tipografia | All'avvio (fallback di sistema se offline) |
| Riconoscimento vocale del browser | Comandi vocali | Solo attivando 🎤 VOCE DEMO (richiede rete) |

## Architettura

Applicazione single-file, senza framework né bundler. Moduli logici dentro lo stesso `<script>`:

| Modulo | Responsabilità |
|---|---|
| **Deck** | Caricamento e decodifica, analisi BPM al centesimo, beat grid, waveform a 3 bande (bassi/medi/alti), trasporto, pitch (±8/16/50%), hot cue, loop/roll, slip, censor, scratch bidirezionale. |
| **Sync** | Aggancio tempo + fase con loop di correzione continuo (PLL, max ±0,6% di velocità, non udibile); stato blu = fase agganciata, oro = solo tempo; half/double tempo. |
| **Mixer** | Trim, EQ 3 bande, filtro / Color FX, fader di canale, crossfader, master, CUE di canale, CUE MIX software. |
| **FX** | Catena per deck: HPF, LPF, Flanger, Echo, Reverb, Phaser, con Beats e Wet/Dry sincronizzati al BPM. Color FX (Dub Echo, Sweep, Noise, Filter) nelle skin Club/All-in-One. |
| **Stems** | Separazione approssimata mid/side senza IA: voce off, musica off, bassi off. |
| **Sampler** | 4 slot, horn, TAP tempo. |
| **Libreria** | Tab Files / Browse / Prepare / History, ricerca, Auto Gain (−9…+6 dB), Instant Doubles. |
| **REC** | Registrazione del master in WAV 16 bit stereo (~600 MB/h). |
| **MIDI** | Input/output, mappatura, LEARN, configurazione guidata, LED. |
| **Input alternativi** | Touch, tastiera, gesti delle mani (webcam), voce (demo). |
| **UI** | 3 skin (Studio, Club Mixer, All-in-One), modalità tablet, Wake Lock, schermo intero. |

## Grafo audio

```text
 Deck A ─► trim ─► EQ(3) ─► filtro/ColorFX ─► FX deck ─► fader ─┬─► crossfader ─► master ─┬─► ch 1-2 (casse)
                                                                └─► CUE A ─┐               └─► REC
 Deck B ─► trim ─► EQ(3) ─► filtro/ColorFX ─► FX deck ─► fader ─┬─► crossfader             │
                                                                └─► CUE B ─┴─► cueBus ─► CUE MIX ─► ch 3-4 (cuffia)
```

- **Uscita a 4 canali**: `ChannelMerger(4)`; master sui canali 1-2, `cueBus` mixato col master tramite CUE MIX sui canali 3-4. La scheda si sceglie con `AudioContext.setSinkId`; se la scheda non espone 4 canali la cuffia ricade sul master.
- **REC**: `AudioWorkletNode` caricato da Blob URL; su `file://`, dove il worklet può essere bloccato, fallback automatico su `ScriptProcessorNode`.
- **Stems**: `ChannelSplitter(2)` → somma/differenza (mid/side) → `ChannelMerger(2)`.

## MIDI

Formato della mappa (`djfly.midimap`), chiave → azione:

| Chiave | Significato |
|---|---|
| `n:<ch>:<num>` | Note on/off (canale, nota) |
| `c:<ch>:<num>` | Control change |
| suffisso `@s` | Stesso comando con SHIFT premuto |
| `scene:<mode>:<i>` | Pad `i` nella modalità pad `<mode>` |

Modalità di interpretazione: `btn` (note), `ccbtn` (CC come tasto), `ccnz` (CC solo se ≠ 0), `abs` (assoluto, es. fader), `rel` (relativo, es. jog/encoder). Controlli a **14 bit**: MSB sul CC `n`, LSB sul CC `n+32`.

**Preset incorporato** (`PRESET_CTRL`, versione `PRESET_VER = '3'`): mixer, trasporto, SHIFT e scene dei pad, ricavato da una mappatura completa sul controller reale.

- Si carica da solo se la mappa è vuota; se esce una versione nuova viene proposto una volta.
- Il controller è riconosciuto per nome della porta MIDI già usata (`djfly.ctrlName`), senza regex su nomi di prodotto.
- La stessa parola chiave serve a preselezionare la scheda audio del controller in 🎛 MIDI → uscita.
- Export/import della mappa in JSON (`dropdeck-controller-map.json`).

## Persistenza locale

Le chiavi conservano il prefisso `djfly.` per compatibilità con i dati già salvati dagli utenti early access:

| Chiave `localStorage` | Contenuto |
|---|---|
| `djfly.settings` | Skin, tablet, mani, voce, CUE MIX, Wake Lock |
| `djfly.midimap` | Mappa MIDI corrente |
| `djfly.presetVer` | Versione del preset già proposta |
| `djfly.ctrlName` | Nome della porta MIDI del controller in uso |

Gli ID skin salvati prima della rinomina vengono migrati all'avvio. I brani **non** sono persistiti: a ogni riavvio vanno riaggiunti (vedi roadmap).

## PWA e offline

- `manifest.json`: `display: fullscreen`, `orientation: landscape`.
- `sw.js`: cache `dropdeck-v1` con `dj-live.html`, `manifest.json`, `icon.svg`; strategia **network-first** con fallback in cache, solo richieste GET same-origin.
- L'installazione richiede HTTPS.

## Landing e deploy

La landing (`landing/index.html`) è statica e autonoma: bilingue IT/EN con rilevamento della lingua e scelta salvata, responsive da 320 px, nessun framework, screenshot 3200×1800 in WebP.

| File | Ruolo |
|---|---|
| `vercel.json` | `outputDirectory: landing`, nessuna build, `cleanUrls`, header `X-Robots-Tag: noindex, nofollow` su ogni percorso. |
| `.vercelignore` | Esclude tutto tranne `landing/` e `vercel.json` dagli upload CLI. |

Produzione: **https://flydj.cdalise.com** (CNAME su Cloudflare, DNS only, verso Vercel). Verifica:

```bash
curl -sI https://flydj.cdalise.com/ | grep -i x-robots-tag          # noindex, nofollow
curl -sL -o /dev/null -w "%{http_code}\n" https://flydj.cdalise.com/dj-live.html   # 404
```

La pagina non va inserita in sitemap né bloccata in `robots.txt` (altrimenti i crawler non leggono il `noindex`).

## Limiti noti

- Stems approssimati (mid/side), non paragonabili a una separazione con IA.
- Nessun keylock: cambiare tempo cambia anche il tono.
- Libreria non persistente.
- Comandi vocali solo dimostrativi: con musica alta il microfono riprende le casse.
- Su Android la cuffia separata non è disponibile (la cuffia sente il master).
- File unico da ~2.000 righe: da dividere in moduli.

## Roadmap

| Fase | Contenuto | Stato |
|---|---|---|
| 0 | Console web | Fatto |
| 0+ | Libreria persistente (File System Access + IndexedDB), keylock (AudioWorklet time-stretch), gesti più affidabili, moduli | In corso |
| 1 | Repository del codice | Fatto |
| 2 | Web app online in HTTPS e prova su tablet | Prossimo |
| 3 | Backend unico: account, licenze, sync di preset, dati dei brani, playlist, impostazioni | Prossimo |
| 4 | App desktop (.exe) firmata con licenza, installer e aggiornamenti automatici | Prossimo |
| 5 | Telefono: telecomando e preparazione del set | Prossimo |

Dettagli in [`docs/PROMEMORIA_PROGETTO.md`](docs/PROMEMORIA_PROGETTO.md).

---

© 2026 **DropDeck** — di DJ Fly. Tutti i diritti riservati. I nomi di prodotti di terzi eventualmente citati appartengono ai rispettivi proprietari.
