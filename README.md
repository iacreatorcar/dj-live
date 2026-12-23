<p align="center"><img src="landing/img/banner.jpeg" alt="DropDeck Console" width="900"></p>

# DropDeck

![DropDeck console](landing/img/console-sync-locked.png)

Console DJ a due deck che gira interamente nel browser: motore audio Web Audio, controller via Web MIDI, gesti delle mani da webcam, installabile come PWA. Nessun server, nessuna build.

Autore: **DJ Fly** · progetto **DropDeck**.

**Presentazione e roadmap:** https://flydj.cdalise.com

## Schermate

| Sync agganciato + Browse | Mix live S·Compat |
|---|---|
| ![Sync 0.0 ms](landing/img/console-sync-locked.png) | ![Mix live](landing/img/console-club-live.png) |

| Console con mano virtuale | All-in-One + Impostazioni |
|---|---|
| ![Controllo mano](landing/img/console-live.png) | ![All-in-One](landing/img/console-allin-live.png) |

| Pannello MIDI | Pannello Impostazioni |
|---|---|
| ![MIDI](landing/img/panel-midi.png) | ![Impostazioni](landing/img/panel-settings.png) |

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

Aggancio **tempo + fase** gestito da un PLL (phase-locked loop) che gira ogni **20 ms** sul deck in follow. Due stati distinti:

- **Beat sync (LED blu)** — fase + tempo agganciati. Il PLL calcola la differenza di fase in secondi reali del brano sorgente (`phaseErr`, che tiene conto della beat grid e del rapporto half/double) e applica un **nudge proporzionale** sul `playbackRate` della sorgente audio:

  ```
  c = clamp( -e / 0.5,  -0.006,  +0.006 )   // e = errore di fase in secondi
  rate = base * (1 + c)
  ```

  - **Guadagno**: costante di tempo ~0,5 s (errore di 1 s si correggerebbe in ~0,5 s a piena velocità, ma la correzione è limitata).
  - **Clamp**: ±0,6 % (±6 cent, sotto la soglia percettiva di variazione di tono).
  - **Deadband di update**: il nudge viene riapplicato solo se cambia di più di `1e-5` → nessun jitter inutile sul grafo audio.

- **Soglia di risnap a 25 ms** — se l'errore di fase supera 25 ms (scratch sul master, salto cue, accavallamento) il PLL abbandona la correzione graduale e fa un **salto duro con crossfade di 6 ms** (`startSource` ritempistica): nessun click, nessun buco, fase reset.

- **Tempo sync (LED oro)** — attivo quando l'utente muove il brano a mano (nudge, scratch, salto senza quantize). `beatLock` scende a false: il tempo resta agganciato, la fase la decidi tu. **Premi di nuovo SYNC** → `beatLock` torna true → PLL riaggancia la battuta senza riavviare la sorgente.

- **Half / Double tracking automatico** — `follow()` prova i rapporti `1×`, `0,5×`, `2×` e sceglie quello col BPM più vicino (es. 70 ↔ 140, 87 ↔ 174). Rifiuta con toast se il rapporto scelto richiede più del ±50 % di pitch. Il range del pitch fader si espande da solo a 16 % o 50 % se serve.

- **Guardie del PLL** — la correzione è sospesa (il deck non viene toccato) quando:
  - uno dei due deck è in **drag** del piatto, in **bending** (pitch bend temporaneo), o in **scratch**;
  - il deck in follow è **in loop**, o l'altro deck è in **roll** o in loop corto (< 1 battuta);
  - un **lock temporaneo** è attivo (es. subito dopo un salto di cue — evita che il PLL risucchi il salto).

- **Protezione pitch fader** — con sync attivo il pitch fader del controller viene ignorato finché non viene spostato di almeno **4 %** dal valore che aveva al momento del lock. Niente de-sync accidentale toccando il fader.

- **Instant Doubles** — carica sullo stesso deck il brano dell'altro, stessa posizione, stesso tempo, stesso loop; se l'altro era in sync parte già agganciato.

- Il **LED del SYNC** sul controller riflette lo stato: blu = beat lock, oro = solo tempo, spento = sync off.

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
| **Sync** | PLL a 20 ms sul deck in follow; guadagno proporzionale (errore / 0,5 s), clamp ±0,6 % (sotto soglia percettiva); risnap con crossfade a 6 ms se l'errore supera 25 ms; stato blu = beat lock, oro = solo tempo; tracking automatico half/double (1×, 0,5×, 2×); pitch fader bloccato finché non si muove oltre il 4 %. |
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
