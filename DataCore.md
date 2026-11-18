# Integrazione Sensori & Hardware

Il livello fisico di **LAST EON** connette lo spazio reale al motore digitale. Attraverso microcontrollori e reti di sensori, l'ambiente circostante e i movimenti degli spettatori diventano parte integrante del circuito generativo.

---

## 1. Protocolli di Comunicazione Supportati
* **Seriale (UART over USB):** Ideale per connessioni dirette a bassa latenza con singole schede (Arduino Uno, Nano, Mega). Baud rate standard: `115200 bps`.
* **OSC (Open Sound Control over Wi-Fi / Ethernet):** Consigliato per installazioni su larga scala, sensori distribuiti nello spazio o microcontrollori wireless (ESP32, Teensy con modulo Ethernet).

---

## 2. Tipologie di Sensori Consigliate
* **Prossimità e Distanza (Ultrasuoni HC-SR04 / LiDAR VL53L0X):** Rilevano l'avvicinamento dello spettatore all'installazione, modulando `uDensity` e `uEnergy`.
* **Luce e Colore (Fotoresistenze / Sensori RGB):** Catturano le variazioni luminose ambientali per adattare la palette cromatica e il contrasto degli shader.
* **Movimento e Presenza (Sensori PIR / Radar mmWave):** Rilevano micro-movimenti nello spazio, innescando perturbazioni nel campo vettoriale (`uTurbulence`).
* **Bio-segnali / Capacitivi:** Sensori tattili o di conduttività per interazioni dirette con elementi naturali (piante, acqua, pietra).

---

## 3. Formato del Payload Dati

### Formato Seriale (CSV / Delimitato)
Il firmware sul microcontrollore deve inviare stringhe formattate in modo leggero e deterministico, terminate da un carattere di nuova riga (`\n`):
```text
valore_sensore_1,valore_sensore_2,valore_sensore_3\n
