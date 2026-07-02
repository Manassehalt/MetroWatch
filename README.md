# MetroWatch

# Cahier des Charges : Réplique de la Montre d'Artyom (Metro)

## **1. Introduction**

**Objectif** : Concevoir et fabriquer une réplique fonctionnelle de la montre d'Artyom du jeu *Metro 2033/Last Light*.  
**Inspiration** : [Instructable - Artyom's Wristwatch From Metro](https://www.instructables.com/Artyoms-Wristwatch-From-Metro/)

---

## **2. Fonctionnalités Principales**

### **2.1. Affichage**

- **Type** : Affichage numérique (4 chiffres) ou analogique (version rare).
- **Technologie** :
  - Utilisation de tubes Nixie (ex. ИН-17) pour un style rétro/futuriste.
  - Alternative : Écran OLED/LED pour une version moderne.
- **Indicateurs** :
  - 3 LEDs (rouge, jaune, verte) pour indiquer le niveau de visibilité (stealth) et l'état du filtre à gaz.
  - **Rouge** : Visibilité élevée (dangereux).  
  **Jaune** : Visibilité moyenne.  
  **Vert** : Caché (sécurité).

### **2.2. Fonctions Horloge**

- Affichage de l'heure (format 24h ou 12h).
- Minuteur pour le filtre à gaz (simulation du jeu) :
  - Compte à rebours configurable (ex. 5 à 30 minutes).
  - Alerte sonore/vibrante lorsque le filtre est épuisé.

### **2.3. Capteurs**

- **Lumière ambiante** : Détection pour ajuster la visibilité (simulation du jeu).
- **Température** (optionnel) : Affichage de la température ambiante.

### **2.4. Alimentation**

- **Batterie** : Lithium-ion rechargeable via USB.
- **Autonomie** : 2 à 3 semaines (selon l'utilisation des LEDs/écran).

---

## **3. Composants Matériels**


| **Composant**            | **Rôle**                                      | **Exemple/Modèle**                  |
| ------------------------ | --------------------------------------------- | ----------------------------------- |
| Microcontrôleur          | Gestion des fonctions (heure, capteurs, LEDs) | Seeed Studio XIAO nRF52840          |
| Tubes Nixie              | Affichage numérique rétro                     | ИН-17                               |
| Écran OLED/LED           | Alternative moderne aux tubes Nixie           | SSD1306 (OLED 128x64)               |
| LEDs (RGB ou unicolores) | Indicateurs de visibilité/filtre              | LED 3mm (rouge, jaune, verte)       |
| Capteur de lumière       | Détection de la lumière ambiante              | BH1750 ou LDR                       |
| Capteur de température   | Mesure de la température (optionnel)          | DHT11 ou DS18B20                    |
| Batterie Li-ion          | Alimentation principale                       | 3.7V 500mAh                         |
| Module de charge USB     | Recharge de la batterie                       | TP4056                              |
| Buzzer                   | Alerte sonore pour le minuteur                | Buzzer piézo                        |
| Boîtier                  | Protection des composants                     | Impression 3D (résine/TPU) ou métal |
| Sangle                   | Portabilité (style NATO ou cuir)              | Sangle en nylon ou cuir             |


---

## **4. Schéma Électronique**

- **Schéma de principe** : À concevoir avec KiCad/Fritzing.
- **Connexions clés** :
  - Microcontrôleur ↔ Tubes Nixie/Écran OLED.
  - Microcontrôleur ↔ Capteurs (lumière, température).
  - Microcontrôleur ↔ LEDs et buzzer.
  - Batterie ↔ Module de charge ↔ Microcontrôleur.

---

## **5. Logiciel**

### **5.1. Firmware**

- **Langage** : C++ (Arduino IDE/PlatformIO).
- **Fonctionnalités logicielles** :
  - Gestion de l'heure (RTC ou via microcontrôleur).
  - Logique du minuteur pour le filtre à gaz.
  - Lecture des capteurs (lumière, température).
  - Contrôle des LEDs en fonction de la visibilité.
  - Gestion de l'autonomie (affichage du niveau de batterie).

### **5.2. Bibliothèques Utilisées**

- `RTClib` (pour la gestion de l'heure).
- `Adafruit_SSD1306` (pour écran OLED).
- `BH1750` (pour le capteur de lumière).
- `DHT` (pour le capteur de température).

---

## **6. Design Mécanique**

- **Boîtier** :
  - Forme circulaire ou rectangulaire (selon le style du jeu).
  - Matériau : Résine (impression 3D) ou métal (usinage CNC).
  - Étanchéité : Résistance à la poussière/eau (IP54 minimum).
- **Sangle** :
  - Style militaire (NATO) ou cuir pour un look rétro.
  - Attache rapide pour un port facile.

---

## **7. Contraintes et Exigences**

- **Taille** : Diamètre ≤ 50 mm (pour un port au poignet).
- **Poids** : ≤ 100 g (confortable à porter).
- **Autonomie** : ≥ 2 semaines en utilisation normale.
- **Coût** : Budget cible : 50–150 € (selon les composants choisis).
- **Modularité** : Possibilité de remplacer les tubes Nixie ou l'écran.

---

## **8. Tests et Validation**

- **Tests fonctionnels** :
  - Vérification de l'affichage (heure, minuteur, LEDs).
  - Test des capteurs (lumière, température).
  - Test de l'autonomie et de la recharge.
- **Tests mécaniques** :
  - Résistance aux chocs (boîtier).
  - Confort de port (sangle).

---

## **9. Livrables**

- **Matériel** :
  - Schéma électronique (PDF/KiCad).
  - Liste des composants (BOM).
  - Fichiers 3D pour le boîtier (STL/STEP).
  - Montre fonctionnelle.
- **Logiciel** :
  - Code source (GitHub).
  - Documentation technique (README.md).
- **Documentation** :
  - Guide d'assemblage (PDF/Markdown).
  - Vidéo de démonstration (optionnel).


---

## **10. Références et Inspirations**

- [Instructable original](https://www.instructables.com/Artyoms-Wristwatch-From-Metro/)
- [Hackster.io - Projet similaire](https://www.hackster.io/news/konrad-wohlfahrt-brings-artyom-s-watch-from-the-metro-series-to-life-9bfdb17e5af5)
- [Metro Wiki - Description de la montre](https://metrovideogame.fandom.com/wiki/Metro-Made_Watch)
- [DeviantArt - Modèle Nixie](https://www.deviantart.com/cuestickgenius/art/Metro-Artyom-s-Nixie-Wrist-Watch-891207544)

---
