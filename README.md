# README

## Ornamental Elephant Ear Image Classification

- **TEACHABLE MACHINE**  
- **IMAGE CLASSIFICATION**  
- **PLANT ID**

---

### Quick Start

**VIEW ON GITHUB** **RUN IN COLAB (COMING SOON)**

---

### Frequently Asked Questions

**1. How many plant species can the model identify?**
The model has been trained to recognize 20 distinct species and cultivars of Ornamental Elephant Ear plants, primarily from the genera *Alocasia* and *Colocasia*.

**2. What are the model training details?**
The model was trained for **100 epochs** with a **batch size of 16** and a **learning rate of 0.001**. A minimum of **250 images** was used for each of the 20 classes.

**3. What is the model's accuracy?**
The model achieved **100% accuracy** on the training data. However, this perfect score suggests potential overfitting, where the model memorized the images rather than learning generalizable features.

**4. Which species were most commonly misclassified?**
**Elena** and **Lime Zinger** were the most frequently misclassified. Their similar visual traits—such as leaf color, variegation patterns, or shape—with other varieties likely confused the model.

**5. What challenges were faced during dataset collection?**
The main challenges included dealing with visually similar plants, inconsistent photo quality from webcam uploads, and managing uneven sample sizes across the 20 different classes.

---

### Plant Species Gallery

A quick visual reference for the 20 varieties included in this project.

| | |
|:-------------------------:|:-------------------------:|
| **1. Black Coral**<br><img src="Images/black_coral2.jpg" width="150"> | **2. Black Magic**<br><img src="Images/Black_Magic.jpg" width="150"> |
| **3. White Lava**<br><img src="Images/White_Lava.jfif" width="150"> | **4. Redemption**<br><img src="Images/Redemption.jpg" width="150"> |
| **5. Coffee Cups**<br><img src="Images/coffe_cups.jpg" width="150"> | **6. Mojito**<br><img src="Images/Mojitoo.jpg" width="150"> |
| **7. Blue Hawaii**<br><img src="Images/Blue_Hawaii.jpg" width="150"> | **8. Badjang**<br><img src="Images/badjang.jpg" width="150"> |
| **9. Pink China**<br><img src="Images/china_pink.png" width="150"> | **10. Illustris**<br><img src="Images/Illustris.jpg" width="150"> |
| **11. Metallica**<br><img src="Images/Metallica.jpg" width="150"> | **12. Fontanesii**<br><img src="Images/fontanesii.jpg" width="150"> |
| **13. Green Velvet**<br><img src="Images/Green_Velvet.jpg" width="150"> | **14. Hilo Beauty**<br><img src="Images/Hilo_Beauty.jfif" width="150"> |
| **15. Waikiki**<br><img src="Images/waikiki.jpg" width="150"> | **16. Pharaoh's Mask**<br><img src="Images/mask2.jpg" width="150"> |
| **17. Nancy's Revenge**<br><img src="Images/revenge2.jfif" width="150"> | **18. Lime Zinger**<br><img src="Images/Lime_Zinger.jpg" width="150"> |
| **19. Elena**<br><img src="Images/Elena.jpg" width="150"> | **20. Regal Shields**<br><img src="Images/Regal_Shields.jpg" width="150"> |

---

### Model Evaluation

| Confusion Matrix | Accuracy per Class | Overall Accuracy |
|:----------------:|:------------------:|:----------------:|
| <img src="Model_Evaluation/confusion_matrix.png" width="250"> | <img src="Model_Evaluation/accuracy_per_class.png" width="250"> | <img src="Model_Evaluation/overall_model_accuracy.png" width="250"> |

---

### Model Testing

Real-world predictions on new, unseen images.

| Test Image | Prediction | Test Image | Prediction |
|:----------:|:----------:|:----------:|:----------:|
| <img src="Model_testing/Black_Magic.png" width="150"> | **Black Magic** | <img src="Model_testing/Black_Coral.png" width="150"> | **Black Coral** |
| <img src="Model_testing/Green_Velvet.png" width="150"> | **Green Velvet** | <img src="Model_testing/Hilo_Beauty.png" width="150"> | **Hilo Beauty** |
| <img src="Model_testing/Illustris.png" width="150"> | **Illustris** | <img src="Model_testing/Metallica.png" width="150"> | **Metallica** |
| <img src="Model_testing/Mojito.png" width="150"> | **Mojito** | <img src="Model_testing/Nancy's Revenge.png" width="150"> | **Nancy's Revenge** |
| <img src="Model_testing/Redemption.png" width="150"> | **Redemption** | <img src="Model_testing/White_Lava" width="150"> | **White Lava** |

---

### Reflection

**1. How did the number of images per class affect your model’s accuracy?**
The number of images per class didn't significantly impact the final training accuracy, as even classes with fewer samples scored perfectly. This indicates the model likely memorized the images instead of learning generalizable features, a classic sign of overfitting.

**2. Which plant species were most commonly misclassified and why?**
Elena and Lime Zinger were the most commonly misclassified. They share similar visual traits—like leaf color, variegation patterns, or shape—with other varieties, causing the model to predict the wrong class.

**3. How did changing the epochs, batch size, or learning rate affect the training results?**
The combination of 100 epochs with a batch size of 16 and a 0.001 learning rate likely contributed to overfitting. The model memorized the training data rather than learning underlying patterns, resulting in perfect accuracy scores but suboptimal performance suggested by the confusion matrix.

**4. What challenges did you encounter during dataset collection and labeling?**
Key challenges included managing visually similar plants (like Elena and Lime Zinger), inconsistent photo quality from webcam uploads, and uneven sample sizes across the 20 classes.

**5. If you were to improve your model, what specific changes would you make and why?**
To improve the model, I would focus on improving the dataset: balancing the number of samples per class and ensuring consistent lighting, angles, and backgrounds. Higher quality and more diverse images would help the model learn actual features instead of memorizing, reducing overfitting.

---

### License

This project is open source and available under the [MIT License](LICENSE).

---
