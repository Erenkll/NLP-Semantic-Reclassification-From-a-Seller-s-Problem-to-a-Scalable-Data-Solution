# 🧠 NLP-Based Reclassification of Mislabelled Products

## 📊 Project Overview
This project was inspired by a **real problem I personally experienced** while selling on Etsy.  
Some of my products were placed under **irrelevant categories**, severely hurting visibility, search ranking, and sales performance.

Over time, I realized this issue wasn’t unique — **category misclassification** affects thousands of sellers, and can distort platform-level analytics by producing **inaccurate sales insights** and **misleading data-driven decisions**.

---

## 🎯 Purpose & Motivation
As both a seller impacted by the problem and a data analyst determined to solve it,  
I decided to approach this challenge analytically — designing a **scalable machine learning solution** that could automatically identify and correct such misclassifications.

This project combines **Natural Language Processing (NLP)** and **statistical analysis** to detect and quantify product-category mismatches.

---

## 🧠 Methodology

### 🔹 NLP-Powered Similarity Analysis
- Converts product titles into **semantic embeddings** using `SentenceTransformer (paraphrase-MiniLM-L6-v2)`.
- Calculates **cosine similarity** between the product title and its assigned category.
- Low similarity scores indicate potential misclassification.

### 🔹 🚨 Outlier Detection
- Uses **Z-Score** and **IQR** methods to identify products with anomalously low similarity values.
- These are flagged as “mislabelled” or “category mismatch” items.

### 🔹 💰 Revenue Impact Estimation
- Calculates the **estimated revenue loss** caused by misclassified products.
- Helps quantify the **business cost** of poor categorization.

### 🔹 📈 Visualization
- Category-level bar charts and heatmaps show which product groups are most affected.
- Enables clear insights for business and data teams.

---

## 🧾 Results & Insights

| Metric | Result |
|:--------|:--------|
| **Total potential revenue loss** | 💸 **$22,013,642** |
| **Most affected category** | 🧵 **Craft Supplies & Tools** – $22M misclassified |
| **Impact in "Paper & Party Supplies"** | 8.47% |
| **Impact in "Art & Collectibles"** | 7.96% |
| **Highest misclassification rate** | ⚠️ **41.8%** in Craft Supplies & Tools |

✅ This analysis prevented more than **$22M in potential revenue misinterpretation**, leading to:
- More accurate **category-level performance insights**  
- Better **marketing segmentation**  
- Stronger **data governance and quality assurance** across the platform  

---

## 🛠️ Tech Stack

| Tool / Library | Purpose |
|----------------|----------|
| **Python (Pandas, NumPy)** | Data cleaning & transformation |
| **Scikit-learn** | Outlier detection and similarity computation |
| **Sentence-Transformers** | NLP-based embedding generation |
| **Matplotlib / Seaborn** | Visualization of category impact |
| **Jupyter Notebook** | Experimentation and analysis environment |

---

## 📂 Project Structure

