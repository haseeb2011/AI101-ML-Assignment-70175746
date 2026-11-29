# AI-101 Machine Learning Assignment — Three Data Modalities

**Course:** Introduction to Artificial Intelligence (AI-101) | Fall 2026  
**Department:** Department of Intelligent Systems, The University of Lahore  
**Instructor:** Dr. Muhammad Awais, AI Architect  

## Student Details

| Field | Details |
| :--- | :--- |
| **Student Name** | Muhammad Haseeb |
| **Roll No / SAP ID** | 70175746 |
| **Section** | A |
| **GitHub Username** | `haseeb2011` |
| **Repository URL** | https://github.com/haseeb2011/AI101-ML-Assignment-70175746 |
| **Graded Tasks (1 per pool)** | `A2` (Pool A), `B1` (Pool B), `C1` (Pool C) |
| **Bonus Tasks (All 9 Completed)** | `A1`, `A3`, `B2`, `B3`, `C2`, `C3` |

---

## Completed Tasks (All 9 Tasks Across 3 Pools)

### Pool A — Numerical Data
| Task ID | Task Name | Role | Notebook | 2-Page Report PDF | Data Instructions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A1** | Breast Cancer Diagnosis | Bonus | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70175746_A1_Report.pdf](A1_Breast_Cancer/report/70175746_A1_Report.pdf) | [data/README.md](A1_Breast_Cancer/data/README.md) |
| **A2** | Concrete Compressive Strength | **Graded** | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70175746_A2_Report.pdf](A2_Concrete_Strength/report/70175746_A2_Report.pdf) | [data/README.md](A2_Concrete_Strength/data/README.md) |
| **A3** | Dry Bean Variety Recognition | Bonus | [A3_notebook.ipynb](A3_Dry_Beans/A3_notebook.ipynb) | [70175746_A3_Report.pdf](A3_Dry_Beans/report/70175746_A3_Report.pdf) | [data/README.md](A3_Dry_Beans/data/README.md) |

### Pool B — Mixed Data (Numerical + Text)
| Task ID | Task Name | Role | Notebook | 2-Page Report PDF | Data Instructions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **B1** | Fraudulent Job Postings (EMSCAD) | **Graded** | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70175746_B1_Report.pdf](B1_Fake_Job_Postings/report/70175746_B1_Report.pdf) | [data/README.md](B1_Fake_Job_Postings/data/README.md) |
| **B2** | Wine Critic-Score Prediction | Bonus | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70175746_B2_Report.pdf](B2_Wine_Reviews/report/70175746_B2_Report.pdf) | [data/README.md](B2_Wine_Reviews/data/README.md) |
| **B3** | Clothing Review Star Rating | Bonus | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70175746_B3_Report.pdf](B3_Clothing_Reviews/report/70175746_B3_Report.pdf) | [data/README.md](B3_Clothing_Reviews/data/README.md) |

### Pool C — Unstructured Sequence-to-Sequence
| Task ID | Task Name | Role | Notebook | 2-Page Report PDF | Data Instructions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **C1** | English → Urdu Neural Machine Translation | **Graded** | [C1_notebook.ipynb](C1_English_to_Urdu_Translation/C1_notebook.ipynb) | [70175746_C1_Report.pdf](C1_English_to_Urdu_Translation/report/70175746_C1_Report.pdf) | [data/README.md](C1_English_to_Urdu_Translation/data/README.md) |
| **C2** | Abstractive BBC News Summarisation | Bonus | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70175746_C2_Report.pdf](C2_News_Summarisation/report/70175746_C2_Report.pdf) | [data/README.md](C2_News_Summarisation/data/README.md) |
| **C3** | Image Captioning (CNN + Merge LSTM) | Bonus | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70175746_C3_Report.pdf](C3_Image_Captioning/report/70175746_C3_Report.pdf) | [data/README.md](C3_Image_Captioning/data/README.md) |

---

## How to Run the Code

1. **Clone the repository:**
   ```bash
   git clone https://github.com/haseeb2011/AI101-ML-Assignment-70175746.git
   cd AI101-ML-Assignment-70175746
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *(For Pool C deep learning tasks, ensure `torch`, `torchvision`, `transformers`, and `datasets` are installed.)*

3. **Download datasets:**  
   Large raw datasets and binary model weights (>50 MB) are excluded via `.gitignore`. Refer to each task's `data/README.md` for dataset links and automatic download snippets.

4. **Execute notebooks:**  
   Open any `<TaskID>_notebook.ipynb` in Jupyter Notebook / JupyterLab and run all cells from top to bottom. Every notebook fixes `random_state=42` / `SEED=42` and enforces strict training-only fitting of scalers, imputers, TF-IDF vectorizers, and vocabularies to guarantee zero data leakage.

---

## Disclosure
All generative AI assistance is explicitly documented in [AI_DISCLOSURE.md](AI_DISCLOSURE.md) and at the end of every task report.
