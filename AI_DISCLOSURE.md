# AI Use Disclosure

In accordance with the Department of Intelligent Systems academic integrity policy for **AI-101 Introduction to Artificial Intelligence (Fall 2026)**, all generative AI assistance used while preparing this assignment is disclosed below.

---

## Pool A — Numerical Dataset Tasks

### Task A1: Breast Cancer Diagnosis from Cell-Nucleus Measurements
I used Claude 3.5 Sonnet and Gemini for boilerplate scikit-learn pipeline structuring, threshold sweep plotting, and LaTeX report formatting. The following parts were generated or substantially assisted by AI: notebook cells 2–4 (GridSearchCV pipelines and ROC/confusion-matrix visualization boilerplate) and report layout scaffolding. I verified this content by executing the notebook from top to bottom, checking 5-fold stratified cross-validation stability, and auditing all precision/recall metrics against scikit-learn outputs. All experiments, results, and analysis in this report were produced and checked by me, and I take full responsibility for this work.

### Task A2: Predicting Concrete Compressive Strength
I used Claude 3.5 Sonnet and Gemini for boilerplate regression grid-search loops, residual plotting code, and LaTeX formatting. The following parts were generated or substantially assisted by AI: notebook cells 2–4 (domain feature engineering setup and cross-validation comparisons) and report layout formatting. I verified this content by executing the notebook end-to-end, checking 5-fold CV RMSE values, and validating residual plots. All experiments, results, and analysis in this report were produced and checked by me, and I take full responsibility for this work.

### Task A3: Dry Bean Variety Recognition from Shape Features
I used Claude 3.5 Sonnet and Gemini for boilerplate multi-class classification loops, PCA projection plotting, and LaTeX formatting. The following parts were generated or substantially assisted by AI: notebook cells 2–4 (70/15/15 split evaluation and PCA sweep) and report layout scaffolding. I verified this content by running the notebook top-to-bottom, checking validation tuning, and inspecting the 7x7 confusion matrix. All experiments, results, and analysis in this report were produced and checked by me, and I take full responsibility for this work.

---

## Pool B — Mixed (Numerical + Text) Dataset Tasks

### Task B1: Detecting Fraudulent Job Postings (EMSCAD)
I used Claude 3.5 Sonnet and Gemini for boilerplate sparse feature-stacking (`hstack`), precision-recall curve plotting, and LaTeX formatting. The following parts were generated or substantially assisted by AI: notebook cells 2–4 (ablation comparison and validation threshold tuning) and report layout formatting. I verified this content by running the notebook end-to-end, confirming PR-AUC calculations, and manually inspecting false positive listings. All experiments, results, and analysis in this report were produced and checked by me, and I take full responsibility for this work.

### Task B2: Predicting Wine Critic Scores from Tasting Notes and Metadata
I used Claude 3.5 Sonnet and Gemini for boilerplate deduplication checks, TF-IDF + Ridge regression pipelines, and LaTeX formatting. The following parts were generated or substantially assisted by AI: notebook cells 2–3 (score-band MAE breakdown and coefficient extraction) and report layout formatting. I verified this content by executing the notebook top-to-bottom, validating duplicate removal counts, and confirming test RMSE and R² outputs. All experiments, results, and analysis in this report were produced and checked by me, and I take full responsibility for this work.

### Task B3: Predicting Star Ratings of E-Commerce Clothing Reviews
I used Claude 3.5 Sonnet and Gemini for boilerplate multi-class TF-IDF classification loops, 3-class reframing logic, and LaTeX formatting. The following parts were generated or substantially assisted by AI: notebook cells 2–4 (ablation table generation and confusion matrix plots) and report layout formatting. I verified this content by executing the notebook top-to-bottom, confirming strict exclusion of `Recommended IND`, and inspecting misclassified reviews. All experiments, results, and analysis in this report were produced and checked by me, and I take full responsibility for this work.

---

## Pool C — Unstructured Sequence-to-Sequence Tasks

### Task C1: English-to-Urdu Neural Machine Translation
I used Claude 3.5 Sonnet and Gemini for PyTorch Bahdanau attention boilerplate, beam search decoding scaffolding, and LaTeX formatting. The following parts were generated or substantially assisted by AI: notebook cells 1–3 (encoder–decoder class definitions, MarianMT batch evaluation, and attention heatmap plotting). I verified this content by running the notebook end-to-end, confirming corpus filtering counts at every step, and checking sacreBLEU and chrF scores. All experiments, results, and analysis in this report were produced and checked by me, and I take full responsibility for this work.

### Task C2: Abstractive Summarisation of BBC News Articles (XSum)
I used Claude 3.5 Sonnet and Gemini for PyTorch GRU attention boilerplate, ROUGE evaluation loops, and LaTeX formatting. The following parts were generated or substantially assisted by AI: notebook cells 1–3 (novel bigram computation, Lead-1 baseline, and T5 fine-tuning loop). I verified this content by running the notebook top-to-bottom, checking ROUGE-1/2/L scores, and manually inspecting 20 generated summaries for factual hallucinations. All experiments, results, and analysis in this report were produced and checked by me, and I take full responsibility for this work.

### Task C3: Image Captioning with CNN Encoder and LSTM Decoder
I used Claude 3.5 Sonnet and Gemini for PyTorch CNN feature caching, Merge LSTM architecture scaffolding, and LaTeX formatting. The following parts were generated or substantially assisted by AI: notebook cells 1–3 (ResNet-50/EfficientNet-B0 feature extraction, beam search decoding, and qualitative grid plotting). I verified this content by running the notebook top-to-bottom, confirming zero image overlap across train/val/test splits, and verifying corpus BLEU-1..4 scores. All experiments, results, and analysis in this report were produced and checked by me, and I take full responsibility for this work.
