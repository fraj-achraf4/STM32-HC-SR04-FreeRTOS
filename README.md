# Projet de Télémètre à Ultrasons avec STM32 et FreeRTOS

Ce projet met en œuvre un télémètre de proximité utilisant un capteur à ultrasons HC-SR04 et une carte de développement STM32 (Nucleo-G070RB). Le système est architecturé autour de l'OS temps réel FreeRTOS pour gérer les tâches de mesure et de signalisation de manière concurrente.



## 🎯 Fonctionnalités

* **Mesure de distance** précise avec le capteur HC-SR04.
* **Architecture multitâche** avec FreeRTOS pour une gestion propre et non bloquante.
* **Deux tâches distinctes :**
    1.  Une tâche (`MeasureTask`) dédiée à la mesure de la distance.
    2.  Une tâche (`LedControlTask`) pour la gestion d'une LED d'alerte.
* **Communication inter-tâches** via une file de messages (Queue) pour une synchronisation efficace.
* **Alerte de proximité :** La LED s'allume lorsqu'un objet est détecté à une distance inférieure ou égale à 10 cm.
* **Monitoring en temps réel** via une liaison série (UART) qui affiche la distance mesurée.

---

## 🛠️ Matériel Requis

* Carte de développement **STM32 Nucleo-G070RB** (ou une autre carte STM32 compatible).
* Capteur à ultrasons **HC-SR04**.
* Une **LED** (la LED utilisateur intégrée à la carte, `LD2` sur `PA5`, est utilisée dans ce projet).
* Des câbles de connexion (Jumper wires).
* Un câble USB pour alimenter, programmer la carte et communiquer via UART.

## 💻 Logiciels Requis

* **STM32CubeIDE**
* **STM32CubeMX** (intégré à l'IDE) pour la configuration du projet.
* Un terminal série (ex: **PuTTY**, **Tera Term**, **Hercules**) pour visualiser les données.

---

## ⚙️ Configuration du Projet

### 1. Câblage



| Broche du HC-SR04 | Broche de la carte STM32 | Description                  |
| :---------------- | :----------------------- | :--------------------------- |
| **VCC** | `5V`                     | Alimentation du capteur      |
| **GND** | `GND`                    | Masse commune                |
| **Trig** | `PA9`                    | Déclenchement de la mesure   |
| **Echo** | `PA8` (ou `TIM1_CH1`)    | Réception de l'écho de retour |

*Note : La broche `Echo` doit être connectée à la broche configurée pour le canal 1 du Timer 1 en mode "Input Capture". Sur la Nucleo-G070RB, c'est `PA8`.*

### 2. Configuration STM32CubeMX

Le projet est configuré comme suit :

* **RCC :** Horloge système configurée pour utiliser l'oscillateur interne **HSI**.
* **TIM1 :**
    * Activé en mode **Input Capture Direct Mode** sur le canal 1 (`Channel 1`).
    * **Prescaler** configuré pour que le compteur du timer s'incrémente toutes les 1µs (tick à 1 MHz).
    * Interruption `TIM1 Capture Compare` activée dans le NVIC.
* **USART2 :**
    * Activé en mode **Asynchronous**.
    * **Baud Rate :** 115200 Bits/s.
* **GPIO :**
    * `PA9` (Trig) configuré en **GPIO_Output**.
    * `PA5` (LED) configuré en **GPIO_Output** (correspond à la LED utilisateur `LD2`).
* **Middleware (FreeRTOS) :**
    * Interface `CMSIS_V1` activée.
    * **Tâches créées :**
        * `MeasureTask` (Priorité: `Normal`, Stack: `256`)
        * `LedControlTask` (Priorité: `Normal`, Stack: `256`)
    * **Queue créée :**
        * `distanceQueue` (Taille: `1`, Type d'item: `uint8_t`)

---

## 👨‍💻 Fonctionnement du Logiciel

L'architecture logicielle repose sur deux tâches qui s'exécutent en parallèle, coordonnées par l'ordonnanceur de FreeRTOS.

### `MeasureTask`
Cette tâche est le cœur de la mesure. À intervalles réguliers (toutes les 200 ms) :
1.  Elle appelle la fonction `HCSR04_Read()` pour envoyer une impulsion de 10µs sur la broche **Trig**.
2.  Elle attend que la mesure soit complétée par l'interruption du Timer. La fin de la mesure est signalée par le flag `capture_done`.
3.  Elle calcule la distance en centimètres.
4.  Elle formate et envoie la distance via **UART** au terminal série.
5.  Elle poste la valeur de la distance (`uint8_t`) dans la **`distanceQueue`** pour la tâche `LedControlTask`.

### `LedControlTask`
Cette tâche gère l'aspect "alerte visuelle" du projet.
1.  Elle est bloquée en attente d'un message dans la `distanceQueue`. Cela ne consomme aucun temps CPU.
2.  Dès qu'elle reçoit une valeur de distance, elle se réveille.
3.  Elle compare la distance à la valeur seuil de **10 cm**.
4.  Si `distance <= 10`, elle allume la LED. Sinon, elle l'éteint.
5.  Elle retourne en état de blocage en attendant le prochain message.

### `HAL_TIM_IC_CaptureCallback`
Cette fonction d'interruption est exécutée automatiquement par le matériel. Elle mesure la durée de l'impulsion sur la broche **Echo** et la stocke dans une variable globale, puis positionne le drapeau `capture_done` à 1 pour débloquer la `MeasureTask`.

---

## ▶️ Utilisation

1.  **Compiler et téléverser** le projet sur la carte STM32 à l'aide de STM32CubeIDE.
2.  **Connecter** la carte à l'ordinateur via le câble USB.
3.  **Ouvrir un terminal série** (PuTTY, etc.) et le configurer avec les paramètres suivants :
    * **Port COM :** Le port correspondant à votre ST-Link Virtual COM Port.
    * **Baud Rate :** 115200
    * **Data bits :** 8
    * **Parity :** None
    * **Stop bits :** 1
4.  Alimentez la carte (ou appuyez sur le bouton `RESET`).
5.  Le terminal devrait commencer à afficher les distances mesurées. Placez un objet devant le capteur et observez la LED s'allumer lorsqu'il passe sous la barre des 10 cm.