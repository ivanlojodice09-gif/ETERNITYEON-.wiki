# Sintesi Audio Reattiva & Soundscape

In **LAST EON**, il suono non è una colonna sonora sovrapposta alle immagini, ma un'estensione organica dello stesso ecosistema dati. Il sistema supporta sia la **generazione sonora procedurale interna** sia l'**analisi spettrale di flussi esterni** in tempo reale.

---

## 1. Architettura Bidirezionale Audio-Visiva

Il flusso sonoro opera in simbiosi con il `DataCore` su due direttrici:

* **Audio-to-Visual (Ascolto Ambientale):** Microfoni ambientali o flussi audio in ingresso vengono analizzati tramite trasformata rapida di Fourier (**FFT**) in TouchDesigner (`Audio Spectrum CHOP` / `Analyze CHOP`). Le bande di frequenza (sub-bass, medi, alte frequenze) alimentano direttamente i buffer del `DataCore`, modulando `uEnergy` e `uTurbulence`.
* **Visual-to-Audio (Sonificazione dei Dati):** Le variazioni di stato dei sensori e l'entropia degli shader pilotano sintetizzatori granulari, oscillatori FM o motori esterni (tramite **OSC** o **MIDI**) per generare paesaggi sonori generativi (*soundscape*) coerenti con la mutazione visiva.

---

## 2. Mappatura delle Bande di Frequenza

| Banda Spettrale | Range (Hz) | Variabile DataCore Pilotata | Effetto Generativo |
| :--- | :--- | :--- | :--- |
| **Sub-Bass / Low** | `20 – 150 Hz` | `uEnergy` | Espansione volumetrica e impulsi gravitazionali nelle SDF. |
| **Mid-Range** | `150 – 2000 Hz` | `uDensity` | Stratificazione delle texture e complessità del *domain warping*. |
| **High / Transients** | `2000 – 16000 Hz` | `uTurbulence` / `uEntropy` | Micro-distorsioni, dispersione cromatica e granulosità. |

---

## 3. Integrazione con DAW e Motori Esterni (OSC / MIDI)

Per installazioni che richiedono spazializzazione multicanale (es. quadrifonia o Ambisonics):
1. Abilita il nodo `OSC Out CHOP` nella rete principale di TouchDesigner.
2. Invia i vettori normalizzati (`energy`, `turbulence`, `density`, `entropy`) verso ambienti dedicati come **SuperCollider**, **Pure Data**, **Max/MSP** o **Ableton Live** (via Max for Live).
3. Assicurati di sincronizzare il buffer audio (consigliato `256` o `512` samples a `48 kHz`) per mantenere la latenza complessiva sotto i `15 ms`.

---

[← Torna alla Home](Home) | [Vai a Contributing →](Contributing)
