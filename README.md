# Otonom-Rota-Destekli-Mikro-T-nel-Sistemi (TR)
GPR ve INS sensör verilerini yapay zekâ ile birleştirerek yeraltı engellerini otonom tespit eden ve akıllı rota çizen mikro-tünel navigasyon robotu prototipidir.
# Autonomous Route-Supported Micro-Tunnel System 🚇

An advanced prototype for an autonomous micro-tunnel navigation robot designed to detect underground obstacles and calculate intelligent routes. This project integrates hardware sensing with intelligent software algorithms to navigate complex subterranean environments.

## 🚀 Overview
Subsurface navigation presents unique challenges due to the lack of GPS signals and unpredictable obstacles. This system utilizes a fusion of **GPR (Ground Penetrating Radar)** and **INS (Inertial Navigation System)** data, processed through AI-driven algorithms, to ensure precise positioning and obstacle avoidance.

## ✨ Key Features
* **Sensor Fusion:** Combines GPR for subsurface imaging and INS for dead-reckoning navigation.
* **Autonomous Pathfinding:** Calculates optimal routes in real-time based on environmental feedback.
* **AI Integration:** Utilizes artificial intelligence to interpret sensor data and identify underground structures/obstacles.
* **Prototype Design:** Developed as a scalable model for larger micro-tunneling operations.

## 🛠️ Technical Stack
* **Languages:** C++, Python
* **Navigation:** INS integration, Dead-reckoning algorithms
* **Sensing:** GPR Data Processing, Sensor Fusion
* **AI/ML:** Pattern recognition for obstacle identification

## 🏗️ Architecture & Design
The software is built with scalability and modularity in mind, following **SOLID principles** to ensure each sensor module and navigation component is decoupled and easily maintainable.

---

### How to Run (Simulation/Hardware)
*(Buraya projenin nasıl çalıştırılacağına dair 1-2 satırlık teknik komut veya gereksinim ekleyebilirsin, örneğin:)*
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Run the main controller: `python main.py`
