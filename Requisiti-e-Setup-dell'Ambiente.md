# Requisiti e Setup dell'Ambiente

Questa guida illustra i requisiti hardware e software necessari per eseguire e sviluppare il framework **LAST EON** (*Wildland Revolution / EternityEon*) in locale.

---

## 1. Requisiti di Sistema

### Hardware Consigliato
* **GPU:** Dedicata con supporto pieno a OpenGL 4.6 / Vulkan (es. serie NVIDIA RTX o equivalenti) per l'esecuzione fluida degli shader GLSL ad alta risoluzione in tempo reale.
* **RAM:** Minimo 16 GB (32 GB consigliati per buffer DataCore complessi e texture 4K).
* **Microcontrollori (Opzionale per modalità interattiva):** Schede compatibili con protocollo Seriale / Firmata / OSC (es. Arduino Uno, Mega, ESP32).

### Software
* **TouchDesigner:** Versione `2023.11290` o successiva (Commercial o Non-Commercial per test e sviluppo).
* **Python:** Versione `3.11+` (allineata all'interprete integrato in TouchDesigner).
* **Arduino IDE:** Per il caricamento del firmware sui microcontrollori.

---

## 2. Installazione e Avvio Rapido

### Step 1: Clonazione del Repository
```bash
git clone [https://github.com/ivanlojo/ETERNITYEON.git](https://github.com/ivanlojo/ETERNITYEON.git)
cd ETERNITYEON

