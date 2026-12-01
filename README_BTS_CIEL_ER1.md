# 🔵 CAN / CNA — BTS CIEL option ER, 1re année

**Lycée Baggio, Lille** · Conversion analogique ↔ numérique · Caractéristiques et choix d'un convertisseur

> Échantillonner, quantifier, reconstruire… et choisir le bon convertisseur pour la bonne application (musique ou voix ?).

---

## 🎯 Objectifs

- Maîtriser l'**échantillonnage**, le théorème de **Shannon** et le **repliement de spectre** : $f_{app} = |f - k \cdot F_e|$
- Dimensionner un **filtre anti-repliement** (pente −20n dB/décade)
- Calculer **quantum**, **SNR** ($\approx 6{,}02N + 1{,}76$ dB), **ENOB**, taille mémoire et **débit**
- Comparer les architectures de CAN : **SAR, Flash, Sigma-Delta, double rampe** ; et le CNA **R-2R**
- Lire et interpréter un **spectre de raies** ; choisir une **fenêtre** de FFT (rectangulaire, Hann, Hamming, Blackman-Harris, flat-top)
- **Choisir un convertisseur** à partir d'un cahier des charges (voix, musique, capteur)

---

## 📁 Contenu du dossier

| Fichier | Rôle |
|---|---|
| `Cours_CAN_CNA_BTS_CIEL.pptx` | Diaporama du cours (40 diapos, partie « analyse spectrale », lexique de 28 mots-clés) |
| `TP_CAN_CNA_BTS_CIEL1_ELEVE.docx` | Sujet du TP — commence par un **exercice corrigé** (interphone d'ascenseur) ; partie A guidée, partie B ouverte notée /10 |
| `portail_can_cna.html` | Outil interactif commun : sources audio, Fe, bits, filtres, oscilloscope, spectre / spectrogramme, cas industriel |
| `TP_CAN_CNA.ipynb` | Notebook Python (Google Colab) commun aux 3 classes |

> 👩‍🏫 `TP_CAN_CNA_BTS_CIEL1_CORRIGE.docx` est réservé à l'enseignant.

---

## 🚀 Démarrer

### 1. Le portail HTML
1. Ouvrir `portail_can_cna.html` dans Chrome, Edge ou Firefox (aucune installation, fonctionne hors ligne).
2. Sources : guitare, batterie, sinus, deux sinus, carré, chirp, ou **votre propre MP3**.
3. Régler **Fe**, **N bits**, le **filtre anti-repliement** et le **filtre de lissage** ; comparer avant / après conversion.
4. Panneau **Spectre** : taille de FFT (512 → 65 536 points), fenêtre, moyennes, recouvrement, span, dynamique.

### 2. Le notebook Python
1. [Google Colab](https://colab.research.google.com) → *Fichier → Importer un notebook* → `TP_CAN_CNA.ipynb`.
2. Partie 0 :
   ```python
   CLASSE = "ER1"
   ```
3. *Exécution → Tout exécuter* : seules les cellules prévues pour ER1 tournent (les autres affichent « ⏭️ ignorée »).
4. Répondre aux questions ✍️ marquées **🔵**.

---

## 🧭 Votre parcours dans le notebook

| Partie | À faire |
|---|:-:|
| 0. Préparation | ✅ |
| 1. Signal analogique | ✅ |
| 2. Échantillonnage | ✅ |
| 3. Repliement de spectre (avec écoute) | ✅ |
| 4.1–4.4 Quantification, SNR, plage | ✅ |
| 5. Reconstruction par le CNA | ✅ |
| 6. Dimensionner un convertisseur (cas A à D) | ✅ |
| 7.1–7.3 CNA R-2R : Thévenin, interactif, non-linéarité | ✅ |
| 8.1 Exercice corrigé : broche CNC | ✅ |
| 8.2–8.4 Vibrations, indicateurs, spectre et fenêtres | ✅ |
| 8.5 Analyse d'enveloppe | — |
| 8.6 Choix de la chaîne d'acquisition | ⭐ bonus |
| Bilan | ✅ |

---

## 📐 Formules à retenir

| Grandeur | Formule | Unité |
|---|---|---|
| Shannon | $F_e > 2 f_{max}$ | Hz |
| Fréquence apparente | $f_{app} = \lvert f - k F_e \rvert$ | Hz |
| Quantum | $q = PE / 2^N$ | V |
| SNR idéal | $6{,}02N + 1{,}76$ | dB |
| ENOB | $(SINAD - 1{,}76) / 6{,}02$ | bits |
| Débit | $D = F_e \times N \times n_{voies}$ | bit/s |
| Résolution FFT | $\Delta f = F_e / N_{FFT}$ | Hz |
| Durée d'acquisition | $T = N_{FFT} / F_e$ | s |

**Fenêtres de FFT**

| Fenêtre | 1er lobe secondaire | ENBW (bins) | Erreur d'amplitude max | Usage |
|---|---|---|---|---|
| Rectangulaire | −13 dB | 1,00 | 3,92 dB | transitoires, signaux synchrones |
| Hann | −31,5 dB | 1,50 | 1,42 dB | usage général |
| Hamming | −42,7 dB | 1,36 | 1,74 dB | raies proches |
| Blackman-Harris | −92 dB | 2,00 | 0,82 dB | grande dynamique |
| Flat-top | −92,7 dB | 3,77 | 0,01 dB | mesure précise d'amplitude |

---

## 🔗 Ressources

- **M5Stack Tab5** : [documentation](https://docs.m5stack.com/en/core/Tab5) · [schéma (PDF)](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1132/Tab5_Schematics_PDF.pdf)
- CAN audio 4 voies Sigma-Delta **ES7210** : [datasheet (PDF)](https://files.waveshare.com/wiki/common/ES7210_DS.pdf)
- Codec audio **ES8388** : [datasheet (PDF)](https://www.armdesigner.com/download/ES8388_datasheet.pdf)
- CAN de l'ESP32-P4 : [documentation Espressif](https://docs.espressif.com/projects/esp-idf/en/stable/esp32p4/api-reference/peripherals/adc/index.html)
- **MCP3008** (SAR 10 bits) : [Microchip](https://microchip.com/en-us/product/MCP3008) · **ADS1115** (ΔΣ 16 bits) : [TI](https://www.ti.com/product/ADS1115/datasheet) · **PCM5102A** (CNA audio 32 bits) : [TI](https://www.ti.com/product/PCM5102A/datasheet)
