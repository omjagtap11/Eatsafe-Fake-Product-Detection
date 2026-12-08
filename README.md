# 🍎 EatSafe – Know What's In Your Food

EatSafe is an AI-powered food product verification and nutrition advisor built with **Streamlit**. Snap or upload three photos of a packaged food item (front of pack, nutrition label, ingredients list) and EatSafe will extract the nutrition facts, score the product against your personal health profile, flag risky ingredients, verify the brand logo with a CNN, and suggest healthier alternatives, all in a few seconds.

---

## ✨ Features

- **AI nutrition extraction**: Google Gemini reads the three images and returns product name, brand, ingredients and nutrition values normalised to **per 100 g**.
- **Personalised health score (1–10)**: adjusted for conditions you set in your profile (diabetes, hypertension, obesity / weight management).
- **Risk analysis**: lists risk factors plus what the product is suitable / not suitable for.
- **Ingredient warnings**: flags concerning ingredients found in the ingredients list.
- **Brand authenticity check**: a fine-tuned **MobileNetV2** logo classifier compares the detected logo with the brand Gemini read from the label and produces an authenticity score.
- **Healthier alternatives**: recommends better options based on the product's nutrition profile.
- **PDF report export**: download a full report for each scan (ReportLab).
- **Scan history & dashboard**: track every scan, average score, best / worst products and score trends with Plotly charts.
- **User accounts**: sign-up / sign-in with bcrypt-hashed passwords.
- **Two capture modes**: guided 3-step camera capture or direct image upload (JPG, JPEG, PNG, WEBP).

---

## 🧭 How It Works

```
 Front pack ─┐
 Nutrition  ─┼─► Gemini (extract + normalise to per-100 g) ─┬─► Health score (uses profile)
 Ingredients ┘                                              ├─► Risk analysis
                                                            ├─► Ingredient warnings
 Front pack ──► MobileNetV2 logo classifier ──► Authenticity ├─► Alternatives
                                                            └─► PDF report + saved to history
```

1. **Upload 3 images**: front of pack, nutrition label, ingredients list.
2. **AI processes**: Gemini extracts everything; the CNN identifies the brand logo from the front image.
3. **Get your report**: score, risks, ingredient warnings, alternatives, authenticity and a downloadable PDF.

If Gemini's extraction confidence is below 50%, the app asks you to retake the photos instead of showing unreliable results.

---

## 🗂️ Project Structure

```
EatSafe/
├── app.py                      # Streamlit app (UI, navigation, pages)
├── train_logo_model.py         # Train the MobileNetV2 logo classifier
├── evaluate_model.py           # Evaluate the classifier and generate reports/plots
├── requirements.txt            # Python dependencies
├── config.yaml                 # Credentials / cookie config (see note below)
├── .env                        # API keys (not committed)
├── database/
│   ├── db.py                   # Profiles, scan history, dashboard stats
│   └── auth_db.py              # User registration & login
├── services/
│   ├── gemini_service.py       # Gemini product analysis
│   ├── scoring_service.py      # Health score calculation
│   ├── risk_analysis.py        # Risk factors & suitability
│   ├── ingredient_analyzer.py  # Ingredient warnings
│   ├── recommendation_service.py  # Healthier alternatives
│   ├── logo_service.py         # CNN logo prediction
│   ├── authenticity_service.py # Brand authenticity score
│   └── pdf_service.py          # PDF report generation
├── models/                     # Trained weights (git-ignored)
│   ├── best_model.pth
│   ├── logo_classifier.pth
│   └── checkpoint_latest.pth
└── logos_db/
    └── logo/
        └── logo_datasets/      # Training data: one folder per brand
```

---

## ⚙️ Installation

### Prerequisites

- Python 3.9+
- A [Google Gemini API key](https://aistudio.google.com/app/apikey)
- (Optional) A CUDA-capable GPU for faster logo-model training

### Setup

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd EatSafe

# 2. Create and activate a virtual environment
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt
```

### Environment variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_api_key_here
```

> Use whichever variable name your `services/gemini_service.py` reads.

---

## 🚀 Running the App

```bash
streamlit run app.py
```

Then open the URL Streamlit prints (usually <http://localhost:8501>), create an account, set up your health profile, and start scanning.

> **Note:** The Gemini free tier has a daily request limit. If you hit it, the app shows a quota message, so wait a bit and retry.

---

## 🧠 Logo Classifier (MobileNetV2)

The authenticity check relies on a MobileNetV2 model fine-tuned on food-brand logos.

### Dataset layout

Organise images with one sub-folder per brand (standard `ImageFolder` format). About 20–30+ images per brand is recommended.

```
logos_db/logo/logo_datasets/
├── Parle/
│   ├── img1.jpg
│   └── ...
├── Maggi/
│   └── ...
└── <BrandName>/
    └── ...
```

### Train

```bash
python train_logo_model.py
```

| Setting | Value |
|---|---|
| Base model | MobileNetV2 (ImageNet weights) |
| Fine-tuning | All layers frozen except the last feature block + new classifier head |
| Image size | 224 × 224 |
| Batch size | 32 |
| Epochs | 10 |
| Optimizer | Adam (lr = 0.001) |
| Train / val split | 80 / 20 |
| Early stopping | Patience of 5 epochs |

Training saves a resumable checkpoint every epoch. If `models/checkpoint_latest.pth` exists, training resumes from it automatically. Outputs:

- `models/best_model.pth`: best validation accuracy (used for evaluation)
- `models/logo_classifier.pth`: final model
- `models/checkpoint_latest.pth`: latest checkpoint

### Evaluate

```bash
python evaluate_model.py
```

Edit `MODEL_PATH` and `DATASET_PATH` at the top of the script if your paths differ. Results are written to `./evaluation_results/`:

| Output | Description |
|---|---|
| `metrics.csv` | Accuracy, precision, recall, F1 (weighted) |
| `classification_report.txt` / `_table.csv` | Per-class precision, recall, F1, support |
| `confusion_matrix.png` / `.csv` | Confusion matrix |
| `per_class_accuracy.png` | Per-class accuracy (recall) |
| `prec_recall_f1_comparison.png` | Per-class P/R/F1 comparison |
| `sample_predictions.png` | Random correct predictions |
| `misclassified_images.png` | Examples the model got wrong |
| `gradcam_samples.png` | Grad-CAM attention maps |
| `dataset_distribution.png` | Images per class |
| `inference_time_report.csv` / `inference_time_chart.png` | Latency breakdown |
| `training_curves.png` | Only if a `training_log.csv` is present |

---

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| UI | Streamlit, Plotly, custom CSS |
| LLM / vision | Google Gemini (`google-generativeai`) |
| Deep learning | PyTorch, torchvision (MobileNetV2) |
| Image handling | Pillow, OpenCV |
| Data | pandas, NumPy |
| Auth | bcrypt |
| Reports | ReportLab |
| Config | python-dotenv |

---

## 🔐 Security Notes

- Never commit your `.env` file or API keys. They are already listed in `.gitignore`.
- Passwords are stored as bcrypt hashes.
- The user database (`eatsafe.db`), trained model weights and generated PDFs are git-ignored.
- `config.yaml` contains a sample user entry with a hashed password and a cookie key. Replace the cookie key with a strong secret before any real deployment, and don't commit real credentials.

---

## ⚠️ Disclaimer

EatSafe provides general informational guidance based on AI-extracted data and a simple scoring model. Results can contain errors, so always double-check against the physical label. It is **not** medical advice. If you have a medical condition, consult a qualified healthcare professional.

---

## 📄 License

Add your license here (e.g. MIT).
