# Project 3 - Keyword Network Analysis

## Overview
This project looks at the keywords of 49 management research articles published in 2003 and builds a keyword co-occurrence network from them. Two keywords are linked every time they show up in the same article, and the number of times they appear together is used as the weight of the link. After that I checked which keywords are the most connected and the most important in the network using node degree and node strength.

The main steps in the notebook are:
1. Load the dataset (each row is one article) with pandas
2. Extract the keywords (lowercase only) and build a symmetric co-occurrence (adjacency) matrix
3. Read the matrix and convert it into a weighted graph using NetworkX
4. Calculate degree and strength for each keyword
5. Show the top 10 keywords by degree and by strength
6. Show the top 10 keyword pairs by weight
7. Plot strength (y-axis) against degree (x-axis)

## Main findings
- The network has 248 keywords (nodes) and 2,141 links (edges)
- "organizational behavior" is the most central keyword (degree 166, strength 265)
- The strongest pair is "organizational behavior" and "organizational effectiveness" (appeared together 11 times)
- Degree and strength are almost linearly related because most pairs appear together only once

## Repo contents
- `Aditya_Mohanty.Project_3.ipynb` - the main notebook with all the code, explanations and outputs
- `keywords_data.csv` - the dataset (article titles and their keywords)
- `Project_3_Report.pdf` - one page report explaining the results
- `data/keywords_data.csv` - one csv file containing the dataset.

## How to run
Put all the files in the same folder, open the notebook in Jupyter and run all the cells from top to bottom. The libraries needed are pandas, networkx and matplotlib.
