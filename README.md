# AI-Powered Healthcare Security System

Autonomous AI agents protecting healthcare data from ransomware attacks and data leaks in real-time.

---

## 🚀 Features

* 🤖 **Autonomous AI Agents**: Independent agents for threat detection and response
* 🛡️ **Ransomware Detection**: Deep learning-based file behavior analysis
* 🔍 **Data Leak Prevention**: Multi-model anomaly detection and classification
* ⚡ **Real-time Monitoring**: Continuous tracking of system activities
* 🧪 **Threat Simulation**: Simulate ransomware attacks and data breaches (test files generated automatically)
* 📊 **Live Dashboard**: Interactive UI for monitoring threats and system status

---

## 🏗️ Project Structure

```
HEALTHCARE_SECURITY_SYSTEM/
│
├── models/                         # Trained ML models (auto-generated after training)
│   ├── dataleak_detector_*.pkl
│   ├── ransomware_detector.h5
│   └── threat_classifier.h5
│
├── static/
│   ├── script.js
│   └── style.css
│
├── templates/
│   └── dashboard.html
│
├── test_files/                     # Auto-generated during threat simulation
│
├── agent_a.py                      # Ransomware detection agent
├── agent_b.py                      # Data leak prevention agent
├── app.py                          # Backend server (Flask)
├── model_training.py               # Model training scripts
├── run_complete_system.py          # Main execution script
│
├── __pycache__/
└── requirements.txt
```

---

## ⚙️ Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/anubhhv/healthcare-security-system.git
   cd healthcare-security-system
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Train models (if not already available):

   ```bash
   python model_training.py
   ```

4. Run the system:

   ```bash
   python run_complete_system.py
   ```

5. Open the dashboard:

   * Visit `http://127.0.0.1:5000` in your browser

---

## 📈 Usage

* Launch the system to start monitoring
* Use the dashboard to view threats and system status
* Click simulation buttons to:

  * Generate test files automatically
  * Trigger ransomware or data breach scenarios
* Observe real-time agent responses and alerts

---

## 🤖 AI Agents

### Agent A – Breach Defense

* Detects ransomware using neural network models
* Analyzes file behavior and entropy patterns

### Agent B – Data Leak Prevention

* Combines anomaly detection and classification
* Prevents unauthorized data access and exfiltration

---

## 🧠 Technologies Used

* Python
* TensorFlow / Keras
* Scikit-learn
* Flask
* HTML, CSS, JavaScript

---

## 🔐 Security Concepts

* Zero-trust inspired architecture
* Predictive threat detection
* Autonomous response mechanisms
* Real-time anomaly monitoring

---

## 🤝 Contributing

1. Fork the repository
2. Create a new branch
3. Make your changes
4. Submit a pull request

---

## 📄 License

This project is licensed under the MIT License.
