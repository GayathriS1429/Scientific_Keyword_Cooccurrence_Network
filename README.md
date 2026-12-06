# Exploring Keyword Co-occurrence Networks in Scientific Publications

## Project Overview

This project investigates relationships and patterns among keywords in scientific publications through the construction and analysis of a keyword co-occurrence network. It aims to identify prominent research themes, examine keyword connectivity, and uncover frequently occurring relationships between publication topics.

Using Python, Pandas, and NetworkX, the project transforms publication keyword data into an undirected weighted network and applies network analysis techniques to explore the structure, connectivity, and strength of relationships within the keyword network.

## Project Objectives

- Inspect and preprocess scientific publication keyword data to ensure consistency and reliability.
- Extract unique keywords and construct a weighted co-occurrence matrix.
- Represent keyword relationships through an undirected weighted network.
- Calculate node degree and strength to evaluate keyword connectivity and co-occurrence intensity.
- Identify the top 10 keywords based on degree and strength.
- Determine the 10 most frequently co-occurring keyword pairs.
- Visualize the relationship between keyword degree and strength using a scatter plot.

## Dataset

The project uses `keywords_data.csv`, a dataset containing scientific publication records with article titles and up to 12 keyword columns.

Each row represents an individual publication, while the keyword columns contain the associated research terms. Since publications contain varying numbers of keywords, the dataset includes missing values in some keyword columns.

The dataset was examined and preprocessed through the following steps:

- Inspected the dataset structure, dimensions, column names, data types, and missing values.
- Identified and removed records that contained no keywords and could not contribute to the network.
- Handled missing keyword values while retaining valid publication records.
- Converted keywords to lowercase to maintain consistency during co-occurrence analysis.
- Preserved the original dataset without modifying the source file.

### Data Summary

| Description | Result |
|---|---:|
| Original records | 66 |
| Records without keywords removed | 17 |
| Valid publication records retained | 49 |
| Unique keywords extracted | 248 |
| Unique co-occurring keyword pairs | 2,141 |

## Methodology

The project follows seven main tasks:

**1. Dataset Inspection**

Loaded the original dataset and performed an initial examination of its dimensions, structure, column names, data types, and missing-value distribution to understand the data quality and preprocessing requirements.

**2. Data Cleaning and Co-occurrence Matrix Construction**

Removed records containing no keywords, converted valid keywords to lowercase, and handled missing values. Constructed a symmetric weighted co-occurrence matrix in which each cell represents the number of publications in which a pair of distinct keywords appears together.

**3. Network Construction**

Transformed the co-occurrence matrix into an undirected weighted graph using NetworkX. Each unique keyword represents a node, while an edge represents a co-occurrence relationship between two keywords. Edge weights indicate the frequency with which the corresponding keyword pair appears together across publications.

**4. Degree and Strength Calculation**

Calculated two network metrics for every keyword to examine its connectivity and the overall frequency of its relationships:

- **Degree:** The number of distinct keywords connected to a particular keyword.
- **Strength:** The sum of the weights of all connections associated with a particular keyword.

**5. Top 10 Keywords by Degree and Strength**

Generated two separate ranked lists to identify the 10 most connected keywords and the 10 keywords with the highest total co-occurrence weights. These rankings provide complementary perspectives on keyword importance within the network.

**6. Top 10 Keyword Pairs by Weight**

Identified and ranked the 10 keyword pairs with the highest co-occurrence weights to highlight the most frequently associated research terms.

**7. Degree and Strength Visualization**

Created a scatter plot to examine the relationship between keyword connectivity and co-occurrence intensity. Degree is represented on the X-axis, while strength is represented on the Y-axis, with each point corresponding to an individual keyword in the network.

## Key Findings

- The analysis identified **248 unique keywords** connected through **2,141 unique co-occurring keyword relationships**.
- **Organizational behavior** emerged as the most prominent keyword, recording the highest degree of **166** and strength of **265**, indicating extensive connectivity and frequent co-occurrence with other keywords.
- **Organizational effectiveness** ranked second in both metrics, with a degree of **104** and strength of **144**.
- **Management science** ranked third in both metrics, with a degree of **102** and strength of **136**.
- The most frequent keyword pair was **organizational behavior and organizational effectiveness**, with a co-occurrence weight of **11**, meaning the two keywords appeared together in 11 publications.
- The scatter plot provides a visual comparison of degree and strength across all keywords, showing how the number of distinct connections relates to the total co-occurrence weight of each keyword.

## Technologies Used

- **Python 3.11** – Core programming language for data processing and analysis.
- **Pandas** – Dataset loading, preprocessing, manipulation, and tabular analysis.
- **NumPy** – Numerical operations and data handling.
- **NetworkX** – Construction and analysis of the undirected weighted keyword network.
- **Matplotlib** – Visualization of the relationship between network metrics.
- **Jupyter Notebook** – Interactive environment for implementing, documenting, and presenting the analysis.
- **Git and GitHub** – Version control and project repository management.

## Project Structure

```text
Scientific_Keyword_Cooccurrence_Network/
│
├── data/
│   ├── raw/
│   │   └── keywords_data.csv
│   └── processed/
│       └── cleaned_keywords.csv
│
├── notebooks/
│   └── notebook.ipynb
│
├── outputs/
│   └── figures/
│       └── degree_vs_strength.png
│
├── .gitignore
├── requirements.txt
├── README.md
└── report.md
```

## Installation and Execution

The following instructions explain how to set up the project environment, install the required dependencies, and execute the analysis.

**Prerequisites:**
- Python 3.11 or later
- Git
- Jupyter Notebook

**1. Clone the repository**

```bash
git clone https://github.com/GayathriS1429/Scientific_Keyword_Cooccurrence_Network.git
```

**2. Navigate to the project directory**

```bash
cd Scientific_Keyword_Cooccurrence_Network
```

**3. Create a virtual environment**

```bash
python -m venv key_venv
```

**4. Activate the virtual environment (Windows)**

```bash
.\key_venv\Scripts\activate
```

**5. Install the required packages**

```bash
pip install -r requirements.txt
```

**6. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open `notebooks/notebook.ipynb` and execute the cells sequentially, starting with the dataset inspection and proceeding through all seven analysis tasks.

## Outputs

The project generates the following analytical outputs:

- A cleaned keyword dataset containing valid publication records.
- A symmetric weighted keyword co-occurrence matrix.
- An undirected weighted keyword network.
- Degree and strength measurements for all 248 keywords.
- Separate ranked tables of the top 10 keywords by degree and strength.
- A ranked table of the 10 most frequently co-occurring keyword pairs.
- A scatter plot illustrating the relationship between degree and strength.

The final scatter plot is saved as `outputs/figures/degree_vs_strength.png`.

## Conclusion

This project demonstrates how keyword co-occurrence analysis and network analysis can be applied to explore relationships and identify prominent themes within scientific publications. By transforming publication keywords into a weighted network, the analysis provides insights into keyword connectivity, co-occurrence frequency, and relationships between research topics.

Through data preprocessing, co-occurrence matrix construction, network metric calculations, and visualization, the project demonstrates an end-to-end analytical workflow using Python. It also provides practical experience in extracting meaningful patterns from structured data and interpreting relationships through network-based analytical techniques.