
# Architettura DataCore

Il modulo **DataCore** costituisce il sistema nervoso centrale e la memoria a breve termine di **LAST EON**. Scritto in Python e integrato nei nodi *Execute / Script DAT* di TouchDesigner, il DataCore funge da ponte tra gli stimoli esterni (sensori, audio, rete) e il motore di rendering GLSL.

---

## 1. Principi di Design

* **Disaccoppiamento:** I dati grezzi in ingresso non pilotano mai direttamente i parametri visivi. Passano sempre attraverso un livello di astrazione e normalizzazione per evitare artefatti e scatti visivi.
* **Memoria Temporale (Buffering):** Il sistema conserva una finestra storica degli stati precedenti, permettendo alle reazioni visive di avere inerzia, decadimento organico e risonanza.
* **Determinismo Controllato:** I flussi determinati dai sensori vengono bilanciati con oscillatori procedurali interni, garantendo che l'ecosistema rimanga vivo anche in assenza di input esterni.

---

## 2. Pipeline dei Flussi Dati

```text
[ Sensori / OSC / Audio ] 
         │
         ▼
1. INGESTION LAYER (Serial / OSC In DAT)
         │  (Dati grezzi asincroni)
         ▼
2. DATACORE BUFFER (Python Ring Buffers & Smoothing)
         │  (Normalizzazione [0.0 - 1.0], calcolo derivate e inerzia)
         ▼
3. STATE DISPATCHER (CHOP / Uniforms Mapping)
         │  (Vettori di stato sincronizzati al frame rate)
         ▼
[ Motore Grafico GLSL & Sintesi Audio ]

3. Struttura dei Buffer Python
I buffer sono implementati come strutture circolari (Ring Buffers) ad alta efficienza per minimizzare l'allocazione di memoria durante il ciclo di rendering a 60 FPS:
 * RawStreamBuffer: Acquisisce i pacchetti in entrata filtrando eventuali errori di lettura seriale o picchi anomali (outlier rejection).
 * TemporalMemoryBuffer: Calcola medie mobili esponenziali (EMA) e tassi di variazione (\Delta x / \Delta t) per tradurre movimenti bruschi in transizioni fluide.
 * StateVector: Espone un dizionario normalizzato di variabili di stato (energy, turbulence, density, entropy) pronte per essere inviate come uniform agli shader GLSL.
4. Estensione e Customizzazione
Per aggiungere un nuovo canale sensoriale al DataCore:
 * Registra la nuova chiave nel file di configurazione degli ingressi.
 * Definisci la curva di mappatura (lineare, logaritmica o esponenziale) all'interno del metodo di aggiornamento del buffer.
 * Collega l'uscita CHOP risultante al parametro Uniform desiderato nel nodo GLSL Multi TOP.
← Torna alla Home | Vai al Setup →

---