# Visualizing Nobel Prize History

This project explores the historical distribution of Nobel Prize laureates between 1901 and 2023, focusing on demographic, geographical, and gender-related patterns.

The project was completed as part of the DataCamp Data Scientist Career Track. Using Python, the Nobel Prize dataset was analyzed to answer several data-driven questions about Nobel Prize laureates.

## Project Objectives

The main objective is to explore the historical Nobel Prize dataset and answer the following questions:

- Which gender appears most frequently among Nobel Prize laureates?
- Which country has the highest number of laureates by birth country?
- During which decade was the proportion of US-born laureates the highest?
- In which decade and category was the proportion of female laureates the highest?
- Who was the first female Nobel Prize laureate, and in which category did she receive the award?
- Which individuals and organizations have received the Nobel Prize more than once?

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Seaborn
- Jupyter Notebook

## Dataset

The project uses `nobel.csv`, a dataset containing Nobel Prize laureate information sourced from the Nobel Prize API.

**Dataset overview:**

- **Number of records:** 1,000
- **Number of columns:** 18
- **Year range:** 1901-2023
- **Number of prize categories:** 6

The dataset includes information such as award year, prize category, laureate name, birth country, gender, prize share, and affiliated organization.

## Analysis and Key Findings

### 1. Gender Distribution

The most frequently occurring gender among Nobel Prize laureates was identified using the mode.

**Finding:** Male

### 2. Laureates by Birth Country

The most frequently occurring birth country among Nobel Prize laureates was identified.

**Finding:** United States of America

### 3. Proportion of US-Born Laureates by Decade

The award years were grouped into decades, and the proportion of US-born laureates was calculated for each period.

**Finding:** The highest proportion was observed in the 2000s.

### 4. Female Laureates by Decade and Category

The proportion of female laureates was calculated by grouping the data by decade and prize category.

**Finding:** The highest proportion was observed in the Literature category during the 2020s.

### 5. First Female Nobel Prize Laureate

Female laureates were sorted by award year to identify the first woman to receive a Nobel Prize.

**Finding:** Marie Curie, née Sklodowska - Physics.

### 6. Multiple Nobel Prize Laureates

Individuals and organizations with at least two Nobel Prize awards were identified using value counts.

**Findings:**

- Comité international de la Croix Rouge (International Committee of the Red Cross)
- Linus Carl Pauling
- John Bardeen
- Frederick Sanger
- Marie Curie, née Sklodowska
- Office of the United Nations High Commissioner for Refugees (UNHCR)

## Project Structure

```text
VisualizingNobelPrizeHistory/
│
├── notebook.ipynb
├── nobel.csv
├── Nobel_Prize.png
└── README.md
```

## How to Run

1. Clone or download the repository.
2. Install the required Python libraries.
3. Launch Jupyter Notebook.
4. Open `notebook.ipynb` and run the cells sequentially.

Install the required libraries:

```bash
pip install pandas numpy seaborn jupyter
```

**Note:** The notebook currently references the dataset as `data/nobel.csv`, while the CSV file is located in the project root directory. Before running the notebook, either move the CSV file into a `data` folder or update the loading statement:

```python
df = pd.read_csv("nobel.csv")
```

## Skills Applied

- Exploratory Data Analysis (EDA)
- Data Manipulation with Pandas
- Data Filtering and Grouping
- GroupBy and Aggregation
- Boolean Indexing
- Statistical Summarization
- Time-Based Data Analysis
- Categorical Data Analysis
- Data-Driven Problem Solving

---

**Project:** DataCamp - Data Scientist Career Track  
**Topic:** Visualizing Nobel Prize History
