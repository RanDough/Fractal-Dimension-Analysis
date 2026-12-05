# Audio Fractal Dimension Analysis

A quantitative signal-processing study for my Mechanic 2 class.
<br>We investigated whether the fractal geometry of speech waveforms can differentiate **natural human speech**, **voice-changer audio**, and **AI-generated speech**.

<br>The algorithm was benchmarked against theoretical coloured noise baselines (White, Pink, and Brown noise) to verify results accuracy.

---
## TL;DR & Key Findings

* **Hypothesis:** Natural human speech exhibits distinct micro-temporal self-similarity and spectral roll-off compared to AI-generated speech and real-time voice-changer filters.
* **Voice Changer Smoothing:** Voice-changer audio consistently produces a **lower fractal dimension ($D$)** than human speech across every tested word (`~1.01–1.88`), as pitch/formant processing smooths out natural micro-variations in the vocal waveform.
* **Plosive vs. Fricative Divergence (Human vs. AI):**
  * **Plosives (`B`, `D`, `P`, `Q`):** Human speech begins with a higher initial fractal dimension (`1.59–1.90`), whereas AI speech starts substantially lower (`1.07–1.39`) because synthetic models struggle to replicate rapid vocal-cord glottal transitions.
  * **Sibilants / Fricatives (`S` sound):** Both human and AI speech exceed $D > 2$ on sustained `s` sounds (`"ssss"`, `"Prince"`, `"Princess"`), but AI severely over-amplifies high-frequency noise—spiking to **$D = 3.50–3.90$** compared to human speech (`D = 1.37–3.19`).
  * **Vowel/Consonant Stability:** On steady phonemes (e.g., `"The"`), human speech maintains a tight, consistent fractal dimension (`1.57` $\rightarrow$ `1.55`), whereas AI exhibits sharper drops between transitions (`1.46` $\rightarrow$ `1.29`).

## Result Summary

### 1. Phonetic Fractal Dimension ($D$) Breakdown Across Words

| Word / Phoneme | Slice | Human ($D$) | Voice Changer ($D$) | AI Speech ($D$) | Dominant Acoustic Feature |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **"The"** | 1 | `1.57` | `1.27` | `1.46` | Dental fricative onset |
| | 2 | `1.55` | `1.06` | `1.29` | Steady vowel sustain |
| **"Dog"** | 1 | `1.59` | `1.35` | `1.07` | Voiced plosive (`D`) |
| | 2 | `1.16` | `1.01` | `1.00` | Vowel core (`o`) |
| | 3 | `1.76` | `1.06` | `1.24` | Velar plosive release (`g`) |
| **"Boy"** | 1 | `1.59` | `1.50` | `1.39` | Bilabial plosive (`B`) |
| | 2 | `1.54` | `1.11` | `1.06` | Diphthong transition (`oy`) |
| | 3 | `1.37` | `1.07` | `1.07` | Glide tail |
| **"Prince"** | 1 | `1.88` | `1.65` | `1.17` | Voiceless plosive (`Pr`) |
| | 2 | `1.55` | `1.09` | `1.32` | Nasal vowel (`in`) |
| | 3 | `1.37` | `1.02` | **`3.77`** | Terminal sibilant (`ce` / `s` spike) |
| **"Princess"** | 1 | `1.90` | `1.29` | `1.27` | Plosive onset (`Pr`) |
| | 2 | `1.65` | `1.30` | `1.58` | Nasal vowel (`in`) |
| | 3 | `1.97` | `1.68` | `2.11` | Mid sibilant (`ce`) |
| | 4 | `2.23` | `1.88` | `1.51` | Unstressed vowel (`e`) |
| | 5 | `2.19` | `1.83` | **`3.50`** | Terminal sibilant (`ss` spike) |
| **Sustained `"ssss"`** | 1 | `2.84` | `2.45` | **`3.90`** | Pure high-frequency fricative |
| | 2 | `3.19` | `3.05` | **`3.57`** | Sustained sibilant noise |

### 2. Spectral & Time-Domain Visualizations

#### Log-Log Power Spectral Density (Phonetic Slice Comparison)
![Log-Log PSD Comparison](Results/Phonetics/Dog/Segments/PSD_Slice_1.png)

#### Time-Domain Waveform Overlay
![Time-Domain Waveforms](Results/Phonetics/Dog/Time_Domain_Waveforms.png)

#### Colored Noise Baseline Verification
| Brown Noise PSD | Pink Noise PSD | White Noise PSD |
| :---: | :---: | :---: |
| ![Brown PSD](Results/Brown_White%20Noise/Brown_PSD.png) | ![Pink PSD](Results/Brown_White%20Noise/Pink_PSD.png) | ![White PSD](Results/Brown_White%20Noise/White_PSD.png) |

---

## Repository Structure

```text
├── Dimension_Analysis.ipynb   # Main Jupyter notebook with code, tables, and inline plots
├── Results/                   # Exported CSV metrics (Dimensions.csv) and PSD plots
│   ├── Brown_White Noise/     # Synthetic noise baseline verification
│   ├── Phonetics/             # Onset-sliced word comparisons (Human vs. VC vs. AI)
│   └── Voice/                 # Fixed-window continuous voice comparisons
├── Sounds                     # Sound Samples used in the Project
├── LICENSE                    # Copyright license for the project
├── README.md                  # Project overview and summary findings
└── requirements.txt           # Project module requirements
```

## Quick Start
```python
git clone https://github.com/RanDough/Fractal-Dimension-Analysis
cd Fractal-Dimension-Analysis
pip install -r requirements.txt
jupyter notebook Dimension_Analysis.ipynb
```

## License
MIT License - see [LICENSE](License) file for details
