# 🏥 MediSense AI — Healthcare Decision Support System

> An AI-powered healthcare assistant that helps users identify possible health conditions based on symptoms — through both typed input and an interactive symptom selector.

---

## 📌 Overview

MediSense AI is a smart healthcare assistant that takes user symptoms as input and predicts likely health conditions using a **Random Forest classification model**. The app provides two ways to input symptoms — free-form **text typing** or an **interactive symptom selection panel** — making it accessible for all users. Results include possible conditions, safety guidance, and urgency triage recommendations.

---

## ✨ Features

- ⌨️ **Text Input** — Type symptoms in natural language
- ☑️ **Symptom Selector** — Choose from a list of symptoms via an interactive UI panel
- 🤖 **Random Forest Model** — ML-based condition prediction trained on symptom-disease data
- 🏥 **Urgency Triage** — Classifies severity: Mild / Moderate / Urgent
- 💡 **Safety Guidance** — Provides health suggestions and when to seek medical attention
- 🌐 **Web Interface** — Runs in the browser via HTML/CSS frontend

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python |
| ML Model | Random Forest (Scikit-learn) |
| NLP | Text preprocessing, keyword extraction |
| Frontend | HTML, CSS |
| Tools | Google Colab, GitHub |

---

## 🔄 How It Works

```
User Input (2 ways)
  ├── Option 1: Type symptoms as text
  └── Option 2: Select symptoms from interactive panel
              ↓
     Text Preprocessing & NLP
     (tokenization, keyword extraction)
              ↓
     Random Forest Classifier
     (predicts likely condition)
              ↓
     Output:
       → Possible condition(s)
       → Urgency level (Mild / Moderate / Urgent)
       → Safety guidance & recommendations
```

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install scikit-learn
pip install pandas numpy
pip install nltk
pip install flask
```

### Run the App

```bash
python app.py
```

Then open your browser and go to: `http://localhost:5000`

---

## 📁 Project Structure

```
MediSense-AI/
│
├── app.py                    # Main Flask application
├── model/
│   ├── train_model.py        # Random Forest model training
│   └── rf_model.pkl          # Saved trained model
├── data/
│   └── symptoms_dataset.csv  # Symptom-disease dataset
├── nlp/
│   └── preprocess.py         # Text preprocessing pipeline
├── templates/
│   ├── index.html            # Main UI page
│   └── result.html           # Results display page
├── static/
│   └── style.css             # Styling
└── README.md
```

---

## 📊 Sample Interaction

```
Input (text): "I have a headache, fever and sore throat"
         OR
Input (selector): ☑ Headache  ☑ Fever  ☑ Sore Throat

Output:
  🔍 Possible Condition : Common Cold / Viral Fever
  ⚠️  Urgency Level     : Moderate
  💊 Guidance           : Rest, stay hydrated, monitor temperature.
                          Consult a doctor if fever exceeds 103°F.
```

---

## 🤖 ML Model Details

| Detail | Info |
|--------|------|
| Algorithm | Random Forest Classifier |
| Library | Scikit-learn |
| Input Features | Encoded symptom vectors |
| Output | Predicted disease / condition |
| Evaluation | Accuracy, Precision, Recall, F1-Score |

---

## ⚠️ Disclaimer

> MediSense AI is built for educational purposes only. It is **not** a substitute for professional medical advice, diagnosis, or treatment. Always consult a qualified healthcare provider for medical concerns.

---

## 👩‍💻 Author

**Monisha K**
- GitHub: [@Monisha-krish07](https://github.com/Monisha-krish07)
- LinkedIn: [monishaa-k](https://linkedin.com/in/monishaa-k)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
