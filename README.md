# TOPSIS for Pre-trained Model Selection

This project implements the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** method to rank pre-trained models for a **Text Sentence Similarity** task.

The goal is to identify the best pre-trained model based on multiple performance and efficiency criteria.

---

## 📌 Models Considered
- BERT  
- RoBERTa  
- Sentence-BERT  
- DistilBERT  

---

## 📊 Evaluation Criteria
The models are evaluated using the following criteria:

| Criterion | Type |
|--------|------|
| Cosine Similarity | Benefit (+) |
| Accuracy | Benefit (+) |
| Inference Time (ms) | Cost (−) |
| Model Size (MB) | Cost (−) |

---

## ⚙️ Methodology
1. Constructed a decision matrix using model evaluation metrics  
2. Normalized the decision matrix  
3. Applied user-defined weights to each criterion  
4. Identified ideal best and ideal worst solutions  
5. Computed TOPSIS scores and ranked the models  

---

## 🏆 Results
The TOPSIS analysis produces a ranked list of pre-trained models.  
The model with the **highest TOPSIS score** is considered the **best-performing model** under the selected criteria.

- Output CSV: `topsis_result.csv`
- Ranking graph: `topsis_ranking.png`

---

## 📈 Model Comparison Graph
Below is the visual comparison of pre-trained models based on TOPSIS scores:

![TOPSIS Model Ranking](topsis_ranking.png)

---

## ▶️ How to Run
1. Clone the repository
2. Run the Python script:
   ```bash
   python topsis.py
