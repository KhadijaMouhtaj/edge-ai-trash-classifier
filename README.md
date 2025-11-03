# edge-ai-trash-classifier

Ce projet démontre comment utiliser l’**intelligence artificielle embarquée (Edge AI)** pour classer des **déchets (papier, plastique, verre)** à l’aide d’une **ESP32-CAM** et d’un modèle entraîné sur **Edge Impulse**.

---

## 🎯 Objectif du projet

Mettre en œuvre un **modèle de Machine Learning léger** capable de reconnaître différents types de déchets à partir d’images capturées en temps réel par une caméra embarquée.  
L’objectif est de **favoriser le tri intelligent** et d’illustrer le potentiel du **TinyML** pour des applications environnementales.

---

## 🧩 Description du système

Le système embarqué est constitué de :
- Une carte **ESP32-CAM** pour la capture d’images et l’inférence.
- Trois **LEDs** (verte, bleue, rouge) pour indiquer le type de déchet détecté :
  - 🟩 **Verre**
  - 🟦 **Plastique**
  - 🟥 **Papier**
- Un modèle entraîné avec **Edge Impulse**, converti en **TensorFlow Lite (int8)** et intégré dans le code Arduino.
- Une interface Web simple pour visualiser la prédiction en temps réel.

---

## 🧠 Pipeline du projet

1. **Collecte et labellisation des images**  
   - Utilisation d’Edge Impulse Studio pour importer et étiqueter les images des trois classes (papier, plastique, verre).

2. **Prétraitement des données**  
   - Redimensionnement des images (96x96) et normalisation.

3. **Entraînement du modèle CNN**  
   - Réseau de neurones convolutifs simple (3 couches) avec activation ReLU et Softmax.
   - Taux de précision final : **~90% sur données de test**.

4. **Déploiement embarqué**  
   - Export du modèle en **.ino** compatible Edge Impulse → **Arduino IDE**.
   - Téléversement sur **ESP32-CAM**.
   - Inférence locale sans connexion Internet.

---

## ⚙️ Technologies utilisées

| Catégorie | Outils / Librairies |
|------------|---------------------|
| **IA / ML** | Edge Impulse, TensorFlow Lite |
| **Embarqué** | Arduino IDE, ESP32-CAM |
| **Langages** | Python |
| **Autres** | GPIO pour LEDs, UART pour monitoring série |

---

## 📸 Démonstration
# 🧠 Edge AI Trash Classifier (ESP32-CAM + Edge Impulse)

Ce projet démontre comment utiliser l’**intelligence artificielle embarquée (Edge AI)** pour classer des **déchets (papier, plastique, verre)** à l’aide d’une **ESP32-CAM** et d’un modèle entraîné sur **Edge Impulse**.

---

## 🎯 Objectif du projet

Mettre en œuvre un **modèle de Machine Learning léger** capable de reconnaître différents types de déchets à partir d’images capturées en temps réel par une caméra embarquée.  
L’objectif est de **favoriser le tri intelligent** et d’illustrer le potentiel du **TinyML** pour des applications environnementales.

---

## 🧩 Description du système

Le système embarqué est constitué de :
- Une carte **ESP32-CAM** pour la capture d’images et l’inférence.
- Trois **LEDs** (verte, bleue, rouge) pour indiquer le type de déchet détecté :
  - 🟩 **Verre**
  - 🟦 **Plastique**
  - 🟥 **Papier**
- Un modèle entraîné avec **Edge Impulse**, converti en **TensorFlow Lite (int8)** et intégré dans le code Arduino.
- Une interface Web simple pour visualiser la prédiction en temps réel.

---

## 🧠 Pipeline du projet

1. **Collecte et labellisation des images**  
   - Utilisation d’Edge Impulse Studio pour importer et étiqueter les images des trois classes (papier, plastique, verre).

2. **Prétraitement des données**  
   - Redimensionnement des images (96x96) et normalisation.

3. **Entraînement du modèle CNN**  
   - Réseau de neurones convolutifs simple (3 couches) avec activation ReLU et Softmax.
   - Taux de précision final : **~90% sur données de test**.

4. **Déploiement embarqué**  
   - Export du modèle en **.ino** compatible Edge Impulse → **Arduino IDE**.
   - Téléversement sur **ESP32-CAM**.
   - Inférence locale sans connexion Internet.

---

## ⚙️ Technologies utilisées

| Catégorie | Outils / Librairies |
|------------|---------------------|
| **IA / ML** | Edge Impulse, TensorFlow Lite |
| **Embarqué** | Arduino IDE, ESP32-CAM |
| **Langages** | C++, Python |
| **Interface Web** | HTML / CSS intégré à la carte |
| **Autres** | GPIO pour LEDs, UART pour monitoring série |

---

## 📸 Démonstration

<img width="725" height="305" alt="image" src="https://github.com/user-attachments/assets/5365c7ad-8c6e-415f-a43f-67d254f6acc8" />

<img width="731" height="359" alt="Screenshot 2025-11-03 073052" src="https://github.com/user-attachments/assets/292780da-e9a5-41c9-b730-44f7850e7d77" />
<img width="734" height="343" alt="Screenshot 2025-11-03 073326" src="https://github.com/user-attachments/assets/03064bf1-be2b-447d-a797-98a47347c5ea" />


*(Tu peux ajouter ici une image ou capture du montage et du résultat de classification)*  
Exemple :
