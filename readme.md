# Student Performance Analysis 📊

## Project Overview
This project explores student performance using Python and Exploratory Data Analysis (EDA). It investigates how factors such as study time, parental education, absences, and previous academic grades relate to students' final mathematics grades.

The goal is to discover meaningful patterns in student performance through data analysis and visualization.

## Problem Statement
Student academic performance can be associated with several academic, family, and social factors.

This project analyzes student data to identify patterns and relationships that may help us better understand academic performance.

## Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset:** Student Performance
- **Subject:** Mathematics
- **File:** `student-mat.csv`
- **Records:** 395 students
- **Features:** 33 columns

The target variable is `G3`, representing the final mathematics grade.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure
```text
student-performance-analysis/
│
├── data/
│   ├── raw/
│   │   └── student-mat.csv
│   └── processed/
│
├── notebooks/
│   └── 01_student_performance_eda.ipynb
│
├── src/
│
├── visualisation/
│   ├── correlation_heatmap.png
│   ├── finalgrades_distribution.png
│   ├── student_age_distribution.png
│   └── studytime_vs_grade.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Exploratory Data Analysis

The project explores:

- Data overview and cleaning
- Distribution of student ages and final grades
- Study time and academic performance
- Parental education and student grades
- School absences and academic performance
- Correlation analysis
- Outlier detection
- Multivariate analysis

## Key Findings

## Visualizations

### 1. Age Distribution
## Visualizations

### 1. Age Distribution
![Age Distribution](visualisation/student_age_distribution.png)

# Key findings- Students vary from 15 to 22 with maximum number of students aged between 15-18

### 2. Final Grade Distribution
![Final Grade Distribution](visualisation/finalgrades_distribution.png)

# Key findings- graph is uniformly distributed between 5 and 20 with 0 as a potential outlier which need to be checked

### 3. Study Time vs Final Grade
![Study Time vs Final Grade](visualisation/studytime_vs_grade.png)

# Key findings- higher study time provides higher median final grade and the circle at 0 represents potential outlier

### 4. Correlation Heatmap
![Correlation Heatmap](visualisation/correlation_heatmap.png)

# Key findings- focusing on G1 , G2 and G3, the heatmap shows that the grades are highly interdependent/correlated to each other.

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/aryanpandeycodes/student-performance-analysis.git
   ```

2. Navigate into the project folder:

   ```bash
   cd student-performance-analysis
   ```

3. Install the required libraries:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `notebooks/01_student_performance_eda.ipynb`.

## Future Improvements

- Build a machine learning model to predict student grades.
- Compare different prediction algorithms.
- Develop an interactive dashboard for exploring student performance.

## Author

**Aryan Pandey**

GitHub: [@aryanpandeycodes](https://github.com/aryanpandeycodes)
