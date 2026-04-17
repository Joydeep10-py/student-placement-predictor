# 🎓 Student Placement Predictor: Binary Classification 🚀

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)

An end-to-end Machine Learning implementation designed to predict student placement eligibility. This project leverages **Logistic Regression** to analyze the relationship between academic performance (CGPA) and cognitive ability (IQ) to forecast career outcomes.

---

## 📌 Project Overview
As part of my technical portfolio at **VIT Bhopal University**, I developed this predictor to demonstrate a standard Data Science lifecycle—from raw data ingestion to model deployment and visualization.

### Key Objectives:
* **Predictive Modeling:** Use binary classification to determine placement status (1 = Placed, 0 = Not Placed).
* **Data Preprocessing:** Implement feature scaling to optimize model convergence.
* **Visual Analysis:** Map the decision boundary to understand how the model distinguishes candidate profiles.

---

## 🛠️ Tech Stack & Tools
* **Core Engine:** Python
* **Data Wrangling:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (Logistic Regression, Train-Test-Split)
* **Visualization:** Matplotlib, Mlxtend

---

## 📊 The Data Science Workflow
This project follows a rigorous engineering pipeline to ensure high accuracy and reproducibility:

### 1. Data Cleaning & EDA
* Removed redundant indexing columns (`Unnamed: 0`) to streamline the feature set.
* Performed Exploratory Data Analysis (EDA) using scatter plots to identify patterns between CGPA, IQ, and placement success.

### 2. Feature Engineering
* **Splitting:** Partitioned data into a 90% training and 10% testing split to validate model performance.
* **Scaling:** Applied `StandardScaler` to normalize feature magnitudes, ensuring the model treats CGPA and IQ with appropriate weight.

### 3. Training & Evaluation
* Implemented a **Logistic Regression** classifier to find the optimal linear decision boundary.
* Achieved an **Accuracy Score** of 1.0 (100%) on the test set, demonstrating the model's effectiveness on the provided sample.

---

## 📈 Insights & Visualization
The model generates a **Decision Boundary** that reveals the predictive threshold. Students with a balanced profile of high CGPA and IQ are effectively classified into the "Placed" category.

> **Note:** Visualization is powered by the `plot_decision_regions` library, offering a clear graphical representation of how the algorithm separates different classes.

---

## ⚙️ Installation & Usage
To run this project locally, clone the repository and install the required dependencies:

```bash
# Clone the repository
git clone [https://github.com/Joydeep10-py/student-placement-predictor.git](https://github.com/Joydeep10-py/student-placement-predictor.git)

# Navigate to project folder
cd student-placement-predictor

# Install dependencies
pip install pandas matplotlib scikit-learn mlxtend
```
---

## ⚖️ Professional Ethics & Authenticity
In alignment with my advocacy for **responsible technology use**, this project emphasizes data integrity and authentic online representation. It serves as a foundational step toward more complex AI systems, building on my established experience with **RAG-based** architectures and technical capstone projects like the Placement Tier Predictor and Fitness Level Classifier.

## 👤 About the Author
**Joydeep Samanta** *AI Engineer | Full Stack Developer*

* **Institution:** Student at VIT Bhopal University
* **Academic Performance:** Maintained an 8.5 CGPA
* **Technical Expertise:** Deeply engaged in Python, LangChain, and Retrieval-Augmented Generation (RAG) systems.
* **Lifestyle & Interests:** Passionate about fitness and bodybuilding, frequently integrating data science into health tracking.
* **Community:** Active collaborator within student-led organizations and hackathons like "Summer of Codefest".

---
