# Does a Higher GDP Mean a Happier Country?
### A Data Analysis of the 2015 World Happiness Dataset

**Name:** 林智裕  
**Class:** 生科系1A  
**Date:** 07/12/2026  

---

## 1. About Me
My name is 林智裕. I am a 1st-year student at **NTOU (National Taiwan Ocean University)**, currently learning Python and how to use it to analyze and showcase simple datasets.

---

## 2. My Question
**Research Question:** Is there a relationship between a country's GDP per capita and its overall happiness score?

The purpose of this project is to analyze whether countries with higher GDP per capita tend to have higher happiness scores. Using a scatter plot and a bar chart to showcase the data, this project examines the relationship between the two variables.

---

## 3. My Dataset
For this project, I use the `2015.csv` file from the World Happiness Report dataset on Kaggle. The dataset contains information for **158 countries** across **12 columns**:
* Country
* Region
* Happiness Rank
* Happiness Score
* Economy (GDP per Capita)
* Family
* Health (Life Expectancy)
* Freedom
* Trust (Government Corruption)
* Generosity
* Dystopia Residual

The two main variables in this analysis are **`Economy (GDP per Capita)`** and **`Happiness Score`**. Note that the GDP per capita field represents an index/score indicating how much GDP contributes to the happiness score, rather than a direct currency amount.

* **Dataset Source:** [World Happiness Report on Kaggle](https://www.kaggle.com/datasets/unsdsn/world-happiness?resource=download)

---

## 4. Python Tools
I used **Google Colab** to write and run the Python code, relying on the following main libraries:
* **`pandas`**: Reading and organizing the CSV file
* **`matplotlib`**: Creating graphs and visualizations
* **`NumPy`**: Calculating the linear trend line

```python
import pandas as pd

df = pd.read_csv('/content/2015.csv')
```
*Imports `pandas` and reads the 2015 CSV file into a DataFrame called `df`.*

```python
correlation = df['Economy (GDP per Capita)'].corr(df['Happiness Score'])
```
*Calculates the Pearson correlation coefficient between the GDP per capita index and the happiness score.*

```python
plt.scatter(df['Economy (GDP per Capita)'], df['Happiness Score'])
plt.xlabel('GDP per Capita')
plt.ylabel('Happiness Score')
plt.show()
```
*Creates a scatter plot where each dot represents one country.*

---

## 5. Results

### Figure 1: GDP per Capita vs. Happiness Score
![GDP per Capita vs. Happiness Score (2015)](images/gdp_vs_happiness_scatter.png)

The scatter plot shows a clear upward trend. The correlation between GDP per capita and happiness score is **0.781**, which indicates a fairly strong positive linear relationship in this dataset. In general, countries with higher GDP per capita index values tend to have higher happiness scores. However, the relationship is not perfect, showing that GDP alone does not determine a country's happiness.

### Figure 2: 10 Countries with the Highest Happiness Scores
![Top 10 Happiest Countries (2015)](images/top_10_happiest_countries.png)

The bar chart compares the ten countries with the highest happiness scores in 2015. **Switzerland** holds the highest score in this dataset at **7.587**, followed closely by Iceland, Denmark, and Norway.

### Key Dataset Statistics

| Measurement | GDP per Capita | Happiness Score |
| :--- | :---: | :---: |
| **Average** | 0.846 | 5.376 |
| **Minimum** | 0.000 | 2.839 |
| **Maximum** | 1.690 | 7.587 |

---

## 6. Code I Can Explain
The following three lines are core parts of my project, demonstrating how I loaded the dataset, measured the relationship between two variables, and plotted the results:

1. **Loading the dataset:**
   ```python
   df = pd.read_csv('/content/2015.csv')
   ```
   This line reads the 2015 CSV file and stores its data in a `pandas` DataFrame named `df`. A DataFrame is a table structure that makes it easier to organize and analyze data.

2. **Calculating correlation:**
   ```python
   correlation = df['Economy (GDP per Capita)'].corr(df['Happiness Score'])
   ```
   This line calculates the correlation between GDP per capita values and happiness scores, helping show whether the two variables have a positive or negative linear relationship.

3. **Plotting the data:**
   ```python
   plt.scatter(df['Economy (GDP per Capita)'], df['Happiness Score'])
   ```
   This line generates a scatter plot where each dot represents one country, with GDP per capita on the horizontal axis and happiness score on the vertical axis.

---

## 7. How I Used GenAI
I used generative AI to help me understand how to write Python code for reading the CSV file, calculating correlation, and creating graphs. I reviewed the generated code and analyzed the resulting charts from the dataset to understand the relationship between the variables.

* **Example Prompt:** *"Can you code a scatter plot graph using this file [The 2015 World Happiness Report.csv file] so I may implement it into Google Colab in Python?"*

---

## 8. What I Learned
Through this project, I learned how to load and inspect a CSV file with `pandas` and create clear visualizations with `matplotlib`. I also learned an important statistical concept: correlation can show how strongly two variables move together, but it does not prove that one variable causes the other.

---

## 9. Notebook
* **Google Colab Notebook:** [View Notebook on Google Drive](https://drive.google.com/file/d/1a9YNy7pgkolJClBNCFkC-mDXdh_PpvIi/view?usp=sharing)

---

## 10. Project Demo Video
* **Video File:** `video/project_demo.mp4`

In the demonstration, I show the project `README.md`, open and run the notebook, explain both figures, and describe at least one Python code block in my own words.
