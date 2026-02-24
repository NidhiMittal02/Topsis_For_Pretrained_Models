# 📊 Pretrained Conversational Model Selection using TOPSIS

---

## 📌 Objective

The objective of this project is to evaluate multiple pretrained conversational AI models from Hugging Face and select the best model using the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** method.

This project applies multi-criteria decision analysis to determine the most suitable conversational model based on quality, efficiency, and complexity.

---

## 🤖 Models Evaluated

The following pretrained conversational models were evaluated:

- Microsoft DialoGPT-small  
- Microsoft DialoGPT-medium  
- Facebook BlenderBot-400M-Distill  
- GPT-2  

---

## 🧪 Evaluation Criteria

The models were evaluated based on the following criteria:

| Criteria | Type | Description |
|----------|------|-------------|
| Coherence Score | Benefit | Measures conversational quality and response flow |
| Repetition Score | Benefit | Measures uniqueness of generated words |
| Generation Time | Cost | Time taken to generate output |
| Model Size | Cost | Approximate model size (Million parameters) |

---

## ⚖️ Weights Assigned

| Criteria | Weight |
|----------|--------|
| Coherence | 0.3 |
| Repetition | 0.2 |
| Time | 0.3 |
| Size | 0.2 |

Weights were assigned based on importance of response quality and computational efficiency.

---

## 📊 Decision Matrix (Sample Output)

| Model | Coherence | Repetition | Time | Size |
|--------|------------|------------|--------|--------|
| DialoGPT-small | 32.5 | 0.78 | 1.45 | 117 |
| DialoGPT-medium | 35.8 | 0.82 | 2.10 | 345 |
| BlenderBot-400M | 38.2 | 0.85 | 2.50 | 400 |
| GPT-2 | 30.1 | 0.75 | 1.30 | 124 |

---

## 🧮 TOPSIS Methodology

The following steps were applied:

1. Constructed the Decision Matrix  
2. Normalized the matrix  
3. Applied weights  
4. Determined ideal best and ideal worst  
5. Calculated separation distances  
6. Computed TOPSIS score  

### Formula Used:

Cᵢ = S⁻ / (S⁺ + S⁻)

Where:

- S⁺ = Distance from ideal best  
- S⁻ = Distance from ideal worst  

The model with the highest TOPSIS score is selected as the best model.

---

## 📈 Results

### 🏆 Best Model Selected:

Model Name: **microsoft/DialoGPT-small**  
TOPSIS Score: **0.69524**  

Dataset Used: Custom conversational prompt  
---

## 📊 Ranking Graph

The bar graph generated using Matplotlib shows the TOPSIS ranking of all conversational models.

<img width="714" height="726" alt="image" src="https://github.com/user-attachments/assets/d38d5703-007c-471c-be05-227abf18ed30" />


---

## 🏆 Conclusion

Based on multi-criteria decision analysis using TOPSIS, the selected model provides the best balance between:

- Conversational coherence  
- Response diversity  
- Computational efficiency  
- Model size  

This structured evaluation method ensures objective and data-driven model selection.

---

## 🧠 Tools & Libraries Used

- Python  
- Hugging Face Transformers  
- PyDecision  
- NumPy  
- Pandas  
- Matplotlib  
- Kaggle Notebook  

---
