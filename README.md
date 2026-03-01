# Ornamental Elephant Ear Image Classification

<div align="center">
  
  **A machine learning model to identify 20 distinct species and cultivars of Alocasia and Colocasia**
  
  [![Model Accuracy](https://img.shields.io/badge/Model%20Accuracy-100%25-brightgreen)]()
  [![Images per Class](https://img.shields.io/badge/Images%20per%20Class-250+-blue)]()
  [![Teachable Machine](https://img.shields.io/badge/Trained%20on-Teachable%20Machine-orange)]()
  
</div>

---

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Plant Species Gallery](#-plant-species-gallery)
- [Model Training Details](#-model-training-details)
- [Model Evaluation](#-model-evaluation)
- [Model Testing](#-model-testing)
- [Reflection & Analysis](#-reflection--analysis)

---

## 🌿 Project Overview

This project utilizes a machine learning model, trained on the **Teachable Machine** platform, to accurately identify 20 distinct species and cultivars of Ornamental Elephant Ear plants (primarily from the genera *Alocasia* and *Colocasia*).

The purpose of this image classification model is to provide a quick and accessible tool for gardeners, botanists, and plant enthusiasts to identify different varieties of Elephant Ears based on a simple photograph. By recognizing the unique patterns, colors, and shapes of the leaves, the model helps users learn more about these stunning plants and promotes engagement with tropical horticulture.

---

## 🌱 Plant Species Gallery

<div align="center">
  <i>Click on any image to enlarge • 20 unique varieties showcased</i>
</div>

| | | |
|:-------------------------:|:-------------------------:|:-------------------------:|
| **1. Black Coral**<br>*Colocasia esculenta 'Black Coral'*<br><img src="Images/black_coral2.jpg" width="250" alt="Black Coral"> | **2. Black Magic**<br>*Colocasia esculenta 'Black Magic'*<br><img src="Images/Black_Magic.jpg" width="250" alt="Black Magic"> | **3. White Lava**<br>*Colocasia esculenta 'White Lava'*<br><img src="Images/White_Lava.jfif" width="250" alt="White Lava"> |
| **Dramatic, deep purple-black leaves with a glossy, metallic sheen.** | **Large, heart-shaped leaves maturing to velvety purple-black.** | **Dark green leaves with creamy-white central "lava flow" variegation.** |

| | | |
|:-------------------------:|:-------------------------:|:-------------------------:|
| **4. Redemption**<br>*Alocasia 'Redemption'*<br><img src="Images/Redemption.jpg" width="250" alt="Redemption"> | **5. Coffee Cups**<br>*Colocasia esculenta 'Coffee Cups'*<br><img src="Images/coffe_cups.jpg" width="250" alt="Coffee Cups"> | **6. Mojito**<br>*Colocasia esculenta 'Mojito'*<br><img src="Images/Mojitoo.jpg" width="250" alt="Mojito"> |
| **Striking variegation with dark/light greens, silver, and creamy-white.** | **Cupped leaves hold water like coffee cups; deep green with purple markings.** | **Unpredictable splotchy variegation in purple, black, and cream.** |

| | | |
|:-------------------------:|:-------------------------:|:-------------------------:|
| **7. Blue Hawaii**<br>*Colocasia esculenta 'Blue Hawaii'*<br><img src="Images/Blue_Hawaii.jpg" width="250" alt="Blue Hawaii"> | **8. Badjang**<br>*Likely Colocasia gigantea cultivar*<br><img src="Images/badjang.jpg" width="250" alt="Badjang"> | **9. Pink China**<br>*Colocasia esculenta 'Pink China'*<br><img src="Images/china_pink.png" width="250" alt="Pink China"> |
| **Dusty blue-green leaves with prominent purple veins.** | **Huge, robust stature with enormous solid green leaves.** | **Matte green leaves contrasted by bright pink leaf stalks (petioles).** |

| | | |
|:-------------------------:|:-------------------------:|:-------------------------:|
| **10. Illustris**<br>*Colocasia esculenta 'Illustris'*<br><img src="Images/Illustris.jpg" width="250" alt="Illustris"> | **11. Metallica**<br>*Alocasia 'Metallica'*<br><img src="Images/Metallica.jpg" width="250" alt="Metallica"> | **12. Fontanesii**<br>*Colocasia esculenta 'Fontanesii'*<br><img src="Images/fontanesii.jpg" width="250" alt="Fontanesii"> |
| **Black-green leaves with bright green veins and "painted" effect.** | **Thick, leathery leaves with a distinct metallic steely-blue sheen.** | **Dramatic jet-black stems holding large, glossy green leaves.** |

| | | |
|:-------------------------:|:-------------------------:|:-------------------------:|
| **13. Green Velvet**<br>*Alocasia 'Green Velvet'*<br><img src="Images/Green_Velvet.jpg" width="250" alt="Green Velvet"> | **14. Hilo Beauty**<br>*Alocasia 'Hilo Beauty'*<br><img src="Images/Hilo_Beauty.jfif" width="250" alt="Hilo Beauty"> | **15. Waikiki**<br>*Colocasia esculenta 'Waikiki'*<br><img src="Images/waikiki.jpg" width="250" alt="Waikiki"> |
| **Rich deep green, velvety heart-shaped leaves with pale veins.** | **Random speckling of creamy-white on dark green background.** | **Chartreuse to golden-yellow leaves with dark burgundy center.** |

| | | |
|:-------------------------:|:-------------------------:|:-------------------------:|
| **16. Pharaoh's Mask**<br>*Alocasia 'Pharaoh's Mask'*<br><img src="Images/mask2.jpg" width="250" alt="Pharaoh's Mask"> | **17. Nancy's Revenge**<br>*Colocasia esculenta 'Nancy's Revenge'*<br><img src="Images/revenge2.jfif" width="250" alt="Nancy's Revenge"> | **18. Lime Zinger**<br>*Xanthosoma sagittifolium 'Lime Zinger'*<br><img src="Images/Lime_Zinger.jpg" width="250" alt="Lime Zinger"> |
| **Elongated leaves with silvery-green veins resembling ancient art.** | **Creamy white/yellow leaf centers contrasting with dark green edges.** | **Bright, electrifying chartreuse leaves for neon color pop.** |

| | | |
|:-------------------------:|:-------------------------:|:-------------------------:|
| **19. Elena**<br>*Colocasia esculenta 'Elena'*<br><img src="Images/Elena.jpg" width="250" alt="Elena"> | **20. Regal Shields**<br>*Alocasia 'Regal Shields'*<br><img src="Images/Regal_Shields.jpg" width="250" alt="Regal Shields"> | |
| **Deep, dark purple velvety leaves; compact and vigorous grower.** | **Dark purple-green shield leaves with metallic sheen and light veins.** | |

---

## ⚙️ Model Training Details

The model was trained using **Teachable Machine** with the following hyperparameters:

| Parameter | Value |
|-----------|-------|
| **Epochs** | 100 |
| **Batch Size** | 16 |
| **Learning Rate** | 0.001 |
| **Images per Class** | Minimum 250 |
| **Total Classes** | 20 |

---

## 📊 Model Evaluation

### Confusion Matrix
*Visual representation of model predictions vs. actual classes*

<div align="center">
  <img src="Model_Evaluation/confusion_matrix.png" width="600" alt="Confusion Matrix">
  <p><i>Figure 1: Confusion matrix showing classification results across all 20 classes</i></p>
</div>

---

### Accuracy per Class
*Individual class performance metrics*

<div align="center">
  <img src="Model_Evaluation/accuracy_per_class.png" width="600" alt="Accuracy per Class">
  <p><i>Figure 2: Bar chart displaying accuracy for each Elephant Ear variety</i></p>
</div>

---

### Overall Model Accuracy

<div align="center">
  <img src="Model_Evaluation/overall_model_accuracy.png" width="400" alt="Overall Model Accuracy">
  
  <h2>⭐ 100% Training Accuracy ⭐</h2>
  <p><i>Note: Perfect training accuracy suggests potential overfitting (see reflection section)</i></p>
</div>

---

## 🧪 Model Testing

*Real-world predictions on unseen images*

<div align="center">
  
| Test Image | Prediction | Test Image | Prediction |
|:----------:|:----------:|:----------:|:----------:|
| <img src="Model_testing/Black_Magic.png" width="200" alt="Black Magic Test"> | **Black Magic** | <img src="Model_testing/Black_Coral.png" width="200" alt="Black Coral Test"> | **Black Coral** |
| <img src="Model_testing/Green_Velvet.png" width="200" alt="Green Velvet Test"> | **Green Velvet** | <img src="Model_testing/Hilo_Beauty.png" width="200" alt="Hilo Beauty Test"> | **Hilo Beauty** |
| <img src="Model_testing/Illustris.png" width="200" alt="Illustris Test"> | **Illustris** | <img src="Model_testing/Metallica.png" width="200" alt="Metallica Test"> | **Metallica** |
| <img src="Model_testing/Mojito.png" width="200" alt="Mojito Test"> | **Mojito** | <img src="Model_testing/Nancy's Revenge.png" width="200" alt="Nancy's Revenge Test"> | **Nancy's Revenge** |
| <img src="Model_testing/Redemption.png" width="200" alt="Redemption Test"> | **Redemption** | <img src="Model_testing/White_Lava" width="200" alt="White Lava Test"> | **White Lava** |

</div>

## Export Model
### Google Drive Link
#### https://drive.google.com/drive/folders/1rWiJxOWeVEc5rIkxPByBU6ENCuVi6a8q?usp=drive_link
---

## 💭 Reflection & Analysis

### 1. How did the number of images per class affect your model’s accuracy?

> The number of images per class didn't really matter here — even classes with fewer samples scored perfectly. That usually means the model just memorized the images instead of actually learning. So in this case, sample size didn't affect accuracy because the model was overfitted.

### 2. Which plant species were most commonly misclassified and why?

> **Elena** and **Lime Zinger** were likely misclassified because they share similar visual traits — like leaf color, variegation patterns, or shape — with other varieties. When plants look alike, the model gets confused and predicts the wrong class.

### 3. How did changing the epochs, batch size, or learning rate affect the training results?

> Running 100 epochs with a batch size of 16 and a 0.001 learning rate likely caused overfitting — the model memorized the training data instead of learning patterns, which explains the perfect accuracy scores but poor performance in the confusion matrix.

### 4. What challenges did you encounter during dataset collection and labeling?

> The challenges I encountered were:
> - Plants looking too similar (like Elena and Lime Zinger)
> - Inconsistent photo quality from webcam uploads
> - Uneven sample sizes across classes

### 5. If you were to improve your model, what specific changes would you make and why?

> If I were to improve my model, I would start by **improving the images** — balancing the number of samples per class and ensuring consistent lighting, angles, and backgrounds. Better quality and variety would help the model learn actual features instead of memorizing and overfitting.

---

<div align="center">
  
  **Thank you for exploring the Ornamental Elephant Ear Image Classifier!** 🌿📸
  
  *For questions or contributions, please open an issue or submit a pull request.*
  
  [⬆ Back to Top](#ornamental-elephant-ear-image-classification)

</div>
