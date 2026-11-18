# Libreria Shader GLSL

Il motore visivo di **LAST EON** delega il calcolo grafico pesante alla GPU tramite shader custom scritti in **GLSL** (OpenGL Shading Language) all'interno di nodi `GLSL TOP` e `GLSL Multi TOP` in TouchDesigner. Questo approccio permette di generare forme organiche, simulazioni di fluidi e distorsioni spaziali in tempo reale a 60+ FPS.

---

## 1. Filosofia Estetica & Matematica
Gli shader del framework evitano la geometria poligonale rigida a favore di approcci procedurali continui:
* **Raymarching & Signed Distance Functions (SDF):** Per scolpire volumi organici e paesaggi frattali senza vincoli di mesh.
* **Domain Warping & Simplex/Curl Noise:** Per simulare flussi naturali (correnti marine, vento, crescita cellulare) e perturbazioni atmosferiche.
* **Feedback Loops (Ping-Pong Buffers):** Per creare memoria visiva, scie persistenti e reazioni chimico-fisiche simulati (es. sistemi di reazione-diffusione).

---

## 2. Uniform Standard del Framework
Tutti gli shader di **LAST EON** condividono un set standardizzato di variabili *Uniform* alimentate direttamente dal `DataCore` e dal clock di sistema:

| Uniform | Tipo | Range | Descrizione |
| :--- | :--- | :--- | :--- |
| `uTime` | `float` | `0.0 → ∞` | Tempo continuo di esecuzione (modulato dall'inerzia del sistema). |
| `uResolution` | `vec2` | `px` | Risoluzione corrente del buffer di rendering (`width, height`). |
| `uEnergy` | `float` | `0.0 - 1.0` | Intensità globale dello stimolo in ingresso (dal DataCore). |
| `uTurbulence` | `float` | `0.0 - 1.0` | Grado di caoticità e distorsione applicato alle coordinate spaziali. |
| `uDensity` | `float` | `0.0 - 1.0` | Fattore di stratificazione delle forme e saturazione dello spazio. |
| `uEntropy` | `float` | `0.0 - 1.0` | Livello di decadimento o frammentazione dei pattern visivi. |

---

## 3. Moduli Principali
* **`wildland_terrain.frag`:** Generatore di topografie procedurali basato su rumore frattale multi-ottava (fBm) con illuminazione dinamica.
* **`bio_fluid_feedback.frag`:** Shader a doppio pass per la simulazione di fluidi viscosi e reazioni organiche reattive al movimento.
* **`chromatic_aberration_post.frag`:** Passaggio di post-processing per la dispersione spettrale e la resa ottica analogica.

---

## 4. Creare un Nuovo Shader Compatibile
1. Crea un nuovo nodo `GLSL Multi TOP` in TouchDesigner.
2. Includi l'header delle uniform standard nella sezione **Vectors** e **Arrays** del nodo.
3. Assicurati che l'output colore (`fragColor`) operi nello spazio colore lineare (32-bit float RGBA) per preservare la gamma dinamica nei passaggi di feedback successivi.

---

[← Torna alla Home](Home) | [Vai all'Integrazione Sensori →](Hardware)
