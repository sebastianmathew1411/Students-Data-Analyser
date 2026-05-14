# Students-Data-Analyser
Students data analyser using python (pandas,matplotlib)

# 📊 Students Data Analysis Project

## 📌 Overview
This project analyzes student marks using Python. It processes a CSV file and performs analysis like finding toppers, failed students, total passed/failed count, and average marks. It also visualizes results using graphs.

---

## 📂 Dataset
The dataset (`students.csv`) contains marks of students in:
- English
- Chemistry
- Maths
- Science

Each student also has a Roll Number.

---

## 🛠️ Technologies Used
- Python
- Pandas
- Matplotlib

---

## 📊 Project Features

### 🏆 Topper Analysis
- Calculates total marks for each student
- Finds the student with highest total marks using idxmax()

---

### ❌ Failed Students Analysis
- A student is considered failed if marks < 30 in any subject
- Counts failed students subject-wise:
  - English
  - Chemistry
  - Maths
  - Science

---

### 📈 Visualization of Failed Students
- Bar chart showing number of failed students in each subject
- Uses matplotlib.bar()

---

### 📊 Total Passed vs Failed Students
- Calculates total students who failed in at least one subject
- Computes:
  - Total passed students
  - Total failed students
- Displays results using a pie chart

---

### 📉 Average Marks Calculation
- Finds average marks for:
  - English
  - Chemistry
  - Maths
  - Science
- Uses .mean() function

---

### 📊 Average Marks Visualization
- Pie chart of average marks distribution
- Bar chart comparison of subject averages

---

## 🚀 How to Run
1. Open Google Colab or Jupyter Notebook  
2. Upload students.csv dataset  
3. Run the Python script step by step  

---

## 📌 Key Python Concepts Used
- DataFrame filtering (`df[df['Marks'] < 30]`)
- Aggregation (`mean`, `count`)
- Conditional logic
- Visualization with Matplotlib
- Data selection (`loc`, `idxmax`)

---

## 👨‍💻 Author
Sebastian Mathew
