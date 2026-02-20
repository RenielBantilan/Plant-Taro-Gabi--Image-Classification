<div align="center">

<!-- Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=2d4a2d&height=200&section=header&text=Ornamental%20Elephant%20Ear&fontSize=38&fontColor=d4e8cc&animation=fadeIn&fontAlignY=38&desc=Image%20Classifier%20%C2%B7%20Machine%20Learning%20%C2%B7%20Botanical%20Classification&descAlignY=58&descColor=7a9e72" width="100%"/>

<!-- Badges -->
<br/>

![Accuracy](https://img.shields.io/badge/Training%20Accuracy-100%25-4a6741?style=for-the-badge&labelColor=1a2e1a)
![Classes](https://img.shields.io/badge/Plant%20Classes-20-7a9e72?style=for-the-badge&labelColor=1a2e1a)
![Images](https://img.shields.io/badge/Images%20per%20Class-250%2B-a8c89e?style=for-the-badge&labelColor=1a2e1a)
![Platform](https://img.shields.io/badge/Platform-Teachable%20Machine-c9a84c?style=for-the-badge&labelColor=1a2e1a)

<br/>

> *A machine learning model trained to identify **20 distinct species and cultivars** of*
> *Alocasia and Colocasia from a single photograph.*

</div>

---

## 🌿 Table of Contents

- [Overview](#-overview)
- [Plant Species Gallery](#-plant-species-gallery)
- [Model Training](#-model-training)
- [Evaluation & Results](#-evaluation--results)
- [Real-World Testing](#-real-world-testing)
- [Reflection & Analysis](#-reflection--analysis)

---

## 🌱 Overview

This image classifier uses a model trained on the **Teachable Machine** platform to accurately identify **20 distinct species and cultivars** of Ornamental Elephant Ear plants.

By recognizing unique patterns, colors, and leaf shapes, the model provides gardeners, botanists, and plant enthusiasts a quick, accessible tool for identification from a simple photograph — promoting deeper engagement with tropical horticulture.

---

## 🍃 Plant Species Gallery

<details>
<summary><strong>Click to expand all 20 varieties</strong></summary>

<br/>

| # | Common Name | Scientific Name | Description |
|---|-------------|-----------------|-------------|
| 01 | **Black Coral** | *Colocasia esculenta* 'Black Coral' | Dramatic, deep purple-black leaves with a glossy, metallic sheen |
| 02 | **Black Magic** | *Colocasia esculenta* 'Black Magic' | Large, heart-shaped leaves maturing to a velvety purple-black |
| 03 | **White Lava** | *Colocasia esculenta* 'White Lava' | Dark green leaves with a creamy-white central "lava flow" variegation |
| 04 | **Redemption** | *Alocasia* 'Redemption' | Striking variegation with dark/light greens, silver, and creamy-white |
| 05 | **Coffee Cups** | *Colocasia esculenta* 'Coffee Cups' | Cupped leaves that hold water; deep green with purple markings |
| 06 | **Mojito** | *Colocasia esculenta* 'Mojito' | Unpredictable splotchy variegation in purple, black, and cream |
| 07 | **Blue Hawaii** | *Colocasia esculenta* 'Blue Hawaii' | Dusty blue-green leaves with prominent purple veins |
| 08 | **Badjang** | *Colocasia gigantea* cultivar | Huge, robust stature with enormous solid green leaves |
| 09 | **Pink China** | *Colocasia esculenta* 'Pink China' | Matte green leaves contrasted by bright pink leaf stalks (petioles) |
| 10 | **Illustris** | *Colocasia esculenta* 'Illustris' | Black-green leaves with bright green veins and a "painted" effect |
| 11 | **Metallica** | *Alocasia* 'Metallica' | Thick, leathery leaves with a distinct metallic steely-blue sheen |
| 12 | **Fontanesii** | *Colocasia esculenta* 'Fontanesii' | Dramatic jet-black stems holding large, glossy green leaves |
| 13 | **Green Velvet** | *Alocasia* 'Green Velvet' | Rich deep green, velvety heart-shaped leaves with pale veins |
| 14 | **Hilo Beauty** | *Alocasia* 'Hilo Beauty' | Random speckling of creamy-white on a dark green background |
| 15 | **Waikiki** | *Colocasia esculenta* 'Waikiki' | Chartreuse to golden-yellow leaves with a dark burgundy center |
| 16 | **Pharaoh's Mask** | *Alocasia* 'Pharaoh's Mask' | Elongated leaves with silvery-green veins resembling ancient art |
| 17 | **Nancy's Revenge** | *Colocasia esculenta* 'Nancy's Revenge' | Creamy white/yellow leaf centers contrasting with dark green edges |
| 18 | **Lime Zinger** | *Xanthosoma sagittifolium* 'Lime Zinger' | Bright, electrifying chartreuse leaves for a neon color pop |
| 19 | **Elena** | *Colocasia esculenta* 'Elena' | Deep, dark purple velvety leaves; compact and vigorous grower |
| 20 | **Regal Shields** | *Alocasia* 'Regal Shields' | Dark purple-green shield leaves with a metallic sheen and light veins |

</details>

---

## ⚙️ Model Training

Trained on **Teachable Machine** using carefully selected hyperparameters to balance learning speed and convergence quality across all 20 plant classes.

<div align="center">

| Hyperparameter | Value |
|:--------------:|:-----:|
| 🔁 Epochs | `100` |
| 📦 Batch Size | `16` |
| 📈 Learning Rate | `0.001` |
| 🖼️ Images per Class | `250+` |
| 🌿 Total Classes | `20` |

</div>

---

## 📊 Evaluation & Results

<div align="center">

```
╔══════════════════════════════════════╗
║                                      ║
║        TRAINING ACCURACY             ║
║                                      ║
║              100%                    ║
║                                      ║
╚══════════════════════════════════════╝
```

</div>

> ⚠️ **Note on Overfitting:** Perfect training accuracy suggests the model may have memorized the training data rather than learning generalizable patterns. This is a critical consideration when deploying to real-world images outside the training distribution. See the [Reflection](#-reflection--analysis) section for full analysis.

---

## 🧪 Real-World Testing

Predictions on **unseen, out-of-sample images** to evaluate generalization beyond the training set.

<div align="center">

| Plant | Prediction | Result |
|:------|:----------:|:------:|
| Black Magic | Black Magic | ✅ Correct |
| Black Coral | Black Coral | ✅ Correct |
| Green Velvet | Green Velvet | ✅ Correct |
| Hilo Beauty | Hilo Beauty | ✅ Correct |
| Illustris | Illustris | ✅ Correct |
| Metallica | Metallica | ✅ Correct |
| Mojito | Mojito | ✅ Correct |
| Nancy's Revenge | Nancy's Revenge | ✅ Correct |
| Redemption | Redemption | ✅ Correct |
| White Lava | White Lava | ✅ Correct |

**10 / 10 Correct on Out-of-Sample Test Set**

</div>

---

## 🔍 Reflection & Analysis

<details>
<summary><strong>1. How did the number of images per class affect accuracy?</strong></summary>

<br/>

The number of images per class didn't really matter here — even classes with fewer samples scored perfectly. That usually means the model just **memorized the images** instead of actually learning. So in this case, sample size didn't affect accuracy because the model was overfitted.

</details>

<details>
<summary><strong>2. Which species were most commonly misclassified and why?</strong></summary>

<br/>

**Elena** and **Lime Zinger** were likely misclassified because they share similar visual traits — like leaf color, variegation patterns, or shape — with other varieties. When plants look alike, the model gets confused and predicts the wrong class.

</details>

<details>
<summary><strong>3. How did changing epochs, batch size, or learning rate affect results?</strong></summary>

<br/>

Running **100 epochs** with a batch size of **16** and a learning rate of **0.001** likely caused overfitting — the model memorized the training data instead of learning generalizable patterns. This explains the perfect accuracy scores but variable performance on unseen images.

</details>

<details>
<summary><strong>4. What challenges did you encounter during dataset collection and labeling?</strong></summary>

<br/>

The main challenges were:
- **Visually similar plants** (like Elena and Lime Zinger)
- **Inconsistent photo quality** from webcam uploads
- **Uneven sample sizes** across classes

All of which made it harder for the model to learn reliable distinguishing features.

</details>

<details>
<summary><strong>5. If you were to improve this model, what changes would you make?</strong></summary>

<br/>

The first priority would be **improving the images** — balancing the number of samples per class and ensuring consistent lighting, angles, and backgrounds. Better quality and variety of training images would help the model learn actual distinguishing features instead of memorizing and overfitting to specific photographs.

</details>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=2d4a2d&height=120&section=footer&fontColor=d4e8cc" width="100%"/>

*Thank you for exploring the Elephant Ear Classifier*

**For questions or contributions, open an issue or submit a pull request** 🌿

</div>
