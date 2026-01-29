# Public Policy Document Classification & Analysis

## Executive Summary
The XN Project is a data analytics and machine learning initiative developed in collaboration with **Northeastern University** and **CIVA**. The project uses demographic data and public policy documents to build predictive models that analyze, classify, and evaluate public policies. The objective is to support policymakers with **data-driven insights** that lead to more effective, equitable, and targeted policy decisions across diverse population groups.

---

## Business Problem
Traditional public policy decision-making often relies on broad assumptions and manual analysis, which can overlook the diverse needs of different demographic groups. As a result, policies may be inefficient, ineffective, or unevenly beneficial.

This project addresses that gap by:
- Using data analytics and machine learning
- Analyzing demographic patterns and policy text
- Identifying which policy areas deliver the most impact

The goal is to make public policy evaluation more **objective, scalable, and evidence-based**.

---

## Data Analysis & Visualizations
We performed extensive **Exploratory Data Analysis (EDA)** to understand policy trends and demographic behavior.

### Key Visual Insights
- **Policy Category Distribution (Bar Charts)**  
  Infrastructure, Community, and Safety emerged as the most frequent policy categories.

- **Policy Trends Over Time**  
  Fiscal-year analysis highlighted periods of increased policy activity.

- **Demographic Analysis (Histograms)**  
  Age distributions revealed demographic patterns that informed targeted policy recommendations.

- **User Interest Distribution (Pie Charts)**  
  Showed how public interest varies across policy areas such as Safety, Education, and Infrastructure.

- **Text Analysis Visuals**  
  Word clouds highlighted frequently occurring keywords in policy documents, reinforcing EDA findings.

---

## Methodology
The project followed a structured, end-to-end analytics workflow.

### 1. Data Preparation
- Cleaned and structured demographic and policy datasets
- Extracted text from policy documents

### 2. Text Processing
- Tokenization  
- Stopword removal  
- Lemmatization  
- TF-IDF vectorization for feature extraction  

### 3. Predictive Modeling
- Trained multiple supervised learning models:
  - Decision Tree
  - K-Nearest Neighbors (KNN)
  - Random Forest
- Evaluated models using:
  - Accuracy
  - Precision
  - Recall
  - F1-score

### 4. Model Evaluation
- Compared model performance across policy categories
- Identified strengths and limitations of each algorithm

---

## Key Findings
- Infrastructure and Safety policies consistently showed high impact across demographic groups
- Education and Community services demonstrated strong alignment with public interest
- Machine learning models successfully classified policy documents and revealed patterns not easily identifiable through manual analysis

---

## Recommendations
Based on the analysis and model outputs:
- Prioritize Infrastructure, Safety, Education, and Community policies
- Integrate predictive analytics into policy decision-making workflows
- Continuously retrain models as new data becomes available
- Encourage collaboration between policymakers, analysts, and community stakeholders
- Increase transparency in how policies are evaluated and selected

---

## Technologies Used
- Python
- Pandas, NumPy
- NLTK (text preprocessing)
- Scikit-learn
- TF-IDF Vectorization
- Decision Tree, Random Forest, KNN
- Jupyter Notebook
- Matplotlib / Seaborn

---

## Project Outcome
This project demonstrates how **NLP and machine learning** can be applied to real-world public policy challenges. By transforming unstructured policy text and demographic data into actionable insights, the XN Project highlights the value of **data-driven decision-making** in public administration.

---

## Future Improvements
- Apply advanced NLP models (BERT / Transformers)
- Incorporate real-time data sources
- Expand demographic and regional coverage
- Deploy the model as an API or interactive dashboard
- Conduct bias and fairness analysis on model predictions

---

## Author
**Pinkesh Tandel**  
Data Analyst | NLP & Machine Learning  
Master of Professional Studies in Analytics – Northeastern University, Vancouver, BC  

I am a data analytics graduate with hands-on experience in data analysis, natural language processing, machine learning, and data visualization. This project demonstrates my ability to apply predictive analytics and NLP techniques to real-world public policy challenges.

- GitHub: https://github.com/yourusername  
- LinkedIn: https://linkedin.com/in/yourprofile
