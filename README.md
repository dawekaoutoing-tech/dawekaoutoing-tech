# Frank-Emmanuel Dawe Kaoutoing

**Computer Vision · Robotics · Embedded Systems**

MSc student in Robotics and Autonomous Systems at UTBM, specializing in computer vision. I work on image processing and perception for robotics, from recognizing patterns in images to controlling a mobile robot with sensor feedback.

**Seeking a six-month end-of-studies internship from February 2027** · Open to opportunities across France · [Connect on LinkedIn](https://www.linkedin.com/in/dawe-kaoutoing-frank-emmanuel-23b57221a)

## Selected coursework

| Project | Technical work |
| --- | --- |
| **License plate character recognition** | Extracting zoning features and comparing k-nearest-neighbor classifiers on a 34-class character dataset. |
| **EV3 line-following robot** | Using a light sensor and a PID controller to steer an EV3 robot along a line, with CSV logs for tuning. |
| **FPGA obstacle avoidance** | Designing a finite-state machine for a robot with an ultrasonic sensor and verifying the sensor interface in simulation. |

## Projets de portfolio

Les chiffres communiqués ci-dessous sont à vérifier ou à reproduire. Les objectifs de performance sont indiqués comme tels.

### Vision industrielle et IA embarquée

<details>
<summary><strong>Analyse de schémas de procédés industriels par OCR et IA multimodale</strong></summary>

- YOLOv8 pour détecter les symboles, Hough et morphologie pour extraire lignes et flèches, OCR pour lire les annotations et reconstruire les connexions et le sens des flux.
- Comparaison d’EasyOCR et de règles avec GPT-4o ou Claude. Export JSON et graphe NetworkX. Annotations CVAT, revue du code généré avec assistance, validation pytest et GitHub Actions, API REST FastAPI sous Docker et documentation des limites.
- **Chiffres communiqués** — 300 schémas P&ID annotés, F1 de 0,86 pour le multimodal et de 0,78 pour l’approche à règles, 91 % de connexions retrouvées, 25 tests unitaires. mAP@0,5 des symboles à renseigner.
- **Outils** — Python, OpenCV, YOLOv8, EasyOCR, Tesseract, GPT-4o/Claude, NetworkX, JSON, CVAT, pytest, Docker, FastAPI, GitHub Actions.

</details>

<details>
<summary><strong>Contrôle d’accès intelligent par vision artificielle</strong></summary>

- Détection de véhicules avec YOLOv8, localisation de plaques avec OpenCV et comparaison EasyOCR/Tesseract après prétraitement. Journalisation du texte, des scores, des positions et des décisions ALLOW, DENY et REVIEW. Stockage SQLite prévu.
- Suivi ByteTrack pour une lecture par véhicule, export ONNX, optimisation TensorRT INT8 sur Jetson et anonymisation des données en vue de respecter le RGPD.
- **Chiffres communiqués** — 94 % des plaques détectées, 87 % de lectures exactes et 120 ms/image sur CPU sur 500 images couvrant jour, nuit, flou et variations d’angle. **Cibles** — 12 points de lecture exacte en faveur d’EasyOCR et plus de 25 images/s sur Jetson.
- **Outils** — Python, OpenCV, YOLOv8, EasyOCR, Tesseract, SQLite, ByteTrack, ONNX, TensorRT, NVIDIA Jetson.

</details>

<details>
<summary><strong>Contrôle qualité industriel par deep learning embarqué</strong> · Projet personnel 2026</summary>

- Détection et segmentation non supervisées de défauts avec PatchCore et PaDiM sur MVTec AD. Déploiement ONNX/TensorRT sur Jetson, suivi des expériences avec MLflow et versionnage des données avec DVC. CI/CD et tableau de bord opérateur.
- **Repères à vérifier** — AUROC supérieure à 0,97, latence inférieure à 30 ms et couverture des tests supérieure à 80 %.
- **Outils** — PyTorch, Anomalib, ONNX, TensorRT, MLflow, DVC, Docker, GitHub Actions.

</details>

### Robotique et perception 3D

<details>
<summary><strong>Perception RGB-D sur robot TIAGo</strong> · VA50, UTBM 2026 · En cours</summary>

- Sélection des vues, estimation de leur couverture et de la pose des objets avec OpenCV et Open3D. Segmentation de nuages de points, recalage ICP et calibration main-œil. Protocole de préhension sous Gazebo et sur TIAGo, intégration ROS 2 et planification MoveIt 2.
- **Chiffres communiqués** — 20 essais, 80 % de réussite et erreur de localisation inférieure à 2 cm.

</details>

<details>
<summary><strong>Robot mobile autonome sous ROS 2</strong> · Projet personnel 2026</summary>

- Robot différentiel avec Raspberry Pi ou Jetson, LiDAR 2D, caméra RGB-D et IMU. Cartographie SLAM Toolbox, localisation EKF avec robot_localization, navigation Nav2 avec arbres de comportement et évitement d’obstacles dynamiques. Jumeau numérique sous Gazebo.
- **Repères à vérifier** — 50 missions, 95 % de réussite et erreur de localisation inférieure à 5 cm.
- **Outils** — ROS 2, Nav2, SLAM Toolbox, C++, Python, Gazebo, EKF, LiDAR, Docker.

</details>

<details>
<summary><strong>Perception 3D multi-capteurs par fusion LiDAR-caméra</strong> · Projet personnel 2026</summary>

- Calibration extrinsèque, détection 3D avec PointPillars, projection sur l’image et suivi multi-objets 3D par filtre de Kalman. Pipeline C++/PCL et nœuds ROS 2 sur KITTI et nuScenes.
- **Évaluation** — mAP 3D sur KITTI, MOTA et IDF1 en suivi, latence GPU à vérifier par rapport au repère de 50 ms par trame.
- **Outils** — C++17, PCL, Open3D, PyTorch, OpenPCDet, ROS 2, CUDA.

</details>

<details>
<summary><strong>Bras manipulateur guidé par la vision</strong> · Projet personnel 2026</summary>

- Estimation de pose 6D, calibration main-œil, planification MoveIt 2 et asservissement visuel pour du pick-and-place. Simulation d’un UR5 ou Franka, puis expérimentation sur un bras imprimé en 3D.
- **Repères à vérifier** — 100 saisies, 90 % de réussite et précision de placement inférieure à 5 mm.
- **Outils** — ROS 2, MoveIt 2, Isaac Sim, Gazebo, OpenCV, Open3D, PyTorch.

</details>

### FPGA

<details>
<summary><strong>Inférence de réseau de neurones sur FPGA</strong> · Prototype en simulation 2025</summary>

- Réseau dense 64–32–10 pour reconnaître des chiffres sur des images 8 × 8. Poids sur 8 bits, accumulateurs sur 32 bits, cœur VHDL et interface UART.
- Comparaison bit à bit avec la référence Python sous GHDL ou ModelSim. Synthèse Vivado pour mesurer LUT, DSP, BRAM et latence, avec comparaison à une version Vitis HLS.
- **Validation communiquée** — six tests Python réussis. **Cibles** — 96,4 % de précision en virgule flottante et 95,8 % après quantification.

</details>

**Tools** · Python, OpenCV, NumPy, MATLAB/Simulink, Pybricks MicroPython, VHDL, Quartus and Questa.

<details>
<summary>Présentation en français</summary>

Étudiant en master Robotique et systèmes autonomes à l’UTBM, option Vision artificielle. Je travaille sur le traitement d’image, la commande de robots mobiles et les systèmes embarqués. Je recherche un stage de fin d’études de six mois à partir de février 2027, avec une mobilité dans toute la France.

</details>
