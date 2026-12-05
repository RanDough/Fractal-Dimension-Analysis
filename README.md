# Audio Fractal Dimension Analysis

A quantitative signal-processing and fractal dimension study for my Mechanics 2 class.

We investigated whether the fractal geometry of speech waveforms can differentiate **natural human speech**, **voice-changer audio**, and **AI-generated speech**.

The algorithm was benchmarked against theoretical coloured noise baselines (White, Pink, and Brown noise) to verify result accuracy.

---
## TL;DR & Key Findings

* **Fractals in Speech:** Natural human speech waveforms obey a power-law decay ($S(u) \propto u^{-\beta}$) in Power Spectral Density (PSD), yielding fractal dimensions ($D$) within $1 < D < 2$ for typical voiced speech which is consistent with classic vocal tract turbulence literature *(Pickover & Khorasani, 1986; Sabanal & Nakagawa, 1996)*.
* **Accurate Noise Baseline Validation (< 0.35% Error):** Verified the FFT log-log regression against theoretical colored noise models before analyzing speech:
  * **Brown Noise:** $D_{\text{exp}} = 1.50352$ vs. $D_{\text{theory}} = 1.50000$ (`0.23%` error)
  * **White Noise:** $D_{\text{exp}} = 2.49835$ vs. $D_{\text{theory}} = 2.50000$ (`0.07%` error)
  * **Pink Noise:** $D_{\text{exp}} = 2.00612$ vs. $D_{\text{theory}} = 2.00000$ (`0.31%` error)
* **Core Discovery:**
  * **Voice Changer Smoothing ($D_{\text{Changer}} < D_{\text{Human}}$):** Voice-changer audio consistently produces a **lower fractal dimension ($D$)** across both voiced speech (`~1.01–1.88`) and sibilants (`2.75` mean on `/s/` vs. `3.02` human and `3.74` AI) as pitch processing smooths out natural micro-variations in the vocal waveform.
  * **Non-Fricatives & Plosives ($D_{\text{Human}} > D_{\text{AI}}$):** Across vowels and plosive onsets (`B`, `D`, `P`, `Q`), natural human speech exhibits higher fractal complexity (`1.59–1.90`) due to micro-mechanical laryngeal and vocal-cord variations during glottal bursts, whereas AI speech drops lower (`1.07–1.39`) because neural synthesis struggles to replicate rapid vocal-cord glottal transitions.
  * **Fricatives & Sibilants ($D_{\text{Human}} < D_{\text{AI}}$):** During unvoiced fricatives (`/ʃ/`, `/θ/`, `/f/`, `/s/`), human oral-cavity turbulence is naturally damped by vocal tract geometry. AI models instead approximate fricatives by injecting high-frequency white noise which causes sibilants (`/s/`) to breach the classical $1 < D < 2$ bound ($H < 0$) and spike to **$D = 3.50–3.90$** on terminal and sustained `/s/` phonemes (versus $D = 1.37–3.19$ in human speech).
  * **Phoneme & Vowel Stability:** Human speech maintains consistent fractal dimension across steady vowel transitions (`"The"` `/ð/ = 1.57` $\rightarrow$ `/ə/ = 1.55`, and `"Boy"` `/b/ = 1.59` $\rightarrow$ `/ɔ/ = 1.54`), whereas AI exhibits sharper instability between consonant-vowel boundaries (`"The"` `/ð/ = 1.46` $\rightarrow$ `/ə/ = 1.29`, and `"Boy"` `/b/ = 1.39` $\rightarrow$ `/ɔ/ = 1.06`)

---
## Methodology

1. **Audio Recording & Pre-Processing:**
   * Recorded uncompressed 16-bit PCM `.wav` audio (`44.1 kHz`) to eliminate lossy compression artifacts.
   * Stripped silence below `1%` of peak amplitude and segmented waveforms into isolated phoneme windows (via acoustic onset detection) or fixed-length temporal slices.
2. **Power Spectral Density (PSD) & Log-Log Regression:**
   * Computed the discrete Fast Fourier Transform $X_i(u)$ for each slice $x_i(t)$ and derived spectral power $S_i(u) \propto \lvert X_i(u)\rvert^2$.
   * Isolated the high-frequency fractal scaling regime ($\ln(u) > 7$ for phonetics; $\ln(u) > 6$ for continuous voice) and extracted the spectral slope $-\beta$ via linear regression:

$$\ln S(u) = -\beta \ln(u) + C$$

3. **Hurst Exponent ($H$) & Fractal Dimension ($D$):**
   * Computed waveform persistence and roughness from the power-law relation $S(u) \propto u^{-(2H+1)}$:
   
$$H = \frac{\beta - 1}{2}, \qquad D = 2 - H = \frac{5 - \beta}{2}$$
     
> **Note on $D > 2$ Regimes:** While the literal geometric box-counting dimension of a 1D waveform embedded in a 2D plane is strictly bounded by $1 \le D \le 2$, the spectral relation $D = \frac{5 - \beta}{2}$ is extrapolated across anti-persistent, white-noise, and super-rough regimes ($\beta < 1, H < 0$). Values exceeding $2.0$ therefore function as an **unbounded spectral roughness index** quantifying high-frequency noise energy rather than a literal topological embedding dimension.


---

## Result Summary

### 1. Noise Baseline Validation

| Noise Model | Power Law | Theoretical $D$ | Experimental $D$ | Experimental $H$ | % Error | PSD |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Brown Noise** | $1 / u^2$ | `1.50000` | `1.50352` | `0.49648` | `0.23%` | ![Brown PSD](Results/Brown_White%20Noise/Brown_PSD.png) | 
| **Pink Noise** | $1 / u^1$ | `2.00000` | `2.00612` | `-0.000612` | `0.31%` | ![Pink PSD](Results/Brown_White%20Noise/Pink_PSD.png) | 
| **White Noise** | $1 / u^0$ | `2.50000` | `2.49835` | `-0.49835` | `0.07%` | ![White PSD](Results/Brown_White%20Noise/White_PSD.png) |

### 2. Fricative vs. Non-Fricative Phoneme Comparison

| Phoneme Class | Word | Target Phoneme | Human ($D$) | AI Speech ($D$) | Observed Pattern |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Non-Fricative** | `TWO` | `/u:/` | `1.4560 ± 0.0548` | `1.3643 ± 0.0496` | $D_{\text{Human}} > D_{\text{AI}}$ |
| | `SEE` | `/iː/` | `1.6347 ± 0.0848` | `1.3382 ± 0.0781` | $D_{\text{Human}} > D_{\text{AI}}$ |
| | `FEE` | `/iː/` | `1.4026 ± 0.0419` | `1.2133 ± 0.0525` | $D_{\text{Human}} > D_{\text{AI}}$ |
| | `EE` | `/iː/` | `1.3498 ± 0.0414` | `1.2820 ± 0.0213` | $D_{\text{Human}} > D_{\text{AI}}$ |
| | `EH` | `/ɛ/` | `1.2273 ± 0.0437` | `1.1028 ± 0.0226` | $D_{\text{Human}} > D_{\text{AI}}$ |
| **Fricative** | `SHHH` | `/ʃ/` | `1.5696 ± 0.0312` | `1.8521 ± 0.0238` | $D_{\text{Human}} < D_{\text{AI}}$ |
| | `PATH` | `/θ/` | `1.2402 ± 0.0569` | `1.5887 ± 0.0916` | $D_{\text{Human}} < D_{\text{AI}}$ |
| | `ROUGH` | `/f/` | `1.2157 ± 0.0465` | `1.3449 ± 0.0565` | $D_{\text{Human}} < D_{\text{AI}}$ |

### 3. Multi-Phoneme Word Breakdown

| Word Token | Phoneme | Articulation Type | Human ($D$) | Voice Changer ($D$) | AI Speech ($D$) | Key Takeaway |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **Prince** | `/pr/` | Plosive cluster | `1.88` | `1.65` | `1.17` | AI under-models plosive burst |
| | `/ɪn/` | Nasal vowel | `1.55` | `1.09` | `1.32` | VC smooths vocal richness |
| | `/s/` | Terminal sibilant | `1.37` | `1.02` | **`3.77`** | Severe AI high-frequency spike |
| **Princess** | `/pr/` | Plosive cluster | `1.90` | `1.29` | `1.27` | Plosive burst divergence |
| | `/ɪn/` | Nasal vowel | `1.65` | `1.30` | `1.58` | $D_{\text{Human}} > D_{\text{AI}} > D_{\text{VC}}$ |
| | `/s/` | Medial sibilant | `1.97` | `1.68` | `2.11` | Enters space-filling regime ($D > 2$) |
| | `/ɛ/` | Unstressed vowel | `2.23` | `1.88` | `1.51` | Sharp AI vowel drop |
| | `/s/` | Terminal sibilant | `2.19` | `1.83` | **`3.50`** | AI over-amplifies trailing `/s/` |
| **Dog** | `/d/` | Voiced plosive | `1.59` | `1.35` | `1.07` | Plosive onset gap |
| | `/ɔ/` | Vowel core | `1.16` | `1.01` | `1.00` | Steady vowel core |
| | `/g/` | Velar plosive | `1.76` | `1.06` | `1.24` | Terminal plosive release gap |
| **Boy** | `/b/` | Bilabial plosive | `1.59` | `1.50` | `1.39` | Plosive onset gap |
| | `/ɔ/` | Vowel core | `1.54` | `1.11` | `1.06` | Steady vowel decay |
| | `/ɪ/` | Glide tail | `1.37` | `1.07` | `1.07` | Smooth human glide vs. drops |
| **Quick** | `/kw/` | Labialized velar | `1.78` | `1.15` | `1.28` | Plosive onset gap |
| | `/ɪ/` | Short vowel | `1.08` | `1.01` | `1.04` | Comparable vowel trough |
| | `/k/` | Velar stop | `1.55` | `1.25` | `1.65` | High-frequency stop burst |
| **The** | `/ð/` | Voiced fricative | `1.57` | `1.27` | `1.46` | Voicing damps high-freq AI spike |
| | `/ə/` | Schwa vowel | `1.55` | `1.06` | `1.29` | High human vowel stability |
| **Sustained `/s/`** | `/s/` | Pure sibilant | `2.84` | `2.45` | **`3.90`** | Extreme AI white-noise injection |
| | `/s/` | Pure sibilant | `3.19` | `3.05` | **`3.57`** | Space-filling sibilant ($H < 0$) |

### 4. Spectral & Time-Domain Visualizations

#### Log-Log Power Spectral Density (Phonetic Slice Comparison)
![Log-Log PSD Comparison](Results/Phonetics/Dog/Segments/PSD_Slice_1.png)

#### Time-Domain Waveform Overlay
![Time-Domain Waveforms](Results/Phonetics/Dog/Time_Domain_Waveforms.png)

---
## Limitations & Future Work

* **Single-Feature Scope:** Spectral fractal dimension captures physical airflow and vocal-fold roughness making it strongest as a lightweight **first-line forensic feature** paired with deeper acoustic classifiers.
* **Next Steps:** Expand evaluation across multiple neural TTS architectures, languages with distinct fricative categories, and lossy audio formats (MP3/AAC) to measure compression effects on high-frequency fractal slopes.
  
---

## Repository Structure

```text
├── Dimension_Analysis.ipynb   # Main Jupyter notebook with code, tables, and inline plots
├── Results/                   # Exported CSV metrics (Dimensions.csv) and PSD plots
│   ├── Brown_White Noise/     # Synthetic noise baseline verification
│   ├── Phonetics/             # Onset-sliced word comparisons (Human vs. VC vs. AI)
│   └── Voice/                 # Fixed-window continuous voice comparisons
├── Sounds/                    # Sound Samples used in the Project
├── LICENSE                    # Copyright license for the project
├── README.md                  # Project overview and summary findings
└── requirements.txt           # Project module requirements
```

## Quick Start
```bash
git clone https://github.com/RanDough/Fractal-Dimension-Analysis
cd Fractal-Dimension-Analysis
pip install -r requirements.txt
jupyter notebook Dimension_Analysis.ipynb
```

## License
MIT License - see [LICENSE](LICENSE) file for details

## References
1. Pickover, C. A., & Khorasani, A. L. (1986). Fractal characterization of speech waveform graphs. Computers & graphics, 10(1), 51-61.
2. Sabanal, S., & Nakagawa, M. (1996). The fractal properties of vocal sounds and their application in the speech recognition model. Chaos, Solitons & Fractals, 7(11), 1825-1843.
3. Carr, J. R., & Benzer, W. B. (1991). On the practice of estimating fractal dimension. Mathematical Geology, 23(7), 945–958.
4. Saupe, D. (1988). Algorithms for random fractals. In The science of fractal images (pp. 71-136). New York, NY: Springer New York.
