# Exploring Keyword Co-occurrence Networks in Scientific Publications

## Introduction

This project explores relationships among keywords used in scientific publications through a keyword co-occurrence network. The main objective is to identify important research topics, examine how they are connected, and understand which keywords have the strongest presence within the dataset. By analyzing how frequently keywords appear together in articles, the network provides insights into the relationships between different research topics.

## Data Preparation and Network Overview

The original dataset contained 66 records, with each record representing a scientific research article. Each record included one article title in the Title field and up to 12 associated keywords in the Keyword 1 to Keyword 12 fields. Since articles contained different numbers of keywords, some missing values were expected. However, 17 records contained no keywords and were removed because they could not contribute to the analysis. The remaining 49 records were retained, and valid keywords were converted to lowercase to maintain consistency. This resulted in 248 unique keywords for the network analysis.

The resulting weighted, undirected network contained 248 nodes and 2,141 unique connections. Each node represents a keyword, while each connection represents two keywords appearing together in one or more articles. The connection weight indicates how many articles contain that particular keyword pair. These results show that the dataset contains numerous relationships among its research topics, rather than isolated keywords.

## Interpretation of Network Results

The degree and strength measures helped identify the most prominent keywords in the network. Degree represents the number of distinct keywords connected to a particular keyword, whereas strength represents the total frequency of its connections. **Organizational behavior** ranked highest in both measures, with a degree of 166 and a strength of 265. This means it was connected to 166 different keywords and had the highest overall co-occurrence frequency. Its leading position in both rankings suggests that organizational behavior is a particularly central topic in the publications analyzed.

Other prominent keywords included **organizational effectiveness**, **management science**, **personnel management**, and **decision making**. These keywords also ranked highly in both degree and strength, indicating that they are connected to many other topics and frequently appear alongside them. The rankings show that several management-related subjects have substantial connections within this dataset.

The comparison between degree and strength also provides useful insight. A keyword may be connected to many different keywords, while another may have fewer connections that occur more frequently. Therefore, degree reflects the breadth of a keyword's relationships, whereas strength reflects the overall frequency of those relationships. Considering both measures gives a more complete understanding of keyword importance in the network.

The edge-weight analysis further identified **organizational behavior** and **organizational effectiveness** as the most frequently co-occurring keyword pair, appearing together in 11 articles. This repeated association suggests a notable relationship between these two research topics within the dataset.

## Visualization and Conclusion

The scatter plot comparing degree and strength provides an overall view of how the number of connections relates to their combined co-occurrence frequency across all 248 keywords. It helps identify keywords that have both numerous connections and high total connection weights.

Overall, the analysis identifies organizational behavior as the most central keyword, while organizational effectiveness and other management-related topics also demonstrate substantial connectivity. The findings illustrate how co-occurrence network analysis can reveal prominent topics and recurring relationships in scientific publications. These conclusions reflect the patterns found in the dataset analyzed and should not be generalized to all scientific publications.

## AI Usage Disclosure Statement

ChatGPT (GPT - 6) was used to assist with understanding technical concepts, writing and refining Python code, explaining implementation approaches, and troubleshooting coding errors throughout the project. The assistance included data preprocessing, keyword co-occurrence matrix construction, NetworkX graph creation, degree and strength calculations, keyword rankings, and visualization. It was also used to clarify mathematical formulas and improve the presentation of project documentation. I independently executed and reviewed the code, verified the outputs, and interpreted the analytical findings.