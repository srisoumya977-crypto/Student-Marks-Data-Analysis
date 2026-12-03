# 📊 Student Marks Data Analysis

An exploratory data analysis (EDA) project analyzing student academic performance across Math, Reading, and Writing, as well as the relationship between daily study hours and exam scores.

---

## 🎯 Project Objective

This project answers five key analytical questions:
1. **What is the overall average student mark?**
2. **Who scored the highest and lowest overall averages?**
3. **Which subject has the best average performance?**
4. **Is there a relationship between study hours and exam marks?**
5. **Are there missing values, duplicate records, or outliers in the dataset?**

---

## 🛠️ Tools & Technologies Used

| Tool / Library | Purpose |
| :--- | :--- |
| **Python 3** | Core programming language |
| **NumPy** | Numerical computations |
| **Pandas** | Data loading, cleaning, and manipulation |
| **Matplotlib** | Base plotting and chart customization |
| **Seaborn** | Statistical data visualizations |
| **VS Code + Jupyter** | Development environment and notebook execution |

---

## 📁 Project Structure

```text
Student-Marks-Data-Analysis/
│
├── dataset/
│   ├── student_marks.csv                   # Main exam scores dataset (Math, Reading, Writing)
│   └── study_hours.csv                     # Supplementary dataset for study hours vs. marks
│
├── notebooks/
│   └── Student_Marks_Data_Analysis.ipynb   # Complete analysis & code notebook
│
├── visualizations/
│   ├── subject_average.png                 # Bar chart of average marks per subject
│   ├── marks_distribution.png              # Histogram + KDE of overall student averages
│   ├── subject_boxplot.png                 # Boxplot showing spread & outliers by subject
│   ├── correlation_heatmap.png             # Correlation matrix across subjects
│   └── study_hours_vs_marks.png            # Regression plot of study hours vs. marks
│
└── README.md                               # Project documentation
