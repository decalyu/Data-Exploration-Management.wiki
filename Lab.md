# 🚀 Data Exploration & Management Lab

## 📌 Table of Contents

1. [🎯 Introduction](#1️⃣-🎯-introduction)  
2. [📂 Exploring the Notebooks](#2️⃣-📂-exploring-the-notebooks)  
3. [🔍 Code Explanation](#3️⃣-🔍-code-explanation)  
   - [📜 Importing Libraries](#📜-importing-libraries)  
   - [🧹 Loading and Cleaning Data](#🧹-loading-and-cleaning-data)  
   - [✅ Data Validation](#✅-data-validation)  
   - [📊 Data Visualization](#📊-data-visualization)  
4. [🎉 Wrapping Up](#4️⃣-🎉-wrapping-up)  
5. [🔜 Next Steps](#🔜-whats-next-welcome-to-part-2)

---

## 1️⃣ 🎯 Introduction

Welcome to the **Data Exploration & Management Lab!** 🎉 This lab will guide you through understanding how to analyze datasets and generate insightful visualizations using **Python** and **Jupyter Notebook**. Don't worry if you're new to coding—we'll break everything down step by step! 😊

By the end of this section, you will:
✅ Know how to navigate Jupyter Notebook 🖥️  
✅ Explore a real-world dataset 📊  
✅ Create cool graphs and charts to uncover trends! 📉📈  

Let's dive in! 🚀

---

## 2️⃣ 📂 Exploring the Notebooks

### **🔹 Step 1: Open and Run the Provided Notebooks**

To get started, open **Jupyter Notebook** and navigate to:
- `data_exploration.ipynb` 📒 – Your main workbook!
- `dataset.ipynb` 🧐 – A deeper dive into data analysis.
- `titanic.csv` 🚢 – The dataset we’ll be working with.

> **Tip:** Jupyter Notebook lets you run Python code in small, manageable chunks. If something doesn’t work, no worries—just tweak the code and try again! 🛠️

---

## 3️⃣ 🔍 Code Explanation

### **📜 Importing Libraries**
Before we do anything, we need to **import some Python libraries**. These are like tools in a toolbox—they help us manipulate data and create visualizations. 🔧

```python
import pandas as pd  # 📋 For handling and analyzing structured data
import matplotlib.pyplot as plt  # 🎨 For creating charts and graphs
import seaborn as sns  # 🖌️ A prettier way to make statistical visualizations
```

- `pandas` 🐼: Think of this as Excel for Python! It helps us **read, clean, and analyze data**.
- `matplotlib.pyplot` 🎭: This library lets us **create charts and visualizations**.
- `seaborn` 🎨: A **fancier version of matplotlib** that makes our charts look sleek! 😎

---

### **🧹 Loading and Cleaning Data**
Now, let’s **load the Titanic dataset** (yes, from the famous ship 🚢) and **clean it up** so we can analyze it properly.

```python
# Load the Titanic dataset
df = pd.read_csv("titanic.csv")

# Ensure column names are lowercase and stripped of extra spaces
df.columns = df.columns.str.strip().str.lower()
```

- `pd.read_csv("titanic.csv")` 📂 – Loads the dataset into Python.
- `df.columns.str.strip().str.lower()` ✏️ – Standardizes column names:
  - **Removes spaces** (important when dealing with messy data!).
  - **Converts everything to lowercase** so we don’t have to worry about case sensitivity.

```python
# Display basic dataset information
print(df.info())
```

- `df.info()` 🔎 – Gives us an overview of the dataset, like how many missing values exist.

---

### **✅ Data Validation**
Before we start analyzing, let’s **make sure we have all the necessary data**. Imagine baking a cake 🎂—we need to check if we have flour, eggs, and sugar before we start!

```python
# Check if required columns exist
required_columns = ["age", "fare", "survived", "pclass"]
missing_columns = [col for col in required_columns if col not in df.columns]

if missing_columns:
    print(f"❌ Error: Missing columns in dataset: {missing_columns}")
    exit()
```

- **Why do we need this?** 🤔 If the dataset is missing key pieces of information (like `age` or `fare`), our analysis **won’t make sense**!
- **How does this work?** 🧐
  - We create a **list of important columns**.
  - If any of them are missing, we print an error message and **stop the program**.

```python
# ✅ Fix missing values
df.fillna({"age": df["age"].median(), "fare": df["fare"].median()}, inplace=True)
```

- Missing values? **No problem!** We replace them with the **median** (a smart way to fill gaps without messing up the data). 🎯

---

### **📊 Data Visualization**

Data visualization helps us **see patterns** and **understand trends** in our data. Let's explore different ways to visualize our dataset!

#### **📊 Histogram: Age Distribution**
Histograms show how data is distributed. Here, we plot the **age distribution** of Titanic passengers to see which age groups were most common.

```python
plt.figure(figsize=(8, 5))
df["age"].hist(bins=20, color='skyblue', edgecolor='black')
plt.xlabel("Age")
plt.ylabel("Count")
plt.title("Age Distribution of Titanic Passengers")
plt.grid(axis='y', linestyle='--', alpha=0.7)
plt.show()
```

- **bins=20**: Splits age values into 20 intervals.
- **color='skyblue'**: Makes the bars visually appealing.
- **edgecolor='black'**: Clearly defines bar edges.
- **plt.grid()**: Adds a subtle grid for easier interpretation.

#### **📉 Scatter Plot: Fare vs Age (Colored by Survival)**
Scatter plots help us identify relationships between variables. Here, we check if younger or wealthier passengers had better survival chances.

```python
plt.figure(figsize=(8, 5))
sns.scatterplot(x=df["fare"], y=df["age"], hue=df["survived"], palette="coolwarm", alpha=0.7, edgecolor='black')
plt.xlabel("Fare")
plt.ylabel("Age")
plt.title("Fare vs Age (Colored by Survival)")
plt.legend(title="Survival Status", labels=["Did Not Survive", "Survived"])
plt.show()
```

- **hue=df["survived"]**: Colors data points based on survival.
- **palette='coolwarm'**: Uses cool colors for non-survivors, warm colors for survivors.
- **alpha=0.7**: Makes points slightly transparent to avoid clutter.
- **edgecolor='black'**: Ensures better visibility of overlapping points.

#### **📦 Box Plot: Fare Distribution by Passenger Class**
Box plots show data distribution and highlight outliers. This plot compares ticket fares across different classes.

```python
plt.figure(figsize=(8, 5))
sns.boxplot(x=df["pclass"], y=df["fare"], hue=df["pclass"], palette="Set2")
plt.xlabel("Passenger Class")
plt.ylabel("Fare")
plt.title("Passenger Class vs Fare Distribution")
plt.legend(title="Class")
plt.grid(axis='y', linestyle='--', alpha=0.7)
plt.show()
```

- **Box plots summarize statistics**:
  - The **box** represents the middle 50% of the data.
  - The **line inside the box** is the median.
  - **Whiskers** extend to show variability outside the middle 50%.
  - **Dots outside whiskers** are outliers (e.g., passengers who paid exceptionally high fares).
- **pclass=x-axis**: Compares fares across passenger classes.
- **hue=df["pclass"]**: Colors boxes by passenger class.
- **plt.grid()**: Adds light horizontal grid lines for readability.

#### **📈 Line Chart: Fare Trend by Age Group**
Line charts help show **trends over a continuous range**. Let's examine how fares change across different age groups.

```python
plt.figure(figsize=(8, 5))
sns.lineplot(x=df["age"], y=df["fare"], marker="o", color='blue')
plt.xlabel("Age")
plt.ylabel("Fare")
plt.title("Fare Trend by Age Group")
plt.grid(axis='y', linestyle='--', alpha=0.7)
plt.show()
```

- **marker='o'**: Marks each data point with a small dot.
- **plt.grid()**: Enhances readability by adding grid lines.
- **Observations**: Check if older passengers paid higher fares!

---

# 🎉 Congratulations on Completing Part 1!

## 🎯 What You've Accomplished

Woohoo! 🎉 You did it! You’ve successfully conquered **Part 1: Using a Local Computer** for data exploration and management. Along the way, you’ve built an impressive skill set, including:

✅ **Loading and Cleaning Data** 🧹 – Importing datasets like a pro, filling in missing values, and making sure everything is structured just right.  
✅ **Validating Data** 🔍 – Ensuring your dataset is solid, error-free, and ready for action.  
✅ **Visualizing Data** 📊 – Crafting eye-catching histograms, insightful scatter plots, and informative box plots to uncover hidden trends.  
✅ **Mastering Jupyter Notebook** 💻 – Running Python scripts with ease, making data analysis more interactive and fun.  

You’ve laid the groundwork for working with real-world data, and now it’s time to take things **to the next level!** 🚀

---

## 🔜 What’s Next? Welcome to Part 2!

Get ready to **level up** your skills as we dive into **Part 2: Using High-Performance Computing (HPC)!** 🌟 In this next chapter, you will:

🚀 **Explore HPC Systems** 💻 – Learn how to log in, navigate, and unleash the power of supercomputers!  
🔄 **Master Data Transfers** – Upload and download massive datasets between your local machine and the HPC environment with ease.  
📈 **Optimize Data Management** – Handle large-scale data efficiently and work like a true data scientist.  
📒 **Run Jupyter on HPC** – Supercharge your Jupyter Notebook by running it on an HPC cluster for even more computing power!  

By the end of Part 2, you’ll be handling **big data like a champ**, making complex computations look easy, and preparing for even more advanced data science adventures! 🚀🔥

Buckle up—this is going to be **EPIC!** Let’s go! 🚀🎯
---
